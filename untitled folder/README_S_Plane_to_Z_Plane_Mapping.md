# DIGITAL CONTROL SYSTEMS

## Chapter 3 — Analysis of Discrete-Time Control Systems

# 3.1 S-Plane to Z-Plane Mapping and Vice Versa

**Lecture notes | Department of Electrical Engineering**

**Author:** Er. Om Prakash Jaiswal  
**Institution:** IOE, Purwanchal Campus, Dharan, Tribhuvan University, Nepal

---

## About this chapter

The transition from continuous-time control systems to digital control systems requires a clear understanding of how continuous-time system modes are represented after sampling. Continuous-time systems are commonly studied in the Laplace domain, whereas discrete-time systems are analysed in the Z-transform domain. The relationship between these two domains provides the basis for interpreting pole locations, stability, and frequency in sampled-data systems.

This chapter develops the exponential mapping between the \(s\)-plane and the \(z\)-plane from the sampled response of a continuous-time exponential signal. It then examines the geometrical interpretation of the mapping, its implications for stability, the periodic nature of the frequency transformation, and the inverse mapping from the \(z\)-plane to the \(s\)-plane. Worked numerical examples are included to demonstrate the calculations.

> **Typesetting note:** This Markdown file is intended as the readable GitHub version of the lecture notes. GitHub controls the display typography of a README, so it cannot enforce Times New Roman, 12 pt, 1.5 line spacing, or A4 page dimensions. Those print-layout requirements should be applied to the accompanying LaTeX source. The recommended LaTeX settings are provided near the end of this document.

---

## Learning objectives

After studying this section, students should be able to:

1. Explain the roles of the \(s\)-plane and the \(z\)-plane in continuous-time and discrete-time control-system analysis.
2. Derive the fundamental relation \(z=e^{sT}\) from a sampled exponential signal.
3. Interpret the magnitude and angle of a mapped point in the \(z\)-plane.
4. Identify how the left-half plane, imaginary axis, and right-half plane map into the \(z\)-plane.
5. Explain frequency periodicity, the principal frequency interval, and the connection with aliasing.
6. Derive the inverse mapping, including its multiple logarithmic branches.
7. Determine the stability of mapped poles and solve numerical mapping problems.

---

## 3.1.1 Introduction

In continuous-time control-system analysis, the system is commonly represented in the Laplace domain. The complex variable used in this domain is denoted by \(s\), and the corresponding complex plane is called the **\(s\)-plane**. In discrete-time control-system analysis, the Z-transform is used, and its complex variable is denoted by \(z\). The corresponding complex plane is called the **\(z\)-plane**.

The location of system poles is important in both domains because it is directly related to the behaviour of the system response. For a continuous-time linear time-invariant system, asymptotic stability requires all poles to lie in the open left-half \(s\)-plane. For a discrete-time linear time-invariant system, asymptotic stability requires all poles to lie strictly inside the unit circle in the \(z\)-plane.

The relationship between the two complex domains is described by the exponential transformation

\[
\boxed{z=e^{sT}}
\]

where:

- \(s\) is the complex frequency variable in the Laplace domain;
- \(z\) is the complex variable in the Z-transform domain; and
- \(T\) is the sampling period, measured in seconds.

The sampling period is the time interval between two successive samples. If the sampling frequency is \(f_s\), then

\[
\boxed{T=\frac{1}{f_s}}
\]

The corresponding sampling angular frequency is

\[
\boxed{\omega_s=2\pi f_s=\frac{2\pi}{T}}
\]

The purpose of this section is to derive the mapping and establish how it relates the pole locations and stability regions of continuous-time and discrete-time systems.

## 3.1.2 Representation of the \(s\)-Plane

The complex frequency variable in the Laplace domain is written as

\[
\boxed{s=\sigma+j\omega}
\]

where:

- \(\sigma\) is the real part of the complex frequency variable;
- \(\omega\) is the imaginary part, expressed as angular frequency in rad/s; and
- \(j=\sqrt{-1}\).

The horizontal axis of the \(s\)-plane represents the real component \(\sigma\), while the vertical axis represents the imaginary component \(j\omega\).

The \(s\)-plane is divided into three regions:

