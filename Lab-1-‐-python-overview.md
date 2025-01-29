REVIEW FUNCTIONS

''' phython

def resistance(R1,R2,R3):
  
  '''
  Function to add 2 numbers
  params:
  -num1
  -num2
  return: sum of 2 numbers
  '''

  R = 1/x + 1/y + 1/R3
  Rtot = 1/R

  return Rtot

'''


MATRIX:

''' python
import numpy as np

Vbattery = 9
R1 = 9
R2 = 1
#define the matrix
A = np.array([[1,1,-1], [R1, 0, 0], [0,R2, 0]])
B = np.array([0,Vbattery, Vbattery])

I = np.linalg.solve(A,B)
print("result = ", I)

#output
print(f"I1   =  {I[0]:4.1f} Amp")

print(f"I2   =  {I[1]:4.1f} Amp")

print(f"Itot   =  {I[2]:4.1f} Amp")

'''