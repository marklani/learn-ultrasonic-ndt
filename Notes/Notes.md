
## Table of Contents

* [CHAPTER 1: GENERAL KNOWLEDGE](#chapter-1-general-knowledge)
  * [Summary](#summary)
  * [1. Basic Principles & Methods of NDT](#1-basic-principles--methods-of-ndt)
  * [2. Physical and Mechanical Properties of Materials](#2-physical-and-mechanical-properties-of-materials)
  * [3. Processing Methods & Discontinuities](#3-processing-methods--discontinuities)
  * [4. In-Service Degradation & Failure](#4-in-service-degradation--failure)
  * [5. Quality, Standardization, & Certification Levels](#5-quality-standardization--certification-levels)
* [CHAPTER 2: TERMINOLOGY, PHYSICAL PRINCIPLES AND FUNDAMENTALS OF ULTRASONICS](#chapter-2-terminology-physical-principles-and-fundamentals-of-ultrasonics)
  * [Summary](#summary-1)
  * [1. Nature and Parameters of Ultrasonic Waves](#1-nature-and-parameters-of-ultrasonic-waves)
  * [2. Wave Propagation Modes](#2-wave-propagation-modes)
  * [3. Normal Incidence (Reflection & Transmission)](#3-normal-incidence-reflection--transmission)
  * [4. Oblique Incidence and Snell's Law](#4-oblique-incidence-and-snells-law)
  * [5. Piezoelectric Effect & Transducers](#5-piezoelectric-effect--transducers)
  * [6. Ultrasonic Beam Structure](#6-ultrasonic-beam-structure)
  * [7. Sound Attenuation](#7-sound-attenuation)
* [CHAPTER 3: BASIC ULTRASONIC TESTING TECHNIQUES AND THEIR LIMITATIONS](#chapter-3-basic-ultrasonic-testing-techniques-and-their-limitations)
  * [Summary](#summary-2)
  * [1. Primary Ultrasonic Test Methods](#1-primary-ultrasonic-test-methods)
  * [2. Sensor Construction and Design Components](#2-sensor-construction-and-design-components)
  * [3. Probe Configurations & Functional Types](#3-probe-configurations--functional-types)
  * [4. Special Testing Configurations](#4-special-testing-configurations)
* [CHAPTER 4: ULTRASONIC EQUIPMENT AND ACCESSORIES](#chapter-4-ultrasonic-equipment-and-accessories)
  * [Summary](#summary-3)
  * [1. Functional Architecture of Flaw Detectors](#1-functional-architecture-of-flaw-detectors)
  * [2. Equipment Characteristics and Performance Parameters](#2-equipment-characteristics-and-performance-parameters)
  * [3. Data Presentation Formats](#3-data-presentation-formats)
* [CHAPTER 5: CALIBRATION OF THE TESTING SYSTEM](#chapter-5-calibration-of-the-testing-system)
  * [Summary](#summary-4)
  * [1. Calibration Objectives & Reference Blocks](#1-calibration-objectives--reference-blocks)
  * [2. Equipment Performance Checks](#2-equipment-performance-checks)
  * [3. Angle Probe Calibration Procedures](#3-angle-probe-calibration-procedures)
  * [4. Compensation for Attenuation and Divergence](#4-compensation-for-attenuation-and-divergence)
* [CHAPTER 6: SPECIFIC APPLICATIONS](#chapter-6-specific-applications)
  * [Summary](#summary-5)
  * [1. Inspection of Castings](#1-inspection-of-castings)
  * [2. Inspection of Welds](#2-inspection-of-welds)
  * [3. Rolled and Forged Products](#3-rolled-and-forged-products)
  * [4. Non-Metallic Materials and Advanced Composites](#4-non-metallic-materials-and-advanced-composites)
* [CHAPTER 7: CODES, STANDARDS, SPECIFICATIONS AND PROCEDURES](#chapter-7-codes-standards-specifications-and-procedures)
  * [Summary](#summary-6)
  * [1. Hierarchy of Technical Documentation](#1-hierarchy-of-technical-documentation)
  * [2. Major Standardization Organizations](#2-major-standardization-organizations)
  * [3. ASME Section V Code Architecture](#3-asme-section-v-code-architecture)
  * [4. Essential Elements of a Written NDT Procedure](#4-essential-elements-of-a-written-ndt-procedure)
* [CHAPTER 8: RECORDING AND EVALUATION OF TEST RESULTS](#chapter-8-recording-and-evaluation-of-test-results)
  * [Summary](#summary-7)
  * [1. Defect Characterization & Flaw Sizing Methods](#1-defect-characterization--flaw-sizing-methods)
  * [2. Ultrasonic Signatures for Defect Classification](#2-ultrasonic-signatures-for-defect-classification)
  * [3. Code Acceptance/Rejection Threshold Comparison](#3-code-acceptancerejection-threshold-comparison)
  * [4. Test Reports & Documentation](#4-test-reports--documentation)
* [CHAPTER 9: SPECIAL TECHNIQUES](#chapter-9-special-techniques)
  * [Summary](#summary-8)
  * [1. Phased Array Ultrasonic Testing (PAUT)](#1-phased-array-ultrasonic-testing-paut)
  * [2. Time of Flight Diffraction (TOFD)](#2-time-of-flight-diffraction-tofd)
  * [3. Ultrasonic Guided Wave Testing (GWUT)](#3-ultrasonic-guided-wave-testing-gwut)
  * [4. Non-Contact Ultrasonic Techniques](#4-non-contact-ultrasonic-techniques)
  * [5. Advanced Imaging and Data Processing](#5-advanced-imaging-and-data-processing)

# CHAPTER 1: GENERAL KNOWLEDGE

## Summary

Chapter 1 provides the foundational knowledge required for Non-Destructive Testing (NDT) personnel, covering the core principles of NDT, material properties, manufacturing/processing discontinuities, in-service degradation mechanisms, and quality assurance principles.

### 1. Basic Principles & Methods of NDT

NDT monitors quality across raw materials, manufacturing/fabrication, finished products, and in-service inspection, increasing safety/reliability while reducing scrap and cost.

* **Visual Testing (VT):** Evaluates surface conditions, alignment, shape, and leakage. Uses borescopes, fiber optics, magnifiers, and mirrors. *Limitations:* Surface-only detection, eye fatigue/resolution limits.


* **Liquid Penetrant Testing (PT):** Detects surface-breaking flaws in non-porous materials via capillary action using visible or fluorescent dyes (water-washable, post-emulsifiable, or solvent-removable).
* **Magnetic Particle Testing (MT):** Detects surface and near-surface flaws in ferromagnetic materials using magnetic flux leakage that attracts fine magnetic particles.
* **Eddy Current Testing (ET):** Uses electromagnetic induction in conductive materials to detect surface/subsurface flaws, measure coating/wall thickness, and sort alloys. Limited by a skin-depth penetration (~8 mm max).
* **Radiographic Testing (RT):** Uses penetrating X-rays or gamma rays ($Co-60$, $Ir-192$) to capture differential absorption density shadows on film or digital detectors. High health hazard requiring radiation safety.
* **Ultrasonic Testing (UT):** Introduces high-frequency sound waves (0.5 to 20 MHz) to detect deep internal flaws (up to 7–8 m in steel) and measure thickness via pulse-echo or transmission energy loss.

```
┌─────────────────────────────────────────────────────────┐
│                     NDT METHODS                         │
├───────────────────┬─────────────────┬───────────────────┤
│    Surface Only   │ Surface/Near    │   Volumetric      │
├───────────────────┼─────────────────┼───────────────────┤
│ • Visual (VT)     │ • Magnetic (MT) │ • Radiography (RT)│
│ • Penetrant (PT)  │ • Eddy Current  │ • Ultrasonic (UT) │
│                   │   (ET, ~8mm)    │                   │
└───────────────────┴─────────────────┴───────────────────┘

```

### 2. Physical and Mechanical Properties of Materials

* **Elasticity vs. Plasticity:** Elasticity is the ability to strain under load and return to original shape within the proportional limit (Hooke's Law). Plasticity represents permanent deformation past the yield point. Modulus of elasticity (stiffness slope) varies inversely with temperature but is independent of heat treatment/microstructure.
* **Strength & Hardness:** Tensile strength ($\text{Maximum Load} / \text{Original Area}$). Hardness measures deformation/penetration resistance (Rockwell, Brinell, Vickers). Tensile strength generally scales with Brinell/Rockwell hardness.
* **Ductility, Malleability, Brittleness:** Ductility is plastic deformation under tension (% elongation, % area reduction). Malleability is deformation under compression. Brittleness is fracture without plastic deformation.
* **Notch Toughness:** Resistance to rupture from sudden impact loads in the presence of a stress raiser (notch).
* **Crystal Structures:**
* *Body-Centered Cubic (BCC):* Hard, strong (e.g., $\alpha$-iron/ferrite below $723^\circ\text{C}$, Cr, Mo, W).
* *Face-Centered Cubic (FCC):* Ductile (e.g., $\gamma$-iron/austenite from $910^\circ\text{C}$ to $1400^\circ\text{C}$, Al, Cu, Ni, Au).
* *Hexagonal Close-Packed (HCP):* Work-hardens readily (e.g., Zn, Cd, Mg, Ti).


* **Iron-Carbon Phase Diagram:** Ferrite (BCC $\alpha$-Fe, dissolves max 0.025% C); Austenite (FCC $\gamma$-Fe, dissolves up to 2.0% C); Cementite ($Fe_3C$, hard intermetallic compound); Pearlite (lamellar mixture of ferrite + cementite formed at $723^\circ\text{C}$ / $1333^\circ\text{F}$). Rapid quenching suppresses pearlite to form Bainite or Martensite (the hardest phase).

### 3. Processing Methods & Discontinuities

* **Ingot & Sand/Die/Centrifugal/Investment Casting:** Discontinuities include pipe, blowholes, gas porosity, non-metallic inclusions, shrinkage voids, sponginess, hot tears (ragged thermal contraction cracks), cold shuts (failure of two streams to fuse), and unfused chaplets.
* **Powder Metallurgy:** Blending powders, compaction/pressing, and sintering at elevated temperatures below melting point. Finished via coining, machining, or oil/metal impregnation.
* **Welding Processes & Positions:** Joints include Butt, Lap, Corner, T, and Edge. Weld positions:
* *Plate:* 1G (flat), 2G (horizontal), 3G (vertical), 4G (overhead).
* *Pipe:* 1G (rolled horizontal), 2G (fixed vertical), 5G (fixed horizontal), 6G (inclined fixed $45^\circ\pm5^\circ$).


* **Forming Processes:** Forging, rolling, extrusion, drawing, and spinning. Defects include laps, seams, bursts, laminations, flash line cracks, and center bursts.

### 4. In-Service Degradation & Failure

Discontinuities develop under operational environment: Fatigue cracks (from cyclic stresses at stress raisers), Stress Corrosion Cracking (SCC), creep rupture, erosion, and hydrogen embrittlement.

### 5. Quality, Standardization, & Certification Levels

* **Level 1:** Authorized to set up equipment, perform tests, and record/report results per written instructions under supervision. Cannot select methods/techniques or evaluate results independently.
* **Level 2:** Authorized to select NDT techniques, translate codes/standards into practical instructions, calibrate equipment, perform/supervise inspections, evaluate results against standards, and report findings.
* **Level 3:** Fully qualified to direct testing operations, assume technical responsibility for facilities, establish/approve procedures, interpret codes, and designate test methods.

---

# CHAPTER 2: TERMINOLOGY, PHYSICAL PRINCIPLES AND FUNDAMENTALS OF ULTRASONICS

## Summary

Chapter 2 covers the wave physics, elastic wave propagation modes, boundary acoustic behaviors, probe physics, and beam propagation characteristics essential to ultrasonic testing.

### 1. Nature and Parameters of Ultrasonic Waves

Ultrasonic waves are mechanical elastic vibrations propagating through continuous media at frequencies above human hearing ($>20\text{ kHz}$).

* **Frequency ($f$):** Number of cycles per second ($\text{Hz}$).
* **Velocity ($c$):** Speed of sound propagation, determined entirely by material density ($\rho$) and elastic moduli. Independent of frequency.
* **Wavelength ($\lambda$):** Spatial length of one full cycle:

$$\lambda = \frac{c}{f}$$


* **Acoustic Impedance ($Z$):** Resistance of a medium to sound propagation:

$$Z = \rho \cdot c \quad \left[\text{kg}/(\text{m}^2\cdot\text{s})\text{ or Rayl}\right]$$


* **Acoustic Pressure ($p$) & Intensity ($I$):** $I$ is proportional to $p^2$ and inversely proportional to $Z$ ($I \propto p^2/Z$).

### 2. Wave Propagation Modes

* **Longitudinal / Compressional Waves ($L$-waves):** Particle displacement is **parallel** to wave propagation direction. Can travel through solids, liquids, and gases. Has the highest velocity in a given material.
* **Transverse / Shear Waves ($S$-waves):** Particle displacement is **perpendicular** to wave propagation direction. Travels **only through solids** (liquids/gases cannot sustain shear). Velocity $c_S \approx 0.5 \cdot c_L$.
* **Surface / Rayleigh Waves:** Elliptical particle motion near the material surface. Penetration depth is approximately $1\lambda$. Velocity $c_R \approx 0.9 \cdot c_S$.
* **Plate / Lamb Waves:** Propagate in thin plates where thickness $d \approx \lambda$. Divided into **Symmetrical** and **Asymmetrical** mode complex vibration patterns.

```
Mode Comparison in Steel (approximate velocities):
────────────────────────────────────────────────────────────────
Longitudinal (c_L)  │ ~5900 m/s  │ Fast, solids/liquids/gases
Transverse (c_S)    │ ~3200 m/s  │ Medium, solids only (~0.5*c_L)
Rayleigh (c_R)      │ ~2900 m/s  │ Slow, surface (~0.9*c_S)
────────────────────────────────────────────────────────────────

```

### 3. Normal Incidence (Reflection & Transmission)

At a perpendicular boundary ($0^\circ$) between Medium 1 ($Z_1$) and Medium 2 ($Z_2$):

* **Acoustic Pressure Reflection Coefficient ($R$):**

$$R = \frac{Z_2 - Z_1}{Z_2 + Z_1}$$


* **Acoustic Pressure Transmission Coefficient ($T$):**

$$T = \frac{2 Z_2}{Z_2 + Z_1}$$


* Note: $R + 1 = T$ for sound pressure; Energy conservation applies to sound intensity/power coefficients ($R_I + T_I = 1$). High impedance mismatch (e.g., Steel/Air) causes near 100% reflection ($R \approx -1$).

### 4. Oblique Incidence and Snell's Law

When a wave hits an interface at an angle, mode conversion occurs (splitting into reflected/refracted $L$- and $S$-waves).


$$\frac{\sin\alpha_1}{c_{L1}} = \frac{\sin\alpha_{R1}}{c_{L1}} = \frac{\sin\beta_{R1}}{c_{S1}} = \frac{\sin\alpha_2}{c_{L2}} = \frac{\sin\beta_2}{c_{S2}}$$


Where $\alpha_1$ is incident angle, $\alpha_2$ is refracted $L$-wave angle, and $\beta_2$ is refracted $S$-wave angle.

* **1st Critical Angle ($\alpha_{cr1}$):** Incident angle causing the refracted longitudinal wave in Medium 2 to reach $90^\circ$ ($\sin\alpha_{cr1} = c_{L1} / c_{L2}$).
* **2nd Critical Angle ($\alpha_{cr2}$):** Incident angle causing the refracted shear wave in Medium 2 to reach $90^\circ$ ($\sin\alpha_{cr2} = c_{L1} / c_{S2}$).
* **Angle Probe Range:** Incident angles between $\alpha_{cr1}$ and $\alpha_{cr2}$ create a pure shear wave ($S$-wave) inspection beam in the test part. Angles exceeding $\alpha_{cr2}$ generate surface Rayleigh waves.

### 5. Piezoelectric Effect & Transducers

* **Direct Piezoelectric Effect:** Mechanical strain/pressure applied to crystal generates an electric charge (used in reception).
* **Converse Piezoelectric Effect:** Applied alternating electric voltage causes crystal lattice mechanical expansion/contraction (used in transmission).
* **Materials:** Quartz (natural, durable), Barium Titanate ($BaTiO_3$), Lead Zirconate Titanate (PZT, most common, high efficiency), Lithium Sulfate (best receiver), Polymer/Piezocomposites (broadband, low acoustic impedance).

### 6. Ultrasonic Beam Structure

A sound beam emitted by a flat circular transducer is divided into two distinct zones:

* **Near Field / Fresnel Zone ($N$ or $N_0$):** Characterized by high acoustic pressure fluctuations due to wave interference. Flaw sizing/evaluation inside $N$ is unreliable.

$$N = \frac{D^2 f}{4 c} = \frac{D^2}{4 \lambda}$$



*(where $D$ = transducer diameter)*.
* **Far Field / Fraunhofer Zone:** Beyond distance $N$. Acoustic intensity decays exponentially with distance following a smooth profile. Beam diverges at half-angle ($\gamma$ or $\theta/2$):

$$\sin\gamma = k \cdot \frac{\lambda}{D} = k \cdot \frac{c}{f D}$$



*(where $k = 1.22$ for beam edge/zero pressure, $k = 1.08$ for $-6\text{ dB}$, $k = 0.51$ for $-20\text{ dB}$ limit)*.

### 7. Sound Attenuation

Decrease in acoustic pressure/intensity as sound propagates through a medium.


$$\text{Attenuation } (\alpha) = \text{Absorption} + \text{Scattering}$$

* **Absorption:** Conversion of sound energy into heat (viscous damping, thermal conduction).
* **Scattering:** Reflection of sound in random directions by grain boundaries, inclusions, or second phases. Increases drastically when grain size approaches $\lambda$. Expressed in $\text{dB/mm}$ or $\text{dB/m}$.

---

# CHAPTER 3: BASIC ULTRASONIC TESTING TECHNIQUES AND THEIR LIMITATIONS

## Summary

Chapter 3 reviews primary inspection modes (Through-Transmission, Pulse-Echo, Resonance), transducer components/designs, probe categories, and specialized scan configuration techniques.

### 1. Primary Ultrasonic Test Methods

* **Through-Transmission Method:** Employs separate transmitting and receiving probes on opposite sides of the part. Detects flaws by monitoring the reduction or total drop in transmitted signal amplitude. *Advantages:* No dead zone; ideal for coarse-grained/attenuative materials. *Limitations:* Gives no defect depth/distance information; requires double-sided access.
* **Pulse-Echo Method:** Employs a single transducer (or dual transmit-receive pair in one housing) to send pulses and receive reflected echo signals from internal discontinuities or backwall boundaries. *Advantages:* Requires single-sided access; yields precise flaw location, depth, and amplitude sizing data. *Limitations:* Subject to probe dead zone limitations near the entry surface.
* **Resonance Method:** Uses continuous variable frequency sound waves. Resonance occurs when part thickness $d = n \cdot (\lambda/2)$. Used for high-precision thickness measurement of thin sheets or bond evaluation.

```
Through-Transmission vs. Pulse-Echo Setup:
Through-Transmission:  [Tx Probe] ──>  | Object (Flaw) |  ──> [Rx Probe]
Pulse-Echo:           [Tx/Rx Probe] ⇄  | Object (Flaw) |

```

### 2. Sensor Construction and Design Components

A standard piezoelectric transducer unit contains:

1. **Piezoelectric Element:** Converts electrical pulses to mechanical sound waves and vice versa.
2. **Backing Material:** Damps the crystal vibration after excitation to produce short ring-down pulse durations (improves axial/axial-depth resolution). High acoustic impedance backing yields high damping/resolution (broadband); light backing yields narrow bandwidth/high power.
3. **Matching Layer:** Quarter-wavelength ($\lambda/4$) transformer layer designed to optimize acoustic energy transfer between crystal and test material.
4. **Protective Face Plate & Housing:** Protects element against mechanical wear, corrosion, and electrical shielding.

### 3. Probe Configurations & Functional Types

* **Single-Crystal Normal Beam Probes:** Produces $L$-waves entering normal ($90^\circ$) to the surface. Has a single "dead zone" region right under the pulse where near-surface flaws are hidden.
* **Twin-Crystal (Dual / TR) Normal Probes:** Features separate transmitter and receiver crystals angled slightly inward (roof angle / pseudo-focus). Prevents crosstalk via an acoustic barrier. Eliminates single-element main bang ring-down dead zone, allowing detection of near-surface flaws and thin wall measurement.
* **Focused Probes:** Uses curved piezoelectric elements or acoustic lenses to converge the sound beam to a focal spot. Boosts signal-to-noise ratio, lateral resolution, and defect sensitivity within the focal zone.
* **Angle Beam Probes:** Employs a plastic wedge (lucite/perspex) to introduce longitudinal sound into the part at an angle exceeding $\alpha_{cr1}$, creating a pure refracted shear wave ($45^\circ$, $60^\circ$, $70^\circ$) inside steel parts.

### 4. Special Testing Configurations

* **Tandem Technique:** Uses two angle probes facing the same direction in line to detect vertically oriented planar defects (e.g., lack of side-wall fusion in thick welds) where reflected specular energy escapes a single probe.
* **Surface Wave (Rayleigh) Technique:** Angle probe configured past $\alpha_{cr2}$ to direct surface waves that follow part surface contours. Detects minute surface cracks.
* **Immersion Testing Technique:** Part and probe are submerged in a fluid couplant (water). Eliminates direct probe contact wear, ensures uniform coupling, and enables rapid automated scanning.

---

# CHAPTER 4: ULTRASONIC EQUIPMENT AND ACCESSORIES

## Summary

Chapter 4 details the electronic structure, architecture, amplifier performance criteria, signal presentation representations (A-scan, B-scan, C-scan), and data recording instruments used in ultrasonic flaw detectors.

### 1. Functional Architecture of Flaw Detectors

An ultrasonic flaw detector contains six primary sub-units:

1. **Clock / Synchronizer (Timer):** Triggers periodic voltage pulses to synchronize timing across the system.
2. **Pulser / Transmitter:** Converts sync signals into high-voltage spikes/square pulses to drive the piezoelectric crystal.
3. **Receiver / Amplifier:** Amplifies microvolt-level return signals from the transducer via Gain controls ($\text{dB}$).
4. **Sweep Generator (Time Base Generator):** Generates a linear ramp voltage synchronized with time to drive horizontal display deflection.
5. **Display (CRT / Digital Screen):** Visualizes signal echoes on calibrated horizontal (time/distance) and vertical (amplitude) axes.
6. **Power Supply:** Supplies stabilized operating voltages.

```
┌───────────────────────────────────────────────────────────┐
│              FLAW DETECTOR BLOCK DIAGRAM                  │
│                                                           │
│ ┌──────────────┐   Sync    ┌───────────────┐              │
│ │ Synchronizer ├──────────>│ Sweep Generator────────────┐ │
│ └──────┬───────┘           └───────────────┘            │ │
│        │ Sync                                           │ │
│        v                                                v │
│ ┌──────────────┐           ┌───────────────┐     ┌──────┴┐│
│ │    Pulser    │           │ Amplifier/Rx  ├────>│ Display││
│ └──────┬───────┘           └───────▲───────┘     └──────┬┘│
│        │ Pulse                     │ Echo               │ │
│        └──────────>┌───────┐───────┘                    │ │
│                    │ Transd│<───────────────────────────┘ │
│                    └───────┘                              │
└───────────────────────────────────────────────────────────┘

```

### 2. Equipment Characteristics and Performance Parameters

* **Vertical Linearity:** The relationship between incoming echo acoustic pressure and displayed screen signal height. Must remain linear across $20\%\text{--}80\%$ (or $90\%$) Full Screen Height (FSH) within specified tolerance limits.
* **Horizontal Linearity:** Proportionality between sound travel time/distance and signal displacement along the horizontal baseline axis.
* **Amplifier Gain Control:** Calibrated strictly in Decibels ($\text{dB}$):

$$\Delta \text{Gain (dB)} = 20 \log_{10} \left( \frac{A_2}{A_1} \right)$$



*(A ratio of 2:1 amplitude change corresponds to $6\text{ dB}$; a ratio of 10:1 corresponds to $20\text{ dB}$; a ratio of 100:1 corresponds to $40\text{ dB}$)*.
* **Resolving Power (Resolution):** Ability of the system to separate two adjacent echoes in close proximity (axial/depth resolution along beam axis; lateral resolution perpendicular to beam axis). Higher frequency and high damping improve resolution.
* **Dead Zone:** The depth zone directly beneath the front entry surface where flaws cannot be distinguished from the trailing edge of the initial main bang pulse.

### 3. Data Presentation Formats

* **A-Scan Presentation:** A 1D plot displaying signal **time of flight / distance on the horizontal axis** versus **echo amplitude (%) on the vertical axis**.
* **B-Scan Presentation:** A 2D cross-sectional profile view showing depth along the vertical axis versus probe position/distance along the scanning line on the horizontal axis.
* **C-Scan Presentation:** A 2D plan / top-view map showing probe horizontal ($X, Y$) position coordinates with flaw signals gated at specific depth thresholds displayed as color intensity maps.

---

# CHAPTER 5: CALIBRATION OF THE TESTING SYSTEM

## Summary

Chapter 5 focuses on testing system calibration, standardized test blocks (IIW V1, V2, ASME, ASTM), amplifier/screen linearity verification, range calibration, and distance-amplitude correction methods (DAC/DGS).

### 1. Calibration Objectives & Reference Blocks

Calibration standardizes the time-base screen range, adjusts test sensitivity, and compensates for attenuation.

* **IIW V1 Block (Calibration Block No. 1):** Steel block featuring a $100\text{ mm}$ radius arc, $1.5\text{ mm}$ side-drilled hole (SDH), $50\text{ mm}$ reference hole, plastic insert, and notch. Used for probe index point location, refracted angle verification, normal beam range/sensitivity calibration, and linearity checks.
* **Miniature Angle-Beam V2 Block:** Compact portable block featuring $25\text{ mm}$ and $50\text{ mm}$ concentric radii. Used for rapid field calibration of angle beam probe index points and delay/range settings.
* **ASME Reference Blocks:** Feature flat-bottom holes (FBH) or specific side-drilled holes (SDH) drilled at specific depths in sections matched to part thickness.
* **ASTM Area-Amplitude & Distance-Amplitude Blocks:**
* *Area-Amplitude:* Sets of blocks with varying FBH diameters at a constant depth to verify linearity of echo amplitude versus flaw area.
* *Distance-Amplitude:* Sets of blocks with identical FBH diameters set at varying metal distance paths to compensate for beam attenuation and divergence.



```
Common Calibration Blocks:
• IIW V1 Block: Range calibration, Probe Index Point (Exit point), Angle verification.
• V2 Block: Compact field calibration for angle probes (25mm / 50mm radii).
• ASME Block: SDHs for building DAC curves for weld inspection.
• ASTM Sets: Area-amplitude (FBH diameter evaluation) and Distance-amplitude (attenuation).

```

### 2. Equipment Performance Checks

* **Horizontal Linearity Verification:** Verify screen echo spacing accuracy across 5 to 10 backwall reflections on a parallel block.
* **Screen Height Linearity Verification:** Verify amplitude ratio constancy across screen heights from $20\%$ to $100\%$ FSH using a $2:1$ ($6\text{ dB}$) step change.
* **Amplifier Linearity Verification:** Compare input attenuator $\text{dB}$ changes against observed output amplitude changes.

### 3. Angle Probe Calibration Procedures

1. **Probe Index (Exit Point) Determination:** Position probe on the IIW block's $100\text{ mm}$ radius curve. Peak the reflection signal; the mark on the probe body aligning with the engraved block center represents the exact beam exit index.
2. **Refracted Angle ($\beta$) Verification:** Aim probe beam towards the IIW $50\text{ mm}$ hole or target arc. Peak signal amplitude and read the actual beam exit angle from the block scale.
3. **Time-Base Range Calibration:** Adjust delay and range parameters on known step radii ($25\text{ mm}, 100\text{ mm}$) to map full-scale range directly in sound path distance ($S$).

### 4. Compensation for Attenuation and Divergence

* **Distance Amplitude Correction (DAC):** A curve plotted across equal-sized reference reflectors (e.g., SDHs) located at varying depths. Signals falling above the DAC curve exceed the reference threshold regardless of depth.
* **DGS / AVG System:** Distance-Gain-Size diagram comparing reflector signal amplitude to equivalent ideal flat-bottom hole sizes ($EFH$) mathematically, removing the need for multi-hole test blocks.
* **Couplant Requirements:** Liquids (water, oil, grease, cellulose paste) displace air gaps between probe and specimen face. Surface roughness transfer correction factors must be measured and added in $\text{dB}$.

---

# CHAPTER 6: SPECIFIC APPLICATIONS

## Summary

Chapter 6 details practical procedures for inspecting various engineering components, including castings, welds, rolled products, forgings, non-metallic materials, and composites.

### 1. Inspection of Castings

* **Cast Microstructure Challenges:** Coarse grains and dendritic structures cause severe sound scattering, beam attenuation, and high grass/noise levels.
* **Technique:** Use low frequencies ($0.5\text{--}2.25\text{ MHz}$) and longitudinal wave probes. Twin-crystal probes are preferred for thin cast walls.
* **Target Defects:** Shrinkage cavities, porosity, gas blowholes, inclusions, cold shuts, and hot tears.

### 2. Inspection of Welds

* **Lamination Screening:** Prior to angle-beam weld inspection, the base metal adjacent to the weld joint (scan zone) **must be scanned using a normal beam probe** to detect laminations or inclusions that would block/redirect the angle beam.
* **Angle Beam Scanning Mechanics:**
* *Skip Distance ($S$):*

$$S = 2 \cdot t \cdot \tan\beta$$



*(where $t = \text{plate thickness}$, $\beta = \text{refracted probe angle}$)*.
* *Sound Path Length ($W$):*
* Full-skip sound path to bottom surface: $W_{1/2} = \frac{t}{\cos\beta}$.
* Full-skip sound path to top surface: $W_1 = \frac{2t}{\cos\beta}$.




* **Scan Motion:** Traverse movement (back and forth across skip distance), rastering/swivelling (slight oscillation $\pm15^\circ$ to detect misoriented flaws), and longitudinal scanning parallel to weld axis.
* **Weld Geometry Types:** T-welds, nozzle joints, and circumferential butt welds require contoured wedges or specialized tandem setups.

```
Angle Beam Weld Scanning Geometry:
            Probe Angle β
             \
  Top Surface ──\──────────────────────── Standard Skip Distance (S) 
                \                     /   S = 2 * t * tan(β)
                 \                   /
  Bottom Surface  \─────────────────/  <-- Half-skip Reflection Point
                    Thickness (t)

```

### 3. Rolled and Forged Products

* **Rolled Products (Plates, Sheets, Strips):** Primary defect is **laminations** (flattened inclusions parallel to plate surface). Inspected using normal beam longitudinal probes (straight beam pulse-echo or through-transmission).
* **Forged Workpieces:** Forging homogenizes grain structure, improving sound penetrability. Target defects: internal forging bursts, flakes (hydrogen hairline cracks), piping, center voids, and seams. Evaluated using normal beam straight scan from orthogonal directions or angle beam scans on cylindrical forgings.

### 4. Non-Metallic Materials and Advanced Composites

* **Concrete & Ceramics:** High attenuation and inhomogeneous structures require low frequencies ($20\text{ kHz to }500\text{ kHz}$) and specialized pitch-catch methods.
* **Fiber-Reinforced Composites (GFRP, CFRP):** Anisotropic materials prone to delaminations, matrix cracking, fiber breakage, and disbonds. Inspected using high-frequency immersion C-scan, dual-crystal high-resolution probes, or air-coupled ultrasound.

---

# CHAPTER 7: CODES, STANDARDS, SPECIFICATIONS AND PROCEDURES

## Summary

Chapter 7 introduces regulatory frameworks, international standards bodies, structural design codes (ASME, AWS, API), and the technical steps required to create formal NDT procedures.

### 1. Hierarchy of Technical Documentation

* **Standard:** A overarching document established by consensus providing rules, guidelines, or characteristics for activities.
* **Code:** A body of laws or regulations adopted by a governmental body or enforcing organization that dictates mandatory compliance (e.g., ASME Boiler and Pressure Vessel Code).
* **Specification:** A document detailing explicit requirements that a product, material, or process must meet.
* **Procedure:** A step-by-step written instruction describing how to perform a specific NDT examination in accordance with applicable codes/standards.

### 2. Major Standardization Organizations

* **ISO:** International Organization for Standardization.
* **ASME:** American Society of Mechanical Engineers (e.g., Section V for NDT methodology, Section VIII/XI for pressure vessel acceptance criteria).
* **AWS:** American Welding Society (e.g., AWS D1.1 Structural Welding Code).
* **API:** American Petroleum Institute (e.g., API 1104 for cross-country pipelines).
* **ASTM:** American Society for Testing and Materials (equipment/block standardization).
* **EN / CEN:** European Committee for Standardization.

### 3. ASME Section V Code Architecture

* **Article 4:** Ultrasonic Examination Methods for Welds. Specifies requirements for calibration block selection, search units, scanning sensitivity (calibration level $+6\text{ dB}$ minimum for scanning), and DAC construction using side-drilled holes.
* **Article 5:** Ultrasonic Examination Methods for Materials and Fabrication.

### 4. Essential Elements of a Written NDT Procedure

A formal Level 2/3 written procedure must specify:

1. Scope and field of application.
2. Staff qualification requirements.
3. Equipment details (flaw detector model, probe types, frequencies, sizes, wedge angles).
4. Calibration blocks and reference reflectors.
5. Surface preparation requirements.
6. Extent of coverage and scanning pattern layout.
7. Evaluation thresholds and acceptance criteria.
8. Reporting format.

---

# CHAPTER 8: RECORDING AND EVALUATION OF TEST RESULTS

## Summary

Chapter 8 details flaw evaluation, sizing methodologies (6 dB drop, 20 dB drop, TOFD, DGS), defect characterization, code compliance thresholds, and documentation reporting.

### 1. Defect Characterization & Flaw Sizing Methods

Once an indication exceeds the recording threshold, its boundaries and dimensions must be sized:

* **Intensity Threshold Method (6 dB Drop Method / Half-Amplitude Technique):** Move probe along flaw until signal amplitude drops by half ($6\text{ dB}$) from its peak. Accurate for large planar flaws exceeding beam diameter.
* **20 dB Drop Method:** Moves probe until amplitude drops by $20\text{ dB}$ ($1/10\text{th}$ peak amplitude) to identify beam boundary limits; requires beam spread correction.
* **Maximized Amplitude / Peak Technique:** Measures indication width by observing probe movement distance while the signal remains at its maximum peak.
* **DGS / AVG Chart Method:** Compares flaw signal amplitude against equivalent flat-bottom hole ($EFH$) curves for small, sub-beam reflectors.

```
6 dB Drop Sizing Principle:
 Signal Amplitude
    100% (Peak) ──┐
                  │   Probe position shift = Flaw Length
     50% (-6dB) ──┼───────[x]───────────────[x]───────
                  │        │                 │
                  └────────┴─────────────────┴───────> Probe Position

```

### 2. Ultrasonic Signatures for Defect Classification

* **Isolated Gas Pore:** Smooth, single sharp echo; low spatial extent; amplitude drops rapidly when probe swivels.
* **Porosity Clusters:** Multiple low-amplitude, jagged, rapidly changing signals.
* **Slag Inclusion:** Broad, jagged multi-peaked echo; remains relatively stable during minor swivelling.
* **Planar Defects (Cracks, Lack of Fusion, Incomplete Penetration):** High amplitude, sharp single peak; high directivity (drops rapidly if angle changes); can be detected from opposite side or via tip diffraction signals.

### 3. Code Acceptance/Rejection Threshold Comparison

* **ASME Section VIII (Div 1):** Rejects any indication characterized as a crack, lack of fusion, or incomplete penetration. Linear indications exceeding specific lengths based on thickness ($t$) are rejected.
* **AWS D1.1 (Structural Welding Code):** Uses a rating formula:

$$\text{Indication Rating } (d) = a - b - c$$



*(where $a = \text{instrument gain dB}$, $b = \text{reference gain dB}$, $c = \text{attenuation factor}$)*. Evaluates indications into Severity Classes (A, B, C, D) based on $d$ value.
* **API 1104 (Pipelines):** Defines strict rejection limits for individual and cumulative lengths of un-cleared defects in circumferential butt welds.

### 4. Test Reports & Documentation

Formal records must capture: component ID, testing procedure number, equipment and transducer serial numbers, couplant used, calibration details, transfer correction value, defect location coordinates ($X, Y, Z$), maximum peak amplitude relative to DAC/DGS, sized length, defect classification, and inspector certification level/date/signature.

---

# CHAPTER 9: SPECIAL TECHNIQUES

## Summary

Chapter 9 provides an overview of advanced, high-resolution ultrasonic methods, including Phased Array UT (PAUT), Time of Flight Diffraction (TOFD), Guided Waves, Electromagnetic Acoustic Transducers (EMAT), Laser Ultrasonics, and Automated Data Processing.

### 1. Phased Array Ultrasonic Testing (PAUT)

* **Principle:** Uses multi-element transducers (e.g., 16 to 128 individual piezoelectric elements) excited with precise, computer-controlled time delays (focal laws). Constructive wave interference allows dynamic beam steering, focusing, and scanning without moving the probe.
* **PAUT Scan Views:**
* *S-Scan (Sectorial Scan):* Fan-shaped view sweeping across a range of angles (e.g., $45^\circ\text{ to }70^\circ$) at a fixed probe position.
* *E-Scan (Electronic Raster Scan):* Moves a fixed angle beam multiplexed across the array elements sequentially.



```
Phased Array Steering (S-Scan):
   [ Element 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 ]  <-- Pulsed with delayed timing
            \      |      /
             \     |     /
              \    |    /   Sweeping angular sector (45° to 70°)
               v   v   v

```

### 2. Time of Flight Diffraction (TOFD)

* **Principle:** Employs two angle probes (one transmitter, one receiver) in a pitch-catch setup facing each other across a weld. Relies on **diffracted energy generated at the top and bottom tips of a crack** rather than direct specular reflection.
* **Key Signals on Screen:**
1. Lateral Wave (travels just under top surface).
2. Upper Tip Diffracted Wave.
3. Lower Tip Diffracted Wave.
4. Backwall Reflected Wave.


* **Advantages & Limitations:** Precise flaw height/depth sizing independent of amplitude. Creates dead zones at the extreme outer surface and backwall boundary.

```
TOFD Signal Hierarchy:
  [ Tx Probe ]                         [ Rx Probe ]
       │  \   Top Surface Lateral Wave   /   │
       │   \──> [Upper Flaw Tip] ──────>/    │
       │    └──> [Lower Flaw Tip] ─────>/    │
       └────────> Bottom Backwall ─────>     │

```

### 3. Ultrasonic Guided Wave Testing (GWUT)

Uses low frequencies ($10\text{ kHz to }100\text{ kHz}$) introduced around the full circumference of a pipe. Waves (Lamb or torsional modes) travel along the pipe wall over long distances (up to $100\text{ m}$) to screen for internal/external corrosion and wall loss under insulation.

### 4. Non-Contact Ultrasonic Techniques

* **EMAT (Electromagnetic Acoustic Transducers):** Induces ultrasonic waves directly within the metallic skin of the part via Lorentz forces and magnetostriction without requiring liquid couplant. Ideal for extremely hot or cold surfaces.
* **Laser Ultrasonics:** Uses short pulsed laser beams to generate ultrasound thermoelastically, and laser interferometers to detect surface displacements without physical contact.
* **Air-Coupled UT:** Uses high-power, low-impedance transducers matched to air to inspect sensitive composites that cannot tolerate liquid couplant.

### 5. Advanced Imaging and Data Processing

* **SAFT (Synthetic Aperture Focusing Technique):** Uses signal processing to combine spatial ultrasound data over a wide scan area, synthesizing a large virtual aperture to sharpen lateral resolution and focused image clarity.
* **Acoustic Microscopy (SAM):** Operates at ultra-high frequencies ($100\text{ MHz to }>1\text{ GHz}$) to achieve micron-level spatial resolution for microelectronic package and material microstructure evaluation.
* **Automated UT Systems:** Combines mechanical scanners, multi-channel acquisition instruments, automatic gain control, position encoders, and computerized data processing. Reduces operator variability and enables inspection in hazardous environments (e.g., nuclear reactor pressure vessels).