1. **Left-half plane (LHP):** \(\sigma<0\).
2. **Imaginary axis:** \(\sigma=0\).
3. **Right-half plane (RHP):** \(\sigma>0\).

The real component determines whether a continuous-time exponential mode decays, remains undamped, or grows with time. In particular, a mode with a negative real component decays exponentially, while a mode with a positive real component grows exponentially.

## 3.1.3 Representation of the \(z\)-Plane

The complex variable in the Z-transform domain can be expressed in polar form as

\[
\boxed{z=re^{j\theta}}
\]

Using Euler's identity,

\[
e^{j\theta}=\cos\theta+j\sin\theta
\]

the polar representation can also be written as

\[
z=r(\cos\theta+j\sin\theta)
\]

where:

- \(r=|z|\) is the magnitude, or radial distance, from the origin; and
- \(\theta=\arg(z)\) is the angular position measured from the positive real axis.

If \(z=x+jy\), its magnitude is

\[
|z|=\sqrt{x^2+y^2}
\]

and its angle is determined by the quadrant-aware argument function,

\[
\theta=\arg(z)
\]

The \(z\)-plane is commonly considered in terms of the unit circle, which divides the plane into three regions:

1. **Inside the unit circle:** \(|z|<1\).
2. **On the unit circle:** \(|z|=1\).
3. **Outside the unit circle:** \(|z|>1\).

The unit circle is centred at the origin and has a radius equal to one. It forms the stability boundary for discrete-time systems.

## 3.1.4 Derivation of the \(s\)-Plane to \(z\)-Plane Mapping

The mapping can be derived by considering a continuous-time exponential signal and examining its values at uniformly spaced sampling instants.

Consider the continuous-time exponential signal

\[
x(t)=e^{st}
\]

where \(s\) is a complex variable. Let the signal be sampled at a constant interval \(T\). The sampling instants are

\[
t=kT,\qquad k=0,1,2,\ldots
\]

At these instants, the sampled signal is

\[
x(kT)=e^{skT}
\]

Rearranging the expression gives

\[
x(kT)=\left(e^{sT}\right)^k
\]

A discrete-time exponential sequence is conventionally written as

\[
x[k]=z^k
\]

Comparing the sampled continuous-time expression with the discrete-time exponential sequence gives

\[
z^k=\left(e^{sT}\right)^k
\]

Therefore, the corresponding mapping is

\[
\boxed{z=e^{sT}}
\]

This equation is the fundamental exponential relationship between a continuous-time exponential mode and its sampled discrete-time counterpart. It is the starting point for the geometrical and stability interpretations developed in the following sections.

## 3.1.5 Magnitude and Angular Relationships

The complex variable in the \(s\)-plane is

\[
s=\sigma+j\omega
\]

Substituting this expression into the mapping equation gives

\[
z=e^{sT}=e^{(\sigma+j\omega)T}
\]

Separating the real and imaginary components in the exponent,

\[
z=e^{\sigma T}e^{j\omega T}
\]

Using Euler's identity,

\[
e^{j\omega T}=\cos(\omega T)+j\sin(\omega T)
\]

we obtain

\[
z=e^{\sigma T}
\left[\cos(\omega T)+j\sin(\omega T)\right]
\]

Comparing this expression with \(z=re^{j\theta}\), the magnitude and angular relationships are

\[
\boxed{|z|=e^{\sigma T}}
\]

and

\[
\boxed{\theta=\omega T\pmod{2\pi}}
\]

These two equations provide a direct interpretation of the exponential mapping:

- The real part \(\sigma\) determines the magnitude, or radius, of the mapped point in the \(z\)-plane.
- The imaginary part \(\omega\) determines the angular position of the mapped point.
- The sampling period \(T\) influences both the magnitude and angular position.

The radius depends exponentially on the real component of \(s\), while the angle is periodic because angles that differ by an integer multiple of \(2\pi\) identify the same point on the complex plane.

## 3.1.6 Mapping of the Different Regions of the \(s\)-Plane

The geometrical mapping of the \(s\)-plane can be established by examining the magnitude equation

\[
|z|=e^{\sigma T}
\]

The sampling period is positive, \(T>0\). Therefore, the sign of \(\sigma\) determines whether the mapped point lies inside, on, or outside the unit circle.

