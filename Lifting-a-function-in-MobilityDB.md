This document explains the steps to lift a function in MobilityDB.

Lifting is a powerful mechanism allowing to "temporally extend" a traditional "static" function. Consider the arithmetic operators  `+`, `-`, `*`, and `/`. These operators require two arguments, each one can be either an integer or a float, and return as result either an integer or a float depending on the type of the arguments. Lifting these operators means that we allow one or both arguments to be temporal numbers and the result would also be a temporal number. As another example, consider the traditional distance function between two points, which in PostGIS is implemented by the `ST_Distance` function. This function requires two geometries or two geographies as arguments and returns the distance between them. Lifting this function would allow one or the two arguments to be a temporal point and the result would be a temporal float.

MobilityDB provides a generic infrastructure for lifting functions and operators on temporal types. These functions are used for lifting arithmetic operators (`+`, `-`, `*`, `/`), Boolean operators (`and`, `or`, `not`), comparisons (`<`, `<=`, `>`, `>=`), distance (`<->`), spatial relationships (`tcontains`), etc.

The lifting of functions and operators must take into account the following characteristic of the function to be lifted
1. The number of arguments of the function, as follows,
   - binary functions and operators, such as the arithmetic functions or binary spatial relationships functions (e.g., `tintersects`).
   - ternary functions, such as spatial relationships functions that need an additional parameter (e.g., `tdwithin`).
   - quaternary functions which apply binary operators (e.g., `+` or `<`) to temporal number types that can be of different base type (that is, integer and float), and thus the third and fourth arguments are the  Oids of the first two arguments.
2. The type of the arguments
   - a temporal type and a base type. In this case the non-lifted function is applied to each instant of the temporal type.
   - two temporal types. In this case the operands must be synchronized and the function is applied to each pair of synchronized instants.
3. Whether the function has instantaneous discontinuities at the crossings. Examples of such functions are temporal comparisons for temporal floats or temporal spatial relationships since the value of the result may change immediately before, at, or immediately after a crossing.
4. Whether intermediate points must be added to take into account the crossings or the turning points (i.e., local minimum/maximum) of the function. For example, `tfloat + tfloat` only needs to synchronize the arguments while `tfloat * tfloat` requires in addition to add the turning point, which is the timestamp between the two consecutive synchronized instants in which the linear functions defined by the two segments are equal. Similarly, none of the arithmetic operators <op> (+, -, *, /) require to add a turning point to tfloat <op> base but for distance tpoint <-> base we need to add a turning point at the shortest distance between the temporal point and the point.

Examples
 - `tfloatseq * base => tfunc_tsequence_base`
   applies the `*` operator to each instant and results in a `tfloatseq`.
 - `tfloatseq < base => tfunc_tsequence_base_discont`
   applies the `<` operator to each instant, if the sequence is equal
   to the base value in the middle of two consecutive instants add an
   instantaneous sequence at the crossing. The result is a `tfloatseqset`.
 - `tfloatseq + tfloatseq => sync_tfunc_tsequence_tsequence`
   synchronizes the sequences and applies the `+` operator to each instant.
 - `tfloatseq tfloatseq => sync_tfunc_tsequence_tsequence`
   synchronizes the sequences possibly adding the turning points between
   two consecutive instants and applies the `*` operator to each instant.
   The result is a `tfloatseq`.
 - `tfloatseq < tfloatseq => sync_tfunc_tsequence_tsequence1`
   synchronizes the sequences, applies the `<` operator to each instant,
   and if there is a crossing in the middle of two consecutive pairs of
   instants add an instant sequence at the crossing. The result is a
   `tfloatseqset`.

A struct named `LiftedFunctionInfo` is used to describe the above
characteristics of the function to be lifted. Such struct is filled by
the calling function and is passed through the dispatch functions.
To avoid code redundancy when coping with functions with 2, 3, and 4
arguments, variadic function pointers are used. The idea is sketched next.
```
typedef Datum (*varfunc)    (Datum, ...);

TInstant *
tfunc_tinstant(const TInstant *inst, Datum param, LiftedFunctionInfo lfinfo)
{
  Datum resvalue;
  if (lfinfo.numparam == 1)
    resvalue = (*lfinfo.func)(temporalinst_value(inst));
  else if (lfinfo.numparam == 2)
    resvalue = (*lfinfo.func)(temporalinst_value(inst), param);
  else
    elog(ERROR, "Number of function parameters not supported: %u",
      lfinfo.numparam);
  TInstant *result = tinstant_make(resvalue, inst->t, lfinfo.restypid);
  DATUM_FREE(resvalue, lfinfo.restypid);
  return result;
}

// Definitions for TInstantSet, TSequence, and TSequenceSet
[...]

// Dispatch function
Temporal *
tfunc_temporal(const Temporal *temp, Datum param,
 LiftedFunctionInfo lfinfo)
{
  // Dispatch depending on the temporal type
  [...]
}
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
 The mandatory parameters are `func`, `numparam`, and `restypid`. These
 parameters are used by function `tfunc_temporal`, which applies the lifted
 function to every instant of the temporal value. The remaining parameters
 are used by functions `tfunc_temporal_base` and `sync_tfunc_temporal_temporal`
 that apply the lifted function to two base values.
 */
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
