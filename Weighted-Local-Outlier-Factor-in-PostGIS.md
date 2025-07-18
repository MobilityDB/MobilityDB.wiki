The [Local Outlier Factor](https://en.wikipedia.org/wiki/Local_outlier_factor) is commonly used for finding anomalous data points by measuring the local deviation of a given data point with respect to its neighbors, for example, in [scikit-learn](https://scikit-learn.org/stable/auto_examples/neighbors/plot_lof_outlier_detection.html). When there are duplicates in the data points, the Weighted Local Outlier Factor (WLOF) algorithm can be used, as implemented for example in [Matlab](https://www.mathworks.com/help/stats/lof.html).

An implementation of the WLOF algorithm in PostGIS is given below, where the different steps of the computation are illustrated.

```SQL
-- Input points
DROP TABLE IF EXISTS Points;
CREATE TABLE Points(Id, Geom) AS
SELECT 'A', ST_Makepoint(7,6) UNION
SELECT 'B', ST_Makepoint(1,5) UNION
SELECT 'C', ST_Makepoint(1,4) UNION
SELECT 'D', ST_Makepoint(4,1) UNION
SELECT 'E', ST_Makepoint(3,1) UNION
SELECT 'F', ST_Makepoint(3,0) UNION
SELECT 'G', ST_Makepoint(4,0) UNION
-- Duplicates points so the distance to all the CK neareast neighbors is 0
SELECT 'H', ST_Makepoint(5,5) UNION
SELECT 'I', ST_Makepoint(5,5) UNION
SELECT 'J', ST_Makepoint(5,5) UNION
SELECT 'CK', ST_Makepoint(5,5);
```
The WLOF algorithm treats each set of duplicates as one observation. Defining the set of observations can be done
either using *equality* of points or using the [ST_ClusterWithinWin](https://postgis.net/docs/ST_ClusterWithinWin.html) for grouping in a cluster the geometries that are within an epsilon value as shown next. 
```SQL
-- Clusters obtained using equality
WITH PointsCount(Geom, NoDups, IdArray) AS (
  SELECT ST_AsText(Geom), COUNT(Geom), array_agg(Id)
  FROM Points
  GROUP BY Geom ),
Clusters(CK, Geom, NoDups, IdArray) AS (
  SELECT ROW_NUMBER() OVER (), ST_AsText(Geom), NoDups, IdArray
  FROM PointsCount )
SELECT * FROM Clusters;

/*
 ck |    geom    | nodups |  idarray
----+------------+--------+-----------
 1  | POINT(4 1) |      1 | {D}
 2  | POINT(1 5) |      1 | {B}
 3  | POINT(7 6) |      1 | {A}
 4  | POINT(4 0) |      1 | {G}
 5  | POINT(5 5) |      4 | {J,I,CK,H}
 6  | POINT(1 4) |      1 | {C}
 7  | POINT(3 0) |      1 | {F}
 8  | POINT(3 1) |      1 | {E}
(8 rows)
*/

-- Clusters obtained using ST_ClusterWithinWin with an epsilon value (here 0.01)
WITH ClusteredPoints(CK, Geom, Id) AS (
  SELECT ST_ClusterWithinWin(geom, 0.01) OVER () + 1, Geom, Id
  FROM Points ),
Clusters(CK, Geom, NoDups, IdArray) AS (
  SELECT DISTINCT ON (CK) CK, 
    ST_AsText(FIRST_VALUE(Geom) OVER W), COUNT(*) OVER W, array_agg(Id) OVER W
  FROM ClusteredPoints
  WINDOW W AS (PARTITION BY CK) )
SELECT * FROM Clusters;

/*
 dk |    geom    | nodups |  idarray
----+------------+--------+-----------
 1  | POINT(5 5) |      4 | {H,I,CK,J}
 2  | POINT(1 4) |      1 | {C}
 3  | POINT(3 1) |      1 | {E}
 4  | POINT(3 0) |      1 | {F}
 5  | POINT(4 1) |      1 | {D}
 6  | POINT(4 0) |      1 | {G}
 7  | POINT(1 5) |      1 | {B}
 8  | POINT(7 6) |      1 | {A}
(8 rows)
*/
```

In the following we will use the `ST_ClusterWithinWin` function with an epsilon value for defining the clusters.

```SQL
WITH ClusteredPoints(CK, Geom, Id) AS (
  SELECT ST_ClusterWithinWin(geom, 0.01) OVER () + 1, Geom, Id
  FROM Points ),
Clusters(CK, Geom, NoDups, IdArray) AS (
  SELECT DISTINCT ON (CK) CK, 
    ST_AsText(FIRST_VALUE(Geom) OVER W), COUNT(*) OVER W, array_agg(Id) OVER W
  FROM ClusteredPoints
  WINDOW W AS (PARTITION BY CK) ),
Distances(CK1, CK2, NoDups1, NoDups2, Distance) AS (
  SELECT P1.CK, P2.CK, P1.NoDups, P2.NoDups,
    round((P1.Geom <-> P2.Geom)::numeric, 3)
  FROM Clusters P1, Clusters P2
  WHERE P1.CK != P2.CK ),
Knn(CK1, CK2, NoDups1, NoDups2, Rank, Distance) AS ( 
  SELECT CK1, CK2, NoDups1, NoDups2, Rank, Distance
  FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY CK1 ORDER BY Distance) AS Rank
    FROM Distances ) T
  WHERE T.Rank <= 3 )
SELECT *
FROM Knn
ORDER BY 1;

/*
 ck1 | ck2 | nodups1 | nodups2 | rank | distance
-----+-----+---------+---------+------+----------
  1  |  8  |       4 |       1 |    1 |    2.236
  1  |  7  |       4 |       1 |    2 |    4.000
  1  |  5  |       4 |       1 |    3 |    4.123 <--------- 1
  2  |  7  |       1 |       1 |    1 |    1.000
  2  |  3  |       1 |       1 |    2 |    3.606
  2  |  1  |       1 |       4 |    3 |    4.123 <--------- 2
  3  |  5  |       1 |       1 |    1 |    1.000
  3  |  4  |       1 |       1 |    2 |    1.000
  3  |  6  |       1 |       1 |    3 |    1.414 <--------- 3
  4  |  6  |       1 |       1 |    1 |    1.000
  4  |  3  |       1 |       1 |    2 |    1.000
  4  |  5  |       1 |       1 |    3 |    1.414 <--------- 4
  5  |  3  |       1 |       1 |    1 |    1.000
  5  |  6  |       1 |       1 |    2 |    1.000
  5  |  4  |       1 |       1 |    3 |    1.414 <--------- 5
  6  |  4  |       1 |       1 |    1 |    1.000
  6  |  5  |       1 |       1 |    2 |    1.000
  6  |  3  |       1 |       1 |    3 |    1.414 <--------- 6
  7  |  2  |       1 |       1 |    1 |    1.000
  7  |  1  |       1 |       4 |    2 |    4.000
  7  |  3  |       1 |       1 |    3 |    4.472 <--------- 7
  8  |  1  |       1 |       4 |    1 |    2.236
  8  |  5  |       1 |       1 |    2 |    5.831
  8  |  7  |       1 |       1 |    3 |    6.083 <--------- 8
(24 rows)
*/

WITH ClusteredPoints(CK, Geom, Id) AS (
  SELECT ST_ClusterWithinWin(geom, 0.01) OVER () + 1, Geom, Id
  FROM Points ),
Clusters(CK, Geom, NoDups, IdArray) AS (
  SELECT DISTINCT ON (CK) CK, 
    ST_AsText(FIRST_VALUE(Geom) OVER W), COUNT(*) OVER W, array_agg(Id) OVER W
  FROM ClusteredPoints
  WINDOW W AS (PARTITION BY CK) ),
Distances(CK1, CK2, NoDups1, NoDups2, Distance) AS (
  SELECT P1.CK, P2.CK, P1.NoDups, P2.NoDups,
    round((P1.Geom <-> P2.Geom)::numeric, 3)
  FROM Clusters P1, Clusters P2
  WHERE P1.CK != P2.CK ),
Knn(CK1, CK2, NoDups1, NoDups2, Rank, Distance) AS ( 
  SELECT CK1, CK2, NoDups1, NoDups2, Rank, Distance
  FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY CK1 ORDER BY Distance) AS Rank
    FROM Distances ) T
  WHERE T.Rank <= 3 ),
WReachDist(CK1, CK2, Dist, Dist3, NoDups, WRDist) AS (
  SELECT T1.CK1, T1.CK2, T1.Distance, T2.Distance AS Dist3, T2.NoDups1, 
    T2.NoDups1 * greatest(T1.Distance, T2.Distance)
  FROM Knn T1, Knn T2 
  WHERE T1.CK2 = T2.CK1 AND T2.Rank = 3)
SELECT *
FROM WReachDist
ORDER BY 1,3;

/*
 ck1 | ck2 | dist  | dist3 | nodups | wrdist
-----+-----+-------+-------+--------+--------
  1  |  8  | 2.236 | 6.083 |      1 |  6.083
  1  |  7  | 4.000 | 4.472 |      1 |  4.472
  1  |  5  | 4.123 | 1.414 |      1 |  4.123
  2  |  7  | 1.000 | 4.472 |      1 |  4.472
  2  |  3  | 3.606 | 1.414 |      1 |  3.606
  2  |  1  | 4.123 | 4.123 |      4 | 16.492
  3  |  5  | 1.000 | 1.414 |      1 |  1.414
  3  |  4  | 1.000 | 1.414 |      1 |  1.414
  3  |  6  | 1.414 | 1.414 |      1 |  1.414
  4  |  6  | 1.000 | 1.414 |      1 |  1.414
  4  |  3  | 1.000 | 1.414 |      1 |  1.414
  4  |  5  | 1.414 | 1.414 |      1 |  1.414
  5  |  3  | 1.000 | 1.414 |      1 |  1.414
  5  |  6  | 1.000 | 1.414 |      1 |  1.414
  5  |  4  | 1.414 | 1.414 |      1 |  1.414
  6  |  4  | 1.000 | 1.414 |      1 |  1.414
  6  |  5  | 1.000 | 1.414 |      1 |  1.414
  6  |  3  | 1.414 | 1.414 |      1 |  1.414
  7  |  2  | 1.000 | 4.123 |      1 |  4.123
  7  |  1  | 4.000 | 4.123 |      4 | 16.492
  7  |  3  | 4.472 | 1.414 |      1 |  4.472
  8  |  1  | 2.236 | 4.123 |      4 | 16.492
  8  |  5  | 5.831 | 1.414 |      1 |  5.831
  8  |  7  | 6.083 | 4.472 |      1 |  6.083
(24 rows)
*/

WITH ClusteredPoints(CK, Geom, Id) AS (
  SELECT ST_ClusterWithinWin(geom, 0.01) OVER () + 1, Geom, Id
  FROM Points ),
Clusters(CK, Geom, NoDups, IdArray) AS (
  SELECT DISTINCT ON (CK) CK, 
    ST_AsText(FIRST_VALUE(Geom) OVER W), COUNT(*) OVER W, array_agg(Id) OVER W
  FROM ClusteredPoints
  WINDOW W AS (PARTITION BY CK) ),
Distances(CK1, CK2, NoDups1, NoDups2, Distance) AS (
  SELECT P1.CK, P2.CK, P1.NoDups, P2.NoDups,
    round((P1.Geom <-> P2.Geom)::numeric, 3)
  FROM Clusters P1, Clusters P2
  WHERE P1.CK != P2.CK ),
Knn(CK1, CK2, NoDups1, NoDups2, Rank, Distance) AS ( 
  SELECT CK1, CK2, NoDups1, NoDups2, Rank, Distance
  FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY CK1 ORDER BY Distance) AS Rank
    FROM Distances ) T
  WHERE T.Rank <= 3 ),
WReachDist(CK1, CK2, Dist, Dist3, NoDups, WRDist) AS (
  SELECT T1.CK1, T1.CK2, T1.Distance, T2.Distance AS Dist3, T2.NoDups1, 
    T2.NoDups1 * greatest(T1.Distance, T2.Distance)
  FROM Knn T1, Knn T2 
  WHERE T1.CK2 = T2.CK1 AND T2.Rank = 3),
WLocReachDist(CK, WLRDist) AS (
  SELECT CK1, SUM(WRDist) / SUM(NoDups)
  FROM WReachDist
  GROUP BY CK1 )
SELECT *
FROM WLocReachDist
ORDER BY 1;

/*
 ck |       wlrdist
----+--------------------
 1  | 4.8926666666666667
 2  | 4.0950000000000000
 3  | 1.4140000000000000
 4  | 1.4140000000000000
 5  | 1.4140000000000000
 6  | 1.4140000000000000
 7  | 4.1811666666666667
 8  | 4.7343333333333333
(8 rows)
*/

WITH ClusteredPoints(CK, Geom, Id) AS (
  SELECT ST_ClusterWithinWin(geom, 0.01) OVER () + 1, Geom, Id
  FROM Points ),
Clusters(CK, Geom, NoDups, IdArray) AS (
  SELECT DISTINCT ON (CK) CK, 
    ST_AsText(FIRST_VALUE(Geom) OVER W), COUNT(*) OVER W, array_agg(Id) OVER W
  FROM ClusteredPoints
  WINDOW W AS (PARTITION BY CK) ),
Distances(CK1, CK2, NoDups1, NoDups2, Distance) AS (
  SELECT P1.CK, P2.CK, P1.NoDups, P2.NoDups,
    round((P1.Geom <-> P2.Geom)::numeric, 3)
  FROM Clusters P1, Clusters P2
  WHERE P1.CK != P2.CK ),
Knn(CK1, CK2, NoDups1, NoDups2, Rank, Distance) AS ( 
  SELECT CK1, CK2, NoDups1, NoDups2, Rank, Distance
  FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY CK1 ORDER BY Distance) AS Rank
    FROM Distances ) T
  WHERE T.Rank <= 3 ),
WReachDist(CK1, CK2, Dist, Dist3, NoDups, WRDist) AS (
  SELECT T1.CK1, T1.CK2, T1.Distance, T2.Distance AS Dist3, T2.NoDups1, 
    T2.NoDups1 * greatest(T1.Distance, T2.Distance)
  FROM Knn T1, Knn T2 
  WHERE T1.CK2 = T2.CK1 AND T2.Rank = 3),
WLocReachDens(CK, WLRDens) AS (
  SELECT CK1, SUM(NoDups) / SUM(WRDist)
  FROM WReachDist
  GROUP BY CK1 )
SELECT *
FROM WLocReachDens
ORDER BY 1;

/*
 ck |        wlrdens
----+------------------------
 1  | 0.20438751873552255076
 2  | 0.24420024420024420024
 3  | 0.70721357850070721358
 4  | 0.70721357850070721358
 5  | 0.70721357850070721358
 6  | 0.70721357850070721358
 7  | 0.23916769641647068203
 8  | 0.21122298106033936492
(8 rows)
*/

WITH ClusteredPoints(CK, Geom, Id) AS (
  SELECT ST_ClusterWithinWin(geom, 0.01) OVER () + 1, Geom, Id
  FROM Points ),
Clusters(CK, Geom, NoDups, IdArray) AS (
  SELECT DISTINCT ON (CK) CK, 
    ST_AsText(FIRST_VALUE(Geom) OVER W), COUNT(*) OVER W, array_agg(Id) OVER W
  FROM ClusteredPoints
  WINDOW W AS (PARTITION BY CK) ),
Distances(CK1, CK2, NoDups1, NoDups2, Distance) AS (
  SELECT P1.CK, P2.CK, P1.NoDups, P2.NoDups,
    round((P1.Geom <-> P2.Geom)::numeric, 3)
  FROM Clusters P1, Clusters P2
  WHERE P1.CK != P2.CK ),
Knn(CK1, CK2, NoDups1, NoDups2, Rank, Distance) AS ( 
  SELECT CK1, CK2, NoDups1, NoDups2, Rank, Distance
  FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY CK1 ORDER BY Distance) AS Rank
    FROM Distances ) T
  WHERE T.Rank <= 3 ),
WReachDist(CK1, CK2, Dist, Dist3, NoDups, WRDist) AS (
  SELECT T1.CK1, T1.CK2, T1.Distance, T2.Distance AS Dist3, T2.NoDups1, 
    T2.NoDups1 * greatest(T1.Distance, T2.Distance)
  FROM Knn T1, Knn T2 
  WHERE T1.CK2 = T2.CK1 AND T2.Rank = 3),
WLocReachDens(CK, WLRDens) AS (
  SELECT CK1, SUM(NoDups) / SUM(WRDist)
  FROM WReachDist
  GROUP BY CK1 ),
WNeighReachDens(CK1, CK2, WNRDens) AS (
  SELECT T.CK1, R.CK, R.WLRDens
  FROM Knn T, WLocReachDens R 
  WHERE T.CK2 = R.CK )
SELECT *
FROM WNeighReachDens
ORDER BY 1;

/*
 ck1 | ck2 |        wnrdens
-----+-----+------------------------
  1  |  8  | 0.21122298106033936492
  1  |  7  | 0.23916769641647068203
  1  |  5  | 0.70721357850070721358
  2  |  7  | 0.23916769641647068203
  2  |  3  | 0.70721357850070721358
  2  |  1  | 0.20438751873552255076
  3  |  5  | 0.70721357850070721358
  3  |  4  | 0.70721357850070721358
  3  |  6  | 0.70721357850070721358
  4  |  6  | 0.70721357850070721358
  4  |  3  | 0.70721357850070721358
  4  |  5  | 0.70721357850070721358
  5  |  3  | 0.70721357850070721358
  5  |  6  | 0.70721357850070721358
  5  |  4  | 0.70721357850070721358
  6  |  4  | 0.70721357850070721358
  6  |  5  | 0.70721357850070721358
  6  |  3  | 0.70721357850070721358
  7  |  2  | 0.24420024420024420024
  7  |  1  | 0.20438751873552255076
  7  |  3  | 0.70721357850070721358
  8  |  1  | 0.20438751873552255076
  8  |  5  | 0.70721357850070721358
  8  |  7  | 0.23916769641647068203
(24 rows)
*/

WITH ClusteredPoints(CK, Geom, Id) AS (
  SELECT ST_ClusterWithinWin(geom, 0.01) OVER () + 1, Geom, Id
  FROM Points ),
Clusters(CK, Geom, NoDups, IdArray) AS (
  SELECT DISTINCT ON (CK) CK, 
    ST_AsText(FIRST_VALUE(Geom) OVER W), COUNT(*) OVER W, array_agg(Id) OVER W
  FROM ClusteredPoints
  WINDOW W AS (PARTITION BY CK) ),
Distances(CK1, CK2, NoDups1, NoDups2, Distance) AS (
  SELECT P1.CK, P2.CK, P1.NoDups, P2.NoDups,
    round((P1.Geom <-> P2.Geom)::numeric, 3)
  FROM Clusters P1, Clusters P2
  WHERE P1.CK != P2.CK ),
Knn(CK1, CK2, NoDups1, NoDups2, Rank, Distance) AS ( 
  SELECT CK1, CK2, NoDups1, NoDups2, Rank, Distance
  FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY CK1 ORDER BY Distance) AS Rank
    FROM Distances ) T
  WHERE T.Rank <= 3 ),
WReachDist(CK1, CK2, Dist, Dist3, NoDups, WRDist) AS (
  SELECT T1.CK1, T1.CK2, T1.Distance, T2.Distance AS Dist3, T2.NoDups1, 
    T2.NoDups1 * greatest(T1.Distance, T2.Distance)
  FROM Knn T1, Knn T2 
  WHERE T1.CK2 = T2.CK1 AND T2.Rank = 3),
WLocReachDens(CK, WLRDens) AS (
  SELECT CK1, SUM(NoDups) / SUM(WRDist)
  FROM WReachDist
  GROUP BY CK1 ),
WNeighReachDens(CK, WNRDens) AS (
  SELECT T.CK1, AVG(R.WLRDens)
  FROM Knn T, WLocReachDens R 
  WHERE T.CK2 = R.CK 
  GROUP BY T.CK1)
SELECT *
FROM WNeighReachDens
ORDER BY 1;

/*
 ck |        wnrdens
----+------------------------
 1  | 0.38586808532583908684
 2  | 0.38358959788423348212
 3  | 0.70721357850070721358
 4  | 0.70721357850070721358
 5  | 0.70721357850070721358
 6  | 0.70721357850070721358
 7  | 0.38526711381215798819
 8  | 0.38358959788423348212
(8 rows)
*/

WITH ClusteredPoints(CK, Geom, Id) AS (
  SELECT ST_ClusterWithinWin(geom, 0.01) OVER () + 1, Geom, Id
  FROM Points ),
Clusters(CK, Geom, NoDups, IdArray) AS (
  SELECT DISTINCT ON (CK) CK, 
    ST_AsText(FIRST_VALUE(Geom) OVER W), COUNT(*) OVER W, array_agg(Id) OVER W
  FROM ClusteredPoints
  WINDOW W AS (PARTITION BY CK) ),
Distances(CK1, CK2, NoDups1, NoDups2, Distance) AS (
  SELECT P1.CK, P2.CK, P1.NoDups, P2.NoDups,
    round((P1.Geom <-> P2.Geom)::numeric, 3)
  FROM Clusters P1, Clusters P2
  WHERE P1.CK != P2.CK ),
Knn(CK1, CK2, NoDups1, NoDups2, Rank, Distance) AS ( 
  SELECT CK1, CK2, NoDups1, NoDups2, Rank, Distance
  FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY CK1 ORDER BY Distance) AS Rank
    FROM Distances ) T
  WHERE T.Rank <= 3 ),
WReachDist(CK1, CK2, Dist, Dist3, NoDups, WRDist) AS (
  SELECT T1.CK1, T1.CK2, T1.Distance, T2.Distance AS Dist3, T2.NoDups1, 
    T2.NoDups1 * greatest(T1.Distance, T2.Distance)
  FROM Knn T1, Knn T2 
  WHERE T1.CK2 = T2.CK1 AND T2.Rank = 3),
WLocReachDens(CK, WLRDens) AS (
  SELECT CK1, SUM(NoDups) / SUM(WRDist)
  FROM WReachDist
  GROUP BY CK1 ),
WNeighReachDens(CK, WNRDens) AS (
  SELECT T.CK1, AVG(R.WLRDens)
  FROM Knn T, WLocReachDens R 
  WHERE T.CK2 = R.CK 
  GROUP BY T.CK1)
SELECT N.CK, N.WNRDens, L.WLRDens, N.WNRDens / L.WLRDens AS WLOF
FROM WNeighReachDens N, WLocReachDens L
WHERE N.CK = L.CK
ORDER BY 1;

/*
 ck |        wnrdens         |        wlrdens         |          wlof
----+------------------------+------------------------+------------------------
 1  | 0.38586808532583908684 | 0.20438751873552255076 | 1.88792391880422203884
 2  | 0.38358959788423348212 | 0.24420024420024420024 | 1.57079940333593610931
 3  | 0.70721357850070721358 | 0.70721357850070721358 | 1.00000000000000000000
 4  | 0.70721357850070721358 | 0.70721357850070721358 | 1.00000000000000000000
 5  | 0.70721357850070721358 | 0.70721357850070721358 | 1.00000000000000000000
 6  | 0.70721357850070721358 | 0.70721357850070721358 | 1.00000000000000000000
 7  | 0.38526711381215798819 | 0.23916769641647068203 | 1.61086601403426790826
 8  | 0.38358959788423348212 | 0.21122298106033936492 | 1.81604101958325604888
(8 rows)
*/

WITH ClusteredPoints(CK, Geom, Id) AS (
  SELECT ST_ClusterWithinWin(geom, 0.01) OVER () + 1, Geom, Id
  FROM Points ),
Clusters(CK, Geom, NoDups, IdArray) AS (
  SELECT DISTINCT ON (CK) CK, 
    ST_AsText(FIRST_VALUE(Geom) OVER W), COUNT(*) OVER W, array_agg(Id) OVER W
  FROM ClusteredPoints
  WINDOW W AS (PARTITION BY CK) ),
Distances(CK1, CK2, NoDups1, NoDups2, Distance) AS (
  SELECT P1.CK, P2.CK, P1.NoDups, P2.NoDups,
    round((P1.Geom <-> P2.Geom)::numeric, 3)
  FROM Clusters P1, Clusters P2
  WHERE P1.CK != P2.CK ),
Knn(CK1, CK2, NoDups1, NoDups2, Rank, Distance) AS ( 
  SELECT CK1, CK2, NoDups1, NoDups2, Rank, Distance
  FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY CK1 ORDER BY Distance) AS Rank
    FROM Distances ) T
  WHERE T.Rank <= 3 ),
WReachDist(CK1, CK2, Dist, Dist3, NoDups, WRDist) AS (
  SELECT T1.CK1, T1.CK2, T1.Distance, T2.Distance AS Dist3, T2.NoDups1, 
    T2.NoDups1 * greatest(T1.Distance, T2.Distance)
  FROM Knn T1, Knn T2 
  WHERE T1.CK2 = T2.CK1 AND T2.Rank = 3),
WLocReachDens(CK, WLRDens) AS (
  SELECT CK1, SUM(NoDups) / SUM(WRDist)
  FROM WReachDist
  GROUP BY CK1 ),
WNeighReachDens(CK, WNRDens) AS (
  SELECT T.CK1, AVG(R.WLRDens)
  FROM Knn T, WLocReachDens R 
  WHERE T.CK2 = R.CK 
  GROUP BY T.CK1),
ClusterWLOF(CK, WLOF) AS (
  SELECT N.CK, N.WNRDens / L.WLRDens AS WLOF
  FROM WNeighReachDens N, WLocReachDens L
  WHERE N.CK = L.CK )
SELECT * 
FROM ClusterWLOF
ORDER BY 1;

/*
 ck |          wlof
----+------------------------
 1  | 1.88792391880422203884
 2  | 1.57079940333593610931
 3  | 1.00000000000000000000
 4  | 1.00000000000000000000
 5  | 1.00000000000000000000
 6  | 1.00000000000000000000
 7  | 1.61086601403426790826
 8  | 1.81604101958325604888
(8 rows)
*/

WITH ClusteredPoints(CK, Geom, Id) AS (
  SELECT ST_ClusterWithinWin(geom, 0.01) OVER () + 1, Geom, Id
  FROM Points ),
Clusters(CK, Geom, NoDups, IdArray) AS (
  SELECT DISTINCT ON (CK) CK, 
    ST_AsText(FIRST_VALUE(Geom) OVER W), COUNT(*) OVER W, array_agg(Id) OVER W
  FROM ClusteredPoints
  WINDOW W AS (PARTITION BY CK) ),
Distances(CK1, CK2, NoDups1, NoDups2, Distance) AS (
  SELECT P1.CK, P2.CK, P1.NoDups, P2.NoDups,
    round((P1.Geom <-> P2.Geom)::numeric, 3)
  FROM Clusters P1, Clusters P2
  WHERE P1.CK != P2.CK ),
Knn(CK1, CK2, NoDups1, NoDups2, Rank, Distance) AS ( 
  SELECT CK1, CK2, NoDups1, NoDups2, Rank, Distance
  FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY CK1 ORDER BY Distance) AS Rank
    FROM Distances ) T
  WHERE T.Rank <= 3 ),
WReachDist(CK1, CK2, Dist, Dist3, NoDups, WRDist) AS (
  SELECT T1.CK1, T1.CK2, T1.Distance, T2.Distance AS Dist3, T2.NoDups1, 
    T2.NoDups1 * greatest(T1.Distance, T2.Distance)
  FROM Knn T1, Knn T2 
  WHERE T1.CK2 = T2.CK1 AND T2.Rank = 3),
WLocReachDens(CK, WLRDens) AS (
  SELECT CK1, SUM(NoDups) / SUM(WRDist)
  FROM WReachDist
  GROUP BY CK1 ),
WNeighReachDens(CK, WNRDens) AS (
  SELECT T.CK1, AVG(R.WLRDens)
  FROM Knn T, WLocReachDens R 
  WHERE T.CK2 = R.CK 
  GROUP BY T.CK1),
ClusterWLOF(CK, WLOF) AS (
  SELECT N.CK, N.WNRDens / L.WLRDens AS WLOF
  FROM WNeighReachDens N, WLocReachDens L
  WHERE N.CK = L.CK )
SELECT unnest(P.IdArray) AS Id, G.WLOF 
FROM ClusterWLOF G, Clusters P
WHERE G.CK = P.CK
ORDER BY 1;

/*
 id |          wlof
----+------------------------
 A  | 1.81604101958325604888
 B  | 1.61086601403426790826
 C  | 1.57079940333593610931
 D  | 1.00000000000000000000
 E  | 1.00000000000000000000
 F  | 1.00000000000000000000
 G  | 1.00000000000000000000
 H  | 1.88792391880422203884
 I  | 1.88792391880422203884
 J  | 1.88792391880422203884
 K  | 1.88792391880422203884
(11 rows)
*/