### Case 1: Mapping of the left-half plane

For the left-half plane,

\[
\sigma<0
\]

Since \(T>0\),

\[
\sigma T<0
\]

Consequently,

\[
e^{\sigma T}<1
\]

and hence

\[
\boxed{|z|<1}
\]

Thus, the left-half \(s\)-plane maps inside the unit circle of the \(z\)-plane.

### Case 2: Mapping of the imaginary axis

On the imaginary axis,

\[
\sigma=0
\]

Substituting into the magnitude equation gives

\[
|z|=e^{0T}=1
\]

Therefore,

\[
\boxed{|z|=1}
\]

The imaginary axis of the \(s\)-plane maps onto the circumference of the unit circle in the \(z\)-plane.

### Case 3: Mapping of the right-half plane

For the right-half plane,

\[
\sigma>0
\]

Since \(T>0\),

\[
\sigma T>0
\]

Therefore,

\[
e^{\sigma T}>1
\]

and hence

\[
\boxed{|z|>1}
\]

Thus, the right-half \(s\)-plane maps outside the unit circle of the \(z\)-plane.

### Summary of the stability-region mapping

| Region in the \(s\)-plane | Condition | Corresponding region in the \(z\)-plane |
|---|---:|---|
| Left-half plane | \(\sigma<0\) | Inside the unit circle, \(|z|<1\) |
| Imaginary axis | \(\sigma=0\) | On the unit circle, \(|z|=1\) |
| Right-half plane | \(\sigma>0\) | Outside the unit circle, \(|z|>1\) |

The relationship can be expressed compactly as

\[
\boxed{
\begin{aligned}
\sigma<0 &\quad\Longrightarrow\quad |z|<1\\
\sigma=0 &\quad\Longrightarrow\quad |z|=1\\
\sigma>0 &\quad\Longrightarrow\quad |z|>1
\end{aligned}}
\]

This mapping provides the geometrical connection between the stability regions of continuous-time and discrete-time systems.

## 3.1.7 Geometrical Interpretation of the Mapping

The magnitude and angular relationships also describe how individual lines in the \(s\)-plane are transformed.

For a fixed real component \(\sigma=c\),

\[
|z|=e^{cT}
\]

The image is therefore a circle centred at the origin with radius \(e^{cT}\).

For a fixed imaginary component \(\omega=c\),

\[
\theta=cT\pmod{2\pi}
\]

The image is a ray from the origin at the corresponding angle, with the angle understood modulo \(2\pi\).

The real axis of the \(s\)-plane has \(\omega=0\), so its image lies on the positive real axis of the \(z\)-plane. The origin \(s=0\) maps to \(z=1\).

These geometrical properties explain why the left-half plane maps into the interior of the unit circle, the imaginary axis maps onto the unit circle, and the right-half plane maps into its exterior.

## 3.1.8 Frequency Periodicity and Many-to-One Mapping

An important property of the exponential mapping is its periodicity with respect to the imaginary component of \(s\).

The mapping is

\[
z=e^{\sigma T}e^{j\omega T}
\]

The complex exponential satisfies

\[
e^{j(\theta+2\pi n)}=e^{j\theta}
\]

where \(n\) is any integer. Therefore,

\[
e^{j\omega T}
=
e^{j(\omega T+2\pi n)}
\]

Rearranging the exponent,

\[
\omega T+2\pi n
=
\left(\omega+\frac{2\pi n}{T}\right)T
\]

It follows that

\[
e^{(\sigma+j\omega)T}
=
e^{\left[\sigma+j\left(\omega+\frac{2\pi n}{T}\right)\right]T}
\]

Thus, frequencies separated by integer multiples of \(2\pi/T\) map to the same angular position in the \(z\)-plane. Since

\[
\omega_s=\frac{2\pi}{T}
\]

the equivalent frequencies can be written as

\[
\boxed{\omega_2=\omega_1+n\omega_s}
\]

where \(n=0,\pm1,\pm2,\ldots\).

This means that the mapping is many-to-one: different points in the \(s\)-plane can correspond to the same point in the \(z\)-plane. In sampled-signal analysis, frequency components separated by integer multiples of the sampling frequency cannot be distinguished from their sampled values alone. This is the basis of frequency aliasing.

