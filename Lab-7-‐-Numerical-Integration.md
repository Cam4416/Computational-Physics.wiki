# Goal:
The goal of this lab is to write a function used to calculate the area under the curve of different functions.
To check our work, we will compare the function with Python's built-in modules.

# Main:
## Part 1: Write a Function to Implement the Trapezoid Integration Method

First, we start by creating the function to integrate a surface using the trapezoid method. The function involves a loop that goes through all the x values.

```python
def trap (y, x):

  A = 0
  for i in range(len(x)-1):
    A += 1/2*(y[i]+y[i+1])*(x[i+1]-x[i])
  return A
```

## Part 2: Calculate the area under the half circle
Knowing that the general equation for a circle is:
$$r^2 = x^2 + y^2$$
and setting the $r=2$ we wrote a function (mycricle) that returns the y value of the circle.

Then, using mycircle function and an x array between -2 and 2, with 100 division, we found out that the area calculated is A = 6.276

### Determine the accuracy of our integral:
To do so, we compare our answer with an accepted value of the integral and calculate the percentage error.

```python
A2 = np.pi*2**2/2 #accepted value of the integral
print(f'Area: {A2:.4f}')
print(math.isclose(6.2764,A, abs_tol = 0.001))

print(f'Percentage error: {(6.2764-A2)*100/A2:.2f} %')
```

For the first trial, the percentage error was 0.11%

### The impact of spacing in the x array
As the size of the steps decreases in the x direction, the accuracy increases. This happens because with a smaller size of the steps the inaccuracy decreases as well, making the calculation more precise to the actual value expected.
To prove this we repeated the calculation above, this time dividing the region in 1000 steps.
Unsurprisingly, this time, the percentage error was 0.00%

## Part 3: Integral of the Gaussian Distribution
For this part of the lab, we were asked to find the area under the curve of the Gaussian Distribution.

The Gaussian function or normal distribution is:
$$f(x) = \frac{1}{\sqrt{2 \pi} \sigma} e^{-\frac{1}{2}\left(\frac{x-\bar{x}}{\sigma}\right)^2}$$ where $\bar{x}$ is the average of a distribution and $\sigma$ is the standard deviation of the distribution.

We started by creating a function that represents the Gaussian function in terms of x, the x mean, and sigma.
Then we repeated the same procedure above and calculated the areas under the Gaussian function with a range between $-\sigma \le x \le \sigma$, $-2\sigma \le x \le 2\sigma$ and $-3\sigma \le x \le 3\sigma $, always with an error of 0.00%

## Part 4: Using Python Built-In Functions
Python has a built-in function that calculates the integral:

```python
import scipy.integrate as integ
# set up x and y arrays for the half circle
x = np.linspace(-2,2,100)
y = mycircle(x, r=2)

# call scipy.integrate.trapezoid to perform the integration
area = trapezoid.trapezoid(y,x)
```

## Part 5: Calculating Area Using Monte Carlo
For this part, we are going to build a function that uses the Monte Carlo method (generation of random numbers to solve integrals):

```python
#setting up arrays
xrandom = np.random.uniform(low=-2, high=2, size=10000)
yrandom = np.random.uniform(low=0, high=2, size=10000)

#setting up function
def mcintegrate (xrandom, yrandom, visualize = False):
  # get min and max values of xrandom
  xmin = np.min(xrandom)
  xmax = np.max(xrandom)
  # get min and max values of yrandom
  ymin = np.min(yrandom)
  ymax = np.max(yrandom)
  # test if yrandom < mycirc(xrandom)
  goodflag = yrandom < mycircle(xrandom)
  Ngood = np.sum(goodflag)
  Ntotal = len(xrandom)

  integral = Ngood/Ntotal * (xmax-xmin)*(ymax-ymin)

  if visualize == True:
    plt.plot(xrandom[goodflag],yrandom[goodflag],'b.')
    plt.plot(xrandom[~goodflag],yrandom[~goodflag],'r.')

    x = np.linspace(-2,2,100)
    y = mycircle(x, r=2)
    plt.plot(x, y, 'k')
```
The result shows the function in black, the random numbers outside the curve in red, and the random numbers inside the curve in blue:

![download](https://github.com/user-attachments/assets/2c659501-0492-447d-9e24-c628f7dba9c1)
