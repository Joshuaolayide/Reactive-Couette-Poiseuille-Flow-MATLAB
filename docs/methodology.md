# Research Methodology: Homotopy Analysis Method

## 1. Introduction

The Homotopy Analysis Method (HAM) is employed to obtain approximate analytical series solutions for the coupled nonlinear momentum and energy equations governing the reactive Couette–Poiseuille flow.

HAM is a semi-analytical technique introduced by Liao (1992). It is useful for solving nonlinear differential equations and provides a convergence-control parameter that allows the convergence behaviour of the resulting series solutions to be investigated.

In this study, HAM is applied to the governing equations under three different thermal boundary conditions:

1. Conductive boundary condition.
2. Convective boundary condition.
3. Radiative boundary condition.

The method is used to determine the velocity and temperature distributions across the channel.

## 2. General Formulation of HAM

Consider a general nonlinear differential equation represented by

\[
\mathcal{N}[u(r)]=0,
\]

where \(\mathcal{N}\) denotes a nonlinear operator, \(u(r)\) is the unknown function, and \(r\) is the independent variable.

The zeroth-order deformation equation is constructed as

\[
(1-q)\mathcal{L}[\phi(r;q)-u_0(r)]
=qhH(r)\mathcal{N}[\phi(r;q)],
\]

where:

- \(q\) is the embedding parameter, with \(0\leq q\leq1\).
- \(\mathcal{L}\) is an auxiliary linear operator.
- \(h\) is the auxiliary convergence-control parameter.
- \(H(r)\) is a non-zero auxiliary function.
- \(u_0(r)\) is the initial approximation.
- \(\phi(r;q)\) is the deformation function.

At the two limiting values of the embedding parameter,

\[
\phi(r;0)=u_0(r),
\]

and

\[
\phi(r;1)=u(r).
\]

Thus, as \(q\) increases from zero to one, the initial approximation is continuously deformed into the required solution, provided the resulting series converges.

The deformation function is expanded as a Maclaurin series:

\[
\phi(r;q)=u_0(r)+\sum_{m=1}^{\infty}u_m(r)q^m.
\]

When the series converges at \(q=1\), the solution is expressed as

\[
u(r)=u_0(r)+\sum_{m=1}^{\infty}u_m(r).
\]

The individual series components are defined by

\[
u_m(r)=
\left.
\frac{1}{m!}
\frac{\partial^m\phi(r;q)}{\partial q^m}
\right|_{q=0}.
\]

## 3. Application to the Coupled Governing Equations

The method is applied simultaneously to the dimensionless momentum and energy equations:

\[
\frac{d}{dr}\left[(1-\alpha\theta)\frac{du}{dr}\right]-K=0,
\]

and

\[
\frac{d}{dr}\left[(1+\beta\theta)\frac{d\theta}{dr}\right]
+Br(1-\alpha\theta)\left(\frac{du}{dr}\right)^2
+\delta(1+\epsilon\theta)^n
\exp\left(\frac{\theta}{1+\epsilon\theta}\right)=0.
\]

The velocity and temperature are represented by the deformation functions \(u(r;q)\) and \(\theta(r;q)\), respectively.

The corresponding zeroth-order deformation equations are

\[
(1-q)\mathcal{L}_u[u(r;q)-u_0(r)]
=qh_uH_u(r)\mathcal{N}_u[u(r;q),\theta(r;q)],
\]

\[
(1-q)\mathcal{L}_\theta[\theta(r;q)-\theta_0(r)]
=qh_\theta H_\theta(r)\mathcal{N}_\theta[u(r;q),\theta(r;q)].
\]

Here, \(h_u\) and \(h_\theta\) are the auxiliary convergence-control parameters for the velocity and temperature equations.

The nonlinear operators are defined as

\[
\mathcal{N}_u=
\frac{d}{dr}\left[(1-\alpha\theta)\frac{du}{dr}\right]-K,
\]

and

\[
\mathcal{N}_\theta=
\frac{d}{dr}\left[(1+\beta\theta)\frac{d\theta}{dr}\right]
+Br(1-\alpha\theta)\left(\frac{du}{dr}\right)^2
+\delta(1+\epsilon\theta)^n
\exp\left(\frac{\theta}{1+\epsilon\theta}\right).
\]