### Numerical illustration of frequency periodicity

Consider two continuous-time angular frequencies,

\[
\omega_1=5\pi\ \text{rad/s}
\]

and

\[
\omega_2=25\pi\ \text{rad/s}
\]

Let the sampling period be

\[
T=0.1\ \text{s}
\]

The corresponding angles in the \(z\)-plane are

\[
\theta_1=\omega_1T=5\pi(0.1)=0.5\pi
\]

and

\[
\theta_2=\omega_2T=25\pi(0.1)=2.5\pi
\]

Since

\[
2.5\pi=0.5\pi+2\pi
\]

the two angles represent the same point on the unit circle. Therefore, the two continuous-time frequencies map to the same \(z\)-plane point.

## 3.1.9 Principal Frequency Strip and Nyquist Frequency

Because the exponential mapping is periodic in frequency, one representative interval is sufficient to describe one complete revolution around the unit circle.

The angular relationship is

\[
\theta=\omega T
\]

A principal angular interval is

\[
-\pi\leq\theta\leq\pi
\]

Substituting \(\theta=\omega T\),

\[
-\pi\leq\omega T\leq\pi
\]

Since \(T>0\), division by \(T\) gives

\[
\boxed{-\frac{\pi}{T}\leq\omega\leq\frac{\pi}{T}}
\]

This interval is called the **principal frequency strip**. It represents one principal range of continuous-time angular frequencies for the exponential mapping.

The sampling angular frequency is

\[
\omega_s=\frac{2\pi}{T}
\]

so the principal interval extends from \(-\omega_s/2\) to \(+\omega_s/2\). The corresponding Nyquist angular frequency is

\[
\boxed{\omega_N=\frac{\pi}{T}}
\]

In hertz, the sampling frequency is \(f_s=1/T\), and the Nyquist frequency is

\[
\boxed{f_N=\frac{f_s}{2}=\frac{1}{2T}}
\]

At the upper boundary of the principal strip,

\[
\omega=\frac{\pi}{T}
\]

and therefore

\[
z=e^{j\pi}=-1
\]

At the lower boundary,

\[
\omega=-\frac{\pi}{T}
\]

and

\[
z=e^{-j\pi}=-1
\]

Both boundaries consequently map to the same point, \(z=-1\).

**Important distinction:** The principal frequency strip describes the periodic frequency representation of the exponential mapping. The sampling theorem imposes additional conditions on signal bandwidth and sampling frequency. For a band-limited baseband signal, sampling above twice its highest frequency is required for ideal reconstruction under the usual sampling assumptions. Merely identifying the principal strip does not, by itself, guarantee that aliasing is absent.

## 3.1.10 Inverse Mapping: From the \(z\)-Plane to the \(s\)-Plane

The reverse transformation can be obtained from

\[
z=e^{sT}
\]

Taking the complex logarithm gives

\[
\ln z=sT
\]

and therefore

\[
\boxed{s=\frac{1}{T}\ln z}
\]

This is the inverse mapping in compact form. However, the complex logarithm is multivalued, so all possible branches must be considered.

Let the point in the \(z\)-plane be represented in polar form as

\[
z=re^{j\theta}
\]

The complex logarithm is

\[
\ln z=\ln r+j(\theta+2\pi k)
\]

where \(k\) is an integer. Substituting into the inverse mapping gives

\[
\boxed{
s=\frac{1}{T}
\left[\ln r+j(\theta+2\pi k)\right]
}
\]

where

\[
k=0,\pm1,\pm2,\ldots
\]

Comparing this result with \(s=\sigma+j\omega\), the real and imaginary components are

\[
\boxed{\sigma=\frac{\ln r}{T}}
\]

and

\[
\boxed{\omega=\frac{\theta+2\pi k}{T}}
\]

The inverse transformation therefore produces infinitely many possible \(s\)-plane points for a nonzero \(z\)-plane point. The principal value is obtained by selecting the principal argument, usually with \(k=0\) and \(-\pi<\theta\leq\pi\).

The inverse magnitude relationship also confirms the stability-region mapping:

