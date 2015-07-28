From time to time, developers may wish to add new algorithms to the [[geometry library]]. Most of the work will be covered by [[adding new geometric types]] for the input and output objects. 

In general, algorithms will be implemented as free functions. For example, Melkman's algorithm takes as input a polyline and returns a polygon representing its convex hull. Algorithms that wish to be animated will need to have a `Visual::IGeometryObserver*` parameter.

```C++
Polygon_2r Melkman(const Polyline_2r& P,
                   Visual::IGeometryObserver* observer = nullptr);
```
