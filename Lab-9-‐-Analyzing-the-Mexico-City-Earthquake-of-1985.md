# Goal:
This lab will analyze the earthquake that happened in 1985 in Mexico City. The earthquake was devastating; it mostly destroyed buildings with a height between 6 to 15 stories, while shorter buildings were damaged but didn't collapse. The goal of this lab is to take the seismic data taken during the earthquake and compute the Fourier transform to determine the dominant frequencies in the surface waves. By comparing these frequencies to the natural frequencies of the buildings, we can understand why buildings with 6 to 15 stories collapsed and make recommendations to improve the building of future structures in Mexico City.

# Overview:
Firstly, I downloaded with wget and read in with stropy.table a data file with wget containing information on earthquakes that occurred between 1984 and 1986 in the world. Below is a graph of the longitude vs the latitude of the earthquakes. 

![image](https://github.com/user-attachments/assets/4d1f4a21-adf7-4486-9924-2587eb67817a)

By the positions of the earthquakes, we can conclude that the earthquakes are not evenly distributed across the Earth's surface; they are, in fact, distributed along the meeting points of two tectonic plates, the movement of which creates earthquakes.

To better represent the data that I will study, I plotted the magnitudes of the earthquakes with a histogram.

![image](https://github.com/user-attachments/assets/14f5f868-2a39-490f-a28b-f4f914b25fbe)

This graph shows that earthquakes above 8 magnitude are really uncommon. 0.0001016 is, in fact, the fraction of all the earthquakes with 𝑚𝑎𝑔>2.5 that have a magnitude equal to 8.


I then uploaded another data file from a seismograph located in Mexico City, containing the time of measurements, acceleration, velocity, and displacement.

Plotting the Acceleration, Velocity, and Displacement vs time this is the result graph:

![image](https://github.com/user-attachments/assets/cc42b09e-2ee1-4b69-b39a-c7ca0232e5b9)

I then plotted the Fourier spectrum of the acceleration, velocity, and displacement data. Firstly, I got the frequency using the fft.rfftfreq module, and then I calculated the amplitude using the np.abs module.

 
![image](https://github.com/user-attachments/assets/fb5010b6-d70a-427a-aa85-26210b881940)


At 0.5 Hz frequency, the amplitude is maximum. Between 0 Hz and 2 Hz, the Fourier spectrum shows large amplitudes. The frequencies between the three graphs are slightly different, but the peak values remain the same.

Now, knowing that the scaling relation between resonant frequency/period and the number of stories in a building is:

$$ f_0 = \frac{10}{N_{stories}} $$

or

$$ T_0 = 0.1 N_{stories} $$

Knowing this, I calculated what size the buildings would resonate if another similar earthquake hit Mexico City: 

0.5 Hz = 10/Nstories
Nstories = 10/0.5 = 20 stories

After this analysis, I would suggest avoiding building structures with less than 20 stories, as those types of buildings have the same natural frequency of the 8 magnitude earthquake that happened in Mexico City; so those buildings are likely to fall when subjected to this type of earthquake.
