# Lab 5:
## Goal:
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

## Main:
### Visualize Data and Determine Analytic Solution:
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


### Model Motion with Euler Method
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

### Model Motion with the Euler-Cromer Method:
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


# Lecture Damped - Driven - Oscillator - Chaos
## Part 1 - Euler-Cromer Method for Simple Harmonic Oscillator with Damping
### Context:
The equation for a mass on a spring with a damping force is:

$$ a_x = - \omega^2 x - q v_x $$

where $\omega^2 = \frac{k}{m}$.


First we wrote a function to calculate the acceleration:

```python
def acceleration(omega, x, q=0, vx=0):
  """
  description: Function that return acceleration

  parameters: omega, posiiton x, damping parameter q, velocity in x direction vx

  return: a


  """

  a = -(omega**2)*x - q*vx

  return a
```

Then we wrote a function to calculate the Euler-Cromer Solution. The function is similar to the previous one (in lab section) but with some adjustments.
```python
def euler_cromer_calculate(t, pos, vel, omega, dt, q=0):
  """
  description: function that calculates the position and velocity as a function of time using the Euler-Cromer method

  parameters: t, position, vel, k, m, dt

  return: t, position, vel
  """
  for i in range(1, len(pos)):
    t[i] = t[i-1]+dt
    vel[i] = vel[i-1] + acceleration(omega, pos[i-1], q=q, vx=vel[i-1])*dt
    pos[i] = pos[i-1] + vel[i]*dt

  return t, pos, vel
```

Then we set our variables:
```python
# set the amplitude, mass and spring constant to the values from Part 1
A = .05
m = 1
k = 1
x0 = A
vx0 = 0
phi = 0
# calculate omega from k and m
omega = np.sqrt(k/m)
# calculate the period from omega
T = 2*np.pi/omega
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 3x the period
tmax = 3*T
```

And plot the results using 3 different values of q
```python
# choose 3 different values of q to create the damping scenarios shown above
qvals = [0, 0.5, 2, 5]
for myq in qvals:
  # call initialize (same as the part in lab 5)
  t, pos, vel = initialize(x0, vx0, tmax, dt)

  # call calculate
  t, pos, vel = euler_cromer_calculate(t, pos, vel, omega, dt, q=myq)


  plt.subplot(1,2,1)
  # plot position versus time
  plt.plot(t, pos, '.', label = f'q={myq}')

  plt.subplot(1,2,2)
  # plot velocity vs position - the phase space diagram
  plt.plot(pos, vel, label = f'q={myq}')


# label axes for subplot(1,2,1) using 16 point font
# add a title and legend for suplot(1,2,1)

plt.subplot(1,2,1)
plt.title('position vs time')
plt.xlabel('time', fontsize = 16)
plt.ylabel('position', fontsize=16)

# overplot your analytic solution from Part 1
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)
plt.plot(t_analytic,xeqn,ls='--',lw=3,label='Analytic Solution')
plt.legend()


plt.subplot(1,2,2)
# label axes for subplot(1,2,2) using 16 point font
plt.xlabel('position', fontsize = 16)
plt.ylabel('velocity', fontsize=16)
# add a title (Phase Space Diagram) and legend for subplot (1,2,2)
plt.title('Phase Space Diagram')
plt.legend()
```
This is the result:

