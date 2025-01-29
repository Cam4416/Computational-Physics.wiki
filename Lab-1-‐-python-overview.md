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

We can have multiple lists in a list and append values in each of that lists:
```python
mylist2 = []
sub1 = ["One", "Two", "Three"]
sub2 = [1,2,3]
mylist2.append(sub1)
mylist2.append(sub2)
```
Using indeces in a list of lists:
```python
print(mylist2[0][1])
```

### Loops:
- While:
To print out the even numbers from 0-10:
Remember to set value of i to 0 if u used the variable in other cells
```python
i = 0
while i <=8:
  i += 2
  print(i)
```