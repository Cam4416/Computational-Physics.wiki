# Goal: 
In his lab, we will analyze the random walk in one dimension, the random walk in 2D, and diffusion. To do this, we will use random numbers and the numpy function np.random.random to generate numbers between 0 and 1.

# Procedure:
## Part 1: Random Walkers in One Dimension
In this part, we examine the path of a random walker in one direction.
I wrote a function based on these directions:
- Assume that our walker can take a step of length 1, and that the direction is either left (negative) or right (positive).
- The walker is likely to move both to the left and right.
- To determine the direction of the walk, the function will pick a random number. If the number is <0.5, the walker steps to the left; otherwise, to the right.