# H3Index

An H3Index is, internally, a 64 bit unsigned long integer. A breakdown of the bits can be found at [https://h3geo.org/docs/core-library/h3indexing].

H3Index in H3Net is a readonly struct, so modifications to the value msut be done via assignment.

_Example:_

```c#
H3Index h3 = new H3Index();
h3 = h3.SetResolution(12);
```

This also allows for a fluid interface, which means methods can be chained together like so:

```c#
H3Index h3 = new H3Index().SetResolution(12);
```

Information provided at this point is non-comprehensive.  Further information can be found in the source code.

## Constructors

* H3Index() - Will result in an H3Index that is considered invalid.
* H3Index(ulong number) - Undetermined result, depends on each of the bits.
* H3Index(int res, int baseCell, int initDigit) - Much higer odds of creating a valid H3Index, depending on the values.  There are still combinations that are invalid due to how pentagons work.

  * res - Resolution, should be 0 to 15 inclusive.
  * baseCell - base cell the H3Index is on, should be 0 to 121 inclusive
  * initDigit - should be a value from 0 to 6 inclusive

For all practical putposes, let other data types or the Uber API create your H3Index values.

## Properties

* Value - The actual 64 bit unsigned long.
* Resolution - Wheat resolution the cell is in
* BaseCell - What the base cell is the cell is on.
* LeadingNonZeroDigit - The highest resolution non-sero digit of the cell.
* IsPentagon - if the cell is a pentagon or not
* Mode - Whether the H3Index is a cell or a directed edge.
* HighBit - The value of the highest bit in the H3Index
* ReservedBits - the value of the reserved bits with the lowest bit shifted to 2^0
* IsResClassIii - Indicates if the cell is in a resolution known as Claa III.

## Methods

The following methods are attached and available to an H3Index. Using a function on the wrong mode will produce unpredictable results.

### Cell mode methods

* decimal CellAreaKm2() - Exact area of a specific cell in square kilometers
* decimal CellAreaM2() - Exact area of a specific cell in square meters
* decimal CellAreaRads2() - Exact area of a specific cell in square radians
* bool IsBeighborTo(H3Index cell) - indicates if the cell parameter is a neighbor sharing an edge
* H3Index UniDirectionalEdgeTo(H3Index neighbor) - Returns a Unidirectional edge that goes from the originating cell to the neighbor cell.
* H3Index[] GetUniEdgesFromCell() - Returns an array of edges originating from the cell to all of its neighbors.

### Edge mode methods

* decimal EdgeLengthKM() - Exact length of a unidirectional edge in kilometers
* decimal EdgeLengthM() - Exact length of a unidirectional edge in meters
* decimal EdgeLengthRads() - Exact length of a uniderectional edge in radians
* bool IsValidUniEdge() - Indicates if the unidirectional edge is valid
* H3Index OriginFromUniDirectionalEdge() - Returns the originating cell of an edge
* H3Index DestinationFromUniDirectionalEdge() - Returns the destination cell of an edge
* Tuple&lt;H3Index, H3Index&gt; GetH3IndexesFromUniEdge() - Returns a tuple containing the orgin cell and the destination cell
* GeoBoundary UniEdgeToGeoBoundary() - Provides the coordinates that define the edge