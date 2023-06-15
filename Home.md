# Development

The origami editor is built around the Elmish Model-View-Update architecture and the Avalonia.FuncUI package.

# Fold Package

The main input type is the FOLD file type developed by Erick Demaine for use of encoding origami related data. This is how this program stores information on the hard drive. The part of the fold format specification that we are using focuses around storing information about crease patterns. The main types of information that you need to store a crease pattern are
* **Edges** represent the creases or folds in the paper
* **Vertices** are the points on the paper where two creases intersect
* **Faces** are the polygons, usually triangles or squares that are created from creases and the edges of the paper

The fold specification provides a common serialization and deserialization format which has become the standard mode of encoding of origami documents. This is great for serialization and deserialization, but since the specification of the fold format is so broad, it makes it cumbersome to use as is within this program. The manipulation of the program is instead handled by it's own origami format.

# Origami Crease Patterns

This data structure uses the same basic data information as above and is all contained in the same data structure called the **Graph**
* Graph
  * Edges
  * Vertices
  * Faces

