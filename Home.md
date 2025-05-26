# IEKF for 3D Target Tracking Using the Frenet-Serret Frame

This project implements an **Invariant Extended Kalman Filter (IEKF)** for tracking a highly maneuvering target in 3D space using the **Frenet-Serret frame**. The filter estimates **position**, **orientation**, **curvature**, **torsion**, and **speed** based solely on noisy position measurements.

---

## 📄 Reference

Based on the paper:

> **Tracking the Frenet-Serret frame associated to a highly maneuvering target in 3D**  
> H. Pilte, E. Fridman, I. Y. Bar-Itzhack, Signal Processing, Volume 147, 2018, Pages 209–220.  
> [DOI: 10.1016/j.sigpro.2018.01.013](https://doi.org/10.1016/j.sigpro.2018.01.013)

---

## 📦 Project Structure

- `main.m` – runs the full simulation and IEKF
- `frenet_model.m` – implements the Frenet-Serret dynamics
- `linearize_model.m` – provides the linearized model for the Riccati equation
- `IEKF_update.m` – performs the correction step of the IEKF
- `B_matrix.m`, `skew.m` – auxiliary math functions
- `README.md` – project documentation
- `report.tex` – LaTeX technical documentation (see PDF version)

---

## ⚙️ System Overview

- **State**: SE(3) matrix + scalar parameters: \( \gamma \) (curvature), \( \tau \) (torsion), \( u \) (speed)
- **Measurements**: Noisy position vectors only
- **Trajectory**: Composed of straight, planar, and helicoidal segments

---

## 📈 Output and Results

The simulation generates:
- 3D plots comparing true trajectory, measurements, and IEKF estimate
- Position error over time and RMS
- Estimated vs. true curvature and torsion
- Velocity estimation comparison
- Frenet-Serret frame visualization along the path

---

## 🛠️ Requirements

- MATLAB (R2018a or newer recommended)
- No external toolboxes required

---

## 📘 License

This project is intended for academic and research purposes only. Attribution to the original paper is required if reused or extended.

---

## 📬 Contact

Feel free to open an issue or fork the project if you'd like to contribute or ask questions!
