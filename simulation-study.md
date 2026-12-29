# Simulation Study Notes

## 1. Objective

To reproduce and compare two high-voltage SiC power-module packaging configurations described in the cited publication using COMSOL Multiphysics. The study focuses on the role of Through-Ceramic Vias (TCVs) and sintered-silver interconnections in package-level thermal, thermo-mechanical and electric-field behaviour.

## 2. Configuration comparison

| Feature | Module A | Module B |
|---|---|---|
| Architecture | Proposed double-sided cooling | Conventional |
| TCVs | Included | Not included |
| Sintered-silver interconnections | Included | Included in the described package stack |
| Main comparison | Additional vertical thermal paths | Conventional heat-flow path |

## 3. Materials and dimensions documented

The package description identifies a SiC die, sintered silver, copper spacers/layers, AlN ceramic substrate and epoxy encapsulation. The SiC die dimensions are given as 7 mm × 7 mm × 1 mm. Sintered silver thermal conductivity is reported as 175 W/(m·K).

## 4. Boundary conditions documented

The thermal model applies volumetric heat generation to the SiC die, corresponding to approximately 10 kW of power dissipation in the active region. Convective cooling is applied at the bottom surface, and the initial temperature is 293.15 K.

The exact heat-transfer coefficient, ambient/coolant temperature, detailed heat-source distribution, electrical potential conditions and other numerical boundary values are not included in the presentation.

## 5. Reported outcomes

- Thermal: Module A 365.70 K; Module B 398.85 K in the main analysis and conclusion text. A thermal-results caption separately states 398.25 K for Module B.
- Thermo-mechanical: Module A maximum deformation 0.0147514 mm; Module B 0.0416563 mm.
- Electric field: Module A maximum 13.4 kV/mm; Module B maximum 55.7 kV/mm.

The comparison values and percentage differences are provided in `results.csv`.

## 6. Notes before reuse

- Confirm the Module B thermal maximum (398.85 K versus 398.25 K) from the native COMSOL dataset.
- Keep the same mesh, material properties, loads and boundary conditions when making a direct A/B comparison.
- Document mesh quality and perform a mesh-convergence check before making quantitative design claims.
- Record the exact electrical excitation and dielectric-property assumptions before interpreting peak electric-field values.
- Treat the results as simulation findings until correlated with experimental data or a validated benchmark.