![image](https://github.com/user-attachments/assets/22c95e9e-917e-4e45-b1cf-55ac873cb145)


## Part 2 - Damped and Driven Mass on a Spring
In this part, in addition to the damping force, we added a driving force.  The acceleration equation then becomes:

$$ a_x = -\frac{k}{m} x - q v_x  + F_D sin(\Omega_D t)$$
and the function code is:
```python
def acceleration(omega, x, q=0, t=0, vx=0, FD=0, Omega_D=0):
  """
  description: Function that return acceleration

  parameters: omega, posiiton x, damping parameter q, velocity in x direction vx

  return: a


  """

  a_d = -(omega**2)*x - q*vx + FD*np.sin(Omega_D*t)

  return a_d
```
Then we uploaded the calculate with the new acceleration
```python
def euler_cromer_calculate_dumping(t, pos, vel, omega, dt, q=0, FD=0, Omega_D=0):
  """
  description: function that calculates the position and velocity as a function of time using the Euler-Cromer method

  parameters: t, position, vel, k, m, dt

  return: t, position, vel
  """
  for i in range(1, len(pos)):
    t[i] = t[i-1]+dt
    vel[i] = vel[i-1] + acceleration(omega, pos[i-1], q=q, t= t[i-1], vx=vel[i-1], FD=FD, Omega_D = Omega_D)*dt
    pos[i] = pos[i-1] + vel[i]*dt

  return t, pos, vel
``` 

Then we set the new parameters and plotted the results:
```python
# enter the parameters listed above
# set the amplitude, mass and spring constant
A = .05
m = 1
k = 1
# set the initial conditions to easy values
x0 = A
vx0 = 0
phi = 0

# calculate omega from k and m
omega = np.sqrt(k/m)
# calculate the period from omega
T = 2*np.pi/omega

# set the time step to a small fraction of the period
dt = T/100

# set tmax to 15x the period
tmax = 15*T

# add a figure with a figsize = (10,4)
plt.figure(figsize = (10,4))
# adjust the spacing between plots
plt.subplots_adjust(wspace=.3)

# use q = 0.5 while we vary the values of FD
myq = 0.5

# set the frequency of the damping force, OmegaD, to 1/3 of the
# natural frequency omega
OmegaD = 1/3*omega

# create a list of values to loop over
FDlist = [0, 0.5, 1.2]
for FD in FDlist:
  # call initialize and save returned arrays as t, x, and v
  td, posd, vd = initialize(x0, vx0, tmax, dt)

  # call calculate
  td, posd, vd = euler_cromer_calculate_dumping(td, posd, vd, omega, dt, q=myq, FD=FD, Omega_D=OmegaD )

  plt.subplot(1,2, 1)
  # plot position versus time, label each plot with value of q and FD
  plt.plot(td, posd, label = f'q={myq} FD = {FD}')

  plt.subplot(1,2,2)
  # plot velocity vs position to create a phase-space diagram
  # label each plot with value of q and FD
  plt.plot(posd, vd, label = f'q = {myq} FD = {FD}')



# overplot your analytic solution from Part 1
plt.subplot(1,2,1)
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)
plt.plot(t_analytic,xeqn,ls='--',lw=1,label='Analytic Solution')

# add legend, labels and title for the left plot
plt.legend()
plt.xlabel('time', fontsize= 16)
plt.ylabel('position', fontsize= 16)
plt.title("Position vs time with dumping")

plt.subplot(1,2,2)
# add legend, labels and title for the right plot
plt.legend()
plt.xlabel('position')
plt.ylabel('velocity')
plt.title("Position vs time with dumping")
```

![image](https://github.com/user-attachments/assets/cc9cf60f-833c-497a-9bca-e8fe52463593)


## Part 3 - Damped and Driven Pendulum
### Context:
For a simple pendulum, the angular acceleration is:

$$ \frac{d^2\theta}{dt^2} = - \frac{g}{\ell} sin(\theta) $$

At small angles, the pendulum undergoes simple harmonic motion (when $sin(\theta) \approx \theta$), where the angular velocity $\omega$ is $\omega^2 = g/\ell$.  However, the pendulum's motion can become nonlinear when damping and driving forces are added, resulting in chaotic motion.  To observe this phenomenon, We will use the following equation for acceleration equation:

$$ a_\theta = -\omega^2 sin(\theta) - q \omega  + F_D sin(\Omega_D t)$$

We create a new acceleration function "accelerationP" by first copying the acceleration equation from Part 2, and then changing the position from x to theta, and replacing x by np.sin(theta) in the first term.

```python
def accelerationP(omega, theta, q=0, vx=0, FD=0, Omega_D=0, t=0):
  """
  description: Function that return acceleration for a Pendulum

  parameters: omega, theta, damping parameter q, velocity in x direction vx, FD, Omega_D

  return: a
  """

  a_p = -(omega**2)*np.sin(theta) - q*vx + FD*np.sin(Omega_D*t)

  return a_p
```

Then we reviewd the function of calculate with the new acceleration:
```python
def calculateP(t,x,v, omega, dt, q=0, FD=0, OmegaD=0):
  """
  description: function to calucluate time position and velocity for a pendulum

  parameters: t, x, vx, omega, dt, q, FD, Omega_D

  return: time, position velocity
  """

  for i in range(1,len(t)):
    t[i] = t[i-1] + dt
    v[i] = v[i-1] + accelerationP(omega, x[i-1], q=q, vx=v[i-1], FD=FD, Omega_D=OmegaD, t=t[i-1]) * dt
    x[i] = x[i-1] + v[i] * dt
    #if i == 1:
    #  print(i, x[i])
    if (x[i] > np.pi):
      x[i] = x[i] - 2*np.pi
    if (x[i] < -np.pi):
      x[i] = x[i] + 2*np.pi
    #if i == 1:
    #  print(i, x[i])
  return t, x, v
```

Then we set the initial conditions and plot the result:
```python
# initial conditions for the pendulum
theta0 = np.pi/6
omega0 = 0

# parameters of the pendulum
g = 9.8
l = 9.8
omega = np.sqrt(g/l)

# calculate period T from omega
T = (2*np.pi)/ omega

# set the time step to a small fraction of the period
dt = T/100

# set tmax to 10x the period
tmax = T*10

# we will use a damping constant of 0.5 and explore the impact of
# different driving forces
myq = 0.5

# we set the frequency of the driving force to 2/3 of the natural frequency
OmegaD = 2/3*omega

###   PLOTTING
# make a figure with figsize=(10,4)
plt.figure(figsize = (10,4))
# adjust spacing between plots
plt.subplots_adjust(wspace=.3)


# calculate the result for the following damping forces
FDlist = [0, 0.5, 1.2]

# loop over values of FD
for FD in FDlist:
  # call initialize
  tp, posp, vp = initialize(x0, vx0, tmax, dt)
  # call calculateP

  tp, posp, vp =calculateP(tp, posp, vp, omega, dt, q=myq, FD=FD, OmegaD=OmegaD)

  # plot position versus time in plt.subplot(1,2,1)
  plt.subplot(1,2,1)
  plt.plot(tp, posp, label = f'FD={FD}')
  # plot velocity vs time in plt.subplot(1,2,2)
  plt.subplot(1,2,2)
  plt.plot(posp, vp, label = f'FD={FD}')

# overplot your analytic solution
plt.subplot(1,2,1)
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)

# label axes for subplot(1,2,1) using 16 point font
plt.legend()
plt.xlabel('time', fontsize= 16)
plt.ylabel('position', fontsize= 16)
plt.title("Position vs time pendulum")


plt.subplot(1,2,2)
# label axes for subplot(1,2,2) using 16 point font
plt.legend()
plt.xlabel('time', fontsize= 16)
plt.ylabel('position', fontsize= 16)
plt.title("Phase Space Diagram")
# add a title (Phase Space Diagram) and legend for suplot(1,2,2)

```

![image](https://github.com/user-attachments/assets/4286f77b-34a9-4a71-8791-ea68f60fa59c)
