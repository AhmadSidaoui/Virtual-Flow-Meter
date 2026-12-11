# Virtual Flow Meter & Pump Frequency Optimization

A physics-based **virtual flow meter** for wells lifted by an electric submersible pump (ESP). It estimates flow rate from pressure and motor signals instead of a physical meter, then uses **reinforcement learning** to recommend the pump frequency that balances production against operating cost.

The project combines three techniques:

1. **Dynamic simulation**: a set of differential equations for pressure and flow, solved with GEKKO
2. **Moving-horizon estimation (MHE)**: calibrates the model's unknown parameters so it matches measured data
3. **Reinforcement learning (PPO)**: an agent learns which pump frequency to run, using the calibrated model as its environment

---

## Results

### 1. Dynamic simulation

The model starts from an initial state and settles to steady state within about 3 seconds of simulated time. At a pump frequency of 61 Hz, flow settles at **52.9 m³/h**. The pump adds about **78 bar** of pressure, and the motor draws **61.4 A**.

![Simulated pressures](images/simulation_pressures.png)

![Pump pressure boost and motor current](images/simulation_pump.png)

### 2. Parameter estimation with MHE

The fluid inertia `M` and the bulk moduli `β₁` and `β₂` are hard to measure directly. Moving-horizon estimation adjusts them so the model's flow rate matches a reference series. Here the reference series is the simulation's own output, used to validate the method. The estimate converges to the reference and stays within **0.20 m³/h RMSE after the first 2 seconds**, which is under 0.4% of the steady-state flow.

![MHE flow rate fit](images/mhe_flow_rate_fit.png)

A second notebook repeats the estimation using **wellhead pressure** as the fitted signal instead of flow rate.

---

## How it works

### Physics model

The well is split into two volumes, below and above the pump. Their pressures and the flow between them follow three ordinary differential equations:

$$
\frac{dp_{bh}}{dt} = \frac{\beta_1}{V_1}\big(PI\,(p_r - p_{bh}) - q\big)
\qquad
\frac{dp_{wh}}{dt} = \frac{\beta_2}{V_2}\big(q - C_c\, z\sqrt{p_{wh} - p_0}\big)
$$

$$
\frac{dq}{dt} = \frac{1}{M}\big(p_{bh} - p_{wh} - \rho g h_w - \Delta p_f + \Delta p_p\big)
$$

- **Inflow:** from the reservoir, set by the productivity index `PI`.
- **Outflow:** through the choke valve (constant `C_c`, opening `z`).
- **Friction loss** `Δp_f`: computed for the pipe below and above the pump.
- **Pump pressure boost** `Δp_p`: comes from the pump's head curve, scaled with the affinity laws (head ∝ f², power ∝ f³).
- **Motor current:** derived from pump power and the motor's nameplate rating.

### Calibration on field data

`ESP_Optimization_Calibration.ipynb` runs per well. It loads static data (well depths, pump setting depth, pipe diameters, reservoir pressure) and time-series data (flow rate, pump intake pressure, motor current, wellhead pressure). It then fits four unknown parameters with **L-BFGS-B**, minimizing the mean squared error between the model and the measurements:

- fluid inertia `M`
- `β₁` and `β₂`
- the productivity index `PI`

The calibrated values are written back to the data platform.

### Reinforcement learning for pump frequency

`ESP_Optimization_Training.ipynb` wraps the calibrated model in an **OpenAI Gym environment**:

- **Observation:** motor current, flow rate, pump intake pressure and wellhead pressure
- **Action:** pump frequency, a continuous value from 35 to 65 Hz
- **Reward:** the value of the produced volume minus a penalty on bottomhole pressure. Frequencies outside the allowed range are penalized.

A **PPO actor-critic** agent (PyTorch, two hidden layers of 64 units, Adam optimizer, γ = 0.99, clipping ε = 0.2) is trained for each well. The best-performing model is saved.

`ESP_Optimization_Prediction.ipynb` loads each well's trained model, feeds it the latest measurements and writes a **recommended frequency** for every time step.

---

## Repository contents

| File | Purpose |
|---|---|
| `Simulation V0 copy.ipynb` | Dynamic simulation of the well and pump; exports results to `simulation_values.xlsx` |
| `MHE (obj flow rate).ipynb` | Moving-horizon estimation of `M`, `β₁` and `β₂`, fitted to flow rate |
| `MHE (obj well head pressure).ipynb` | Moving-horizon estimation of `M`, fitted to wellhead pressure |
| `ESP_Optimization_Calibration.ipynb` | Per-well parameter calibration on field data (L-BFGS-B) |
| `ESP_Optimization_Training.ipynb` | Gym environment and PPO agent training |
| `ESP_Optimization_Prediction.ipynb` | Recommends a pump frequency with the trained agent |
| `MachineLearningModel.ipynb` | Exploration of field signals loaded from the data platform |
| `simulation_values.xlsx` | Simulation output: pressures, flow rate, pump boost and current over time |
| `images/` | Result charts used in this README |

## Tech stack

Python · GEKKO (dynamic optimization and MHE) · NumPy · pandas · SciPy · PyTorch · OpenAI Gym · Matplotlib · PetroVisor (data platform)

## Getting started

```bash
pip install gekko numpy pandas scipy matplotlib torch gym openpyxl
```

The simulation and both MHE notebooks run on their own with no data or account needed.

The calibration, training, prediction and data-exploration notebooks read field data through the PetroVisor platform. They need an account there.

> **Add your own credentials:** in `MachineLearningModel.ipynb`, replace the placeholders `your-username` and `your-password` with your own PetroVisor login. No real credentials are included in this repository.
