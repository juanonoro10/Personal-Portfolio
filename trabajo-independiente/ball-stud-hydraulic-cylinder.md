---
title: "Ball Stud for Hydraulic Cylinder"
short_title: "Ball Stud for Hydraulic Cylinder"
description: "Failure analysis of a fractured ball stud from the steering cylinder of a heavy-duty mining truck: visual and stereomicroscope examination, sectioning, metallography, Vickers hardness profile, failure hypotheses and recommendations."
authors:
  - name: Juan Camilo Oñoro Araujo
  - name: Juan David Díaz Fernández
---

*Final project of the Failure Analysis and Prevention course, Universidad del Norte. The component was supplied by a mining company; the company, the equipment identification and the location have been omitted, and all dates are given relative to the failure. The analysis follows a root cause analysis framework (BS EN 62740), keeping observation, interpretation and hypothesis separate.*

```{figure} img/ball-stud/system_field_photo.jpg
:label: fig-bs-system
:width: 55%

Steering cylinder at its joint with the frame of the truck (field photo provided by the operator).
```

```{figure} img/ball-stud/steering_linkage.jpg
:label: fig-bs-linkage
:width: 75%

Steering linkage, top view. The fractured ball stud joins the left steering cylinder (yellow) to the frame; section A-A shows the location of the fracture line.
```

```{figure} img/ball-stud/component_as_received.jpg
:label: fig-bs-received
:width: 45%

Lower half of the ball stud, as received by the laboratory.
```

## 1. Context and function

### What the component does

A ball stud is a fastener with a spherical head. The ball connects to one component and the threaded end to another. This ball stud has a tapered shank, and it anchors the left hydraulic steering cylinder of a heavy-duty mining truck to the frame:

1. The ball is seated in the rod end of the steering cylinder and receives the cylinder force $F_c$, which reverses at every steering maneuver.
2. The tapered shank is locked in the frame bore and carries the cylinder force to the frame as reversed bending.
3. The nut clamps the taper in its seat with the installation preload $F_i$.

The fracture occurred in the middle of the taper, in the section seated inside the frame bore ({numref}`fig-bs-schematic`). This zone cannot be seen while the stud is installed.

```{figure} img/ball-stud/joint_schematic.png
:label: fig-bs-schematic
:width: 45%

How the joint works (schematic, not to scale): (1) ball, (2) tapered shank, (3) fracture plane, (4) nut. The frame has never been replaced.
```

```{figure} img/ball-stud/free_body_diagram.jpg
:label: fig-bs-fbd
:width: 70%

Free body diagram of the ball stud: cylinder force $F_c$ at the ball, weight $W$, preload $F_i$ in the threaded zone, and reactions $F_{R}$ and $M_R$ at the nut–frame interface.
```

### Operating conditions

The values below come from the operational information available and were not verified or calculated.

| Parameter | Value |
|---|---|
| Steering system pressure | 17–24 MPa (2,500–3,500 psi) |
| Cylinder force | approximately 200–400 kN |
| Loading | load reversal at each steering maneuver, thousands of reversals per shift |
| Preload | clamping load from the specified tightening torque |
| Environment | coal dust, water, haul-road vibration and impacts from ground irregularities |
| Service at failure | 12,713 h; according to the operator, the specified service hours had already been reached |

### Incident and inspection history

The ball stud fractured on the cylinder-side connection while the truck was operating on a slope. No injuries were reported. The truck had been in service for about two years and eight months (14,161 machine hours). The frame used for the attachment had never been replaced.

The ball stud had a scheduled ultrasonic testing (UT) inspection, performed with the component installed. Its record, relative to the failure, was:

| Time before the failure | Event |
|---|---|
| ≈ 22 months | Ball stud enters service |
| ≈ 20 months | First UT inspection: no findings |
| ≈ 20 to 5 months | Ten UT inspections in total, roughly every 2 months: no findings |
| ≈ 5 months (146 days) | Last documented UT inspection: no findings |
| ≈ 3 months | Scheduled inspection with no UT record |
| ≈ 3.5 weeks | Scheduled inspection with no UT record |
| ≈ 2.5 weeks | UT reported as performed, but not found in the system |
| 0 | Fracture: first critical finding in the whole record |

### Condition of the evidence

The lower half of the ball stud reached the laboratory about 2.5 months after the failure, without protection against corrosion or wear during transport, and after unknown storage conditions. According to the operator, the upper half was not recovered. As a result, the mating fracture surface cannot be examined, and post-failure corrosion or contamination cannot be excluded.

## 2. Macro analysis

The fracture surface shows two distinct zones ({numref}`fig-bs-top`):

