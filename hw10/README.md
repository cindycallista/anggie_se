# SimpleFit Utils

A lightweight Python package for basic fitness and nutrition calculations. It uses only the Python standard library.

## Installation

Install from the repository directory:

```bash
python -m pip install .
```

After publication to PyPI, the package can be installed with:

```bash
pip install simplefit-utils
```

## Usage

```python
from simplefit_utils import (
    calculate_bmi, calculate_bmr, calculate_tdee,
    calculate_pace, calculate_macros
)

print(calculate_bmi(70, 175))  # 22.86
print(calculate_bmr(60, 165, 25, "female"))  # 1345.25
print(calculate_tdee(1500, 1.4))  # 2100.0
print(calculate_pace(5, 30))  # 6.0 min/km
print(calculate_macros(1800))  # protein: 135g, carbs: 180g, fat: 60g
```

## Functions

| Function | Description |
| --- | --- |
| `calculate_bmi(weight_kg, height_cm)` | Body mass index |
| `calculate_bmr(weight_kg, height_cm, age, sex)` | Estimated adult basal metabolic rate |
| `calculate_tdee(bmr, activity_factor)` | Estimated daily energy expenditure |
| `calculate_pace(distance_km, duration_minutes)` | Decimal minutes per kilometer |
| `calculate_macros(calories, protein_ratio, carb_ratio, fat_ratio)` | Macronutrients in grams; ratios must sum to 1 |

The BMR calculation uses the Mifflin-St Jeor equation. Energy and nutrition results are estimates, not medical recommendations.

## Testing

```bash
python -m unittest discover -s tests -v
```

## Building and publishing

Create a PyPI account and API token. Verify that the project name is available before publishing; if necessary, change the name in `pyproject.toml` and update the installation instructions.

```bash
python -m pip install build twine
python -m build
python -m twine check dist/*
python -m twine upload dist/*
```

Use `__token__` as the username and the PyPI API token as the password when prompted. Never commit the token to GitHub.
