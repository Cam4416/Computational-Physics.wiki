# Goal:
The goal of this lab is to use the Euler method to 2D projectile motion with air resistance.

# Main section:

### Coefficient of air resistance  𝐵2  for the cannonball:
 $$B_2 = \frac{1}{2} C \rho A$$.

Where:
* C = constant.  Set this equal to 0.5
* rho is the density of air.  Set this to 1.225 kg/m$^3$ for the density of air at sea level.
* A is the cross-sectional area of the cannonball - you need to figure this part out!

```python
def B2(C,p,A):
  myb2 = 0.5*(C*p*A)
  return myb2
```

### Function to calculate the y acceleration due to air resistance:
Need to keep track of the direction of velocity and make sure the drag force is always the opposite of velocity.  
So, we will use the approach shown in Giordano & Nakanashi Equation 2.19, where:
  $$ a_{drag,y} = -\frac{B_2}{m} v ~v_y.$$

```python
def y_acceleration (v, vy, m, B2):
  ay = - (9.8) - (B2/m)*v*vy
  return ay
```

### Function for the horizontal acceleration:
```python
def x_acceleration (v, vx, m, B2):
  ax = - (B2/m)*v*vx
  return ax
```

### Main function:
```python
def calculate(x0,y0,v0x,v0y,dt, m, myB2):
  #Settign initial values
  x = [x0]
  y = [y0]
  vx = [v0x]
  vy = [v0y]
  t = [0]

  i = 1
  #loop to calulate x, y, velocity and time values
  while (y[i-1] >= 0):
    x.append(x[i-1] + vx[i-1]*dt)
    y.append(y[i-1] + vy[i-1]*dt)

    v = np.sqrt((vx[i-1])**2 + (vy[i-1])**2)
    vx.append(vx[i-1] + x_acceleration(v, vx[i-1], m, myB2)*dt)


    vy.append(vy[i-1] + y_acceleration(v, vy[i-1], m, myB2)*dt)

    t.append(t[i-1] + dt)


    i = i + 1

  return t, x, y, vx, vy
```

### Running the code:
```python
dt= 0.01
t, x, y, vx, vy = calculate(x0,y0,v0x,v0y,dt,m , myB2)
```

### Plotting results:
```python
plt.plot(x,y,'.')
plt.xlabel('x axes')
plt.ylabel('y axes')
plt.title('Projectile of a cannon ball with air resistance')
```
![image](https://github.com/user-attachments/assets/51f539b3-96f5-4a8e-bc9e-b7bc6eaba9ac)

### Exploring range:
Using different numbers of angles:
```python
theta0_deg = np.arange(15,90,15)

theta0 = np.radians(theta0_deg)

for s in theta0:
  v0x = v0*np.cos(s)
  v0y = v0*np.sin(s)



  t, x, y, vx, vy = calculate(x0,y0,v0x,v0y,dt,m , myB2)
  plt.plot(x,y,'.')
  plt.title('Projectile of a cannon ball at different angles')
  plt.xlabel('x position')
  plt.ylabel('y position')
  plt.legend
```

![image](https://github.com/user-attachments/assets/f0c117ca-4255-40ce-93a9-7ab18fdde3a9)

### Rearranging the code to have no air resistance
```python
myB2 = 0

theta0_deg = np.arange(15,90,15)

theta0 = np.radians(theta0_deg)

for s in theta0:
  v0x = v0*np.cos(s)
  v0y = v0*np.sin(s)

  t, x, y, vx, vy = calculate(x0,y0,v0x,v0y,dt,m, myB2)
  plt.plot(x,y,'.')
  plt.title('Projectile of a cannon ball at different angles')
  plt.xlabel('x position')
  plt.ylabel('y position')
  plt.legend

```

This is the result without air resistance:

![image](https://github.com/user-attachments/assets/573be3f5-efaa-4481-b28a-1d1663a4ca84)


# Final conclusions:
* As the angle becomes bigger the air resistance increases and the ball fall at lower values of x
* Without air resistance the ball will fall further away as no drag force is involved in the projectile.
