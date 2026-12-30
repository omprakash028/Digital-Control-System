
# Digital Control Systems – Lecture Notes

## Chapter 3: Analysis of Discrete-Time Control Systems

### 3.1 S-Plane to Z-Plane Mapping and Vice Versa

This section presents a detailed mathematical study of the relationship between the continuous-time **S-plane** and the discrete-time **Z-plane**. It explains how continuous-time poles and system modes are mapped into the discrete-time domain through the exponential transformation.

The notes are prepared for undergraduate Electrical Engineering students studying Digital Control Systems.

---

## 1. Introduction

In continuous-time control systems, system behavior is generally analyzed in the complex \(s\)-plane using the Laplace transform.

The complex frequency variable is defined as

\[
s = \sigma + j\omega
\]

where:

- \(\sigma\) represents the real part of the complex frequency.
- \(\omega\) represents the imaginary part or angular frequency.
- \(j = \sqrt{-1}\).

In discrete-time control systems, the corresponding analysis is performed in the complex \(z\)-plane.

The complex variable in the Z-plane is expressed as

\[
z = re^{j\theta}
\]

where:

- \(r\) represents the magnitude of \(z\).
- \(\theta\) represents the angle of \(z\).

Understanding the relationship between these two planes is essential for analyzing the stability and frequency characteristics of digital control systems.

## 2. Derivation of S-Plane to Z-Plane Mapping

Consider a continuous-time exponential signal:

\[
x(t) = e^{st}
\]

Substituting the complex frequency variable:

\[
x(t) = e^{(\sigma+j\omega)t}
\]

Using the property of exponential functions:

\[
x(t) = e^{\sigma t}e^{j\omega t}
\]

For a digital control system, the continuous-time signal is sampled at regular intervals.

Let the sampling period be \(T\). The sampling instants are

\[
t = kT,\qquad k=0,1,2,\ldots
\]

At the sampling instants:

\[
x(kT)=e^{skT}
\]

Rearranging,

\[
x(kT)=(e^{sT})^k
\]

The discrete-time exponential signal is conventionally represented as

\[
x[k]=z^k
\]

Comparing the two expressions:

\[
\boxed{z=e^{sT}}
\]

This is the fundamental relationship between the S-plane and the Z-plane.

Substituting \(s=\sigma+j\omega\):

\[
z=e^{(\sigma+j\omega)T}
\]

Therefore,

\[
\boxed{z=e^{\sigma T}e^{j\omega T}}
\]

Comparing this with the polar representation of \(z\):

\[
z=re^{j\theta}
\]

we obtain

\[
\boxed{r=e^{\sigma T}}
\]

and

\[
\boxed{\theta=\omega T\pmod{2\pi}}
\]

Thus, the magnitude of the Z-plane point depends on the real part of the S-plane, while its angle depends on the imaginary part.

## 3. Mapping of the S-Plane into the Z-Plane

The transformation

\[
z=e^{sT}
\]

produces the following important mappings.

### 3.1 Mapping of the Left-Half S-Plane

For the left-half S-plane:

\[
\sigma<0
\]

Since the sampling period is positive:

\[
e^{\sigma T}<1
\]

Therefore,

\[
|z|<1
\]

Hence, the entire left-half S-plane maps inside the unit circle of the Z-plane.

This region corresponds to stable discrete-time modes.

### 3.2 Mapping of the Imaginary Axis

For the imaginary axis:

\[
\sigma=0
\]

Therefore,

\[
|z|=e^{0}=1
\]

Hence, the imaginary axis of the S-plane maps onto the unit circle of the Z-plane.

### 3.3 Mapping of the Right-Half S-Plane

For the right-half S-plane:

\[
\sigma>0
\]

Therefore,

\[
e^{\sigma T}>1
\]

Hence,

\[
|z|>1
\]

The right-half S-plane maps outside the unit circle of the Z-plane.

### Summary of Stability Mapping