- Zone 1: a generalized zone with depressions and beach marks. Chevron marks are visible in the depression and on the lateral side.
- Zone 2: a plane at approximately 45°, rough and reflective, with no visible plastic deformation.

```{figure} img/ball-stud/fracture_top_view.jpg
:label: fig-bs-top
:width: 50%

Top view of the fracture: beach marks zone, transition zone and brittle fracture surface.
```

Beach marks and chevron marks both converge on the outer surface, at the periphery of the cross-section ({numref}`fig-bs-origin-beach`, {numref}`fig-bs-origin-chevron`). At that location there are craters of localized surface attack.

```{figure} img/ball-stud/origin_beach_marks.jpg
:label: fig-bs-origin-beach
:width: 50%

Origin located from the beach marks.
```

```{figure} img/ball-stud/origin_chevrons.jpg
:label: fig-bs-origin-chevron
:width: 70%

Origin located from the chevron marks.
```

Localized surface attack, porosity, material loss and corrosion are visible on the external surface of the shank next to the 45° zone ({numref}`fig-bs-attack`).

```{figure} img/ball-stud/surface_attack_45deg.jpg
:label: fig-bs-attack
:width: 55%

Localized surface attack on the external surface next to the 45° zone.
```

### Working classification

The fatigue propagation zone covers approximately 70% of the cross-section, which indicates a low nominal stress and a high number of cycles. The fracture shows complete separation with a quasi-brittle final fracture. The probable loading is reversed bending, consistent with the free body diagram; torsion is not a load of normal service. Compared with the schematic fatigue fracture patterns for round sections in the ASM Handbook (Vol. 12), the surface resembles the low-nominal-stress patterns.

The fracture is located in the middle of the taper, not at the expected stress concentrators (the neck below the ball and the threads).

This classification is a working interpretation. Beach marks are not exclusive to fatigue, and the 45° plane does not by itself establish the type of load at the origin. Fatigue must be confirmed with SEM (fatigue striations).

## 3. Micro analysis (stereomicroscope)

The fracture surface was examined with a stereomicroscope before and after cleaning with ethyl alcohol. Before cleaning, the stereomicroscope resolves the transition between the 45° zone and the beach marks zone ({numref}`fig-bs-stereo-zones`).

```{figure} img/ball-stud/stereo_fracture_zones.jpg
:label: fig-bs-stereo-zones
:width: 70%

Stereomicroscope: 45° brittle fracture zone, transition zone and beach marks zone.
```

After cleaning, two additional features were found:

- A new lateral beach marks zone in the transition between the main beach marks zone and the 45° zone. It extends the area that carries fatigue marks ({numref}`fig-bs-lateral`).
- Sink marks from material loss inside the beach marks zone ({numref}`fig-bs-sink`).

```{figure} img/ball-stud/stereo_lateral_beach_marks.jpg
:label: fig-bs-lateral
:width: 80%

After cleaning: a new lateral beach marks zone extends the area with fatigue marks.
```

```{figure} img/ball-stud/stereo_sink_marks.jpg
:label: fig-bs-sink
:width: 70%

After cleaning: localized surface attack with sink marks in the beach marks zone.
```

Away from the fracture, localized surface attack of varying size was found on several threads ({numref}`fig-bs-threads`).

```{figure} img/ball-stud/stereo_threads.jpg
:label: fig-bs-threads
:width: 65%

Localized surface attack on the threads.
```

It is not yet established whether this surface damage preceded the crack or is related to its origin. At this scale, fretting damage and corrosion pits look alike, so SEM is needed to tell them apart.

## 4. Microstructure

### Sectioning and secondary crack

The stud was sectioned with four coolant-assisted cuts ({numref}`fig-bs-sectioning`): (1) just below the vertex of the fracture surface; (2) through the vertex; (3) 15 mm from that face, to extract the metallographic disc; and (4) through the middle of the disc, for handling.

Cut 2 exposed a hidden secondary crack of about 40 mm in the fibrous final-fracture region ({numref}`fig-bs-secondary`). It appears as a flat, bright, lobed area bounded by a dark line, different from the saw marks, which suggests that the cut coincided with a pre-existing discontinuity. Two readings are possible: a second fatigue crack from the opposite side, since reversed bending loads both sides of the taper in tension, or a crack formed during the final overload. Oxidized faces, an origin at the surface or beach marks would point to fatigue. This requires SEM.

```{figure} img/ball-stud/sectioning.jpg
:label: fig-bs-sectioning
:width: 45%

Sectioned ball stud: (1) threaded end, (2) fracture surface, (3) metallographic disc, halved, (4) specimen from the cut through the vertex.
```

```{figure} img/ball-stud/secondary_crack.jpg
:label: fig-bs-secondary
:width: 45%

Face of cut 2, through the fracture vertex, showing the secondary crack.
```

