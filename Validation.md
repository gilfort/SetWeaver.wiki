# Validation

SetWeaver includes a built-in validation system that checks all set definitions for errors.

## Running Validation

1. Open the Sets Manager (`/setweaver editor`)
2. Click **Validate** in the bottom bar
3. Results are displayed in the right panel

## What Gets Checked

### Tag Validation
- Tag must not be empty
- Tag must include a namespace (e.g., `c:armors`, not just `armors`)
- Tag must reference an existing registered tag

### Scope Validation
- If a specific role is set, a specific level must also be set
- `ALL roles + specific level` is valid
- `Specific role + ALL levels` is valid
- `Specific role + no level` is **invalid**

### Part Validation
- At least **one** part threshold must be enabled (1Part, 2Part, 3Part, or 4Part)
- Every enabled part must have at least **one** effect or attribute
- Empty enabled parts are flagged as errors

### Effect Validation
- Effect ID must not be empty
- Effect must reference a valid registered effect

### Attribute Validation
- Attribute ID must not be empty
- Operation must be selected (`addition`, `multiply_base`, or `multiply_total`)
- Value must be a valid number

## Error Display

Validation results show as a list with color-coded messages:
- **Red** — Errors that prevent the set from working correctly
- **Green** — "All sets valid" when no issues are found

Each error message includes the **file name** and **specific field** that failed validation.
