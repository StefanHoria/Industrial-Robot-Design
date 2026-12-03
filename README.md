***English** · [Română](README.ro.md)*

# Industrial Robot Design – Wall-Mounted T–R Manipulator

Design of a fixed industrial robot with a translation module (T) and a rotation module (R) that handles a 237 kg steel cylinder. University project for the *Robot Design* course (*Proiectarea Roboților*), Transilvania University of Brașov, 2026.

<p align="center">
  <img src="CATIA/imagini/Robot_v2_iso.png" height="420" alt="Robot ver. 2 – CATIA V5, isometric view">
  &nbsp;&nbsp;
  <img src="MATLAB/imagini/animatie_mechanics_explorer.png" height="420" alt="Simscape Multibody model (ver. 0) in Mechanics Explorer">
</p>

## Task

- Kinematic structure **B(H) – T(HH) – R(VV) – P(V)**: wall-mounted base, horizontal translation, vertical rotation axis, vertical gripper.
- Handled object: steel cylinder, R = 200 mm, H = 240 mm (237 kg).
- Translation module T: stroke 225 mm, v<sub>max</sub> = 0.9 m/s, a<sub>max</sub> = 12.5 m/s².
- Rotation module R: φ = 280°, ω<sub>max</sub> = 140 °/s, ε<sub>max</sub> = 490 °/s².

## Work completed (stages I–IV and the drawings)

1. Functional and structural scheme, joint coordinate systems and workspace.
2. Gripping analysis (friction gripping with V-jaws, μ = 0.3) and gripper selection: **SCHUNK PGN-plus-P 380-2-AS-K** (pneumatic, 26.1 kN gripping force at 6 bar); design of the V-jaws.
3. 3D model, version 0, in **CATIA V5**: translation and rotation modules, base, 90° connecting elements, gripper, jaws and object; assembly by constraints and clash analysis (no interferences).
4. Inertial parameters about the rotation axis.
5. Dynamic model in **MATLAB / Simulink – Simscape Multibody (SimMechanics)**, built from the CATIA parts: trapezoidal motion laws, joint forces and torques, validation against CATIA and hand calculations.
6. Detailed design of the rotation module R: load cycle from the simulation, harmonic reducer **HDUC 50, i = 120**, servomotor **Festo EMMT-AS-100-M** with brake, crossed roller bearing **INA SX01 1848**, bolted joints; 3D model version 1 in CATIA V5 and updated dynamic model; all components re-checked with the version 1 loads. Improved V-jaws for version 1: 5.7 kg instead of 13.2 kg, with the same 90° V and rubber pads, mounted on the gripper with the catalogue interface (M20 screws, Ø28 centering sleeves). Design of the gripper – module II link: a horizontal aluminium arm bolted under the hub, carrying the gripper under its free end (centering, dowel pins and bolted joints checked on the version 1 load cycle); ribbed angle bracket between modules T and R; gripper re-modelled with its catalogue mounting interfaces.
7. Detailed design of the translation module T: U-section aluminium body cantilevered from the wall, ball screw **THK SBK3220** (lead 20 mm) driven directly by the servomotor **Festo EMMT-AS-100-L** with brake through a **R+W BK2/60** bellows coupling, fixed bearing **ZKLN2557-2Z** and floating bearing 16005, guide with two rails and four **INA RUE35** roller carriages mounted upside down; component choice on the version 1 load cycle and re-check on the version 2 cycle. Bolted link between the sled and the R module angle bracket, and a new base: a welded S355 wall bracket with ribs, carrying the module body on a 345 mm support plate and anchored with six M20 anchors. 3D model version 2 in CATIA V5 (no interferences over the whole stroke) and updated dynamic model.
8. Assembly drawing in CATIA Drafting (extended A0, scale 1:2): main section A-A through the plane of symmetry, with the purchased and solid parts left unsectioned, side view, top view and section B-B through the guide; overall, interface and mounting dimensions, item numbers, parts list with 38 items, title block, technical data and assembly notes.
9. Detail drawings in CATIA Drafting for one part of each group: the module T sled (A1, 1:1), the module R output hub (A2, 1:1) and the L3 arm (A1, 1:1), with sections, fits (H7, h6), geometric tolerances to datums, surface roughness, material and manufacturing notes.

## Key results

| Quantity | Ver. 0 | Ver. 1 | Ver. 2 |
|---|---|---|---|
| Total mass of the robot | 473.4 kg | 472.8 kg | 500.6 kg |
| Distance from the R axis to the gripper axis, L<sub>E</sub> | 300 mm | 300 mm | 300 mm |
| Moment of inertia about the R axis, J<sub>R</sub> | 35.04 kg·m² | 32.70 kg·m² | 32.70 kg·m² |
| Maximum driving force, joint T * | 5528 N | 5497 N | 5582 N |
| Maximum driving torque, joint R * | 1059 N·m | 1005 N·m | 1005 N·m |
| Mass / inertia deviation, Simscape vs. CATIA | < 0.05 % | < 0.05 % | < 0.05 % |

\* simultaneous motion of both joints (worst case); with a single joint moving, ver. 2: 5061 N = m·a (405.0 kg moved) and 279.5 N·m = J<sub>R</sub>·ε.

