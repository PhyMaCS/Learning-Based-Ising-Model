# Learning-Based Ising Model

First-year exploration of the Ising model, entanglement gates, and basic parameter fitting in `Ising_Model.ipynb`.

## What This Is
- A beginner notebook where I learned the basics of the Ising model, expected shifts, qubits, and entanglement gates (`H`, `CRX`, `RY`) using Qiskit
- The ML/training part in the notebook was written with AI because I didn't know that side yet
- Not a real physics study or benchmark—just a learning log

## Limitations and Caveats:-
-Treat the fitted numbers and results as rough prototypes, not verified physics

-Because the ML syntax came from AI, the training setup still needs to be checked by hand

## Future Work
-Add noise to generate more realistic training data (for example, using qiskit_aer noise models like phase damping and shot-count variations)

-Actually learn and audit the ML/fitting code instead of relying on AI-generated scaffolding
![Ising model energy fit](b.png)
*Ground-state energy sweep and fit from `Ising_Model.ipynb` (
