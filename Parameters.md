## Control parameters
### MPC tuning parameters
```math
Q = \begin{pmatrix} 0.5 & 0 & 0 & 0 \\ 0 & 100 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 10 \end{pmatrix}
```
```math
Q_u = \begin{pmatrix} 150 & 0 \\ 0 & 150 \end{pmatrix}
```
```math
R = \begin{pmatrix} 50 & 0 \\ 0 & 50 \end{pmatrix}
```
Prediction horizon of the MPC is $N = 10$.

### Stanley Control Law
| Parameter | Value |
| ---- | ---- |
| $k_1$ | 1 |
| $k_2$ | 0.5 |
| $k_{soft}$ | 1 |


## Vehicle model parameters
| Parameter | Value | Unit |
| ---- | ---- | ---- |
| $l_F$ | 0.3 | m |
| $l_R$ | 0.3 | m |
| $C_F$ | 53.3964 | N/deg |
| $C_R$ | 68.8640 | N/deg |
| $m$ | 21 | kg |
| $I_z$ | 1.2562 | kg $\cdot$ m $^\textnormal{2}$ |
| $\tau_F$ | 0.5 | s $^{-1}$ |
| $\tau_R$ | 0.5 | s $^{-1}$ |
