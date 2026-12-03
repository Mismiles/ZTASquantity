# Zaponex Supply Calculator

## Overview

The Zaponex Supply Calculator is a lightweight HTML, CSS and JavaScript tool designed to support prescribing and dispensing calculations for Zaponex (clozapine) tablets and orodispersible tablets.

The calculator:

- Calculates total tablet quantities required.
- Calculates quantities for different supply durations.
- Provides rounded strip quantities.
- Provides rounded box quantities.
- Supports both standard tablets and orodispersible formulations.
- Allows inclusion or exclusion of individual strengths.
- Identifies whether a prescribed dose can be achieved using whole tablets.
- Calculates the closest achievable dose based on selected strengths.

---

## Features

### Formulation Selection

Choose between:

- Zaponex Tablets
- Zaponex Orodispersible Tablets

The available strengths automatically update depending on the selected formulation.

---

### Dose Entry

Enter the patient's daily dose in milligrams.

Examples:

- 25 mg
- 187.5 mg
- 350 mg
- 425 mg

---

### Supply Duration

Standard options:

- 7 days
- 14 days
- 28 days
- 42 days

Custom option:

- Other (1 to 42 days)

---

### Strength Selection

Users can enable or disable available strengths using the green toggle buttons.

Only selected strengths are used during calculation.

Example:

Selected strengths:

✅ 200 mg

✅ 100 mg

❌ 50 mg

✅ 25 mg

✅ 12.5 mg

The calculator will determine the most appropriate combination using only the selected strengths.

---

### Dose Validation

The Dose Validation panel displays:

- Requested dose
- Closest achievable dose
- Difference between requested and achievable dose

This allows rapid identification of doses that cannot be produced exactly from available strengths.

---

### Tablet Splitting Indicator

The calculator reports whether:

✅ Whole tablets can be used

or

⚠ Tablets will have to be split

based on the selected tablet strengths and requested dose.

---

### Quantity Calculations

For each strength used, the calculator calculates:

| Column | Description |
|----------|-------------|
| Strength | Tablet strength used |
| Daily Tablets | Number of tablets required per day |
| Total Tablets | Total tablets required for the entire supply |
| Rounded to Nearest Strip | Quantity rounded to full strips |
| Rounded to Nearest Box | Quantity rounded to full boxes |

---

## Packaging Assumptions

### Standard Tablets

- Strip size = 14 tablets
- Box size = 84 tablets

### Orodispersible Tablets

- Strip size = 10 tablets
- Box size:
  - 84 tablets for smaller quantities
  - 500 tablet packs for larger quantities

---

## Technology

The calculator uses:

- HTML5
- CSS3
- Bootstrap 5
- Vanilla JavaScript

No external databases or servers are required.

The calculator runs entirely within the web browser.

---

## Installation

Download or copy the files to a local folder.

Open:

index.html

using any modern web browser including:

- Microsoft Edge
- Google Chrome
- Mozilla Firefox

No installation is required.

---

## Intended Use

This calculator is intended as an aid for pharmacy and prescribing calculations involving Zaponex products.

Users should:

- Confirm all calculations independently.
- Check current product packaging information.
- Verify clinical appropriateness before dispensing.

The calculator does not replace professional judgement.
