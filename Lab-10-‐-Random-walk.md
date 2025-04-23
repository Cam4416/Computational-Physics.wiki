# Goal: 
In his lab, we will analyze the random walk in one dimension, the random walk in 2D, and diffusion. To do this, we will use random numbers and the numpy function np.random.random to generate numbers between 0 and 1.

# Procedure:
## Part 1: Random Walkers in One Dimension
In this part, we examine the path of a random walker in one direction.
I wrote a function based on these directions:
- Assume that our walker can take a step of length 1, and that the direction is either left (negative) or right (positive).
- The walker is likely to move both to the left and right.
- To determine the direction of the walk, the function will pick a random number. If the number is <0.5, the walker steps to the left; otherwise, to the right.
- Assume that the time between steps is constant (so that step number is directly proportional to the time).

```python
def randomwalker(Nsteps=100, stepsize=1):
  x = np.zeros(Nsteps)
  for i in range(Nsteps):
    r = np.random.random()
    if r < 0.5:
      x[i] = x[i-1] - stepsize
    else:
      x[i] = x[i-1] + stepsize
  return x
 ```
We repeated the same thing for two random walkers taking 100 steps. Below the results:

![image](https://github.com/user-attachments/assets/8cda91d2-75f8-4805-b11f-cd4560b056c0)

Then we wanted to graph a plot of the average of the square of the distance (as a function of step number) for 500 walkers, each of them taking 100 steps.
To do that, we first create an array of zeros to store the values. Then we created a loop to call the function used in the first part 500 times. After each time the function was called, we squared the x values returned and added them to the initial array. At the end of the loop, we divided the array by the number of walkers to get the average of the square of the distance.

Below is a plot with the line of best fit (function: y = 1.14*x + 3.42)

![image](https://github.com/user-attachments/assets/8263f946-eb82-4ee3-b7a9-c563d5b0babb)

Then I repeated the calculation for step sizes of 2, 3, and 4 and noticed that the step size gets bigger as the slope gets bigger.
I also noticed that as time progresses, the average distance a random walker travels from its starting point increases, but this increase is proportional to the square root of the time elapsed.

This is the relationship between the step size and the best-fit slope. 

![image](https://github.com/user-attachments/assets/3df34367-f9c7-4937-bcd0-f7ce50be09b1)


## Part 2: Random walk in 2D
For this part of the lab, we analyzed the random walk in 2 dimensions, showing that the motion is diffusive. I wrote another function similar to the function in part 1, but for both the x and y components.

```python
def randomwalker2d(Nsteps=100):
  x = np.zeros(Nsteps)
  y = np.zeros(Nsteps)
  for i in range(Nsteps):
    r = np.random.random()
    if r < 0.25:
      x[i] = x[i-1] - 1
      y[i] = y[i-1] - 1
    elif r < 0.5:
      x[i] = x[i-1] - 1
      y[i] = y[i-1] + 1
    elif r < 0.75:
      x[i] = x[i-1] + 1
      y[i] = y[i-1] - 1
    else:
      x[i] = x[i-1] + 1
      y[i] = y[i-1] + 1
  return x,y
```

![image](https://github.com/user-attachments/assets/2ad505d2-7aab-48f6-a6df-bce9b4a9ef8f)


To determine how the r^2 scales with the number of steps we used the same progress of part 1.
This is the result:

![image](https://github.com/user-attachments/assets/81bda85a-2989-4e9b-af3d-fee33c550d78)


## Part 3: Brownian Motion
In this part, we simulated the motion of a gas particle that undergoes random collisions with other gas molecules.
- We used our function in part 2, but confined the particle to a box of length 10.
- We started the particle in the center of the box.
- We put some restrictions on the motion of the particle: if the particle gets to the edge of the box, another number has to be picked for its direction.

```python
def randomwalker2d_2(Nsteps=100, L = 10):
  x = np.zeros(Nsteps+1)
  y = np.zeros(Nsteps+1)
  x[0] = L/2
  y[0] = L/2
  for i in range(1,Nsteps+1):
    theta = np.random.random()*2*np.pi
    xnew = x[i-1] + np.cos(theta)
    ynew = y[i-1] + np.sin(theta)
    #while xnew < 0 or xnew > L or ynew < 0 or ynew > L:
      #theta = np.random.random()*2*np.pi
      #xnew = x[i-1] + np.cos(theta)
      #ynew = y[i-1] + np.sin(theta)
    x[i] = xnew
    y[i] = ynew
  return x,y

```

I graphed the particle both using 100 steps and 1000 steps. Below is the result for the 1000 steps:

![image](https://github.com/user-attachments/assets/1bfec48f-725f-42f3-af41-d6dd163d7394)


## Part 4: Animate Brownian Motion
In this part, we animated a particle going through Brownian Motion. The animation has 100 timesteps (the speed of the animation), and an interval = 300. To animate the particle we referenced to a previous lab.