| S-plane region | Condition | Z-plane region | Interpretation |
|---|---|---|---|
| Left-half plane | \(\sigma<0\) | \(|z|<1\) | Stable modes |
| Imaginary axis | \(\sigma=0\) | \(|z|=1\) | Marginal modes |
| Right-half plane | \(\sigma>0\) | \(|z|>1\) | Unstable modes |

The relationship can be summarized as

\[
\boxed{
\begin{aligned}
\operatorname{Re}(s)<0 &\Longleftrightarrow |z|<1\\
\operatorname{Re}(s)=0 &\Longleftrightarrow |z|=1\\
\operatorname{Re}(s)>0 &\Longleftrightarrow |z|>1
\end{aligned}
}
\]

These relationships describe the mapping of individual exponential modes under the sampling transformation.

## 4. Frequency Mapping

From the fundamental mapping equation:

\[
z=e^{sT}
\]

we have

\[
z=e^{\sigma T}e^{j\omega T}
\]

The magnitude is

\[
|z|=e^{\sigma T}
\]

The phase angle is

\[
\boxed{\theta=\omega T\pmod{2\pi}}
\]

Therefore, the continuous-time angular frequency \(\omega\) is mapped into the discrete-time angular frequency \(\theta\).

The discrete-time frequency is expressed in radians per sample.

### 4.1 Frequency Periodicity

Consider two continuous-time frequencies:

\[
\omega_1
\]

and

\[
\omega_2=\omega_1+\frac{2\pi n}{T}
\]

where \(n\) is an integer.

Their corresponding Z-plane angles are

\[
\theta_1=\omega_1T
\]

and

\[
\theta_2=\omega_2T
\]

Substituting:

\[
\theta_2=
\left(\omega_1+\frac{2\pi n}{T}\right)T
\]

\[
\theta_2=\omega_1T+2\pi n
\]

Since angles differing by integer multiples of \(2\pi\) represent the same point:

\[
\boxed{e^{j\theta_1}=e^{j\theta_2}}
\]

Therefore, multiple continuous-time frequencies can map to the same discrete-time frequency.

This phenomenon is associated with frequency aliasing.

### 4.2 Principal Frequency Range

The principal discrete-time frequency range is

\[
-\pi\leq\theta\leq\pi
\]

Since

\[
\theta=\omega T
\]

we obtain

\[
-\pi\leq\omega T\leq\pi
\]

Dividing by \(T\):

\[
\boxed{
-\frac{\pi}{T}\leq\omega\leq\frac{\pi}{T}
}
\]

The corresponding sampling frequency is

\[
f_s=\frac{1}{T}
\]

The Nyquist frequency is

\[
\boxed{f_N=\frac{f_s}{2}=\frac{1}{2T}}
\]

In angular frequency:

\[
\boxed{\omega_N=\frac{\pi}{T}}
\]

Frequencies outside the principal range are represented by equivalent frequencies within this range.

## 5. Mapping of Important Geometrical Regions

The exponential transformation provides several useful geometrical relationships.

| S-plane element | Z-plane mapping |
|---|---|
| Left-half plane | Inside the unit circle |
| Imaginary axis | Unit circle |
| Right-half plane | Outside the unit circle |
| Real axis | Positive real axis |
| Horizontal line \(\sigma=c\) | Circle of radius \(e^{cT}\) |
| Vertical line \(\omega=c\) | Constant-angle ray, modulo \(2\pi\) |
| Point \(s=0\) | Point \(z=1\) |

The transformation is periodic in the imaginary direction:

\[
e^{(\sigma+j\omega)T}
=
e^{(\sigma+j(\omega+2\pi n/T))T}
\]

Consequently, the complete S-plane does not map one-to-one onto the Z-plane.

## 6. Inverse Mapping: Z-Plane to S-Plane

Starting from

\[
z=e^{sT}
\]

Taking the natural logarithm on both sides:

\[
\ln z=sT
\]

Therefore,

\[
\boxed{s=\frac{1}{T}\ln z}
\]

Using the polar representation:

\[
z=re^{j\theta}
\]

Taking the complex logarithm:

\[
\ln z=\ln r+j\theta
\]

However, the complex logarithm is multivalued because

\[
\arg(z)=\theta+2\pi n
\]

