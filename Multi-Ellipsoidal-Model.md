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

## 4. Existing C# Data Structures (Architecture)

The library is implemented in the `DiGi.Communication` assembly. Reflection coefficients use `System.Numerics.Complex`; spatial vectors use `DiGi.Geometry.Spatial.Classes.Point3D` / `Vector3D` (not `System.Numerics.Vector3`).

**Enums & delegates:**

```csharp
namespace DiGi.Communication.Enums
{
    public enum Polarization { Vertical, Horizontal }
}

namespace DiGi.Communication
{
    // Normalized antenna radiation characteristic g(theta, phi). Integral of |g|^2 over the full solid angle equals 1.
    public delegate double AntennaCharacteristic(double theta, double phi);
}
```

**Interfaces (Section 2 input contracts):**

```csharp
namespace DiGi.Communication.Interfaces
{
    public interface IAntenna : ICommunicationGuidObject
    {
        HashSet<Function>? Functions { get; }
        Point3D? Location { get; }
    }

    public interface IScatteringObject : ICommunicationGuidObject
    {
        Mesh3D? Mesh3D { get; }
        string? Reference { get; }
        double ScatteringCoefficient { get; }
    }

    public interface IScatteringProfile : ICommunicationGuidObject
    {
        IEnumerable<Scattering>? Scatterings { get; }
        bool Visible { get; }
        Point3D? Location_1 { get; }
        Point3D? Location_2 { get; }
    }

    public interface ISimpleMultipathPowerDelayProfile : IMultipathPowerDelayProfile
    {
        HashSet<double>? Delays { get; }
        double GetPower(double delay);
    }
}
```

**Input data classes:**

```csharp
namespace DiGi.Communication.Classes
{
    // epsilon_wk (RelativePermittivity) and sigma_k (Conductivity) of a scattering object
    public class MaterialProperties : SerializableObject, ICommunicationSerializableObject
    {
        public double RelativePermittivity { get; }
        public double Conductivity { get; }
    }

    // Triangular cell of the scattering-object mesh, in the model coordinate system (Tx at origin, Tx-Rx = OX, ground = XOY)
    public class MeshCell : SerializableObject, ICommunicationSerializableObject
    {
        public Point3D? Center { get; }
        public Vector3D? Normal { get; }
        public MaterialProperties? MaterialProperties { get; }
    }

    // Normalized Power Delay Profile carried by the PropagationModel: delays tau_n mapped to the normalized (fractional) powers p'_n (expected to sum to 1)
    public class SimpleMultipathPowerDelayProfile : GuidObject, ISimpleMultipathPowerDelayProfile
    {
        public HashSet<double>? Delays { get; }
        public double GetPower(double delay);
    }

    public class Antenna : GuidObject, IAntenna
    {
        public HashSet<Function>? Functions { get; }
        public Point3D? Location { get; }
    }
}
```

**Output data classes (Section 3 / Stage I-III results):**

```csharp
namespace DiGi.Communication.Classes
{
    // Contribution of a single mesh cell (l of subset k) to an ellipsoid component
    public class RayContribution : SerializableObject, ICommunicationSerializableObject
    {
        public double IncidenceAngle { get; }                   // gamma_kl [rad]
        public double ThetaTransmitter { get; }                  // theta_Tkl [rad]
        public double PhiTransmitter { get; }                    // phi_Tkl [rad]
        public double ThetaReceiver { get; }                     // theta_kl [rad]
        public double PhiReceiver { get; }                       // phi_kl [rad]
        public double TransmittingGain { get; }                  // g_T0kl [-]
        public double ReceivingGain { get; }                     // g_0kl [-]
        public Complex ReflectionCoefficient { get; }            // Gamma_kl [-]
        public Complex WeightedReflectionCoefficient { get; }    // Gamma'_kl = g_T0kl * g_0kl * Gamma_kl [-]
    }

    // Power component P_n of a single propagation ellipsoid related to delay tau_n
    public class EllipsoidComponent : SerializableObject, ICommunicationSerializableObject
    {
        public double Delay { get; }                                  // tau_n [s]
        public double SemiMajorAxis { get; }                          // a_n [m]
        public double SemiMinorAxis { get; }                          // b_n = c_n [m]
        public List<RayContribution>? RayContributions { get; }
        public Complex ReflectionCoefficientSum { get; }              // Gamma_n [-]
        public double Power { get; }                                  // P_n = |Gamma_n|^2 [-]
        public double ReferencePower { get; }                         // P'_n [-]
        public double PowerEquivalenceCoefficient { get; }            // w_Pn = P_n / P'_n [-]
        public double FractionalPower { get; }                        // p_n = P_n / P [-]
        public double MeasuredFractionalPower { get; }                // p'_n from the measured PDP [-]
        public double MappingErrorCorrectionCoefficient { get; }      // w_0n = p'_n / p_n [-]
    }

    // Ray arriving at the receiving antenna: direction (theta_kl, phi_kl) with assigned corrected power p_nkl
    public class ArrivalRay : SerializableObject, ICommunicationSerializableObject
    {
        public double Theta { get; }
        public double Phi { get; }
        public double Power { get; }
    }

    // Result of the comparative multi-ellipsoidal propagation analysis
    public class PropagationResult : SerializableObject, ICommunicationSerializableObject
    {
        public double TotalPower { get; }                          // P [-]
        public List<EllipsoidComponent>? EllipsoidComponents { get; }
        public List<ArrivalRay>? Rays { get; }
        public double DirectionalPower { get; }                    // P_0 [-]
    }
}
```

