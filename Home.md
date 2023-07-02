# Development

The origami editor is built around the Elmish Model-View-Update architecture and the Avalonia.FuncUI package.

# Fold Package

The main input type is the FOLD file type developed by Erick Demaine for use of encoding origami related data. This is
how this program stores information on the hard drive. The part of the fold format specification that we are using
focuses around storing information about crease patterns. The main types of information that you need to store a crease
pattern are

* **Edges** represent the creases or folds in the paper
* **Vertices** are the points on the paper where two creases intersect
* **Faces** are the polygons, usually triangles or squares that are created from creases and the edges of the paper

The fold specification provides a common serialization and deserialization format which has become the standard mode of
encoding of origami documents. This is great for serialization and deserialization, but since the specification of the
fold format is so broad, it makes it cumbersome to use as is within this program. The manipulation of the program is
instead handled by it's own origami format.

# Origami Crease Patterns

This data structure uses the same basic data information as above and is all contained in the same data structure called
the **Graph**

* **Graph**
    * Edges
    * Vertices
    * Faces

This origami editor tries to provide an easy way to create a crease pattern. Luckily origami often follows predictable
folding patterns when folding by reference. These basic folding patterns broken down to a nitty gritty level come to us
in the form of the [Origami Axioms](https://en.wikipedia.org/wiki/Huzita%E2%80%93Hatori_axioms). Using these axioms, we
can help the user work out where they want to fold by having them select the reference points and creases that are used
in the operation. From these references in the graph, we can look through the axioms to determine where we can fold the
paper using those operations.

The main workflow is then as follows

1. Select all your reference elements (vertices and edges)
2. Program shows you possible folds created from those elements
3. Select the new crease to put into the fold diagram

* Clip the line down or select only partial segment

# ![Fold Icon](Icons/fold.svg)old Gui Operation

When creating a crease pattern, you start with a blank sheet of paper which defaults to a unitless square sheet of
paper. You can change the units of you sheet of paper at any time. With your blank paper, you can use the axioms of
origami to help create new creases into the paper. The application helps you create these creases by giving you previews
of possible folds from selected reference objects like edges or vertices on the page. You can toggle different 
axioms on and off depending on which creases you are trying to create.

* ![Connecting Two Points](Icons/Axiom_1.png) Axiom 1: Crease an edge between two points
* ![Bisect Two Points](Icons/Axiom_2.png) Axiom 2: Create a crease that bisects two points
* ![Bisect Two Lines](Icons/Axiom_3.png) Axiom 3: Bisect two lines