where \(n\) is an integer.

Thus, the complete inverse mapping is

\[
\boxed{
s=\frac{1}{T}
\left[
\ln r+j(\theta+2\pi n)
\right]
}
\]

where

\[
n=0,\pm1,\pm2,\ldots
\]

This shows that a single point in the Z-plane can correspond to infinitely many points in the S-plane.

### 6.1 Principal Value of the Inverse Mapping

For the principal branch:

\[
n=0
\]

Therefore,

\[
\boxed{
s=\frac{1}{T}(\ln r+j\theta)
}
\]

This expression gives the principal S-plane representation.

## 7. Numerical Examples

### Example 1: Mapping a Stable Pole

Given:

\[
s=-2+j3
\]

and sampling period:

\[
T=0.1\text{ s}
\]

Using

\[
z=e^{sT}
\]

Substituting:

\[
z=e^{(-2+j3)(0.1)}
\]

\[
z=e^{-0.2+j0.3}
\]

Using Euler's formula:

\[
z=e^{-0.2}(\cos0.3+j\sin0.3)
\]

Therefore,

\[
z\approx0.8025+j0.2483
\]

Its magnitude is

\[
|z|=e^{-0.2}=0.8187
\]

Since

\[
|z|<1
\]

the mapped pole lies inside the unit circle.

Hence, the discrete-time mode is stable.

### Example 2: Mapping an Unstable Pole

Given:

\[
s=2+j3
\]

and

\[
T=0.1\text{ s}
\]

Using

\[
z=e^{sT}
\]

\[
z=e^{(2+j3)(0.1)}
\]

\[
z=e^{0.2+j0.3}
\]

The magnitude is

\[
|z|=e^{0.2}=1.2214
\]

Since

\[
|z|>1
\]

the mapped pole lies outside the unit circle.

Therefore, the discrete-time mode is unstable.

### Example 3: Mapping a Pole on the Imaginary Axis

Given:

\[
s=j10
\]

and

\[
T=0.1\text{ s}
\]

Using

\[
z=e^{j10(0.1)}
\]

\[
z=e^{j1}
\]

Therefore,

\[
z=\cos1+j\sin1
\]

\[
z\approx0.5403+j0.8415
\]

Its magnitude is

\[
|z|=1
\]

Hence, the mapped pole lies on the unit circle.

### Example 4: Inverse Mapping

Given:

\[
z=0.8e^{j0.5}
\]

and

\[
T=0.1\text{ s}
\]

Using

\[
s=\frac{1}{T}(\ln r+j\theta)
\]

Substituting:

\[
s=\frac{1}{0.1}(\ln0.8+j0.5)
\]

Since

\[
\ln0.8=-0.2231
\]

we obtain

\[
\boxed{s=-2.231+j5}
\]

This is the principal S-plane value.

The complete set of inverse values is

\[
s=-2.231+j(5+20\pi n)
\]

where \(n\) is any integer.

## 8. Stability of Continuous-Time and Discrete-Time Systems

The stability conditions in the two domains are different in their mathematical representation.

### Continuous-Time Stability

For a continuous-time linear time-invariant system, asymptotic stability requires all poles to lie in the left-half S-plane.

\[
\boxed{\operatorname{Re}(s_i)<0}
\]

### Discrete-Time Stability

For a discrete-time linear time-invariant system, asymptotic stability requires all poles to lie strictly inside the unit circle.

\[
\boxed{|z_i|<1}
\]

The relationship

\[
z=e^{sT}
\]

shows how continuous-time exponential modes are mapped into discrete-time exponential modes.

**Important:** This pole mapping should not be confused with the complete discretization of a transfer function. The actual discrete-time model of a continuous-time plant depends on the sampling and hold mechanism, such as a zero-order hold (ZOH). The mapping of poles alone does not determine the complete discrete-time transfer function.

## 9. Important Observations

