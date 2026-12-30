# Wadi
# Wadi Fitness Clubs: Membership Non-Renewal Prediction

AE-201 Capstone. The model predicts which memberships ending next month will not be renewed, so the team knows whom to call. The data are synthetic.

## Framing
- **Decision:** whom to contact with a retention call
- **Target:** `lapsed` (1 = not renewed)
- **Unit:** one membership expiry
- **Prediction moment:** before the expiry month starts
- **Population:** memberships expiring next month (12,000 rows, all assumed eligible)
- **Costs:** call SAR 25; lapse SAR 600; 25% success; 20% monthly capacity
- **Excluded inputs:** identifiers, dates, age and two leakage columns

## Validation
Four expanding time folds with a one-month gap. March to June 2026 is reserved for the final test. Preprocessing is fitted on training rows only.

## Leakage audit
Removing `exit_survey_score` and `member_lapse_rate` lowered the mean ROC AUC from 0.9999 to 0.779, the realistic score.

## Models (mean over four folds)
| Model | Average precision | ROC AUC | Saving per membership |
|---|---|---|---|
| No action | 0.230 | 0.500 | SAR 0 |
| Low-visits rule | 0.407 | 0.722 | SAR 8.63 |
| **Logistic regression** | **0.522** | **0.779** | **SAR 10.47** |
| Gradient boosting | 0.489 | 0.762 | SAR 9.89 |

**Decision:** keep logistic regression. Gradient boosting saves SAR 0.58 less per membership (95% interval: -1.17 to -0.01).

## Final test
At threshold 0.318 and 19.9% coverage: recall 38.5%, precision 57.6%, expected saving SAR 31,025 (SAR 12.25 per membership).

## Errors and limits
- The monthly plan is the weakest slice, with 18% validation recall.
- A missed case loses the chance to keep a member. A false alarm wastes a call and may annoy the member.
- Savings assume a 25% success rate. Performance on new members is not established.
- Do not use scores to refuse a renewal or change a price.

## Reproduce
Seed: 42. Outputs are saved in `results/`.

```bash
python -m pip install -r requirements-lock.txt
jupyter nbconvert --to notebook --execute Wadi_Capstone_Demo.ipynb --output Wadi_Capstone_Executed.ipynb
```

This project is part of the **Machine Learning ** course (AE-201), AI Engineering Track, offered by **SDAIA Academy**: https://github.com/SDAIAAcademy
