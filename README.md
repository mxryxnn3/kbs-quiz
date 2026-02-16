# Campus Access Control System - KBS Practical Quiz

## Student Information
- **Name:** Were Maryanne Achieng
- **Registration Number:** 672030
- **Course:** APT3020B

## Project Description
This is a Knowledge-Based System (KBS) that determines campus access decisions using forward chaining. The system evaluates student eligibility based on ID verification, registration status, fee payment, and health checks.

## How It Works
1. **Base Facts** are added (what we know about the student)
2. **Rules** are applied using forward chaining
3. **New facts** are inferred
4. **Final decision** is made based on whether "entry_granted" is inferred

## How to Run
1. Open `kbs_quiz.ipynb` in Jupyter Notebook
2. Click "Run All" (or run cells sequentially)
3. View the inference process and final decision

## Facts Used (Base Facts)
- has_id_card
- is_registered_student
- has_paid_semester_fees
- wears_mask
- temperature_normal

## Rules Used (IF-THEN Format)

### Single-Condition Rules:
1. IF has_id_card THEN id_verified
2. IF is_registered_student THEN enrollment_valid

### Multi-Condition Rules:
3. IF id_verified AND enrollment_valid AND has_paid_semester_fees THEN student_verified
4. IF wears_mask AND temperature_normal THEN health_check_passed

### Chained Rule:
5. IF student_verified AND health_check_passed THEN entry_granted

### Extra Rule (for originality):
6. IF entry_granted THEN access_all_buildings

## Final Decision Logic
- **ENTRY GRANTED:** When "entry_granted" is inferred
- **ENTRY DENIED:** When "entry_granted" is NOT inferred

## Expected Output
The system will show:
- Facts being added
- Rules being added
- Inference iterations with new facts
- All facts after inference
- Newly inferred facts only
- Final decision (GRANTED or DENIED)

## Files
- `kbs_quiz.ipynb` - Main notebook
- `README.md` - This file

## Originality
For this quiz, I added an extra rule (access_all_buildings) and used my own fact naming style.