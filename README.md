 1. What Our Project Does

This project proposes a lightweight, multilayer stealth-coating system designed to reduce the radar and infrared (IR) signature of UAVs. The solution integrates polyimide, PTFE, graphite, and Al₂O₃ layers to achieve effective radar absorption, surface heat dissipation, and environmental protection.

 2. Problem Statement & Our Solution
Problem

Modern UAVs face challenges in avoiding detection due to their strong radar reflections and heat signatures. Existing stealth materials are heavy, expensive, or unsuitable for small UAVs.

Solution

We designed a 4-layer metamaterial-based stealth coating that is:

Lightweight (≈1.6 kg per meter)

Radar-absorbing (microwave attenuation)

IR-dissipative (reduces thermal footprint)

Heat-resistant (handles 150–400°C surfaces)

Easy to fabricate using commercially available materials

Our solution is validated through simulations, material analysis, T-peel adhesion tests, and lifetime estimation using Arrhenius accelerated aging.

 3. Features

✔️ Multilayer RAS (Radar Absorbing Structure)

✔️ IR heat dissipation using graphite sheets

✔️ High-temperature stability up to 400°C

✔️ Lightweight and flexible polyimide substrate

✔️ PTFE dielectric spacer for controlled permittivity

✔️ Al₂O₃ ceramic coating for surface protection

✔️ Lifetime prediction of 5–6 years using Arrhenius model

✔️ Compatible with UAVs, drones, and small aircraft structures

 4. Technologies Used

Material modelling: Polyimide, PTFE, Graphite, Al₂O₃

Simulation tools: ANSYS HFSS / CST Microwave Studio (Radar Absorption)

Thermal analysis: COMSOL / ANSYS

Mechanical tests: T-Peel test, adhesion test

Lifetime estimation: Arrhenius accelerated aging formula

Fabrication materials: Epoxy resin for layer bonding

5. Steps to Install and Run

Clone the repository:

git clone https://github.com/ksselvakumaran/BREAKERS-BRAIN.git


Navigate into the project folder:

cd BREAKERSBRAIN_SIH25224


Open the simulation files using ANSYS HFSS:

Go to /simulation/hfss/

Open the .aedt file in ANSYS Electronics Desktop

For thermal and signal calculations, open MATLAB scripts:

Located in /matlab/ folder

(Optional) Install Python libraries for analysis:

pip install -r requirements.txt


View documentation and test results in the /docs/ and /results/ folders.

 6. Required Environment Variables / Software Requirements

You must have the following software installed to run the project:

✔️ ANSYS Electronics Desktop (HFSS Module)

Used for:

Radar absorption simulation

S-parameter extraction

Structure modelling

✔️ MATLAB (R2020 or above)

Used for:

Arrhenius lifetime calculation

Thermal analysis scripts

Data visualization



GITHUB REPOSITORY LINK : https://github.com/ksselvakumaran/BREAKERS-BRAIN.git