1. The S-plane is used for continuous-time system analysis.
2. The Z-plane is used for discrete-time system analysis.
3. The fundamental mapping is \(z=e^{sT}\).
4. The left-half S-plane maps inside the unit circle.
5. The imaginary axis maps onto the unit circle.
6. The right-half S-plane maps outside the unit circle.
7. The sampling period affects the magnitude and angular position of mapped poles.
8. The frequency mapping is periodic with a period of \(2\pi/T\).
9. The inverse transformation is multivalued.
10. The principal frequency range is \(-\pi/T\leq\omega\leq\pi/T\).

## 10. Summary of Important Equations

| Description | Equation |
|---|---|
| Continuous-time complex frequency | \(s=\sigma+j\omega\) |
| Discrete-time complex variable | \(z=re^{j\theta}\) |
| S-plane to Z-plane mapping | \(z=e^{sT}\) |
| Exponential mapping | \(z=e^{\sigma T}e^{j\omega T}\) |
| Magnitude relationship | \(r=e^{\sigma T}\) |
| Angular relationship | \(\theta=\omega T\pmod{2\pi}\) |
| Inverse mapping | \(s=\frac{1}{T}\ln z\) |
| Complete inverse mapping | \(s=\frac{1}{T}[\ln r+j(\theta+2\pi n)]\) |
| Stable discrete-time region | \(|z|<1\) |
| Unit circle | \(|z|=1\) |
| Unstable discrete-time region | \(|z|>1\) |
| Nyquist angular frequency | \(\omega_N=\pi/T\) |
| Nyquist frequency | \(f_N=1/(2T)\) |

---

## 11. Figures and Diagrams

The accompanying Overleaf LaTeX document contains TikZ-based diagrams illustrating:

- The continuous-time S-plane.
- The discrete-time Z-plane and unit circle.
- The mapping between the S-plane and Z-plane.
- The principal frequency strip.
- Stable, marginally stable, and unstable regions.

These diagrams are intended to help students understand the geometrical interpretation of the exponential transformation.

---

## 12. Repository Structure

A suggested repository structure is:

```text
Digital-Control-Systems-Lecture-Notes/
│
├── Chapter-3/
│   └── 3.1-S-Plane-to-Z-Plane-Mapping/
│       ├── S_Plane_to_Z_Plane_Mapping.tex
│       ├── S_Plane_to_Z_Plane_Mapping.pdf
│       └── README.md
│
└── README.md
```

## 13. Compilation Instructions

The LaTeX source uses standard LaTeX packages and can be compiled using **pdfLaTeX**.

### Option 1: Overleaf

1. Open [Overleaf](https://www.overleaf.com/).
2. Create a new blank project.
3. Upload `S_Plane_to_Z_Plane_Mapping.tex`.
4. Select pdfLaTeX as the compiler.
5. Click Recompile.
6. Download the generated PDF.

### Option 2: TeXstudio

1. Install a LaTeX distribution such as MiKTeX or TeX Live.
2. Open the `.tex` file in TeXstudio.
3. Select pdfLaTeX.
4. Compile the document.

---

## 14. References

The following standard textbooks are recommended for further study:

1. K. Ogata, *Discrete-Time Control Systems*, 2nd Edition, Prentice Hall, 1995.
2. B. C. Kuo and F. Golnaraghi, *Automatic Control Systems*, 8th Edition, Wiley, 2003.
3. K. Ogata, *Modern Control Engineering*, 5th Edition, Prentice Hall, 2010.

---

## 15. Learning Outcomes

After studying this section, students should be able to:

- Explain the relationship between the S-plane and Z-plane.
- Derive the exponential mapping \(z=e^{sT}\).
- Map continuous-time poles into the discrete-time domain.
- Identify stable and unstable regions in both planes.
- Explain the relationship between continuous-time and discrete-time frequencies.
- Understand frequency periodicity and aliasing.
- Derive the inverse Z-plane to S-plane transformation.
- Solve numerical problems involving pole mapping and inverse mapping.

---

## Author

**Er. Om Prakash Jaiswal**  
Department of Electrical Engineering  
IOE, Purwanchal Campus, Dharan  
Tribhuvan University, Nepal

---

## License

This repository is intended for educational and academic purposes. Please refer to the repository license for terms of use and redistribution.


