# Chaos in a Driven Damped Pendulum

This project simulates a driven, damped pendulum using Newton's second law for the pendulum and an adaptive Runge-Kutta method(SciPy's 'solve_ivp'). It begins with a simple simulation without the driving force and checks the model's accuracy using energy dissipation before introducing the driving force. It then shows periodic vs. chaotic behavior and uses Poincaré sections and a Bifurcation diagram to illustrate the period-doubling patterns in the pendulum's behavior. 

## Key results
With no damping, the total energy is conserved to within ~10⁻⁷ (relative error),
which confirms the solver's accuracy.

At a drive strength of A/ω₀² = 0.9, the motion settles into a periodic
orbit, while at A/ω₀² = 1.15 it becomes chaotic. Its Poincaré section
traces out a strange attractor.

The bifurcation diagram shows period doubling followed by chaos, with
periodic windows inside the chaotic region.

## Figures:

<img width="2400" height="1000" alt="image" src="https://github.com/user-attachments/assets/462d3d0a-3446-4730-bb76-92c540f47e00" />
<img width="2000" height="1200" alt="image" src="https://github.com/user-attachments/assets/dc6a1bc1-2df3-4521-b331-6fe92ccf6993" />

## Running the notebook
pip install -r requirements.txt       
jupyter notebook driven_damped_pendulum.ipynb

The bifurcation diagram takes a few minutes to compute.

## References
Most parameter values follow G. L. Baker and J. P. Gollub,
*Chaotic Dynamics: An Introduction* (Cambridge University Press).

