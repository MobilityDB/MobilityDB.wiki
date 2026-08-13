Lifting is a powerful mechanism allowing to "temporally extend" a traditional "static" function. This document explains the steps to lift a function in MobilityDB.

Consider the arithmetic operators  `+`, `-`, `*`, and `/`. These operators require two arguments, each one can be either an integer or a float, and return as result either an integer or a float depending on the type of the arguments. Lifting these operators means that we allow one or both arguments to be temporal numbers and the result would also be a temporal number. As another example, consider the traditional distance function between two points, which in PostGIS is implemented by the `ST_Distance` function. This function requires two geometries or two geographies as arguments and returns the distance between them. Lifting this function would allow one or the two arguments to be a temporal point and the result would be a temporal float.

MobilityDB provides a generic infrastructure for lifting functions and operators on temporal types. These functions are used for lifting arithmetic operators (`+`, `-`, `*`, `/`), Boolean operators (`and`, `or`, `not`), comparisons (`<`, `<=`, `>`, `>=`), distance (`<->`), spatial relationships (`tcontains`), etc.

The lifting of functions and operators must take into account the following characteristic of the function to be lifted.
1. The number of arguments of the function:
   - unary functions, such as `degrees` for temporal floats or `setPrecision` for temporal points.
   - binary functions and operators, such as arithmetic operators and comparisons (e.g., `+` or `<`) or spatial relationships functions (e.g.,`tintersects`).
2. The type of the arguments for binary functions:
    - a temporal type and a base type, such as `tfloat + float`. In this case, the non-lifted function is applied to each instant of the temporal type.
    - two temporal types, such as `tfloat + tfloat`. In this case the operands must be synchronized and the function is applied to each pair of synchronized instants.
4. Whether the type of the arguments may vary. For example, temporal numbers can be of different base type (that is, `integer` or `float`). Therefore, the type of the arguments must be taken into account when computing binary operators (e.g., `+` or `<`) for temporal numbers.
5. The number of optional parameters of the function:
   - no arguments, such as most spatial relationships functions (e.g., `tintersects`).
   - one argument, such as spatial relationships functions that need an additional parameter (e.g., `tdwithin`).
   - two arguments, e.g., when assembling a temporal point from two temporal floats, the SRID and and a boolean flag stating whether the resulting temporal point is geometric or geographic are needed.
6. The result type of the function at every instant. For example, it would be either `integer` or `float` for arithmetic operators but would be `boolean` for comparisons.
7. Whether the result is linear or stepwise. Obviously, this is required only for base types that are continuous, such as floats or points. For example, the result of arithmetic operators over temporal floats will be linear if at least one argument is linear. 
8. Whether the base function is symmetric. For example, considering arithmetic operators, addition and multiplication are symmetric, while subtraction and division are not.
9. Whether the function has instantaneous discontinuities at the crossings. Examples of such functions are temporal comparisons for temporal floats or temporal spatial relationships since the value of the result may change immediately before, at, or immediately after a crossing.
10. Whether the ever or always semantics is used. Examples of such functions are eDisjoint or aDisjoint.
11. Whether intermediate points must be added to take into account the crossings or the turning points (i.e., local minimum/maximum) of the function. We need to consider two cases depending on the type of the arguments as follows
    - a temporal type and a base type: in this case the non-lifted function is applied to each instant of the temporal type.
    - two temporal types: in this case the operands must be synchronized and the function is applied to each pair of synchronized instants.

    Turning points may be added in each of the above cases. For the first case above, none of the arithmetic operators (`+`, `-`, `*`, `/`) require to add a turning point when computing `tfloat <op> base` but for when computing the temporal distance `tpoint <-> point` we need to add a turning point at the shortest distance between the temporal point and the point. For the second case above, `tfloat + tfloat` and `tfloat - tfloat` only needs to synchronize the arguments while `tfloat * tfloat` and `tfloat / tfloat` requires in addition to add the turning point, which is the timestamp in which the linear functions defined by the two segments are equal. 

