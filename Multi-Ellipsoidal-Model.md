# C# Library Specification: Comparative Analysis of Signal Power (Multi-Ellipsoidal Models)

## 1. Project Objective

Creation of a C# library implementing a procedure for the comparative analysis of received signal power levels. The library aims to evaluate the change in power level when an omnidirectional antenna system is replaced by a directional antenna system with defined parameters. The computational engine is based on a multi-ellipsoidal propagation model, taking into account single scatterings and reflections from three-dimensional objects.

## 2. Input Data

The spatial and environmental model requires the following parameters to be defined before starting calculations:

* **System and environment parameters:**
  * $d$ - distance between the transmitter (Tx) and receiver (Rx) expressed in meters. In the spatial model, this distance is also denoted as $D$.
  * $f$ - frequency of the propagating electromagnetic wave in $[MHz]$. Based on this, the wavelength is calculated as $\lambda=\frac{300}{f}$.
  * Wave polarization type - vertical or horizontal.
* **Power Delay Profile (PDP):**
  * An array or dictionary containing pairs: delay $\tau_n$ and the normalized power (Fractional Power) arriving with that given delay. (See Section 6: Test Data).
* **Material properties of objects (for $K$ subsets):**
  * $\epsilon_{wk}$ - relative electrical permittivity of the $k$-th object.
  * $\sigma_k$ - electrical conductivity of the $k$-th object.
* **Scattering Objects (`IScatteringObject`):**
  * A collection of interfaces representing real-world physical structures. The raw global mesh is **not** the direct input for the physical calculations. Instead, the input payload is strictly the mathematical intersection of these objects with defined $N$-ellipsoids, which yields isolated subsets ($K$ sets) of triangular spatial cells.
* **Antenna characteristics:**
  * Normalized radiation characteristic functions $g_{T0}(\theta_T,\varphi_T)$ (omnidirectional transmitting), $g_T(\theta_T,\varphi_T)$ (directional transmitting).
  * Normalized reception characteristic functions $g_0(\theta,\varphi)$ (omnidirectional receiving), $g(\theta,\varphi)$ (directional receiving). Normalization condition: $\int_\Omega|g(\theta,\varphi)|^2d\Omega=1$.

## 3. Output Data

The algorithm's execution should result in the following structures:

* $P$ - total received signal power (before applying the directional antenna characteristics).
* A compilation of the ray arrival directions $(\theta_{kl},\varphi_{kl})_n$ along with their assigned corrected power $p_{nkl}$.
* $P_0$ - total power reaching the receiving antenna, after applying the directional characteristics (the final result of the comparative analysis).

## 4. Proposed C# Data Structures (Architecture)

*Note to the code-generating model: Use the* `System.Numerics.Complex` *type for operations on reflection coefficients and* `System.Numerics.Vector3` *to represent vectors in space.*