## 4. Choice of Initial Approximations and Linear Operators

Since the flow problem is defined over a finite interval, polynomial base functions are adopted for the series representation of the velocity and temperature.

The initial approximation for the velocity is selected as

\[
u_0(r)=\frac{1+r}{2}.
\]

For the conductive boundary condition, the initial temperature approximation is

\[
\theta_0(r)=Q(1-r).
\]

For the convective and radiative cases, the initial temperature approximations are selected to satisfy their respective thermal boundary conditions.

The auxiliary linear operators are chosen as

\[
\mathcal{L}_u=\frac{d^2}{dr^2},
\]

and

\[
\mathcal{L}_\theta=\frac{d^2}{dr^2}.
\]

The auxiliary functions are taken as

\[
H_u(r)=H_\theta(r)=1.
\]

These choices provide a convenient framework for constructing the higher-order deformation equations.

## 5. Higher-Order Deformation Equations

Differentiating the zeroth-order deformation equations successively with respect to the embedding parameter and evaluating at \(q=0\) produces the higher-order deformation equations.

The resulting equations are

\[
\mathcal{L}_u[u_m(r)-\chi_m u_{m-1}(r)]
=h_u\mathcal{D}_{m-1}[\mathcal{N}_u],
\]

and

\[
\mathcal{L}_\theta[\theta_m(r)-\chi_m\theta_{m-1}(r)]
=h_\theta\mathcal{D}_{m-1}[\mathcal{N}_\theta].
\]

Here, \(\mathcal{D}_{m-1}\) denotes the homotopy derivative operator, while

\[
\chi_m=
\begin{cases}
0, & m\leq1,\\
1, & m>1.
\end{cases}
\]

The higher-order equations are solved successively to obtain the velocity and temperature series components.

The appropriate boundary conditions for each correction function must be obtained by differentiating the corresponding zeroth-order boundary conditions with respect to the embedding parameter. This ensures that the complete series solution satisfies the original physical boundary conditions.

## 6. Convergence Control

An important feature of HAM is the use of auxiliary parameters to control the convergence of the solution series.

In this investigation, \(h_u\) and \(h_\theta\) are introduced to regulate the convergence of the velocity and temperature solutions, respectively.

The admissible ranges of these parameters are investigated using \(h\)-curves. These curves are generated by plotting selected quantities, including \(u''(0)\) and \(\theta'(0)\), against the corresponding auxiliary parameters.

The approximately horizontal portions of the curves indicate ranges within which the series solutions exhibit stable convergence.

Suitable values of \(h_u\) and \(h_\theta\) are then selected from the admissible convergence regions.

## 7. Computational Implementation

The HAM formulation is implemented using the Boundary Value Problem Homotopy (BVPh) package in Mathematica.

The implementation involves:

1. Defining the nonlinear momentum and energy operators.
2. Specifying the initial approximations.
3. Defining the auxiliary linear operators.
4. Selecting the auxiliary functions and convergence-control parameters.
5. Constructing the higher-order deformation equations.
6. Computing the velocity and temperature approximations to the required orders.
7. Examining the convergence behaviour through the \(h\)-curves.
8. Evaluating and comparing the resulting solutions under the three thermal boundary conditions.

Different approximation orders and convergence-control parameters are used for different cases, depending on the convergence behaviour of the corresponding solutions.

## 8. Comparative Analysis

After obtaining the velocity and temperature solutions, the results for the conductive, convective, and radiative cases are examined comparatively.

The comparison is based on the resulting velocity and temperature distributions across the channel.

The purpose is to determine how the different thermal boundary conditions influence the temperature field and whether their effects produce noticeable changes in the velocity distribution.

The numerical values and graphical comparisons obtained from the MATLAB implementation are documented separately in the results and discussion section.

## 9. Summary

The Homotopy Analysis Method provides the analytical framework used to solve the coupled nonlinear governing equations. Its convergence-control parameters make it possible to examine the reliability of the resulting series approximations.

By applying the same governing equations under three different thermal boundary conditions, the study establishes a consistent basis for comparing the thermal and flow characteristics of the reactive Couette–Poiseuille system.
