# Mathematical Model

## 1. Physical Description

This study investigates steady, incompressible Couette–Poiseuille flow of a reactive Newtonian fluid between two parallel plates. The lower plate is stationary, while the upper plate moves with a constant velocity. A pressure gradient is also applied along the channel, producing a combination of shear-driven and pressure-driven fluid motion.

The fluid viscosity and thermal conductivity are assumed to depend on temperature. Heat is generated within the fluid through viscous dissipation and an exothermic chemical reaction. Three thermal boundary conditions are considered independently:

1. Conductive boundary condition.
2. Convective boundary condition.
3. Radiative boundary condition.

The Homotopy Analysis Method (HAM) is employed to obtain approximate analytical solutions for the velocity and temperature distributions.

## 2. Model Assumptions

The mathematical formulation is based on the following assumptions:

- The fluid is Newtonian.
- The flow is steady and laminar.
- The fluid is incompressible.
- The flow occurs between two parallel plates.
- The upper plate moves with a constant velocity, while the lower plate remains stationary.
- A constant pressure gradient drives the flow.
- Fluid viscosity varies with temperature.
- Thermal conductivity varies with temperature.
- Viscous dissipation contributes to heat generation.
- An exothermic Arrhenius reaction is present.
- Body forces are negligible.

## 3. Dimensional Governing Equations

The dimensional momentum equation is

\[
\frac{d}{dy}\left(\mu(T)\frac{d\bar{u}}{dy}\right)
-\frac{d\bar{p}}{d\bar{x}}=0.
\]

The dimensional energy equation is

\[
\frac{d}{dy}\left(k(T)\frac{dT}{dy}\right)
+\mu(T)\left(\frac{d\bar{u}}{dy}\right)^2
+QC_0A(T)e^{-E/(RT)}=0.
\]

Here, \(\bar{u}\) denotes the dimensional velocity, \(T\) is the temperature, \(\bar{p}\) is the pressure, \(\mu(T)\) is the dynamic viscosity, and \(k(T)\) is the thermal conductivity.

## 4. Temperature-Dependent Fluid Properties

Following the formulation adopted in the project, viscosity and thermal conductivity are expressed as

\[
\mu(T)=\mu_0e^{-a(T-T_0)}
\approx \mu_0[1-a(T-T_0)],
\]

and

\[
k(T)=k_0e^{b(T-T_0)}
\approx k_0[1+b(T-T_0)].
\]

The temperature-dependent pre-exponential factor is

\[
A(T)=A_0\left(\frac{T}{T_0}\right)^n.
\]

The symbols \(\mu_0\), \(k_0\), and \(A_0\) represent reference values, while \(a\), \(b\), and \(n\) are model parameters.

## 5. Dimensionless Variables

The following dimensionless variables are introduced:

\[
x=\frac{\bar{x}}{h},\qquad
r=\frac{y}{h},\qquad
u=\frac{\bar{u}}{U_0},
\]

\[
\theta=\frac{T-T_0}{\epsilon T_0},
\qquad
p=\frac{\bar{p}h}{\mu_0U_0}.
\]

Consequently,

\[
T=T_0(1+\epsilon\theta).
\]

The dimensionless transverse coordinate satisfies

\[
-1\leq r\leq 1.
\]

## 6. Dimensionless Governing Equations

After applying the dimensionless transformations, the momentum equation becomes

\[
\boxed{
\frac{d}{dr}\left[(1-\alpha\theta)
\frac{du}{dr}\right]-K=0
}
\]

The corresponding energy equation is

\[
\boxed{
\frac{d}{dr}\left[(1+\beta\theta)
\frac{d\theta}{dr}\right]
+Br(1-\alpha\theta)
\left(\frac{du}{dr}\right)^2
+\delta(1+\epsilon\theta)^n
\exp\left(\frac{\theta}{1+\epsilon\theta}\right)=0
}
\]

These coupled nonlinear ordinary differential equations form the mathematical model used in the investigation.

## 7. Dimensionless Parameters

The principal dimensionless parameters are:

| Parameter | Description |
|---|---|
| \(K\) | Pressure-gradient parameter |
| \(Br\) | Brinkman number |
| \(\delta\) | Frank–Kamenetskii parameter |
| \(\alpha\) | Temperature-dependent viscosity parameter |
| \(\beta\) | Temperature-dependent thermal conductivity parameter |
| \(\epsilon\) | Dimensionless activation-temperature parameter |
| \(n\) | Reaction-rate exponent |
| \(Q\) | Conductive heat-flux parameter |
| \(Bi\) | Biot number |
| \(Rd\) | Thermal radiation parameter |

The parameters \(Q\), \(Bi\), and \(Rd\) correspond to the conductive, convective, and radiative boundary conditions, respectively.

## 8. Boundary Conditions

At the upper plate, \(r=1\), the dimensionless velocity and temperature conditions are

\[
u(1)=1,\qquad \theta(1)=0.
\]

At the lower plate, \(r=-1\), the velocity condition is

\[
u(-1)=0.
\]

The thermal condition depends on the case being investigated.

### 8.1 Conductive Boundary Condition

\[
\left.\frac{d\theta}{dr}\right|_{r=-1}=-Q.
\]

### 8.2 Convective Boundary Condition

\[
\left.\frac{d\theta}{dr}\right|_{r=-1}
=-Bi\,\theta(-1).
\]

### 8.3 Radiative Boundary Condition

\[
\left.\frac{d\theta}{dr}\right|_{r=-1}
=-Rd\left[(1+\epsilon\theta(-1))^4-1\right].
\]

Thus, the same dimensionless governing equations are solved under three different thermal boundary conditions to enable a direct comparison of the resulting velocity and temperature distributions.

---

**End of mathematical model**