Translation module checks (ver. 2 loads):

| Component | Criterion | Value | Limit |
|---|---|---|---|
| Ball screw SBK3220 | static safety factor | 7.22 | ≥ 2…3 |
| Ball screw SBK3220 | life | 11 345 h | 10 000 h required |
| Bearing ZKLN2557-2Z | life | 31 017 h | 10 000 h required |
| Motor EMMT-AS-100-L | peak torque | 25.8 N·m | 30.5 N·m |
| Motor EMMT-AS-100-L | RMS torque | 5.84 N·m | 6.6 N·m |
| Coupling BK2/60 | design torque | 38.7 N·m | 60 N·m |
| Guide RUE35 | static safety factor | 6.46 | ≥ 4 |
| Guide RUE35 | life | 54 694 h | 10 000 h required |

Rotation module checks (ver. 1 loads):

| Component | Criterion | Value | Limit |
|---|---|---|---|
| Reducer HDUC 50-120 | peak torque | 1005 N·m | 1080 N·m |
| Reducer HDUC 50-120 | estimated life | 29 600 h | 10 000 h required |
| Motor EMMT-AS-100-M | peak torque | 13.5 N·m | 22.4 N·m |
| Motor EMMT-AS-100-M | RMS torque | 3.11 N·m | 6.3 N·m |
| Bearing SX01 1848 | static safety factor | 14.62 | ≥ 7 |
| Bearing SX01 1848 | life | 2 360 000 h | 10 000 h required |

The report also lists the requirements this solution does not fully meet: efficiency of about 0.72 for module R (0.9 required; about 0.90 for module T) and motor operation up to about 70 °C ambient for module R and 45 °C for module T (90 °C required).

<p align="center">
  <img src="MATLAB/ver2/imagini/sectiune_modul_T.png" width="560" alt="Longitudinal section and cross-section of the translation module T">
</p>
<p align="center">
  <img src="MATLAB/ver1/imagini/sectiune_modul_R.png" width="480" alt="Axial section of the rotation module R">
</p>
<p align="center">
  <img src="MATLAB/ver1/imagini/forte_momente_R.png" width="560" alt="Forces and torques in the rotation joint R, ver. 1">
</p>

## Repository structure

| Path | Content |
|---|---|
| [`Ghid.10.1 Memoriu tehnic PrRo Stefan Horia.pdf`](Ghid.10.1%20Memoriu%20tehnic%20PrRo%20Stefan%20Horia.pdf) (`.docx`) | technical report (in Romanian) |
| `schema_functionla.jpg` | functional scheme of the robot |
| `CATIA/` | parts (`.CATPart`) and assemblies (`.CATProduct`); main assemblies: `Robot_v2.CATProduct` (current), `Robot_v1.CATProduct`, `Robot_v0.CATProduct`; translation module: `Modul_T1.CATProduct`; rotation module: `Modul_R1.CATProduct` |
| `CATIA/desene/` | assembly drawing `Desen_ansamblu_Robot_v2` (uses the helper assemblies `Desen_Robot_v2_sectionat` / `_nesectionat`) and detail drawings `Desen_executie_*` (sled, hub, arm), as CATDrawing and PDF |
| `CATIA/STEP/` | STEP export of all parts and assemblies (opens in any CAD software) |
| `CATIA/imagini/` | images of the parts and of the robot |
| `MATLAB/robot_v0_sim.slx` | Simscape Multibody model (uses the motion-law function `lege_trapez.m`) |
| `MATLAB/imagini/` | model diagram, motion laws, joint forces and torques, Mechanics Explorer view |
| `MATLAB/ver1/robot_v1_sim.slx` | Simscape Multibody model, version 1 (with its own copy of `lege_trapez.m`) |
| `MATLAB/ver1/imagini/` | model diagram, joint forces and torques, rotation module section, block and load diagrams |
| `MATLAB/ver2/robot_v2_sim.slx` | Simscape Multibody model, version 2 (with its own copy of `lege_trapez.m`) |
| `MATLAB/ver2/imagini/` | model diagram, joint forces and torques, translation module section, block and load diagrams, load cycle, base link |

## Tools

CATIA V5-6R2022 · MATLAB R2026b, Simulink, Simscape Multibody · Microsoft Word

## Opening the files

- **CATIA:** open `CATIA/Robot_v2.CATProduct`, or the STEP files in any CAD software.
- **MATLAB:** open `MATLAB/ver2/robot_v2_sim.slx` (or the earlier `MATLAB/ver1/robot_v1_sim.slx`, `MATLAB/robot_v0_sim.slx`) and press *Run* (requires Simscape Multibody). The 3D animation in Mechanics Explorer needs Java; in MATLAB R2026b, install the *MATLAB Support for OpenJDK* add-on. The *File Solid* blocks load the parts from the `CATIA` folder by absolute path; if the repository is cloned to another location, update the file paths in these blocks.

## Status

Work in progress – stages I–IV completed, assembly and detail drawings done. Next: the project presentation.

## Author

**Horia-Eusebiu Ștefan** – Transilvania University of Brașov.
Course coordinators: Prof. Gheorghe Mogan, Asst. Diana Buzdugan.
