# Onshape FeatureScript: Parametric Tire & Rim Generator

Open-source Onshape FeatureScript utilities (`.fs`) for generating parametric tire profiles, wheel rims, and repeatable sketch-based mechanical geometry.

## Repository Contents
- `*.fs` — Custom FeatureScript modules for Part Studios and sketch generation.
- Parameterized dimensions for outer diameter, width, bead seat geometry, and clearance checks.
- Designed to be imported directly into Onshape documents for rapid iteration.

## Quick Start in Onshape
1. Open your target Onshape Document and go to a **Feature Studio** (or create one).
2. Paste or import the `.fs` script and commit the version.
3. Return to a **Part Studio**, open the custom feature from the toolbar, and adjust the input parameters.
4. Inspect section views and regenerations to verify edge cases before exporting.

## Planned Improvements (Claude for Open Source)
- Refactor shared geometry helpers and tighten input validation.
- Expand automated test fixtures and edge-case documentation.
- Add clear examples for adapting rim/tire presets to custom assemblies.

## Contributing
Issues, pull requests, and dimension edge cases are welcome. Include the Onshape units and input values used when reporting a regeneration failure.

## License
Released under the **MIT License**. See `LICENSE` for details.