- If \(r<1\), then \(\ln r<0\), so \(\sigma<0\).
- If \(r=1\), then \(\ln r=0\), so \(\sigma=0\).
- If \(r>1\), then \(\ln r>0\), so \(\sigma>0\).

Thus, points inside the unit circle correspond to negative real components in the inverse mapping, points on the unit circle correspond to zero real components, and points outside the unit circle correspond to positive real components.

## 3.1.11 Worked Numerical Examples

The following examples demonstrate how to apply the mapping equations and interpret the resulting pole locations.

### Example 1: Mapping a stable pole from the \(s\)-plane to the \(z\)-plane

A continuous-time system has a pole at

\[
s=-2+j5
\]

The sampling period is

\[
T=0.1\ \text{s}
\]

Determine the corresponding pole in the \(z\)-plane and comment on its stability.

**Solution**

The mapping equation is

\[
z=e^{sT}
\]

Substituting the given values,

\[
z=e^{(-2+j5)(0.1)}
=e^{-0.2+j0.5}
\]

Using Euler's identity,

\[
z=e^{-0.2}\left[\cos(0.5)+j\sin(0.5)\right]
\]

Using

\[
e^{-0.2}=0.8187,\quad
\cos(0.5)=0.8776,\quad
\sin(0.5)=0.4794
\]

gives

\[
z=0.8187(0.8776+j0.4794)
\]

Therefore,

\[
\boxed{z\approx0.7185+j0.3925}
\]

The magnitude is

\[
|z|=e^{-0.2}=0.8187
\]

Since \(|z|<1\), the mapped pole lies inside the unit circle. Hence, the corresponding discrete-time mode is asymptotically stable.

### Example 2: Mapping an unstable pole from the \(s\)-plane to the \(z\)-plane

Consider a continuous-time pole

\[
s=1+j4
\]

with a sampling period

\[
T=0.2\ \text{s}
\]

Determine the corresponding pole in the \(z\)-plane and comment on its stability.

**Solution**

Using

\[
z=e^{sT}
\]

and substituting the given values,

\[
z=e^{(1+j4)(0.2)}
=e^{0.2+j0.8}
\]

Applying Euler's identity,

\[
z=e^{0.2}\left[\cos(0.8)+j\sin(0.8)\right]
\]

Using

\[
e^{0.2}=1.2214,\quad
\cos(0.8)=0.6967,\quad
\sin(0.8)=0.7174
\]

we obtain

\[
z=1.2214(0.6967+j0.7174)
\]

Therefore,

\[
\boxed{z\approx0.8512+j0.8766}
\]

The magnitude is

\[
|z|=e^{0.2}=1.2214
\]

Since \(|z|>1\), the mapped pole lies outside the unit circle. Hence, the corresponding discrete-time mode is unstable.

### Example 3: Mapping a pole on the imaginary axis

Consider a continuous-time pole

\[
s=j10
\]

with a sampling period

\[
T=0.1\ \text{s}
\]

Determine its corresponding location in the \(z\)-plane.

**Solution**

Using

\[
z=e^{sT}
\]

gives

\[
z=e^{j10(0.1)}=e^{j1}
\]

Applying Euler's identity,

\[
z=\cos 1+j\sin 1
\]

Therefore,

\[
\boxed{z\approx0.5403+j0.8415}
\]

Its magnitude is

\[
|z|=\sqrt{0.5403^2+0.8415^2}=1
\]

The mapped pole lies on the unit circle. It is therefore on the boundary of the discrete-time asymptotic stability region.

### Example 4: Mapping a point from the \(z\)-plane to the \(s\)-plane

A discrete-time pole is located at

\[
z=0.8e^{j0.6}
\]

and the sampling period is

\[
T=0.1\ \text{s}
\]

Determine the principal continuous-time pole.

**Solution**

The inverse mapping is

\[
s=\frac{1}{T}\ln z
\]

Substituting the polar representation,

\[
s=\frac{1}{0.1}\left[\ln(0.8)+j0.6\right]
\]

Since

\[
\ln(0.8)\approx-0.2231
\]

we obtain

\[
s=10(-0.2231+j0.6)
\]

Therefore,

\[
\boxed{s\approx-2.231+j6\ \text{rad/s}}
\]

