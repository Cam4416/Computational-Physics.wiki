## Goals:
Review some of the basics of python:
* python syntax
* markdown
* formatted printing
* loops
* conditionals
* functions
* basic plotting

## Contex:

### Markdown:
Write out text in bold (**Hello**), italics (*I am*), and both (***Camilla***).

Make a bullet list.
- 1
- 2
- 3

Write out some equations using LaTeX. For more reference click [here](https://artofproblemsolving.com/wiki/index.php/LaTeX:Symbols).

$x=V_0t+(1\div2)at$

$V_f^2=V_i^2+2ad$

$V=V_0+at$

### Formatted Printing:
To limit the number of decimal places that it prints:
```python
print(f"my ratio = {myratio:.2f}")

```

### Lists:
Reference using the proper index the number 13 in a list
```python
print(f"{fib[4]} is the 13th entry in the fib list")
```
To know how many entries are in a list
```python
len(mylist)
```

We can have multiple lists in a list and append values and use indices in each list:
```python
mylist2 = []
sub1 = ["One", "Two", "Three"]
sub2 = [1,2,3]
mylist2.append(sub1)
mylist2.append(sub2)

print(mylist2[0][1])
```

### Loops:
- While loops
- For loops with the range function
  
You can loop numbers in steps of 3
```python
for numbers in range(0,100,3)
```
  You can loop over lists and print out the entries in 2 ways:
  - Iterating over each entry in the list
```python
for i in yourfunction:
  print(i)
```
  - Using "range" and referencing the entries by the index
```python
for i in range(len(yourfunction)):
  print(yourfunction[i])
```

### Conditionals:
Comparing variables a and b:
```python
if a < b:
  print(f"{b} is bigger")

if a == b:
  print(f"They are the same")

else:
  print(f"{a} is bigger")
```

Comparing strings:
```python
x = "00000000000000000000000000000000000000000000000000"
y = "00000000000000000000000000000000000000000000O00000"

for i in range(len(x)):
  if x[i] != y[i]:
    print(f"They are not equal at {i}")
```

### Functions:
They take multiple arguments and return one value.
Es:
```python
def feet2miles(feet):
  miles = feet/5280
  return miles
```
Remember to test your function:
```python
m = feet2miles(5280)
print(m)
```

You can make an array of values using the np.arange function

### Plotting:
- Graphs:

Plots of acceleration / velocity / position over time:
```python
t = np.arange(1,11,1)
y = 15*t + 1/2*9.8*(t**2)
plt.plot(t, y)

vf = 15 + 9.8*t

plt.plot(t,vf)

a = (vf - 15)/t
plt.plot(t,a)
```
Result:

![image](https://github.com/user-attachments/assets/27511685-736e-4e6a-9b05-57969ebbb3d6)

- Subplots:
```python
plt.figure()

plt.subplot(3,1,1)
plt.plot( t,y,"bo", markersize= 4, alpha= .5)
plt.subplot(3,1,2)
plt.plot(t, vf, "k*");
plt.subplot(3,1,3)
plt.plot(t, a, "r^");
```
Result:

![image](https://github.com/user-attachments/assets/7ad68db7-6ba3-4676-a3d2-a4c83ec9ceef)