### Metallography

The disc from cut 3 was ground with SiC papers, polished to a mirror finish and etched with 4% nital. It was examined by optical microscopy at 500× and 1000×, from the outer surface to the center.

The matrix is a fine lath/acicular structure with finely dispersed precipitates, consistent with tempered martensite (lower bainite cannot be excluded optically). The microstructure near the surface is the same, and no decarburized layer was observed. Together with the hardness profile, this indicates a through-hardened, quenched-and-tempered (Q&T) alloy steel with no hardened case in the shank.

```{figure} img/ball-stud/micro_core_500x.jpg
:label: fig-bs-core

Core, 500×, 4% nital.
```

```{figure} img/ball-stud/micro_surface_1000x.jpg
:label: fig-bs-surface

Near the surface, 1000×, 4% nital.
```

Three features were marked:

- A: light-etching blocky constituents, 5–30 µm. Nital leaves both carbides and ferrite unetched, so their identity is not confirmed. Coarse carbides would point to segregation or incomplete dissolution during austenitizing; ferrite would point to a locally slack quench. Either would reduce toughness locally.
- B: inclusions and micro-pits, which are potential sites for pitting and crack initiation.
- C: dark halos around the pits, most likely etchant bleeding out of the pits rather than carbides.

For the shank of a heavily loaded steering ball stud locked in a tapered seat, a through-hardened Q&T martensitic structure is the expected condition and a reasonable compromise between strength and toughness. However, this steel has no intrinsic corrosion resistance.

Limitation: the disc was taken away from the fracture surface, so it describes the shank, not the initiation zone.

## 5. Hardness testing

A Vickers microhardness traverse (HV0.5, 500 gf) was performed on a quarter of the cross-section, with 39 indentations: 34 from the outer surface inward (every 1 mm from 0 to 3 mm, every 0.5 mm from 3 to 5 mm, every 1 mm from 5 to 21 mm, and every 0.5 mm from 21 to 26 mm) and 5 near the center, where the travel of the stage micrometer ran out. The HRC values were converted by the instrument software.

The Vickers indenter is a square-based diamond pyramid, with 136° between opposite faces. Both diagonals of the imprint are measured, and the hardness is

$$
HV = \frac{1.8544\,F}{d^2}
$$

where $F$ is the load in kgf, $d$ is the mean diagonal in mm, and HV is in kgf/mm². For the first indentation at the outer surface ({numref}`fig-bs-indent`), $d_1 = 49.0$ µm and $d_2 = 49.4$ µm, so $d = 0.0492$ mm and

$$
HV = \frac{1.8544 \times 0.5}{0.0492^2} \approx 383\ \text{HV} \;\rightarrow\; 39.1\ \text{HRC}
$$

```{figure} img/ball-stud/vickers_indent.jpg
:label: fig-bs-indent
:width: 75%

First indentation at the outer surface, 400×.
```

```{figure} img/ball-stud/hardness_profile.png
:label: fig-bs-hardness

Hardness profile across the shank cross-section (HV0.5 converted to HRC). The center points were placed assuming a radius of about 30 mm.
```

| Mean | Standard deviation | Range | Indentations |
|---|---|---|---|
| 38.7 HRC | 1.6 HRC | 34.5–43.0 HRC | 39 |

The profile shows no trend from the surface to the center: the quench reached the core of a section of about 60 mm, which indicates an alloy steel with good hardenability. There is no hardened case in the shank, as expected, and no soft surface layer.

## 6. Hypotheses

Based on the visual, stereomicroscope, metallographic and hardness examinations, the failure is classified as a fatigue fracture with complete separation and a quasi-brittle final fracture, induced by reversed bending. The following four hypotheses address the initiation of the crack. None of them has been confirmed or discarded.

| | Hypothesis | Evidence that supports it | What remains open |
|---|---|---|---|
| H1 | Fretting from frame degradation | Frame never replaced; localized attack on the lateral surface; origin at the outer surface | Bore not measured; fretting and corrosion pits look alike without SEM |
| H2 | Material or manufacturing defect | A feature of about 100 µm at the initiation zone; inclusions and blocky constituents in the shank | Identity not confirmed; disc taken away from the origin |
| H3 | Localized corrosion fatigue (pitting or crevice corrosion) | Coal dust and water; attack on the shank, the threads and the beach marks zone; inclusions as pit sites | Steel composition and chloride content unknown; post-fracture corrosion possible |
| H4 | Fatigue at the end of the rated life | 12,713 h against about 12,000 h expected; material in the expected condition | Life is set in hours, but damage depends on cycles; cycles per hour not documented |

H1 to H3 share the same surface evidence, so they may not be independent.

