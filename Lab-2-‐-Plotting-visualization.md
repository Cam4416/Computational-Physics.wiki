### The Modulo Operator

The modulo operator (%) returns the remainder of a division.

Ex:
```python
10 % 2
```
Result = 0

## Reading in data from a file and plotting it:
1) Use !wget to download a sample dataset --> the ! calls a linux command from within colab
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt
```
1.5) To put data into a dataset:
```python
star_data = np.loadtxt('stars.txt')
```
2) To check out the contents of your current directory use:
```python
!ls
```
3) To name the first column of the dataset:
```python
temp = star_data[:,0]
```
4) Plot the graph and modify the markers:
```python
plt.plot(mag, temp, color = 'b', marker='*', markersize = 0.2 )
```
5) Sets the limits
```python
plt.xlim(0,13000)
plt.ylim(-5,20)
```
6) Invert x and y axes:
```python
ax = plt.gca()
ax.invert_xaxis()
ax.invert_yaxis()
```
7) Label axes:
```python
plt.xlabel('Magnitude')
plt.ylabel('Teperature')
```
8) Add text:
```python
plt.text(12500, 15, 'This are white dwarfs')
```

### RESULT:
![image](https://github.com/user-attachments/assets/718aa50e-db4d-4915-8ed0-6849abeecfc4)

9) Plot again using the scatter plot command and color code by the temperature of the star
```python
plt.scatter(temp, mag, c = temp)
```

### RESULT 2:
![image](https://github.com/user-attachments/assets/1bf66c83-2f30-4f25-b5c6-208be33541cc)

## Polar Plot:
### 1st plot
```python
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```

Result: 
![image](https://github.com/user-attachments/assets/e06745ad-4bbf-4afb-a94c-2e539f6f3435)

### 2nd plot showing sine and cosine of theta:
```python
theta = np.linspace(0,2*np.pi,200) #defining theta
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'},figsize=(6,6)) #creating figure

# plot sin(theta)
r = np.sin(theta)
ax.plot(theta, r)

# plot cos(theta)
t = np.cos(theta)
ax.plot(theta, t)

#adjust
ax.set_rticks([0.25, .5, .75,1])  # Less radial ticks
ax.grid(True)
```

Result 2:
![image](https://github.com/user-attachments/assets/a4ebb3f6-6d0e-475d-bb59-ab52d7f99558)


## Displaying an image:
1) Downloading an image from the web using the linux tool wget
```python
!wget http://www.envisionarchitects.com/files/9615/5017/1251/Siena_Obs_3.jpg
```
1.5) Or upload an image from your computer
```python
from google.colab import files
uploaded = files.upload()
```

2) Use the image reader from matplotlib
```python
myimage = image.imread("Siena_Obs_3.jpg")
plt.imshow(myimage)
```

## Fitting a Straight Line to Data:
1) Read in the datafile and name the columns as x and y using the method above
2) Find min/max value in x column 
```python
xmin = min(x)
```
3) Plot the best-fit line with the data
```python
xline = np.linspace(xmin,xmax,100)
yline = np.polyval(c,xline)
```
4) Plot the graph
```python
plt.plot(x,y, "ko")
plt.plot(xline, yline)
```

## Histograms of data:

### Tip:
Explore a function using help:
```python
help(np.random.normal)
```

1) Plot histogram
```python
plt.figure(figsize=(8,6))
gauss_values = np.random.normal(size=100)
plt.hist(gauss_values)
```
2) Print useful values
```python
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))
```
3) Calculate mean and std:
```python
mean = np.mean(gauss_values)
std = np.std(gauss_values)
```
4) Draw a vertical line on the histogram
```python
plt.axvline(mean, color='r', linestyle='--')
```

![image](https://github.com/user-attachments/assets/853974e3-4056-48c0-adf0-63a5a3ea45fd)


## Multipanel plot
```python
plt.figure()
plt.subplot(2,2,1) #1st subplot
plt.plot(tetha, np.sin(tetha),"bo", markersize= 4, alpha= .5)


plt.subplot(2,2,2) #2nd subpot
plt.plot(tetha, np.cos(tetha), "k*", markersize= 4, alpha= .5)


plt.subplot(2,2,3) #3rd subplot
plt.plot(tetha, np.tan(tetha),"r^", markersize= 4, alpha= .5)

plt.subplot(2,2,4) #4th sublpot with all the functions together
plt.plot(tetha, np.cos(tetha),"k*", markersize= 4, alpha= .5)
plt.plot(tetha, np.sin(tetha),"bo" , markersize= 4, alpha= .5)
plt.plot(tetha, np.tan(tetha),"r^", markersize= 4, alpha= .5)
```

## 3D graphs:

![image](https://github.com/user-attachments/assets/d3c2ed5d-03a3-4d5d-9109-aeb20c1eb091)
```python
#Create the figure:
fig = plt.figure()
ax = plt.axes(projection = '3d')

time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time) #plot it
```
### To draw points on the graph:

```python
ax.scatter(x, y, z, color='r', s=100, label="p1")
```

### To draw arrows:
```python
ax.quiver(0, 0, 0, 0.577, 0.577, 0.577, color='r', arrow_length_ratio=0.1)
```


## Horizontal bar chart:
```python
fig, ax = plt.subplots()

#create the data
people = ('Tom', 'Dick', 'Harry', 'Slim', 'Jim')
y_pos = np.arange(len(people))
performance = 3 + 10 * np.random.rand(len(people))
error = np.random.rand(len(people))

#create the plot
ax.barh(y_pos, performance, xerr=error, align='center')
ax.set_yticks(y_pos, labels=people)
ax.invert_yaxis()  # labels read top-to-bottom
ax.set_xlabel('Performance')
ax.set_title('How fast do you want to go today?')
```
![image](https://github.com/user-attachments/assets/b3f24ff5-6ab8-4960-99a2-3ec4c0d9a27f)
