# Goal:
### Part 1: Visualize Data and Determine Analytic Solution
* Plot data of mass oscillating on a spring (as a function of time)
* Determine the analytic solution

### Part 2: Model Motion with the Euler Method
* Implement the Euler method
* Compare Euler solution with your analytic solution
* Plot the energy of the Euler solution vs time.

### Part 3: Model Motion with the Euler-Cromer Method
* Implement the Euler-Cromer method
* Compare the Euler-Cromer solution with your analytic solution
* Plot the energy of the Euler solution vs time.

# Main:
## Visualize Data and Determine Analytic Solution:
We installed wget using pip to transfer data from GitHub and used astropy to read the data file.

```python
!pip install wget
import wget
!wget https://raw.githubusercontent.com/rfinn/computational_physics/refs/heads/main/data/shm_mass_spring_good.csv
from astropy.io import ascii
data = ascii.read("shm_mass_spring_good.csv",delimiter=',')
```

To visualize the data we plot a position vs time graph:
![image](https://github.com/user-attachments/assets/e3c4801c-fb66-4f3a-8767-3b831a1f262f)
From the graph we estimated Amplitude(A) = 0.045m and Period(T) = 0.75s.
Using this information we calculate $$omega(w)= (2np.pi)/T$$ = 8.38s

With these new variables, we wrote a function to calculate the analytic solution for the position of the SHO.
```python
def position_SHO (A, omega, phi, t):
  '''
  input: A, omega(w), phi, t
  
  description: function that calculate the position of the SHO

  returns: position 
  '''
  x = A*(np.cos(omega*t - phi))
  return x
```

Then we plot the analytic solution over the previous graph from the data file:
![image](https://github.com/user-attachments/assets/010010ab-6da0-4920-85a7-0d0992dd6d6f)


## Model Motion with Euler Method
We wrote a function to calculate the acceleration using Hooke's law
```python
def acceleration(k,m,dx):
  """
  description: function that calculate the acceleration using Hooke's law

  parameters: k, m, dx

  return: acceleration

  """
  ax = -(k/m)*dx
  return ax
```

Then we wrote the function initialize:
```python
def initialize(x0, v0, tmax, dt):
  """
  description: function that calculate the number of time steps, create the time, position and velocity arrays
                set the first value of the position array to  𝑥0, set the first value of the velocity array to  𝑣0
  parameters: x0, v0, tmax, dt

  return: t, position, vel


  """
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  position = np.zeros(nsteps)
  vel = np.zeros(nsteps)

  position[0]=x0
  vel[0]=v0

  return t, position, vel
```

And a calculate function:
```python
def calculate(t, position, vel, k, m, dt):
  """
  description: function that calculates the position and velocity as a function of time using the Euler method

  parameters: t, position, vel, k, m, dt

  return: t, position, vel
  """
  for i in range(1, len(position)):
    t[i] = t[i-1]+dt
    vel[i] = vel[i-1] + acceleration(k,m,position[i-1])*dt
    position[i] = position[i-1] + vel[i-1]*dt

  return t, position, vel
```

We then define our initial values and call the functions:
```python
# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = 0.03 #m
vx0 = -0.32 #m/s

# set the amplitude, mass, and spring constant to the values from Part 1
A = 0.045 # amplitude in m
m = 0.15 #kg
k = 10.53


# Enter the period you determined from Part 1
T = 0.75 #s
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = T*5


# call initialize
t, position, vel = initialize(x0, vx0, tmax, dt)
#print(len(vel))

# call calculate
t, position, vel = calculate(t, position, vel, k, m, dt)

'''

Below the plot position vs time with the results. The analytic solution from part 1 is overplotted.

![image](https://github.com/user-attachments/assets/e285cd26-c307-4329-849f-3dade4634b85)


### Conservation of energy:
The goal for this section of the lab was to calculate the total energy  of the system and determine whether the Euler solution from the previous part follows the principle of the conservation of Energy.
So we calculate the energy of the system with the following equation and plot the result.
```python
E = 0.5*(m*(vel**2)) + 0.5*(k*(position**2))
plt.plot(t,E, '.')
plt.ylabel('Energy')
plt.xlabel('Time')
plt.title('Conservation of energy')
```

![image](https://github.com/user-attachments/assets/04bee154-f081-42ef-b8b5-be4f82764554)

Assert: The Euler solution doesn't conserve energy, as it gets bigger when the time increases. Therefore the Euler method is not a good approach for modeling oscillatory motion as the energy should be conserved.

## Model Motion with the Euler-Cromer Method:
To find a solution consistent with the principle of conservation of energy we adjusted our function in order to use the Euler-Cromer Method.
Main differences: 
* vi is calculated before the xi
* instead of using vi-1 in the loop when calculating xi we use vi.

```python
def euler_cromer_calculate(t, position, vel, k, m, dt):
  """
  description: function that calculates the position and velocity as a function of time using the Euler-Cromer method

  parameters: t, position, vel, k, m, dt

  return: t, position, vel
  """
  for i in range(1, len(position)):
    t[i] = t[i-1]+dt
    vel[i] = vel[i-1] + acceleration(k,m,position[i-1])*dt
    position[i] = position[i-1] + vel[i]*dt

  return t, position, vel
```

Computing the same process as before we have the following result:
![image](https://github.com/user-attachments/assets/f7adc21c-a5d9-4e8d-8c67-87479efac032)

We then replotted the conservation of energy graph:
![image](https://github.com/user-attachments/assets/3db5e381-2e2c-43ff-bfca-d87d1a3f5766)

After plotting the results we can conclude that the Euler-cromer method is a better method to model simple harmonic motion as it conserves the energy (as we can see better in the following graph:

```python
plt.scatter(position, vel, c=t)
```
![image](https://github.com/user-attachments/assets/57e044a2-4316-4a51-8bae-e85c1fbe436d)