`GeometricalPropagationModel` (`DiGi.Communication.Classes`) is the orchestrating object: it holds the relations between antennas, multipath/scattering profiles, and scattering objects, and exposes `Assign`/`Update`/`Get*` methods used to build the model before running the computation described in Section 5.

## 5. Computational Scheme (Algorithm Flow)

The computational model is divided into three main stages, which must be implemented in a cascading manner. We assume a coordinate system in which the Tx-Rx direction determines the OX axis, and the earth's surface forms the XOY plane.

### Stage I: Determination of the power of components ($P_n$) from individual ellipsoids

For each local extremum (delay $\tau_n$) from the PDP profile, execute the following:

1. **Ellipsoid geometry:** Calculate the ellipsoid axis parameters. The speed of light is $c\approx3\cdot10^8\frac{m}{s}$.

$$
a_n=\frac{1}{2}(c\tau_n+d)
$$

$$
b_n=c_n=\frac{1}{2}\sqrt{c\tau_n(c\tau_n+2d)}
$$

*(Note from source: The relationship for the semi-major axis in the distance domain is given by the formula $2a_i=r_{1i}+r_{2i}=D+c\tau_i$.)*
2. **Geometric intersections:** Find the common area of the $n$-th ellipsoid with the *mesh* cells of the scattering objects.
3. **Angles of incidence:** For the determined points (centers of triangles $l$ from set $k$) connected to Tx, calculate the angle of incidence $\gamma_{kl}$ on the cell plane. The incident ray, reflected ray, and the center of the cell lie in the same plane.
4. **Reflection coefficient $\Gamma_{kl}$:**
First, calculate the complex electrical permittivity, where $\lambda=\frac{300}{f[MHz]}$:

$$
\epsilon_k'=\epsilon_{wk}-j60\lambda\sigma_k
$$

Next, calculate the complex reflection coefficient depending on the polarization:

* **Vertical:**

$$
\Gamma_{kl}=\frac{\epsilon_k'\sin\gamma_{kl}-\sqrt{\epsilon_k'-\cos^2\gamma_{kl}}}{\epsilon_k'\sin\gamma_{kl}+\sqrt{\epsilon_k'-\cos^2\gamma_{kl}}}
$$

* **Horizontal:**

$$
\Gamma_{kl}=\frac{\sin\gamma_{kl}-\sqrt{\epsilon_k'-\cos^2\gamma_{kl}}}{\sin\gamma_{kl}+\sqrt{\epsilon_k'-\cos^2\gamma_{kl}}}
$$

5. **Spherical coordinates and antenna weights:** Determine the coordinates $(\theta_{Tkl},\varphi_{Tkl})$ for the emitted rays (origin at Tx) and $(\theta_{kl},\varphi_{kl})$ for the received rays (origin at Rx). Calculate the antenna gains $g_{T0kl}$ and $g_{0kl}$.
6. **Weighted reflection coefficient:**

$$
\Gamma_{kl}'=g_{T0kl}\cdot g_{0kl}\cdot\Gamma_{kl}
$$

