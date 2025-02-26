# Goal:
### Part 1: Visualize Data and Determine Analytic Solution
* Plot data of mass oscillating on a spring (as a function of time)
* Determine the analytic solution

### Part 2: Model Motion with the Euler Method
* Implement the Euler method
* Compare Euler solution with your analytic solution
* Plot the energy of the Euler solution vs time.

### Part 3: Model Motion with the Euler-Cromer Method
* Implement the Euler-Cromer method
* Compare the Euler-Cromer solution with your analytic solution
* Plot the energy of the Euler solution vs time.

# Main:
## Part 1:
We installed wget using pip to transfer data from GitHub and used astropy to read the data file.

```python
!pip install wget
import wget
!wget https://raw.githubusercontent.com/rfinn/computational_physics/refs/heads/main/data/shm_mass_spring_good.csv
from astropy.io import ascii
data = ascii.read("shm_mass_spring_good.csv",delimiter=',')
```