On H3, the literature supports the route. Pits initiate at chemical or physical heterogeneities such as inclusions, flaws or mechanical damage (Frankel, 2003). Crevice corrosion needs a wetted surface close to another surface, with a gap of about 0.1–100 µm, and the attack concentrates inside the occluded region (Kelly, 2003). A growing pit is essentially a growing crevice (Frankel and Sridhar, 2008). The taper fit with the frame bore is precisely an occluded region where moisture and dust can be trapped. However, these sources describe mainly passive alloys (stainless steels above about 13% Cr) in chloride media, and neither the steel composition nor the chloride content is documented here.

The Ishikawa diagram summarizes the possible causes in six categories. Machinery, Materials and Environment explain why the crack started; Methods and Management explain why a crack across about 70% of the section was not detected.

```{figure} img/ball-stud/ishikawa.png
:label: fig-bs-ishikawa

Ishikawa (6M) diagram. Tags H1–H4 link each cause to a hypothesis; D marks a detection failure. The color of the dot shows the status of the evaluation.
```

### Recommended inspection path

| Step | Technique | Objective | Hypotheses | Status |
|---|---|---|---|---|
| 1 | Metallographic cross-section | Heat treatment, inclusions, decarburization | H2, H3 | Done: tempered martensite, no decarburized layer |
| 2 | Vickers hardness profile | Heat treatment consistency; soft or brittle surface | H2, H4 | Done: 38.7 ± 1.6 HRC, uniform |
| 3 | SEM of the fracture origin | Morphology of the 100 µm feature; striations; crack front | H1, H2, H4 | Next stage |
| 4 | SEM of the secondary crack | Fatigue marks or overload features: is there a second origin? | H1, H3, H4 | Next stage |
| 5 | SEM of the lateral attack | Fretting damage or corrosion pitting | H1, H3 | Next stage |

An analysis of the corrosion products at the origin and in the attacked zones, including chlorides, and a verification of the steel composition are also recommended to support or discard H3.

## 7. Recommendations

These recommendations are preliminary and may change after the SEM analysis and the load evaluation.

- R1. Review the UT technique. The fatigue crack grew across about 70% of the section without any finding in the record. Confirm that the procedure covers the middle of the taper (probe position, beam angle and scanning path) and check the coupling on the installed component. Demonstrate the detection capability on a reference specimen with an artificial defect at the location of the origin.
- R2. Ensure the traceability of UT inspections. Two scheduled inspections, about 3 months and 3.5 weeks before the failure, have no UT record, and about 5 months passed between the last documented UT and the failure. Every inspection should leave a record with its result, procedure and inspector; a missing record should count as an inspection not performed.
- R3. Add an inspection with disassembly. The origin lies in the section seated in the frame bore, which cannot be seen while installed. Inspect the taper and threads with a surface NDT method suitable for this steel, such as magnetic particle testing, with an interval set once the loads and crack growth are estimated.
- R4. Measure the frame bore and the taper contact against the manufacturer's specification before installing a new ball stud, including the replacement already installed on the same truck. Repair the bore if it is out of tolerance.
- R5. Review the service life criterion. Enforce replacement at the specified life, estimate the steering cycles per hour under real haul-road conditions, and bench-inspect the retired studs to check whether cracks are already present when they are removed.
- R6. Verify the installation torque and the threads. Apply and record the specified torque, and record the condition of the threads at removal.
- R7. Limit moisture access to the taper fit. Until H3 is resolved, check at each installation that the taper fit and the threads are lubricated or sealed.
- R8. Preserve failed components. Recover all fragments, protect the fracture surfaces from contact and moisture, and document storage and transport.

### Limitations

The cause and mechanism of failure have not been determined. SEM and the load evaluation (including FEA where appropriate) were proposed as the next stage and are not part of this report. In addition, only the lower half of the ball stud was received; it was transported without protection after unknown storage; the operating loads were not verified or calculated; the number of steering cycles per hour is unknown; and the metallographic disc was taken away from the fracture surface.

## References

1. ASM International, *ASM Handbook, Vol. 12: Fractography*, 1987.
2. G. S. Frankel, "Pitting Corrosion," in *ASM Handbook, Vol. 13A: Corrosion: Fundamentals, Testing, and Protection*, ASM International, 2003, pp. 236–241.
3. R. G. Kelly, "Crevice Corrosion," in *ASM Handbook, Vol. 13A: Corrosion: Fundamentals, Testing, and Protection*, ASM International, 2003, pp. 242–247.
4. G. S. Frankel and N. Sridhar, "Understanding localized corrosion," *Materials Today*, vol. 11, no. 10, pp. 38–44, 2008.
5. BS EN 62740:2015, *Root cause analysis (RCA)*.