The real component is negative, so the principal continuous-time mode lies in the left-half plane. The other inverse branches have imaginary components differing by integer multiples of \(2\pi/T\).

## 3.1.12 Stability Analysis in the \(s\)-Plane and \(z\)-Plane

Stability analysis is one of the principal applications of the mapping between the two complex planes. For a linear time-invariant system, the pole locations determine whether the natural response decays, remains bounded without decay, or grows.

### Continuous-time stability

A continuous-time linear time-invariant system is asymptotically stable if all its poles lie strictly in the left-half \(s\)-plane. For every pole \(s_i\), the condition is

\[
\boxed{\operatorname{Re}(s_i)<0}
\]

### Discrete-time stability

A discrete-time linear time-invariant system is asymptotically stable if all its poles lie strictly inside the unit circle. For every pole \(z_i\), the condition is

\[
\boxed{|z_i|<1}
\]

### Relationship between the two conditions

From the exponential mapping,

\[
|z|=e^{\sigma T}
\]

and \(T>0\). Consequently,

\[
\begin{aligned}
\sigma<0 &\quad\Longrightarrow\quad |z|<1\\
\sigma=0 &\quad\Longrightarrow\quad |z|=1\\
\sigma>0 &\quad\Longrightarrow\quad |z|>1
\end{aligned}
\]

The mapping therefore preserves the decay or growth character of an individual exponential mode when it is sampled at a fixed positive sampling period.

### Poles on the stability boundary

Poles on the stability boundary require separate consideration. Simple poles on the imaginary axis in continuous time, or simple poles on the unit circle in discrete time, can produce sustained oscillations. Repeated poles on these boundaries generally produce responses that grow without bound. Therefore, poles on the boundary do not satisfy the condition for asymptotic stability.

For a complete system-stability conclusion, all poles and any relevant pole-zero cancellations must be considered in the context of the system realization and transfer function.

## 3.1.13 Comparison Between the \(s\)-Plane and the \(z\)-Plane

| Feature | \(s\)-plane | \(z\)-plane |
|---|---|---|
| Associated domain | Continuous time | Discrete time |
| Complex variable | \(s=\sigma+j\omega\) | \(z=re^{j\theta}\) |
| Asymptotic stability region | \(\operatorname{Re}(s)<0\) | \(|z|<1\) |
| Stability boundary | Imaginary axis | Unit circle |
| Unstable region | Right-half plane | Outside the unit circle |
| Exponential mapping | \(z=e^{sT}\) | \(s=T^{-1}\ln z\), with logarithm branches |
| Frequency representation | Continuous angular frequency | Periodic angular representation |

## 3.1.14 Important Equations and Relationships

For convenience, the principal equations developed in this section are collected below.

**Complex variable in the \(s\)-plane**

\[
s=\sigma+j\omega
\]

**Polar representation in the \(z\)-plane**

\[
z=re^{j\theta}
\]

**Sampling period and sampling frequency**

\[
T=\frac{1}{f_s}
\]

**Sampling angular frequency**

\[
\omega_s=\frac{2\pi}{T}=2\pi f_s
\]

**Mapping from the \(s\)-plane to the \(z\)-plane**

\[
\boxed{z=e^{sT}}
\]

**Magnitude of the mapped point**

\[
\boxed{|z|=e^{\sigma T}}
\]

**Angular position of the mapped point**

\[
\boxed{\theta=\omega T\pmod{2\pi}}
\]

**Inverse mapping**

\[
\boxed{s=\frac{1}{T}\ln z}
\]

**Complete inverse mapping**

\[
\boxed{
s=\frac{1}{T}
\left[\ln r+j(\theta+2\pi k)\right],
\quad k\in\mathbb{Z}
}
\]

**Principal frequency interval**

\[
\boxed{-\frac{\pi}{T}\leq\omega\leq\frac{\pi}{T}}
\]

**Nyquist angular frequency**

\[
\boxed{\omega_N=\frac{\pi}{T}}
\]

**Nyquist frequency**

\[
\boxed{f_N=\frac{1}{2T}=\frac{f_s}{2}}
\]

**Asymptotic stability conditions**

\[
\boxed{\operatorname{Re}(s_i)<0
\quad\text{for all continuous-time poles}}
\]

