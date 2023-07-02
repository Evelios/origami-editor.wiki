# Graph Structure

Origami crease patterns are built around a graph structure representing the edges created by creasing the paper, the vertices created when two creases intersect each other, and the face which is the polygon space between all the creases.

* Vertex: `Point2D`
* Edge:
  ```
  Start: Point2D
  End: Point2D
  Crease: CreaseType
  ```
* Face: `Polygon2D`