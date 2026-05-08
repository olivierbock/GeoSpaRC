You get fugacity coefficients by choosing a **real-gas equation of state** for the moist-air mixture, then computing the **residual chemical potential** of each component.

For component $$i$$, the fugacity coefficient is defined by

$$
f_i = y_i \phi_i p ,
$$

so that

$$
\ln \phi_i = \frac{\mu_i-\mu_i^{\mathrm{ig}}}{RT},
$$

where $$\mu_i^{\mathrm{ig}}$$ is the chemical potential of component $$i$$ in an ideal-gas mixture at the same $$T,p,\{y_j\}$$.

For moist air, $$i=d$$ for dry air and $$i=v$$ for water vapour.

***

# 1. General route from an equation of state

If you know a mixture equation of state, the fugacity coefficient follows from

$$
\boxed{
\ln \phi_i
=
\int_0^p
\left[
\frac{\bar V_i}{RT}
-
\frac{1}{p'}
\right]_{T,\{y_j\}}
\, dp'
}
$$

where $$\bar V_i$$ is the **partial molar volume** of component $$i$$,

$$
\bar V_i =
\left(\frac{\partial V}{\partial n_i}\right)_{T,p,n_{j\neq i}} .
$$

This formula is exact. It says:

*   if the gas were ideal, $$\bar V_i=RT/p$$, so $$\ln\phi_i=0$$;
*   deviations of $$\bar V_i$$ from $$RT/p$$ generate $$\phi_i\neq 1$$.

For atmospheric applications, one usually evaluates this using either:

1.  a **virial equation of state**, or
2.  a **cubic equation of state**, such as Peng–Robinson or Soave–Redlich–Kwong, although virial forms are more natural near atmospheric pressure.

***

# 2. Fugacity coefficients from a virial mixture equation

For moist air at ordinary atmospheric pressures, the virial equation is often the cleanest theoretical description.

Let

$$
c = \frac{n}{V}
$$

be the total molar density, and let

$$
y_d+y_v=1 .
$$

A second-virial equation for the mixture is

$$
\frac{p}{RT}
=
c + B_m c^2 + \cdots ,
$$

or

$$
Z_m = \frac{p}{cRT} = 1+B_m c+\cdots .
$$

For a binary mixture,

$$
B_m
=
y_d^2 B_{dd}
+
2y_d y_v B_{dv}
+
y_v^2 B_{vv}.
$$

Here:

*   $$B_{dd}$$ describes dry-air/dry-air interactions,
*   $$B_{vv}$$ describes water-vapour/water-vapour interactions,
*   $$B_{dv}$$ describes dry-air/water-vapour cross interactions.

At second virial order, the fugacity coefficient of component $$i$$ is

$$
\boxed{
\ln \phi_i
=
2c\sum_j y_j B_{ij}
-
\ln Z_m
}
$$

where the sum runs over $$j=d,v$$.

Therefore, for dry air,

$$
\boxed{
\ln \phi_d
=
2c\left(y_d B_{dd}+y_v B_{dv}\right)
-
\ln Z_m
}
$$

and for water vapour,

$$
\boxed{
\ln \phi_v
=
2c\left(y_d B_{dv}+y_v B_{vv}\right)
-
\ln Z_m
}
$$

with

$$
Z_m = 1+B_m c .
$$

At low density, since $$\ln Z_m \approx B_m c$$, this becomes

$$
\boxed{
\ln \phi_i
\approx
c
\left[
2\sum_j y_j B_{ij}
-
B_m
\right]
}
$$

or, approximately using $$c\simeq p/(RT)$$,

$$
\boxed{
\ln \phi_i
\approx
\frac{p}{RT}
\left[
2\sum_j y_j B_{ij}
-
B_m
\right].
}
$$

***

# 3. Explicit formulas for moist air

For water vapour in moist air,

$$
\ln \phi_v
\approx
\frac{p}{RT}
\left[
2\left(y_d B_{dv}+y_v B_{vv}\right)
-
B_m
\right].
$$

For dry air,

$$
\ln \phi_d
\approx
\frac{p}{RT}
\left[
2\left(y_d B_{dd}+y_v B_{dv}\right)
-
B_m
\right].
$$

The fugacities are then

$$
f_v = y_v \phi_v p ,
$$

$$
f_d = y_d \phi_d p .
$$

If $$e=y_v p$$ is the water-vapour partial pressure, then

$$
\boxed{
f_v = \phi_v e .
}
$$

So the correction from partial pressure to thermodynamic activity is entirely contained in $$\phi_v$$.

***

# 4. Connection with the enhancement factor

In atmospheric thermodynamics, one often writes the saturation condition in terms of an **enhancement factor**.

For liquid water in equilibrium with moist air,

$$
f_v = f_v^{\mathrm{sat}}(T,p).
$$

If $$e_s(T)$$ is the saturation vapour pressure of pure water in the ideal-gas approximation, then one often writes

$$
e_{\mathrm{sat, moist}} = F(T,p)\, e_s(T),
$$

where $$F$$ is the enhancement factor. It includes effects due to:

1.  non-ideal behaviour of water vapour,
2.  non-ideal dry-air/water-vapour interactions,
3.  pressure dependence of the liquid-water chemical potential.

Roughly,

$$
F \sim \frac{\text{fugacity correction for pure saturated vapour}}
{\text{fugacity coefficient of vapour in moist air}}
\times
\text{liquid pressure correction}.
$$

Thus, in precise saturation calculations, one does not simply set

$$
e=e_s(T),
$$

but rather imposes equality of chemical potentials, or equivalently equality of fugacities.

***

# 5. Alternative: cubic equation of state

If instead one uses a cubic equation of state, such as Peng–Robinson,

$$
p=
\frac{RT}{V_m-b_m}
-
\frac{a_m}{V_m^2+2b_mV_m-b_m^2},
$$

then one introduces mixing rules such as

$$
a_m = \sum_i\sum_j y_i y_j a_{ij},
$$

with

$$
a_{ij} = \sqrt{a_i a_j}(1-k_{ij}),
$$

and

$$
b_m = \sum_i y_i b_i .
$$

The fugacity coefficients are then obtained by differentiating the residual Gibbs energy with respect to composition. For Peng–Robinson, the standard result is

$$
\ln \phi_i
=
\frac{b_i}{b_m}(Z-1)
-
\ln(Z-B)
-
\frac{A}{2\sqrt{2}B}
\left[
\frac{2\sum_j y_j a_{ij}}{a_m}
-
\frac{b_i}{b_m}
\right]
\ln
\left[
\frac{Z+(1+\sqrt{2})B}
{Z+(1-\sqrt{2})B}
\right],
$$

where

$$
A=\frac{a_m p}{R^2T^2},
\qquad
B=\frac{b_m p}{RT},
$$

and $$Z$$ is the compressibility factor obtained by solving the cubic equation.

This is useful at higher pressures, but for the lower and middle atmosphere, virial formulations are usually more physically transparent.

***

# 6. Practical atmospheric answer

For non-ideal moist air, the most practical workflow is:

1.  Specify $$T,p,y_v$$, with $$y_d=1-y_v$$.
2.  Obtain virial coefficients
    $$
    B_{dd}(T),\quad B_{dv}(T),\quad B_{vv}(T).
    $$
3.  Compute
    $$
    B_m =
    y_d^2 B_{dd}
    +
    2y_dy_vB_{dv}
    +
    y_v^2B_{vv}.
    $$
4.  Solve
    $$
    \frac{p}{RT}=c+B_m c^2
    $$
    for the molar density $$c$$.  
    At low pressure, use $$c\simeq p/(RT)$$.
5.  Compute
    $$
    Z_m = \frac{p}{cRT}.
    $$
6.  Compute
    $$
    \ln \phi_d
    =
    2c(y_dB_{dd}+y_vB_{dv})-\ln Z_m,
    $$
    $$
    \ln \phi_v
    =
    2c(y_dB_{dv}+y_vB_{vv})-\ln Z_m.
    $$
7.  Then
    $$
    f_d = y_d\phi_d p,
    \qquad
    f_v = y_v\phi_v p.
    $$

The central point is:

$$
\boxed{
\text{Fugacity coefficients are not additional state variables; they are derived from the mixture equation of state.}
}
$$

For atmospheric moist air near standard pressure, $$\phi_i$$ is usually close to unity, but it is the quantity that carries the rigorous non-ideal correction to partial pressure.