\[
\boxed{|z_i|<1
\quad\text{for all discrete-time poles}}
\]

## 3.1.15 Conceptual Note: Pole Mapping and Complete System Discretization

The exponential relation

\[
z=e^{sT}
\]

describes the relationship between a continuous-time exponential mode and the corresponding sampled mode. It also provides the direct mapping of continuous-time poles to their sampled-mode locations.

However, mapping the poles should not be confused with obtaining the complete discrete-time transfer function of a physical plant. The complete discrete-time model depends on how the input is applied and held between sampling instants. In practical digital control systems, a zero-order hold (ZOH) is commonly used. Under a ZOH, the control input is held constant between successive sampling instants.

Consequently, the exact discrete-time transfer function depends on both the continuous-time plant and the hold mechanism. The pole relation is an important part of the analysis, but it does not by itself describe every aspect of the discretized input-output model.

## 3.1.16 Concluding Remarks

The mapping between the \(s\)-plane and the \(z\)-plane provides a mathematical foundation for relating continuous-time exponential modes to their sampled discrete-time equivalents. Starting from the sampled exponential signal, the fundamental transformation is obtained as

\[
\boxed{z=e^{sT}}
\]

The real part of the continuous-time pole determines the radius of the mapped point, while the imaginary part determines its angular position. As a result, the left-half \(s\)-plane maps inside the unit circle, the imaginary axis maps onto the unit circle, and the right-half \(s\)-plane maps outside the unit circle.

The frequency transformation is periodic, which explains why different continuous-time frequencies can produce the same sampled angular position. The inverse transformation involves the complex logarithm and therefore has multiple branches. These properties are essential when interpreting pole locations and analysing the stability of sampled-data and digital control systems.

---

## References

1. K. Ogata, *Discrete-Time Control Systems*, 2nd ed. Englewood Cliffs, NJ: Prentice Hall, 1995.
2. B. C. Kuo and F. Golnaraghi, *Automatic Control Systems*, 8th ed. Hoboken, NJ: Wiley, 2003.
3. K. Ogata, *Modern Control Engineering*, 5th ed. Upper Saddle River, NJ: Prentice Hall, 2010.

---

## Recommended print and typesetting settings

The Markdown version is intended for online reading. For a printed, book-style PDF, use the following settings in the accompanying LaTeX document:

| Setting | Recommended value |
|---|---|
| Paper size | A4 |
| Main font | Times New Roman |
| Main font size | 12 pt |
| Line spacing | 1.5 |
| Text alignment | Justified |
| Paragraph style | First-line indentation; consistent paragraph spacing |
| Margins | Left: 1.25 in; right: 1.00 in; top and bottom: 0.85 in |
| Compiler | XeLaTeX or LuaLaTeX |

For XeLaTeX, the relevant LaTeX setup is:

```latex
\documentclass[12pt,a4paper]{article}

\usepackage{fontspec}
\setmainfont{Times New Roman}

\usepackage{setspace}
\onehalfspacing

\usepackage{geometry}
\geometry{
    left=1.25in,
    right=1in,
    top=0.85in,
    bottom=0.85in
}

\usepackage{microtype}
\usepackage{amsmath,amssymb,mathtools}
\usepackage{booktabs}
\usepackage{array}
\usepackage{tikz}
\usepackage{float}
```

Compile the LaTeX source with **XeLaTeX** (or LuaLaTeX), not pdfLaTeX, when using `fontspec` and the system-installed Times New Roman font.

---

## Suggested repository structure

```text
Digital-Control-Systems-Lecture-Notes/
│
├── Chapter-3/
│   └── 3.1-S-Plane-to-Z-Plane-Mapping/
│       ├── README.md
│       ├── S_Plane_to_Z_Plane_Mapping.tex
│       └── S_Plane_to_Z_Plane_Mapping.pdf
│
└── README.md
```

## Author

**Er. Om Prakash Jaiswal**  
Department of Electrical Engineering  
IOE, Purwanchal Campus, Dharan  
Tribhuvan University, Nepal

## License and use

These notes are prepared for educational and academic use. If you reuse or adapt the material, retain appropriate attribution to the author and follow the licence specified in this repository.
