In Lab5 we learned how to use both the Euler Method and the Euler-Cromer Method to model the simple harmonic motion.

To begin with, we started the general equation that we will use for the oscillation of a spring, x(t)=A*cos(ωt−ϕ).  Where x is the position, A is the oscillation amplitude, ω is the angular frequency, and ϕ is the phase shift.

Our next step was to import the data we would use, then we plot these data into a graph that is more easy for us to determine the amplitude and period of the oscillation.
```python
# save the time and position data
time = data["Time(s)"]
position = data["Position(m)"]
velocity = data["Velocity(m/s)"]
# subtract the mean of the position from the position
mean_pos = np.mean(position)
sub_pos = position - mean_pos
# code to plot your position vs time data here
plt.plot(time, sub_pos)
plt.plot(time, np.zeros_like(time))
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title("Position vs. Time")
plt.grid()
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/3354c427-a0c8-4be1-b69b-9ed1abf8f4c5)

From here, we get that the amplitude is about 0.044 and the period is 0.75.  We then calculate the omega with the equation, ω = 2*pi/T.

After knowing all the needed values, we will use the general position equation to form a new graph that overlaps with the previous graph.  We can see if we obtained the correct value or not from this.
```python
# write a function to calculate the position of the SHO
# input = A, omega, phi, t
# return = position
def calculate(A, omega, phi, t):
  position = A * np.cos(omega * t + phi)
  return position
