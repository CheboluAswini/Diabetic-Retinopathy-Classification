# Diabetic Retinopathy Detection — Binary Classification

## Real Dataset · Complete ML Pipeline · All Outputs

**Dataset:** Diabetic Retinopathy Debrecen — UCI Machine Learning Repository  
**Source:** https://archive.ics.uci.edu/dataset/329/diabetic+retinopathy+debrecen  
**Citation:** Antal, B. & Hajdu, A. (2014). Knowledge-Based Systems. DOI: 10.24432/C5XP4P  
**License:** CC BY 4.0 — free to use for any purpose with attribution

---

## What Is Diabetic Retinopathy?

The retina is a thin layer of light-sensitive tissue at the back of the eye. It is supplied by a dense network of tiny capillaries. When a person has diabetes, chronically elevated blood sugar damages these vessels — they leak, swell, or grow abnormally. This progressive damage is called **Diabetic Retinopathy (DR)**.

DR is the **leading cause of preventable blindness** in working-age adults worldwide. The clinical tragedy is that it is **completely asymptomatic** in early stages — patients feel nothing until vision loss begins, at which point significant and often irreversible damage has already occurred. **Early automated screening is the only scalable solution.**

---

## About This Dataset

The **Messidor image set** is a collection of retinal fundus photographs. Medical experts examined each image and extracted 19 objective features — counts of microaneurysms (MA), exudates, and structural measurements. These features were then used to label each image as DR-positive or DR-negative.

### Feature groups

- **Quality & Pre-screen:** `quality`, `pre_screening`
- **Microaneurysms (MA):** `ma1`–`ma6`
- **Exudates:** `exudate1`–`exudate8`
- **Structural:** `macula_dist`, `optic_diameter`
- **Classifier:** `am_fm`
- **Target:** `target` where **0 = No DR**, **1 = DR Present**

---

## Why This Repository?

A clinician reviewing a retinal image wants to answer: *does this image show signs of DR?* This notebook trains and evaluates multiple supervised models on the dataset, including:

- Logistic Regression (baseline)
- Random Forest
- Gradient Boosting

It also includes feature engineering (e.g., `total_ma`, `total_exudate`, `lesion_score`) and evaluation with cross-validation and test-set metrics.

---

## Included Files

- `DR_Classification_Debrecen.ipynb` — complete end-to-end ML pipeline
- `dr_debrecen.csv` — dataset used by the notebook
- `requirements.txt` — Python dependencies
- `.gitignore` — excludes `venv/`

