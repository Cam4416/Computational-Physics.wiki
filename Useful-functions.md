## Unit vector:
```python
def unitvector (xP,yP,zP,xQ,yQ,zQ):

  PQ = [] #empty list that will contain my direction vector

  #calculate the direction vector
  PQ.append(xQ-xP)
  PQ.append(yQ-yP)
  PQ.append(zQ-zP)

  #calculate the magnitude of the direction vector
  norm_pointPQ = np.linalg.norm(PQ)

  #for every component in the direction vector divide it by the magnitude of the direction vector
  r = []
  for i in PQ:
    q = i/norm_pointPQ
    r.append(q)

  return r
```

### Fibonacci sequence:
```python
def fibonacci (n):
  fib = [0,1] #setting up starting list
  for i in range(n):
    fib.append(fib[-1] + fib[-2]) #appending to the list the result of Fibonacci's formula for every number from 0 to n
  return(fib)
```