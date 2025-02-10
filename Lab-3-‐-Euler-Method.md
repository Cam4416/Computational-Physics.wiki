## Background of the lab:

### What is an O.D.E.?
Ordinary differential equations are differential equations dependent on only a single independent variable.

### What is a Taylor Expansion and why is it useful?
The Taylor series or Taylor expansion of a function is an infinite sum of terms that are expressed in terms of the function's derivatives at a single point. Taylor series are useful to compute difficult calculations e.g. integral of functions that don't have immediate derivatives.


### Euler Method and why this is useful for approximating a solution to a differential equation:
The Euler Method is a procedure to solve O.D.E. and is useful to see how the number of surviving Uranium nuclei changes with time and 
examine how numerical choices in defining the variables affect the accuracy of the final result.

## This Lab:
We started by writing a function called "initialize" that calculated the nsteps as an integer, defined two arrays (one for time t and one for the number of surviving nuclei n_nuclei) and set the arrays with zero values and of nsteps long.
We also make it sure that the first element of n_nuclei was N0.
Here the code:

```python
def initialize(N0, tau, tmax, dt):
  nsteps = int(tmax/dt)
  
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)

  n_nuclei[0] = N0

  return t, n_nuclei
```

Then we defined another function that looped over the two arrays created before for the length of the array itself.

```python
def calculate (t,n_nuclei,dt,tau):
  for i in range(1, len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt

  return t, n_nuclei
```

To show that the time step in the Euler method affects the accuracy of the results we plotted a graph that illustrates how the bigger the step the more accurate the result is.

First, we calculate the number of nuclei versus time using time steps of 0.05 sec, 0.2 sec, and 0.5 sec, 
```python

# initial values
N0 = 100 #nuclei
tau = 1 #s
tmax = 5 #s
dt = 0.05 #s

# call initialize function
tp05, np05 = initialize(N0, tau, tmax, dt)

# call calculate, and save results to tp05, np05 (time for dt=.05s, number for dt=.05s)
tp05, np05 = calculate(tp05, np05, dt, tau)
#print(tp05, np05)


##########################################################
## code to get number of nuclei and time for dt = 0.2 s
##########################################################

dt = 0.2
# initialize the arrays
tp2, np2 = initialize(N0, tau, tmax, dt)

# call calculate, and save results to tp2, np2 (time for dt=.2s, number for dt=.2s)
tp2, np2 = calculate(tp2, np2, dt, tau)
print(tp2, np2)

##########################################################
## code to get number of nuclei and time for dt = 0.5 s
##########################################################

dt = 0.5
# initialize the arrays
tp5, np5 = initialize(N0, tau, tmax, dt)
# call calculate, and save results to tp5, np5 (time for dt=.5s, number for dt=.5s)
tp5, np5 = calculate(tp5, np5, dt, tau)
#print(tp5, np5)

```


Then we plotted the outputs and the analytic solution:
```python
plt.plot(tp05, np05, "o", label = "dt = 0.05" )
plt.plot(tp2, np2, "k^", label = "dt = 0.2")
plt.plot(tp5, np5, "s", label = "dt = 0.5" )


# code to plot the analytic solution
N0 = 100 #nuclei
tau = 1 #s
tmax = 5 #s
dt = 0.05 #s

Noft = N0*np.e**(-t/tau)
plt.plot(t, Noft)


# include a legend
plt.legend()


# label your axes
plt.xlabel("Time steps")
plt.ylabel("Number of nuclei")
# add a title
plt.title("Euler Radioactive Delay") the outputs together with the analytic solution.

```


![image](https://github.com/user-attachments/assets/c044dfbf-788e-4ef8-bad1-308fbd4275d9)





![image](https://github.com/user-attachments/assets/293a16b9-44c7-4d75-be41-1bd8519de58f)