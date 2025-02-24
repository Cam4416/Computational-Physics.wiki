# Goal:
The goal of this lab is to use the Euler method to 2D projectile motion with air resistance.

# Main section:

### Coefficient of air resistance  𝐵2  for the cannonball:
 $$B_2 = \frac{1}{2} C \rho A$$.

Where:
* C = constant.  Set this equal to 0.5
* rho is the density of air.  Set this to 1.225 kg/m$^3$ for the density of air at sea level.
* A is the cross-sectional area of the cannonball - you need to figure this part out!

´´´python
def B2(C,p,A):
  myb2 = 0.5*(C*p*A)
  return myb2
´´´

### Function to calculate the y acceleration due to air resistance:
Need to keep track of the direction of velocity and make sure the drag force is always the opposite of velocity.  
So, we will use the approach shown in Giordano & Nakanashi Equation 2.19, where:
  $$ a_{drag,y} = -\frac{B_2}{m} v ~v_y.$$

´´´python
def y_acceleration (v, vy, m, B2):
  ay = - (9.8) - (B2/m)*v*vy
  return ay
´´´