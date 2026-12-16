# exp_9_design_and_simulation_of_microstrip_patch_antenna

# Experiment 9 — Design and Simulation of a Microstrip Patch Antenna Using Ansys HFSS

---

## Aim

To design and simulate a rectangular microstrip patch antenna at a specified resonant frequency using Ansys HFSS, and to study its return loss, VSWR, bandwidth, gain and radiation pattern.

## Software Used

Ansys HFSS (High Frequency Structure Simulator)

---

## Theory

A **microstrip patch antenna** consists of a thin metallic patch on one side of a dielectric substrate and a ground plane on the other side. It is low profile, lightweight and easy to fabricate, making it suitable for wireless communication, radar and satellite applications.

The antenna radiates electromagnetic waves when excited through a suitable feeding technique.

### Design Equations

**1. Width of the Patch:**

$$
W = \frac{c}{2f_r}\sqrt{\frac{2}{\epsilon_r+1}}
$$

**2. Effective Dielectric Constant:**

$$
\epsilon_{reff} = \frac{\epsilon_r+1}{2}+
\frac{\epsilon_r-1}{2}
\left(1+\frac{12h}{W}\right)^{-1/2}
$$

**3. Length Extension:**

$$
\Delta L = 0.412h
\frac{(\epsilon_{reff}+0.3)(W/h+0.264)}
{(\epsilon_{reff}-0.258)(W/h+0.8)}
$$

**4. Actual Length of the Patch:**

$$
L = \frac{c}{2f_r\sqrt{\epsilon_{reff}}}-2\Delta L
$$

**5. Ground Plane Dimensions:**

$$
L_g = L+6h
$$

$$
W_g = W+6h
$$

where:

- c = Velocity of light
- f_r = Resonant frequency
- ε_r = Dielectric constant
- h = Substrate thickness
- W = Patch width
- L = Patch length

### Feeding Techniques

The microstrip patch antenna can be excited using different feeding techniques:

* **Microstrip Line Feed:** A conducting strip is connected to the patch to provide input power.
* **Coaxial Probe Feed:** A coaxial connector is used to feed the patch at a suitable impedance point.

This design uses an inset microstrip line feed for excitation.

---

## Design Specifications

**Operating Frequency:** 2.4 GHz

**Substrate Material:** FR-4

| Parameter | Value |
|---|---:|
| Resonant Frequency (f_r) | 2.4 GHz |
| Dielectric Constant (ε_r) | 4.4 |
| Substrate Height (h) | 1.6 mm |
| Wavelength (λ) | 125 mm |
| Patch Width (W) | 38.04 mm |
| Patch Length (L) | 29.44 mm |
| Ground Plane Length (L_g) | 39.04 mm |
| Ground Plane Width (W_g) | 47.64 mm |
| Feed Type | Inset Microstrip Feed |
| Feed Line Width | Approximately 3.0 mm |

*Note: These are calculated starting dimensions. The final dimensions may require optimization in HFSS.*

---

## Procedure

1. Launch Ansys HFSS and create a new project. Insert an HFSS Design with solution type Driven Modal.
2. Set the model units to millimetres (mm).
3. Create a rectangular substrate with the required dimensions and assign FR-4 material.
4. Draw the ground plane on the bottom surface of the substrate and assign Perfect E (PEC) boundary.
5. Draw the rectangular patch on the top surface of the substrate using the calculated length and width.
6. Design the inset microstrip feed line and connect it to the patch.
7. Assign a Lumped Port or Wave Port with 50 Ω impedance at the feeding section.
8. Create an air box around the antenna structure with a minimum λ/4 clearance.
9. Assign a Radiation Boundary to the outer surface of the air box.
10. Add a Solution Setup with an operating frequency of 2.4 GHz.
11. Add a frequency sweep covering the required frequency range.
12. Create a Far Field Setup using an Infinite Sphere.
13. Perform validation and run the simulation using Analyze All.
14. Plot S11, VSWR, 2-D radiation patterns and 3-D radiation patterns.
15. Observe the gain, directivity and radiation efficiency at the resonant frequency.

---

## Observations
<img width="1917" height="897" alt="image" src="https://github.com/user-attachments/assets/07a4bcad-4fc8-4d85-b929-7529c9863837" />

<img width="1623" height="661" alt="image" src="https://github.com/user-attachments/assets/38bef60b-5932-4c12-8b6a-795bd0aac8df" />

<img width="1917" height="782" alt="image" src="https://github.com/user-attachments/assets/a79d8083-218b-40f9-bf9f-41217e5ce105" />

The rectangular microstrip patch antenna was designed and simulated using Ansys HFSS at an operating frequency of 2.4 GHz.

### Simulation Results

| Parameter | Observed Value |
|---|---:|
| Resonant Frequency | 2.4 GHz |
| Return Loss (S11) | -25 dB |
| VSWR | 1.12 |
| Gain | 6.5 dBi |

### Graphs

**1. S11 vs Frequency**
<img width="1621" height="662" alt="image" src="https://github.com/user-attachments/assets/4b997a82-bed7-4740-bf5f-6b23029c29c3" />
The return loss graph shows the amount of reflected power at different frequencies. A minimum value of -25 dB indicates good impedance matching.

**2. VSWR vs Frequency**
<img width="1623" height="662" alt="image" src="https://github.com/user-attachments/assets/4826ec27-b2d7-413d-bb43-74a64b9940d9" />
The VSWR graph represents the impedance matching characteristics of the antenna. A value of 1.12 indicates good matching.

**3. 2-D E-plane and H-plane Radiation Patterns**
<img width="1620" height="657" alt="image" src="https://github.com/user-attachments/assets/43f3add5-195b-454f-bc9d-2f7617695d2a" />
The 2-D radiation patterns show the radiation characteristics of the antenna in the E-plane and H-plane.

**4. 3-D Radiation Pattern**

The 3-D radiation pattern represents the radiation distribution of the antenna in different directions.

---

## Precautions

1. Ensure the air box and radiation boundary are at least λ/4 away from the antenna structure.
2. Use a fine mesh near the feed point and patch edges for accurate simulation.
3. Verify the substrate material properties, dielectric constant and thickness.
4. Check the port impedance before analysing S11 and VSWR.
5. Validate the geometry and avoid overlapping structures before running the simulation.

---

## Result

The rectangular microstrip patch antenna was designed and simulated successfully using Ansys HFSS at a resonant frequency of **2.4 GHz**.

The observed return loss was **-25 dB**, VSWR was **1.12**, and gain was **6.5 dBi**.

---

## Conclusion

A rectangular microstrip patch antenna was successfully designed and simulated at 2.4 GHz using Ansys HFSS. The antenna characteristics were studied through return loss, VSWR, gain and radiation patterns. The obtained results indicate good impedance matching and satisfactory radiation performance of the microstrip patch antenna.
