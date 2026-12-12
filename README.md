Trebuchet Dynamics Simulation

Overview

This project is a Stella Architect simulation of a trebuchet I made in my Foundations of Computer Science class. It focuses on how the motion of its arm affects the projectile's position and velocity. The model uses physics concepts I learned in my physics class such as torque, rotational motion, and moment of inertia to simulate the movement of the trebuchet.

How It Works

The simulation models the rotational motion of the trebuchet arm using two main variables: angular position and angular velocity. The net torque acting on the arm is calculated using the gravitational forces of the counterweight, projectile, and arm itself. The resulting angular acceleration is determined using the net torque and moment of inertia. As the arm rotates, the model calculates the projectile's horizontal and vertical positions, as well as its velocity components.

Numerical Methods

The simulation uses Stella Architect's built-in fourth-order Runge-Kutta (RK4) integration method to calculate how the system changes over time. The simulation runs from 0 to 2 seconds with a time step of 0.05 seconds.

Model Parameters

Some of the parameters used in the simulation include:

Counterweight mass: 2 kg

Projectile mass: 0.3 kg

Arm mass: 2 kg

Arm length: 1.5 m

Distance from fulcrum to counterweight: 0.6 m

Gravitational acceleration: 9.81 m/s²

Results and Visualization

The model includes graphs showing the angular velocity of the arm, the projectile's horizontal and vertical positions, and its velocity components. These visualizations help illustrate how the trebuchet's rotational motion affects the projectile's movement.

Files

trebuchetfinal.stmx – Stella Architect model file.

Running the Simulation

Open trebuchetfinal.stmx in Stella Architect and run the simulation to view the model's behavior and graphs.
