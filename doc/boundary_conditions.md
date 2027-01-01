# Thermal Boundary Conditions

## 1. Introduction

This project investigates the influence of three different thermal boundary conditions on the temperature and velocity distributions of reactive Couette–Poiseuille flow between two parallel plates.

The three thermal boundary conditions considered are:

1. Conductive boundary condition.
2. Convective boundary condition.
3. Radiative boundary condition.

In all three cases, the lower plate is located at the dimensionless position \(r=-1\), while the upper plate is located at \(r=1\).

The velocity boundary conditions remain unchanged for all three cases. Only the thermal boundary condition at the lower plate is varied.

## 2. Common Velocity and Temperature Conditions

At the upper plate, the fluid velocity is equal to the velocity of the moving plate, while the temperature is maintained at the reference temperature.

The dimensionless conditions are

\[
u(1)=1,\qquad \theta(1)=0.
\]

At the lower stationary plate, the no-slip condition gives

\[
u(-1)=0.
\]

Therefore, the velocity boundary conditions are identical for the conductive, convective, and radiative cases.

## 3. Conductive Boundary Condition

The conductive case considers a prescribed heat flux at the lower plate.

In dimensional form, the heat-flux condition is

\[
-k\frac{dT}{dy}=q_w,
\]

where \(k\) is the thermal conductivity and \(q_w\) is the prescribed wall heat flux.

The corresponding dimensionless thermal boundary condition is

\[
\left.\frac{d\theta}{dr}\right|_{r=-1}=-Q,
\]

where \(Q\) is the dimensionless heat-flux parameter.

The complete dimensionless boundary conditions are

\[
u(-1)=0,\qquad \theta'(-1)=-Q,
\]

\[
u(1)=1,\qquad \theta(1)=0.
\]

This condition represents a situation in which the heat supplied at the lower wall is prescribed.

## 4. Convective Boundary Condition

The convective case describes heat transfer between the lower plate and an external surrounding medium.

In dimensional form, the convective heat-transfer condition is

\[
-k\frac{dT}{dy}=h_c(T-T_0),
\]

where \(h_c\) is the convective heat-transfer coefficient and \(T_0\) is the reference temperature.

The dimensionless thermal boundary condition becomes

\[
\left.\frac{d\theta}{dr}\right|_{r=-1}
=-Bi\,\theta(-1),
\]

where \(Bi\) is the Biot number.

The complete dimensionless boundary conditions are

\[
u(-1)=0,\qquad
\theta'(-1)=-Bi\,\theta(-1),
\]

\[
u(1)=1,\qquad \theta(1)=0.
\]

The Biot number characterises the relative importance of convective heat transfer at the wall compared with heat conduction within the fluid.

## 5. Radiative Boundary Condition

The radiative case accounts for thermal radiation between the lower plate and its surroundings.

The dimensional radiative heat-transfer condition is

\[
-k\frac{dT}{dy}
=\varepsilon_s\sigma(T^4-T_0^4),
\]

where:

- \(\varepsilon_s\) is the surface emissivity.
- \(\sigma\) is the Stefan–Boltzmann constant.
- \(T\) is the wall temperature.
- \(T_0\) is the surrounding reference temperature.

The corresponding dimensionless thermal boundary condition is

\[
\left.\frac{d\theta}{dr}\right|_{r=-1}
=-Rd\left[(1+\epsilon\theta(-1))^4-1\right],
\]

where \(Rd\) is the thermal radiation parameter and \(\epsilon\) is the dimensionless activation-temperature parameter used in the governing equations.

The complete dimensionless boundary conditions are

\[
u(-1)=0,
\]

\[
\theta'(-1)
=-Rd\left[(1+\epsilon\theta(-1))^4-1\right],
\]

\[
u(1)=1,\qquad \theta(1)=0.
\]

The radiative condition accounts for the nonlinear dependence of thermal radiation on the absolute temperature.

## 6. Comparison of the Three Boundary Conditions

The three cases differ only in the thermal condition imposed at the lower plate.

| Boundary condition | Dimensionless thermal condition |
|---|---|
| Conductive | \(\theta'(-1)=-Q\) |
| Convective | \(\theta'(-1)=-Bi\theta(-1)\) |
| Radiative | \(\theta'(-1)=-Rd[(1+\epsilon\theta(-1))^4-1]\) |

The conductive case specifies a constant dimensionless heat flux. The convective case relates the wall heat flux to the temperature difference between the fluid and its surroundings. The radiative case describes heat transfer through thermal radiation and introduces a nonlinear temperature-dependent boundary condition.

## 7. Purpose of the Comparison

Applying the same governing equations and velocity boundary conditions to all three thermal cases makes it possible to investigate how the choice of thermal boundary condition affects the flow.

The comparison focuses on:

- The temperature distribution across the channel.
- The velocity distribution under each thermal condition.
- The influence of the heat-transfer parameters.
- The differences between conductive, convective, and radiative thermal behaviour.

The resulting solutions are compared to identify the extent to which the thermal boundary condition influences the overall flow characteristics.