# enter your code to plot your data and analytic solution
# be sure to use your function
plt.plot(time, sub_pos, label='data')
plt.plot(time, calculate(A, omega, 1.00, time), label='analytic')
plt.plot(time, np.zeros_like(time))
plt.legend()
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title("Position vs. Time")
plt.grid()
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/a97a5793-61b2-462f-8b39-a9afc56de28f)
The next step is to enter the initial values.
```python
x0 = A * np.cos(0)
v0 = -A * omega * np.sin(0)
k_div_m = omega**2
print(f"Initial Position: {x0:.2f} m")
print(f"Initial Velocity: {v0:.2f} m/s")
print(f"Angular Frequency (ω): {omega:.2f} rad/s")
print(f"Spring Constant per Unit Mass (k/m): {k_div_m:.2f} N/kg")
```
Then, we can start to solve the model motion with the Eular Method.
My code is:
```python
# acceleration function here
# write the multi-line comment at the beginning
def acceleration(k,m,x):
  """
  description: Calculate the acceleration of a mass oscillating on a spring using Hooke's Law.

  parameters:
  k (float): Spring constant (N/m)
  m (float): Mass of the object (kg)
  x (float): Displacement from equilibrium (m)
  return:
  float: Acceleration of the mass (m/s²), directed toward equilibrium.

  """
  # your code here
  a = - (k/m) * x
  return a
# write your initialize function
# be sure to include your multi-line comment string

def initialize(x0,v0,tmax,dt):
  """
  description: Initialize the simulation by setting up time, position, and velocity arrays.
  parameters:
  x0 (float): Initial position (m)
  v0 (float): Initial velocity (m/s)
  tmax (float): Total simulation time (s)
  dt (float): Time step (s)
  return:
  np.ndarray: Time array
  np.ndarray: Position array (initialized with x0 at index 0)
  np.ndarray: Velocity array (initialized with v0 at index 0)

  """
  nsteps = int(tmax / dt)
  time = np.zeros(nsteps)
  position = np.zeros(nsteps)
  velocity = np.zeros(nsteps)
  position[0] = x0
  velocity[0] = v0
  return time, position, velocity
# write your calculate function here
def calculate(time, position, velocity, k, m, dt):
  """
  description: Simulate the motion of a mass-spring system using the Euler method.

  parameters:
  time (np.ndarray): Time array
  position (np.ndarray): Position array
  velocity (np.ndarray): Velocity array
  k (float): Spring constant (N/m)
  m (float): Mass (kg)
  dt (float): Time step (s)
  return:
  np.ndarray: Time array
  np.ndarray: Position array
  np.ndarray: Velocity array
  """

  # your code here
  nsteps = len(time)
  for i in range(nsteps-1):
    acceleration = - (k_div_m) * position[i]
    velocity[i + 1] = velocity[i] + acceleration * dt
    position[i + 1] = position[i] + velocity[i] * dt
    time[i + 1] = time[i] + dt
  return time, position, velocity
# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = A * np.cos(0)
v0 = -A * omega * np.sin(0)

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.044135
m = 0.15
k = omega**2*m

# Enter the period you determined from Part 1
T = 0.75
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T


# call initialize
time, position, velocity = initialize(x0, v0, tmax, dt)


# call calculate
time, position, velocity = calculate(time, position, velocity, k, m, dt)

# plot position versus time
# set the figure size to (8,6)
plt.figure(figsize=(8, 6))
plt.plot(time, position, label="Numerical Solution", linestyle='-', color='b')



# overplot your analytic solution from Part 1
analytic_position = A * np.cos(omega * time)
plt.plot(time, analytic_position, label="Analytic Solution", linestyle='--', color='r')

plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title("Position vs. Time")
plt.legend()
plt.grid()
plt.show()
```
We now plot the graph that shows the relation between position with time,
![Untitled](https://github.com/user-attachments/assets/1d3419bb-df6c-4cee-981d-731bb8c72e8f)
The red dashed line is the analytic line and the blue solid line is the Euler solution.  The numerical solution presents a function with increasing amplitude.
Then we can plot a graph showing the relation of total energy and time.
```python
# Your plot of energy vs time here
plt.figure(figsize=(8, 6))
plt.plot(time, 0.5 * k * position**2 + 0.5 * m * velocity**2, label="Total Energy")
plt.xlabel("Time (s)")
plt.ylabel("Energy")
plt.title("Total Energy vs. Time")
plt.legend()
plt.grid()
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/16694ad7-d8e1-4612-ac06-a99908458f57)
The total energy increases as time increases, instead of a constant value.

Now, we will state the model solution with the Euler-Cromer Method.
The Code is:
```python
# your euler_cromer_calculate

def euler_cromer_calculate(time, position, velocity, m, k, dt):
  """
  description: Simulate the motion of a mass-spring system using the Euler-Cromer method.

  parameters:
  time (np.ndarray): Time array
  position (np.ndarray): Position array
  velocity (np.ndarray): Velocity array
  k (float): Spring constant (N/m)
  m (float): Mass (kg)
  dt (float): Time step (s)
  return:
  np.ndarray: Time array
  np.ndarray: Position array
  np.ndarray: Velocity array
  """
  nsteps = len(time)
  for i in range(1, nsteps):
    acceleration = - (k / m) * position[i-1]
    velocity[i] = velocity[i-1] + acceleration * dt
    position[i] = position[i-1] + velocity[i] * dt
    time[i] = time[i-1] + dt
  return time, position, velocity
# copy your main function cell from above
# call euler_cromer_calculate instead of calculate
x0 = A * np.cos(0)
v0 = -A * omega * np.sin(0)

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.044135
m = 0.15
k = omega**2*m

# Enter the period you determined from Part 1
T = 0.75
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T


# call initialize
time, position, velocity = initialize(x0, v0, tmax, dt)


# call calculate
time, position, velocity = euler_cromer_calculate(time, position, velocity, m, k, dt)

# plot position versus time
# set the figure size to (8,6)
plt.figure(figsize=(8, 6))
plt.plot(time, position, label="Numerical Solution", linestyle='-', color='b')
analytic_position = A * np.cos(omega * time)
plt.plot(time, analytic_position, label="Analytic Solution", linestyle='--', color='r')
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title("Position vs. Time")
plt.legend()
plt.grid()
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/4304ca63-8b43-423e-ac6d-2c34c16cc61d)
We can see the numerical solution and the analytic solution are the same, so the Euler-Cromer method is closer to the real case.
Then is the energy,
```python
# copy your total energy vs time plot from above
# but plot the output from the Euler-Cromer solution here
plt.figure(figsize=(8, 6))
plt.plot(time, 0.5 * k * position**2 + 0.5 * m * velocity**2, label="Total Energy")
plt.xlabel("Time (s)")
plt.ylabel("Energy")
plt.title("Total Energy vs. Time")
plt.legend()
plt.grid()
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/4c3b02bf-6c31-4e3d-840c-2dad4113bb23)
So the energy changing is small, around 0.01025.

The last thing is that the plot is a graph that shows the relation between velocity and Position.
```python
plt.scatter(position, velocity, c=time)
plt.xlabel("Position (m)")
plt.ylabel("Velocity (m/s)")
plt.title("Velocity vs. Position")
plt.colorbar(label="Time (s)")
plt.grid()
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/e0b60cf7-4638-478e-bbd1-6d79f416a303)
From this graph, we can see that when the mass reaches the maximum position, the velocity is zero.  And the speed reaches the maximum value, when the potion of the mass is zero.