*(Source)*
7. **Component power:** Sum the coefficients in the complex number domain for the entire ellipsoid, and then calculate the power:

$$
\Gamma_n=\sum_{k=1}^{K_n}\sum_{l=1}^{L_k}\Gamma_{kl}'
$$

$$
P_n=|\Gamma_n|^2
$$

### Stage II: Assigning power levels to incoming rays

Correction of object mapping errors and mapping energy to individual rays:

1. **Reference powers and equivalence coefficient:**  
   Calculate the sum of squared moduli:

$$
P_n'=\sum_{k=1}^{K_n}\sum_{l=1}^{L_k}|\Gamma_{kl}'|^2
$$

Calculate the power equivalence coefficient:

$$
w_{Pn}=\frac{P_n}{P_n'}
$$

2. **Total power and normalization:**  
   Total power $P=\sum_{n=1}^NP_n$.  
   The normalized power from the model is $p_n=\frac{P_n}{P}$. *(Condition: $\sum p_n=1$)*.
3. **Correction with PDP data:**  
   Retrieve the $p_n'$ value directly from the normalized Power Delay Profile: $p_n'=PDP(\tau_n)$.  
   Calculate the correction coefficient for ray scattering object mapping errors:

$$
w_{0n}=\frac{p_n'}{p_n}
$$

4. **Power assignment to the ray:**  
   Assign the final power to each ray with direction $(\theta_{kl},\varphi_{kl})_n$:

$$
p_{nkl}=\frac{w_{0n}w_{Pn}g_{T0kl}g_{0kl}}{P}\cdot|\Gamma_{kl}|^2
$$

*(Validation: the sum of all $p_{nkl}$ must equal 1).*

### Stage III: Comparative Antenna Analysis (Omnidirectional vs Directional)

1. **Angular distribution (omnidirectional antenna):** Create a power distribution function $p_0(\theta_{kl},\varphi_{kl})$ based on the $p_{nkl}$ values collected in Stage II.
2. **Directional antenna gain:** Determine the gain $G_{kl}$ for each direction:

$$
G_{kl}=\frac{g(\theta_{kl},\varphi_{kl})}{g_0(\theta_{kl},\varphi_{kl})}
$$

3. **Gain application:** Determine the new power distribution for the directional antenna:

$$
p(\theta_{kl},\varphi_{kl})=G_{kl}\cdot p_0(\theta_{kl},\varphi_{kl})
$$

4. **Final result:** Total power received by the directional antenna:

$$
P_0=\sum_{(\theta_{kl},\varphi_{kl})}p(\theta_{kl},\varphi_{kl})
$$

## 6. Test / Reference Data (PDP Profiles)

For the library to be tested (i.e., unit tests), sample arrays representing the normalized Power Delay Profile (Fractional Power delay profiles) must be provided. Below are structured values derived from macrocellular measurements for urban environments ("Typical Urban" and "Bad Urban").

**Typical Urban**:

| Delay $\tau$ \[$\mu s$\] | Normalized Power ($p_n'$) |
|--------------------------|---------------------------|
| 0.0                      | 0.092                     |
| 0.1                      | 0.115                     |
| 0.3                      | 0.231                     |
| 0.5                      | 0.127                     |
| 0.8                      | 0.115                     |
| 1.1                      | 0.074                     |
| 1.3                      | 0.046                     |
| 1.7                      | 0.074                     |
| 2.3                      | 0.051                     |
| 3.1                      | 0.032                     |
| 3.2                      | 0.018                     |
| 5.0                      | 0.025                     |

**Bad Urban**:

| Delay $\tau$ \[$\mu s$\] | Normalized Power ($p_n'$) |
|--------------------------|---------------------------|
| 0.0                      | 0.033                     |
| 0.1                      | 0.089                     |
| 0.3                      | 0.141                     |
| 0.7                      | 0.194                     |
| 1.6                      | 0.114                     |
| 2.2                      | 0.052                     |
| 3.1                      | 0.035                     |
| 5.0                      | 0.140                     |
| 6.0                      | 0.136                     |
| 7.2                      | 0.041                     |
| 8.1                      | 0.019                     |
| 10.0                     | 0.006                     |

*(Note to the developer: The above data should be implemented as static collections in the engine testing class - a so-called Mock/Fixture).*
