# Goal
The goal of this lab is to model the motion of a planet orbiting a star. We will start by modeling the Earth's motion around the Sun, but we write the code in such a way that it can be easily adapted to model other 2-body systems. We will assume that the Sun is fixed at a central position, and the Earth revolves around it.

# Main
### Initialize function:
This function will create the arrays we will use in the calculate function, and then set the first values of the arrays as the initial values that we will set later.  
```python
def initialize (x0, y0, v0x, v0y, tmax, dt):

  '''
  input: initial x position 𝑥0 , initial y position 𝑦0, initial x velocity 𝑣0𝑥, initial y velocity 𝑣0𝑦, total time 𝑡𝑚𝑎𝑥, time step 𝑑𝑡
  
  description: function that
  calculate the number of time steps,
  create the tarr, xarr, yarr, vxarr, vyarr arrays using np.zeros
  set the first value of the xarr array to  𝑥0 
  set the first value of the yarr array to  𝑦0 
  set the first value of the vxarr array to  𝑣0𝑥 
  set the first value of the vyarr array to  𝑣0𝑦

  return: time array, x position array, y position array, x velocity array, y velocity array
  '''

  nsteps = int(tmax/dt)
  tarr = np.zeros(nsteps)
  xarr = np.zeros(nsteps)
  yarr = np.zeros(nsteps)
  vxarr = np.zeros(nsteps)
  vyarr = np.zeros(nsteps)

  xarr[0] = x0
  yarr[0] = y0
  vxarr[0] = v0x
  vyarr[0] = v0y

  return tarr, xarr, yarr, vxarr, vyarr
```

### Write a distance function:
We assume throughout that the Sun is located at  𝑥=0,𝑦=0, and that the Sun does not move. This function calculates the distance between the Earth and the Sun.

```python
def distance (x,y):

  '''
  input: x position, y position

  description: calculate the distance between the Earth and the Sun

  return: distance
  '''

  r = np.sqrt(x**2 + y**2)
  return r
```

### Write calculate function:
This function is where the main calculation occurs. It calculates velocity in both directions, time, and the position. The if statement will be used in a second moment to let us see the difference between using the Euler method and the Euler-Cromer method to calculate the x and y position arrays.

```python
def calculate (tarr, xarr, yarr, vxarr, vyarr, dt, cromer = True):

  '''
  input: time array, x position, y position, x velocity, y velocity, time step, argument cromer that has a default value of True

  description: calculate vx, vy, and time
              if cromer=True, use the Euler-Cromer method to calculate x and y
              if cromer=False, use the Euler method to calculate x and y
  
  return: time array, 𝑥  position array, 𝑦  position array, 𝑣𝑥  velocity array, 𝑣𝑦  velocity array
  '''

  GMs = 4*np.pi**2
  for i in range(1, len(vxarr)):
    r = distance(xarr[i-1],yarr[i-1])
    tarr[i] = tarr[i-1]+dt
    vxarr[i] = vxarr[i-1] + ((-GMs*xarr[i-1])/ r**3)*dt
    vyarr[i] = vyarr[i-1] + ((-GMs*yarr[i-1])/ r**3)*dt
    if cromer == True:
        xarr[i] = xarr[i-1] + vxarr[i]*dt
        yarr[i] = yarr[i-1] + vyarr[i]*dt

    else:
        xarr[i] = xarr[i-1] + vxarr[i-1]*dt
        yarr[i] = yarr[i-1] + vyarr[i-1]*dt

  return tarr, xarr, yarr, vxarr, vyarr
```

### Write plot function:
This function simplifies the procedure of making plots multiple times. For this type of graphical representation, we will use subplots: one with the position, one between the position, the radius, and time between the velocities, and time.
```python
def make_plots (tarr, xarr, yarr, vxarr, vyarr):

  '''
  input: time array, x position,y position, x velocity, y velocity

  description: set the figure size to (15,4)
              make a plot with one row and three columns
              plot y vs. x in the first panel using scatter, and color the points using the time array.
              plot xarr, yarr, and the radius vs time in the second plot
              plot vxarr, vyarr, and the magnitude of the total velocity vs time in the third plot
            
  no return
  '''

  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(1,3,1)
  plt.scatter(xarr,yarr,c=tarr,s=10, label = 'y vs x')
  plt.plot(0,0,'yo',markersize=16)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
  plt.xlabel('x')
  plt.ylabel('y')
  plt.legend()

  plt.subplot(1,3,2)
  r = np.sqrt(xarr**2+yarr**2)
  plt.plot(tarr, xarr, label = 'xarr vs time')
  plt.plot(tarr, yarr, label = 'yarr vs time')
  plt.plot(tarr, r, label = 'r vs time')
  plt.xlabel('time')
  #plt.ylabel('x, y, r')
  plt.legend()

  plt.subplot(1,3,3)
  v = np.sqrt(vxarr**2+vyarr**2)
  plt.plot(tarr, vxarr, label = ' vxarr vs time')
  plt.plot(tarr, vyarr, label = 'vyarr vs time')
  plt.plot(tarr, v, label = 'v vs time')
  plt.xlabel('t')
  #plt.ylabel('x, y, v')
  plt.legend()
```

