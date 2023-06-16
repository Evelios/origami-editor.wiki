The reference finder is a tool that help create a fold sequence to create a point anywhere on a square sheet of paper. For example, if you are looking for a fold that is 1/4th of the way down the page and 1/3 of the way across, you could enter `x=0.25, y=0.33` and the reference finder tool will give you several approximations

![image](https://github.com/Evelios/fsharp-origami-editor/assets/12739352/3d07264a-d9c7-43ef-a7ea-19f37175490a)

The program also provides you with each of the steps that are required to perform the fold sequence. Each of the solutions that are given may contain different numbers of folds and error rates. This is a trade off that is left to the pattern designer to choose from as each solution may have tradeoff of complexity or commonality with their existing design.

# Implementation

The reference finder works by pre-calculating a lookup table of all possible crease patterns. This lookup table is created by starting with a blank square sheet of paper and running through all the origami axioms performing all the possible fold variations and storing them for later. Once this tree is calculated to a particular depth of it's maximum number of folds, the lookup table is ready to query.

This is where the user is able to provide the position of the point that they would like to recreate. We then search through all the results looking to see if any of the crease patterns have a point that is close to the input point. If the point is under a small percent error like 5% away from the desired point, we'll consider this a possible solution. We then rank all those solutions and provide them to the user.

Each solution contains several bits of information that help provide the user with a helpful step by step process of how to get to their desired solution.

The process in a more summarized for is as follows

1. Initialization
    1. Create a blank page
    2. Perform all folds of depth 1
    3. On each of the children run all the axioms again
        * Repeat until the desired depth is reached
2. Querying
    1. Search through the tree analyzing each of the crease patterns created
    2. Find the closest point in the crease pattern to the desired position
    3. Cull any results under the desired error margin
    4. Sort the results by the most helpful (small error and least number of folds)
3. Display
    1. Show the final crease pattern with the person's solution
    2. Provide the user with the opportunity to view other solutions
    3. For each solution, allow the user to walk through each of the fold steps