# ReCell – Used Device Pricing Model

**Type:** Regression  
**Tools:** Python, scikit-learn, Pandas, NumPy

## Problem
ReCell needed a data-driven way to dynamically price used smartphones and tablets based on device specifications, rather than relying on fixed depreciation schedules that ignore actual hardware value.

## Approach
Built a linear regression model to predict normalized resale price across 3,454 used devices. Performed correlation analysis to identify the strongest pricing signals, engineered features from connectivity (4G/5G), OS, screen size, battery, RAM, camera, and days used. Split data 70/30 for training and evaluation.

## Key Findings

**Top features correlated with used price:**
| Feature | Correlation |
|---------|-------------|
| Screen size | 0.62 |
| Battery capacity | 0.61 |
| Main camera MP | 0.59 |
| RAM | 0.52 |
| Days used | -0.36 |

**Connectivity premium:**
| Type | Avg Used Price |
|------|---------------|
| 5G | 5.23 (+21% vs non-5G) |
| 4G | 4.59 (+18% vs non-4G) |

**OS pricing:**
- iOS devices commanded the highest avg resale price at 4.96
- Android averaged 4.41, Windows 4.16

## Recommendations
- Weight screen size, battery, and camera as primary pricing inputs
- Apply a 5G premium of ~21% over comparable non-5G devices
- Price iOS devices above comparable Android devices regardless of specs
- Factor days used as a consistent price reducer in the pricing formula

## Files
| File | Description |
|------|-------------|
| `ReCell.ipynb` | Full modeling notebook |
| `used_device_data.csv` | Raw dataset |
