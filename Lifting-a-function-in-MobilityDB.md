This document explains the steps to lift a function in MobilityDB.

Lifting is a powerful mechanism allowing to "temporally extend" a traditional "static" function. Consider the arithmetic operators  `+`, `-`, `*`, and `/`. These operators require two arguments, each one can be either an integer or a float, and return as result either an integer or a float depending on the type of the arguments. Lifting these operators means that we allow one or both arguments to be temporal numbers and the result would also be a temporal number. As another example, consider the traditional distance function between two points, which in PostGIS is implemented by the `ST_Distance` function. This function requires two geometries or two geographies as arguments and returns the distance between them. Lifting this function would allow one or the two arguments to be a temporal point and the result would be a temporal float.

MobilityDB provides a generic infrastructure for lifting functions and operators on temporal types. These functions are used for lifting arithmetic operators (`+`, `-`, `*`, `/`), Boolean operators (`and`, `or`, `not`), comparisons (`<`, `<=`, `>`, `>=`), distance (`<->`), spatial relationships (`tcontains`), etc.

The lifting of functions and operators must take into account the following characteristic of the function to be lifted
1. The number of arguments of the function, as follows,
   - binary functions and operators, such as arithmetic functions or binary spatial relationships functions (e.g., `tintersects`).
   - ternary functions, such as spatial relationships functions that need an additional parameter (e.g., `tdwithin`).
   - quaternary functions which apply binary operators (e.g., `+` or `<`) to temporal number types that can be of different base type (that is, integer and float), and thus the third and fourth arguments are the Oids (i.e., PostgreSQL object identifiers) of the first two arguments.
2. The type of the arguments
   - a temporal type and a base type. In this case the non-lifted function is applied to each instant of the temporal type.
   - two temporal types. In this case the operands must be synchronized and the function is applied to each pair of synchronized instants.
3. Whether the function has instantaneous discontinuities at the crossings. Examples of such functions are temporal comparisons for temporal floats or temporal spatial relationships since the value of the result may change immediately before, at, or immediately after a crossing.
4. Whether intermediate points must be added to take into account the crossings or the turning points (i.e., local minimum/maximum) of the function. For example, `tfloat + tfloat` only needs to synchronize the arguments while `tfloat * tfloat` requires in addition to add the turning point, which is the timestamp between the two consecutive synchronized instants in which the linear functions defined by the two segments are equal. Similarly, none of the arithmetic operators (`+`, `-`, `*`, `/`) require to add a turning point when computing `tfloat <op> base` but for when computing the temporal distance `tpoint <-> point` we need to add a turning point at the shortest distance between the temporal point and the point.

We will sketch the steps to lift a function using as example the temporal distance operator. In this case, PostGIS already provides the function to be lifted with signature `ST_Distance(point, point): float`, where the `point` arguments are of type `geometry` or `geography` restricted to a point. In other circumstances, for example if we want to add a `bearing` function computing the bearing between two points, we would also need to write the two functions with signature `bearing(point, point): float` for both geometric and geographic points.

After having the function to be lifted, we need to consider the two cases as follows
1. one of the arguments is temporal and another is a base type, i.e., functions `distance(tpoint, point)` and `distance(point, tpoint)`, and
2. both arguments are temporal, i.e., a function `distance(tpoint, tpoint)`.
Therefore, we need to provide the functions required to add the turning points in each case. Consider the first case above, when one of the arguments is temporal and another is a base type. The following figure explains the idea of adding a turning point.

![Adding a turning point for distance(tpoint, point)](https://docs.mobilitydb.com/pub/lifting_base.png)

When computing the temporal distance, we need to add the turning point at time `t` at which the distance between point `p` and the segment defined by the points `p1` and `p2` is minimal. Thus, the result would be composed of three instants: `[ST_Distance(p1, p)@t1, ST_Distance(p, q)@t, ST_Distance(p2, p)@t2]`.

Now consider the second case above when both arguments are temporal points. The first thing to do is to synchronize the two temporal points as illustrated by the following figure

![Synchronizing two temporal point](https://docs.mobilitydb.com/pub/synchronize.png)

Synchronization is done internally by MobilityDB by (1) restricting the two arguments to their command time span, i.e., keeping only the parts between the leftmost and rightmost continuous lines, and (2) adding to both arguments the intermediate points represented by the dashed lines. Consider now the following figure that explains how to add the turning points to a pair of synchronized segments.

![Adding a turning point for distance(tpoint, tpoint)](https://docs.mobilitydb.com/pub/lifting_temp.png)

Here we have two objects o1 and o2. The first object moves from `p1@t1` to `p2@t2` while the second object moves from `p3@t1` to `p1@t2`. The turning point is the defined by the location of the two objects at the time `t` in which the distance between the two objects is minimal. Therefore the result of the temporal function for this segment would be composed of three instants: `[ST_Distance(p1, p3)@t1, ST_Distance(p, q)@t, ST_Distance(p1, p2)@t2]`.

A struct named `LiftedFunctionInfo` is used to describe the above characteristics of the function to be lifted. 
```
typedef struct
{
  Datum (*func)(Datum, ...); /**< Variadic function that is lifted */
  int numparam;              /**< Number of parameters of the function */
  Oid restypid;              /**< Base type of the result of the function */
  bool reslinear;            /**< True if the result has linear interpolation */
  bool invert;               /**< True if the arguments of the function must be inverted */
  bool discont;              /**< True if the function has instantaneaous discontinuities */
  bool (*tpfunc)(const TInstant *, const TInstant *, bool, const TInstant *,
     const TInstant *, bool, TimestampTz *);    /**< Turning point function */
} LiftedFunctionInfo;
```
An example of use of the lifting functions is given next.
```
// Transform the geometry to a geography
PGDLLEXPORT Datum
tgeompoint_to_tgeogpoint(PG_FUNCTION_ARGS)
{
  Temporal *temp = PG_GETARG_TEMPORAL(0);
  // We only need to fill these parameters for tfunc_temporal
  LiftedFunctionInfo lfinfo;
  lfinfo.func = (varfunc) &geom_to_geog;
  lfinfo.numparam = 1;
  lfinfo.restypid = type_oid(T_GEOGRAPHY);
  Temporal *result = tfunc_temporal(temp, (Datum) NULL, lfinfo);
  PG_FREE_IF_COPY(temp, 0);
  PG_RETURN_POINTER(result);
}
```

```
/**
 Structure to represent the information about lifted functions
 *
 
