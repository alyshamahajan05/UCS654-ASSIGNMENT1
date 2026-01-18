
# UCS654 Predictive Analysis Using Statistics
# Assignment-1
## Learning Probability Density Functions using Roll-Number-Parameterized Non-Linear Model
## 1. Introduction

This assignment focuses on understanding probability density functions by working with real air quality data. A nonlinear mathematical transformation is applied to the data, and the parameters of the resulting distribution are learned. To make each student’s work unique, the transformation is defined using the university roll number.

---

## 2. Dataset Information

The dataset used for this assignment is the *India Air Quality Dataset* collected from Kaggle. From the complete dataset, only the nitrogen dioxide (NO₂) concentration values are used for analysis. These values are represented by the variable `x`. Any missing or incorrect data entries were removed before performing further computations.

---

## 3. Approach and Method

The overall approach consists of two main stages as described below.

---

### Step 1: Nonlinear Transformation Based on Roll Number

Each NO₂ data value `x` is converted into a new value `z` using a nonlinear equation:

z = x + a_r · sin⁻¹(b_r · x)

The parameters `a_r` and `b_r` are calculated from the university roll number `r` using the following formulas:

a_r = 0.05 × (r mod 7)
b_r = 0.3 × (r mod 5 + 1)


For the roll number **102303731**, the parameter values are:

| Parameter | Computed Value |
|----------|---------------|
| a_r | 0.25 |
| b_r | 0.6 |

Since the inverse sine function is valid only for values between `-1` and `1`, the transformation is applied only to those data points that satisfy:

-1 ≤ b_r · x ≤ 1


This condition ensures that the transformation remains mathematically valid.

---

### Step 2: Estimation of the Probability Density Function

After applying the nonlinear transformation, the probability density function of the transformed variable `z` is assumed to follow the form:

p̂(z) = c · e^(-λ (z − μ)²)


The goal is to determine the parameters `μ`, `λ`, and `c` using the transformed data.

---

### Parameter Calculation

The parameters are estimated using basic statistical measures:

**Mean:**

μ = (1 / N) Σ zᵢ

**Variance:**

σ² = (1 / N) Σ (zᵢ − μ)²

**Lambda parameter:**

λ = 1 / (2σ²)

**Normalization constant:**

c = √(λ / π)


These calculations ensure that the probability density function is properly scaled and centered.

---

## 4. Results

The final estimated values of the distribution parameters are shown below:

| Parameter | Meaning | Estimated Value |
|----------|--------|-----------------|
| μ | Mean of transformed data | 19.316753706366857 |
| λ | Distribution spread |0.0018482715364983285 |
| c | Normalization factor | 0.02602309542680773 |

*Note: The numerical results depend on the valid data points after applying the transformation constraints.*

---

## 5. Key Observations

- The roll-number-based mapping introduces a controlled nonlinear effect.
- The resulting distribution has a shape similar to a Gaussian curve.
- Parameter estimation relies on standard statistical concepts.
- The method guarantees different models for different roll numbers.

---

## 6. Summary

In this assignment, air quality data containing NO₂ measurements was analyzed using a roll-number-based nonlinear transformation. A probability density function was then learned from the transformed values, and its parameters were calculated using the sample mean and variance. This exercise helps reinforce fundamental ideas related to probability distributions and data modeling.

---

## 7. Histogram
 
<img width="708" height="470" alt="download" src="https://github.com/user-attachments/assets/5de61e0e-220e-480b-8728-3b72fa814d72" />

## 8. Software and Tools

- Google Colab (for executing the computations)
- Python
