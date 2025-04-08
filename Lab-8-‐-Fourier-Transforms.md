# Overview and Goal:
In this lab we learned about Fourier Transforms. Fourier Transforms use the fact that almost every function can be written as the sum of a sine and cosine function.
- We will start by summing 3 cosine wave functions into a single wave, then take the Fourier transform. 
- We will use a Fourier transform to analyze the number of sunspots vs time.
- We will determine the frequencies and harmonics that different instruments give.

# Procedure:
## Part 1: Summing cosine functions
Starting from the general formula of the cosine function: 𝑓(𝑡)=𝐴𝑐𝑜𝑠(𝜔𝑡+𝜙), we plotted 3 cosine graphs made by 3 different angular frequencies, amplitudes, and phase shifts. In another plot, we plotted the sum of these functions.

## Part 2: Compute the Fourier Transform of Your Summed Wave
We used the numpy function to compute the Fourier transform of the sum wave.

Function | What it does
-- | --
np.fft.rfft | returns the amplitudes of the fourier transform components of the input data, giving component frequencies that make up the input function
np.fft.rfftfreq | calculates frequency array that corresponds to the fourier transform amplitudes
np.fft.irfft | returns the inverse Fourier transform, converting frequency data back to time data

Below the code:
```python
# take the FFT of the summed wave by passing sumwave into np.fft.rfft
# save the output into the variable Y

Y = np.fft.rfft(f4)

# set power equal to the absolute value of Y
power = abs(Y)# the power

# set n equal to the length of the time array
n = len(t)

# calculate the time step between data points
dt = t[1]-t[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = dt)

```