### Write main function:
This is the main function that calls all the previous built functions: initialize, calculate and make plots. The result should be the our final and complete arrays.

```python
def main (x0, y0, v0x, v0y, tmax, dt, cromer = True):
  '''
  input: initial x position, initial y position, initial x velocity, initial y velocity, total time, time step, argument cromer that has a default value of True

  description: function call initialize, call calculate, call make_plot

  return: time array, 𝑥  position array, 𝑦  position array, 𝑣𝑥  velocity array, 𝑣𝑦  velocity array
  '''

  tarr, xarr, yarr, vxarr, vyarr = initialize (x0, y0, v0x, v0y, tmax, dt)
  tarr, xarr, yarr, vxarr, vyarr = calculate (tarr, xarr, yarr, vxarr, vyarr, dt, cromer = cromer)
  plot = make_plots (tarr, xarr, yarr, vxarr, vyarr)


  return tarr, xarr, yarr, vxarr, vyarr
```

### Run program:
Set initial values and run the main function:

```python
x0 = 1  # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi  # initial y velocity in AU/yr
tmax = 1 # time in years
dt = .01 # time step in years
GMs = 4*np.pi**2

# call main
tarr, xarr, yarr, vxarr, vyarr = main (x0, y0, v0x, v0y, tmax, dt, cromer = True)
```

Result:

![image](https://github.com/user-attachments/assets/e363403b-0e33-4995-adaa-84cc6e8aef1b)


### Reflection:
Both the radius and the velocity change a little during time, as we can see the little fluctuation in the second and third graphs.

## Modifying the initial velocity:
Let's increase the initial velocity by one and readjust the tmax so that the planet completes at least one full orbit.
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = (2*np.pi)+1 # initial y velocity in AU/yr
tmax = 2 # time in years
dt = 0.01 # time step in years

tarr, xarr, yarr, vxarr, vyarr = main (x0, y0, v0x, v0y, tmax, dt, cromer = True)
```

### Result:

![image](https://github.com/user-attachments/assets/cadf9fd9-5ecc-4773-91be-d056efebff00)

Now let's do the same thing but decreasing the initial velocity by one:
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = (2*np.pi)-1 # initial y velocity in AU/yr
tmax = 2 # time in years
dt = 0.01 # time step in years

tarr, xarr, yarr, vxarr, vyarr = main (x0, y0, v0x, v0y, tmax, dt, cromer = True)
```

![image](https://github.com/user-attachments/assets/784d2be9-0919-4500-b108-127038ce6bf0)

### Reflection:

When the initial velocity is increased, the y position increases too, making the Earth's orbit more elliptical. The distance between the Earth and the Sun (the radius) seems to increase from 1 to 2 in the first half of the orbit and decrease to 1 in the second half. The opposite happens for the speed, as we add velocity to the initial launch at the beginning, the velocity is max and slowly gets smaller until it grows again. The speed and the distance from the sun are inversely proportional.
When the initial velocity is decreased, the y position decreases too, making the orbit elliptical. The distance between the Earth and the Sun is smaller than the radius with a non-changed initial velocity and seems to decrease during the first half of the orbit and increase again during the second half. The opposite happens for the speed, the velocity will increase in the first part and decrease in the second. Again, the speed and the distance are inversely proportional.
I think my two graphs are consistent with Kepler's 1st law as the two motions described seem to be elliptical orbits with the Sun at the right/ left foci. The difference between a circular and elliptical orbit is in the radius: in the circular one, the radius remains constant during the whole path, while in the elliptical orbit the radius changes.
Yes, because when at the beginning we added the velocity, the radius became bigger, therefore the orbit will be bigger, while when we decreased the initial velocity by 1 in the second graph the radius became smaller.


## Stability of the Orbital Model:
We reran your model, but increased the total time to 2, 3, and 4 years, and the orbits remain stable
### Results:
![image](https://github.com/user-attachments/assets/1756f7fa-7e43-47a7-9286-e755969697f8)
![image](https://github.com/user-attachments/assets/179550aa-abe4-40bd-bedb-cfa62f78a49f)
![image](https://github.com/user-attachments/assets/02a7aa3d-1f72-4d8c-bd91-c7ddd2a2f114)


## Euler vs. Euler-Cromer Method:
Rerun the initial model, but use the Euler method instead of the Euler-Cromer method.
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = (2*np.pi) # initial y velocity in AU/yr
tmax = 3 # time in years
dt = 0.01 # time step in years

tarr, xarr, yarr, vxarr, vyarr = main (x0, y0, v0x, v0y, tmax, dt, cromer = False)
```

### Results:
![image](https://github.com/user-attachments/assets/e7c0d073-820c-42e2-90ee-360b0021a2c8)

### Reflection:
The orbit doesn't remain the same using the Euler method. The radius seems to increase over time, while the velocity seems to decrease. This implies that the total energy in this model is not conserved. The Euler method is not appropriate as it is not consistent with the energy conservation principle.