We will sketch the steps to lift a function using as example the temporal distance operator `<->` which is implemented by the `distance` function. In this case, PostGIS already provides the function to be lifted with signature `ST_Distance(geo, geo): float`, where the arguments are of type `geometry` or `geography`, although in our case these arguments are restricted to a point. In other circumstances, for example if we want to add a `bearing` function computing the bearing between two points, we would also need to write the two functions with signature `bearing(point, point): float` for both geometric and geographic points.

After having the function to be lifted, we need to provide the functions required to add the turning points in the two cases as follows
1. one of the arguments is temporal and another is a base type, i.e., functions `distance(tpoint, point)` and `distance(point, tpoint)`, and
2. both arguments are temporal, i.e., a function `distance(tpoint, tpoint)`.

Consider the first case above, when one of the arguments is temporal and another is a base type. The following figure explains the idea of adding a turning point.

![Adding a turning point for distance(tpoint, point)](https://mobilitydb.github.io/MobilityDB/master/images/lifting_base.png)

When computing the temporal distance, we need to add the turning point at the timestamp `t` at which the distance between point `p` and the segment defined by the points `p1` and `p2` is minimal. Thus, the result of the temporal distance would be composed of three instants: `[ST_Distance(p1, p)@t1, ST_Distance(p, q)@t, ST_Distance(p2, p)@t2]`. The MobilityDB function that computes this turning point is called `tpoint_geo_min_dist_at_timestamp`.

Now, consider the second case above when both arguments are temporal points. The first thing to do is to synchronize the two temporal points as illustrated by the following figure

![Synchronizing two temporal point](https://mobilitydb.github.io/MobilityDB/master/images/synchronize.png)

Synchronization is done internally by MobilityDB by (1) restricting the two arguments to their common time span, i.e., keeping only the parts between the leftmost and rightmost continuous vertical lines, and (2) adding to both arguments the intermediate points represented by the dashed vertical lines. Consider now the following figure that explains how to add the turning points to a pair of synchronized segments.

![Adding a turning point for distance(tpoint, tpoint)](https://mobilitydb.github.io/MobilityDB/master/images/lifting_temp.png)

Here we have two objects o1 and o2. The first object moves from `p1@t1` to `p2@t2` while the second object moves from `p3@t1` to `p1@t2`. The turning point is the defined by the location of the two objects at the time `t` in which the distance between the two objects is minimal. Therefore the result of the temporal function for this segment would be composed of three instants: `[ST_Distance(p1, p3)@t1, ST_Distance(p, q)@t, ST_Distance(p1, p2)@t2]`. The MobilityDB function that computes this turning point is called `tpoint_min_dist_at_timestamp`.

A struct named `LiftedFunctionInfo` is used to describe the above characteristics of the function to be lifted. 
```c
#define MAX_PARAMS 1
#define MAX_ARGS   2

typedef struct
{
  varfunc func;               /**< Variadic function that is lifted */
  int numparam;               /**< Number of parameters of the function */
  Datum param[MAX_PARAMS];    /**< Datum array for the parameters of the function */
  meosType argtype[MAX_ARGS]; /**< Type of the arguments of the function */
  meosType restype;           /**< Type of the result of the function */
  bool reslinear;             /**< True if the result has linear interpolation */
  bool invert;                /**< True if the arguments of the function must be inverted */
  bool discont;               /**< True if the function has instantaneous discontinuities */
  bool ever;                  /**< True/false when computing the ever/always semantics */
  tpfunc_base tpfn_base;      /**< Turning point function for temporal and base types*/
  tpfunc_temp tpfn_temp;      /**< Turning point function for two temporal types */
} LiftedFunctionInfo;
```
where the turning point functions are defined as follows
```c
/* Definition of a turning point function for a temporal and a base types */
typedef int (*tpfunc_base)(Datum, Datum, Datum, TimestampTz, TimestampTz,
  TimestampTz *, TimestampTz *);

/* Definition of a turning point function for two temporal types */
typedef int (*tpfunc_temp)(Datum, Datum, Datum, Datum, Datum, TimestampTz,
  TimestampTz, TimestampTz *, TimestampTz *);
```

In the functions that implement the temporal distance, we need to fill this structure with the right values and pass them to the built-in lifting infrastructure in MobilityDB. 

Let us consider first the case of computing the temporal distance between a temporal point and a point (or vice versa). We will explain the overall process starting from the definition of the SQL functions as follows.
```sql
CREATE FUNCTION distance(geometry(Point), tgeompoint)
  RETURNS tfloat
  AS 'MODULE_PATHNAME', 'Distance_geo_tgeo'
  LANGUAGE C IMMUTABLE STRICT PARALLEL SAFE;
CREATE FUNCTION distance(tgeompoint, geometry(Point))
  RETURNS tfloat
  AS 'MODULE_PATHNAME', 'Distance_tgeo_geo'
  LANGUAGE C IMMUTABLE STRICT PARALLEL SAFE;
CREATE FUNCTION distance(tgeompoint, tgeompoint)
  RETURNS tfloat
  AS 'MODULE_PATHNAME', 'Distance_tgeo_tgeo'
  LANGUAGE C IMMUTABLE STRICT PARALLEL SAFE;
```

These SQL functions call the external C functions defined for example as follows. 
```c
Datum
Distance_tgeo_geo(PG_FUNCTION_ARGS)
{
  Temporal *temp = PG_GETARG_TEMPORAL_P(0);
  GSERIALIZED *gs = PG_GETARG_GSERIALIZED_P(1);
  Temporal *result = distance_tgeo_geo(temp, gs);
  PG_FREE_IF_COPY(temp, 0);
  PG_FREE_IF_COPY(gs, 1);
  if (! result)
    PG_RETURN_NULL();
  PG_RETURN_TEMPORAL_P(result);
}
```
As can be seen, these functions just input the given arguments and then call the corresponding MEOS internal function. Let us start with the case where the arguments are a temporal point and a point.
```c
Temporal *
distance_tgeo_geo(const Temporal *temp, const GSERIALIZED *gs)
{
  /* Ensure the validity of the arguments */
  VALIDATE_TGEO(temp, NULL); VALIDATE_NOT_NULL(gs, NULL);
  if (! ensure_same_srid(tspatial_srid(temp), gserialized_get_srid(gs)) ||
      ! ensure_same_dimensionality_tspatial_geo(temp, gs) ||
      ! ensure_same_geodetic_tspatial_geo(temp, gs) ||
      (tpoint_type(temp->temptype) && ! ensure_point_type(gs)) ||
      gserialized_is_empty(gs))
    return NULL;

  LiftedFunctionInfo lfinfo;
  memset(&lfinfo, 0, sizeof(LiftedFunctionInfo));
  lfinfo.func = (varfunc) geo_distance_fn(temp->flags);
  lfinfo.numparam = 0;
  lfinfo.argtype[0] = temp->temptype;
  lfinfo.argtype[1] = temptype_basetype(temp->temptype);
  lfinfo.restype = T_TFLOAT;
  lfinfo.reslinear = MEOS_FLAGS_LINEAR_INTERP(temp->flags);
  lfinfo.invert = INVERT_NO;
  lfinfo.discont = CONTINUOUS;
  lfinfo.tpfn_base = lfinfo.reslinear ? &tpoint_geo_distance_turnpt : NULL;
  return tfunc_temporal_base(temp, PointerGetDatum(gs), &lfinfo);
}
```
After verifying the validity of the arguments and declaring the lifting structure `lfinfo`, we set `lfinfo.func` with the distance function to be used. This is done by a call to the function `geo_distance_fn` shown below, which selects the function depending on whether the temporal points have planar or geodetic coordinates, and whether they have 2D or 3D coordinates.
```c
datum_func2
geo_distance_fn(int16 flags)
{
  if (MEOS_FLAGS_GET_GEODETIC(flags))
    return &datum_geog_distance;
  else
    return MEOS_FLAGS_GET_Z(flags) ?
      &datum_geom_distance3d : &datum_geom_distance2d;
}
```
We continue filling the lifting structure as follows. 
- `lfinfo.numparam = 0;` There are no parameters to be passed to the distance function
- `lfinfo.argtype[0] = temp->temptype` The type of the first argument is a temporal geometric or geodetic point
- `lfinfo.argtype[1] = temptype_basetype(temp->temptype);` The type of the second arguments is a geometry or a geography
- `lfinfo.restype = T_TFLOAT;` The result type at each instant is a long float whose Oid in PostgreSQL is denoted as stated.
- `lfinfo.reslinear = MOBDB_FLAGS_GET_LINEAR(temp->flags);` The result is linear if the temporal point passed as argument is linear
- `lfinfo.invert = INVERT_NO;` The distance function is symmetric and thus no inversion of parameters is needed. In functions that are not symmetric, for example subtraction for temporal numbers, an additional parameter would be passed to the internal C function stating whether the SQL function was called with parameters `(tnumber, number)` or `(number, tnumber)` and thus the built-in lifting infrastructure will call `func(value, number)` or `func(number, value)` for each instant `value@t` of the temporal number.
- `lfinfo.discont = CONTINUOUS;` The distance function does not have instantaneous discontinuities.
- `lfinfo.tpfunc_base = lfinfo.reslinear ? &tpoint_geo_distance_turnpt : NULL;` The function for adding the turning points if the result is linear
- `Temporal *result = tfunc_temporal_base(temp, PointerGetDatum(gs), lfinfo);` Call the built-in lifting infrastructure. Notice that one parameter would be required, for example, for the `tdwithin` function: it would be the distance parameter given by the user in the query.

Similarly, when computing the temporal distance between two temporal points, the internal C function is as follows.
```c
Temporal *
distance_tgeo_tgeo(const Temporal *temp1, const Temporal *temp2)
{
  /* Ensure the validity of the arguments */
  VALIDATE_TGEO(temp1, NULL); VALIDATE_TGEO(temp2, NULL);
  if (! ensure_same_srid(tspatial_srid(temp1), tspatial_srid(temp2)) ||
      ! ensure_same_dimensionality(temp1->flags, temp2->flags) ||
      ! ensure_same_geodetic(temp1->flags, temp2->flags))
    return NULL;

  LiftedFunctionInfo lfinfo;
  memset(&lfinfo, 0, sizeof(LiftedFunctionInfo));
  lfinfo.func = (varfunc) geo_distance_fn(temp1->flags);
  lfinfo.numparam = 0;
  lfinfo.argtype[0] = lfinfo.argtype[1] = temp1->temptype;
  lfinfo.restype = T_TFLOAT;
  lfinfo.reslinear = MEOS_FLAGS_LINEAR_INTERP(temp1->flags) ||
    MEOS_FLAGS_LINEAR_INTERP(temp2->flags);
  lfinfo.invert = INVERT_NO;
  lfinfo.discont = CONTINUOUS;
  lfinfo.tpfn_temp = lfinfo.reslinear ? &tpointsegm_distance_turnpt : NULL;
  return tfunc_temporal_temporal(temp1, temp2, &lfinfo);
}
```
The function fills the lifting structure similarly as above, excepted that now 
- the result is linear as soon as at least one of the temporal points given as arguments is linear
- we need to provide the function for adding the turning points, `tpointsegm_distance_turnpt ` in this case. 

Finally, the function calls the built-in function `tfunc_temporal_temporal` which computes in a single pass (this is crucial for achieving good perfomance) the synchronization and the computation of the lifted function, adding the turning points when necessary.