Result:
![image](https://github.com/user-attachments/assets/73efc644-676b-45a9-8d35-ca5e2313b11a)

Then we used the inverse Fourier transform that returns the original wave and compare it to the sum wave. 

```python
# feed Y into irfft and set the result equal to Yinv
Yinv = np.fft.irfft(Y)

# create a plot that shows Yinv vs t
plt.plot(t, Yinv)
plt.xlabel('time')
plt.ylabel('Yinv')
plt.title('Inverse Fourier Transform')
# overplot sumwave vs t using a dashed line
plt.plot(t, f4, 'r--')
```
![image](https://github.com/user-attachments/assets/2c1b341f-784b-40e3-8aac-ee0afb10b4a5)


Through this graph, we notice that the frequencies that have a significant amplitude (coefficient>10) are the ones with 1 Hz, 0.25 Hz, and 2 Hz frequencies. To notice a correlation between these frequencies and the frequencies of the waves used to calculate the sum wave, we use the formula $f = w/2*pi$ and find out that the frequencies match.
Same for the amplitudes.

## Part 3: Analyzing the Periodicity in Sunspots
We uploaded a data file that has the observed number of sunspots for each month since January 1749.
Then we used the Fourier Transform function to analyze the periodicity of the number of sunspots.

```python
# run np.fft.rfft on nspots
Y = np.fft.rfft(nspots)

n = len(month)

dt = month[1]-month[0]

power = abs(Y)# the power

# calculate the corresponding frequencies using np.fft.rfftfreq
freq = np.fft.rfftfreq(n, d = dt)

# calculate the period corresponding to each frequency
T = 1/freq
print(max(power))
# plot the power versus period, rather than versus frequency
plt.plot(T, power)
plt.xlabel('Period')
plt.ylabel('Power')
plt.title('Fourier Transform')
```
Result:

![image](https://github.com/user-attachments/assets/5af3b6d2-5911-46d4-b019-21f574b38f7b)

## Part 4: Build a square wave from cosine functions
In this part of the lab, we summed sine waves with different frequencies and amplitudes to create a square wave. To do this, I used a for loop:

```python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

# try adding 50 sine functions together
# let the frequency increase each time, and
# let the amplitude decrease as the frequency increases
sum = np.zeros_like(t)
for i in range(1,100,2):
  # compute a new sine function
  f5 = 1/i*sin(w0*t*i)
  # plot the sine versus time
  plt.plot(t, f5)
  # add the new function to the sum
  sum+=  f5
  #plot the sumwave vs time

plt.plot(t, sum, 'k')
plt.title('sum of sine functions')
plt.xlabel('time')
plt.ylabel('sum')
```
![image](https://github.com/user-attachments/assets/b05fdcc8-f089-4a28-9b8f-ac3043702be0)

## Part 5: Analyzing the Sound of Musical Instruments
We uploaded two sound files that recorded the same note played by a piano and a trumpet.
Once again, we used the rfft function to analyze the frequency spectrum and calculate the absolute value of both the notes played by the piano and trumpet.

```python
# compute the Fourier transform of the piano data using rfft
# save the results as Ypiano
Ypiano = np.fft.rfft(piano_intensity)

# set Ppiano to the absolute value of Ypiano
Ppiano = abs(Ypiano)

# compute the Fourier transform of the trumpet data using rfft
# save the results as Ytrumpet
Ytrumpet = np.fft.rfft(trumpet_intensity)

# set Ptrumpet to the absolute value of Ytrumpet
Ptrumpet = abs(Ytrumpet)

# calculate the time array
timearr = np.arange(len(piano_intensity))/44100
# calculate dt
dt = timearr[1] - timearr[0]

# convert the output from rfft to a frequency spectrum
piano_freq = np.fft.rfftfreq(len(piano_intensity), d = dt)
trumpet_freq = np.fft.rfftfreq(len(trumpet_intensity), d = dt)
```

![image](https://github.com/user-attachments/assets/882cfe0d-6d85-408f-8a60-c326864061c2)

From this graph, we can conclude that both instruments have a similar fundamental frequency, which is why they are playing the same note: a C.
The note is in the audible range as it is between 20 Hz and 20.000 Hz. 

## Part 6: 
For this part of the lab I created a function called dft which calculates the Discrete Fourier Transform of a given input signal. The DFT is a mathematical operation that decomposes a signal into its constituent frequencies.

```python
def dft(y):
  """
  PARAMETERS
  y: array giving amplitude at evenly spaced time intervals

  RETURN
  c: fourier coefficients

  """
  # you can copy code from the slides
  N = len(y)
  c = zeros(N//2+1,complex)

  for n in range(N//2+1):
    for m in range(N):
      c[n] += y[m]*exp(-2j*pi*m*n/N)
  return c
```

Using the summed wave from part 1, I compared the result of my function with the numpy.fft.fft function. Below is a graph that shows the result

![image](https://github.com/user-attachments/assets/b01f58a1-9871-4e69-a514-3213fa99be75)

## Part 7: The inverse Fourier Transform.
In this part we took the inverse Fourier transform of the function generated with np.fft.rfft and compared it with the original sum wave. A graph showed a perfect match. 

## Part 8: Filter out noise from an audio signal
In this part of the lab I generated some code that filter out the noise from an audio signal. We started by creating a sine function with a frequency of 1Hz. Then we add a cosine function with a frequency 10 and 15 time higher and an amplitude 10 and 15 times lower. Choosing the highest frequencies from the sum waves to be nice I wrote the following function:

```python
def filter_noise(t, y,fmax=10):
  # take the fft
  Y = np.fft.rfft(y)
  # filter noise - any frequencies above fmax
  n = len(t)
  dt = (t[1]-t[0])
  frequency = np.fft.rfftfreq(n, d = dt)

  Yfiltered = Y.copy()
  Yfiltered[frequency>fmax] = 0

  plt.figure()
  plt.plot(frequency, Y,'bo')
  plt.plot(frequency, Yfiltered, 'cs', mfc='None',markersize=10)
  plt.xlabel('frequency')
  plt.ylabel('Fourier Coefficient')
  plt.title('absolute value of the frequency spectrum')

  yfiltered = np.fft.irfft(Yfiltered)
  # return results
  return filtered

```

This is the result:

![image](https://github.com/user-attachments/assets/da1a6bab-b52c-48ad-a6a0-9203670a172b)

## Part 9: Read in wav file and analyze it
In this part the goal is to analyze how different combination of waves produces different timbres for different instruments.
We downloaded different instruments (trumpet, violin, flute, piano) playing the same note C4, which is the same as 262 Hz for the dominant wave.
We then take the FFT (power vs frequency) and plot the results for all the instruments. 

![image](https://github.com/user-attachments/assets/1c2a23ad-05ad-41aa-be29-ac79272fe928)

As the final part of the lab, we added some noise to our previously downloaded file. We did this by first taking the rfft of the original sound and then setting one of the fourier coefficients to a non zero value. To generate a new file we had to take the irfft of that new signal.
