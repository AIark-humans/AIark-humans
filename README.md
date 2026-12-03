<h1 align="center">Ishaan Kumar</h1>

<p align="center"><strong>Autonomous systems · Embedded electronics · Computational physics</strong></p>
<p align="center">I build and test systems that have to work with incomplete information or in harsh environments. My projects range from a radiation shield tested in a proton beam to camera software and sensing algorithms for robots. This repository does not represent actual development times, its just carries my projects.</p>

<p align="center">
  <a href="#selected-research">Selected research</a> ·
  <a href="#hardware--prototyping">Hardware &amp; prototyping</a> ·
  <a href="https://github.com/AIark-humans?tab=repositories">All repositories</a>
</p>

## Selected research

### [HELIOS](https://github.com/AIark-humans/MaterialTest-PUBLIC)

My teammate and I developed a flexible shield for spacecraft electronics. We ran [preliminary proton-beam tests](https://github.com/AIark-humans/MaterialTest-PUBLIC#preliminary-proton-beam-tests) on an early prototype at UT MD Anderson before refining the design for more consistent fabrication. In the Geant4 simulations I built, HELIOS cut absorbed dose by 40% and high-risk energy-deposition events by 38% versus high-density polyethylene across the 50, 100, and 150 MeV simulations.

- 2nd place in Materials Science at the Texas Science & Engineering Fair
- 2nd place in Materials Science at the Greater Austin Regional Science & Engineering Fair
- U.S. provisional patent application filed in January 2026

<p align="center">
  <img src="https://raw.githubusercontent.com/AIark-humans/MaterialTest-PUBLIC/main/assets/photos/helios-test-setup.jpg" alt="HELIOS proton-beam test setup at UT MD Anderson Cancer Center" width="420">
  <br>
  <em>Preliminary tests of the HELIOS prototype with a 200.3 MeV proton beam.</em>
</p>

### [Canopy & Carousel](https://github.com/AIark-humans/Canopy-Carousel)

I wrote the simulator and developed two ways for drones to share sensing work. In a 2 km simulated arena, Carousel used up to 44% less camera time on successful runs than the comparison methods, locating the object in 72% of trials versus their 75–81%.

*Poster accepted for the 2026 Southwest Robotics Symposium.*

<p align="center">
  <img src="https://raw.githubusercontent.com/AIark-humans/Canopy-Carousel/main/docs/figures/carousel_architecture_overview.png" alt="Carousel diagram showing two active cameras and a target estimate passed between drone groups" width="420">
  <br>
  <em>Coordinating viewpoints and camera handoffs.</em>
</p>

### [Flexible Polymer Radiation Shielding](https://github.com/AIark-humans/Aerospace-Radiation-Shielding-Sim-And-Analysis-)

Flexible TPU reached 96.4% of rigid polyethylene’s shielding efficiency by mass under the study’s 20–75 MeV solar-proton weighting. I checked my proton stopping-power calculations against NIST data.

*Abstract accepted for poster presentation at the 2026 Materials Research Society (MRS) Fall Meeting; presentation subsequently withdrawn.*

<p align="center">
  <img src="https://raw.githubusercontent.com/AIark-humans/Aerospace-Radiation-Shielding-Sim-And-Analysis-/main/Analysis/graphs/all_materials_plateau_start_vs_energy.png" alt="Areal density at the dose plateau by material and proton energy" width="420">
  <br>
  <em>Areal density needed to reach the dose plateau at each simulated proton energy.</em>
</p>

## Hardware & prototyping

### [Vision-Based UAV Target Localization](https://github.com/AIark-humans/UAV-For-Target-Localization)

[Watch the tracking demo](https://github.com/AIark-humans/UAV-For-Target-Localization/raw/refs/heads/main/assets/demos/target-localization-demo.mp4).

I wrote the vision software for Scout Drone, a quadcopter my team assembled at SMU. One camera detected a known marker and estimated its distance and offset from the center of the frame. We presented the drone and its vision algorithm to expert judges at SMU’s Governor’s Science and Technology Champions’ Academy symposium.

<p align="center">
  <img src="https://raw.githubusercontent.com/AIark-humans/UAV-For-Target-Localization/main/assets/screenshots/target-tracking-example.png" alt="Camera view detecting a red target and displaying its estimated distance and offsets" width="420">
  <br>
  <em>Target detection and alignment interface.</em>
</p>

### [Robotic Gripper CAD and Printed Parts](https://github.com/AIark-humans/ArmDesign)

CAD models, STL files, and fabrication documentation for a 3D-printed gripper, including the assembly model and photos of the printed parts.

<p align="center">
  <img src="https://raw.githubusercontent.com/AIark-humans/ArmDesign/main/images/GrabberAssembled.png" alt="CAD assembly of a robotic gripper showing gears, linkage, and jaws" width="420">
  <br>
  <em>Assembly CAD with gears, linkage, and jaws.</em>
</p>
