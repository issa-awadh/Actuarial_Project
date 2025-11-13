Here is a detailed, professional `README.md` template for your project. It is structured to guide a technical or business audience through your work, from the problem statement to the financial impact.

### **Actuarial Data Science Project: AI-Enhanced Life Insurance Underwriting**

#### **1. Executive Summary**
This project demonstrates the application of Machine Learning (XGBoost) to revolutionize life insurance underwriting in the Kenyan market. By moving beyond traditional Generalized Linear Models (GLMs) to AI-driven risk scoring, we uncover hidden non-linear risk factors (e.g., the "Deadly Triad" of Hypertension, Diabetes, and Smoking) and optimize pricing strategies.

**Key Achievements:**
* **Performance:** Achieved an AUC of **0.797** (vs. 0.794 for GLM) and a top-decile Lift of **4.78x** (vs. 4.12x).
* **Financial Impact:** The AI model generates an additional **KSh 174 Million** in lifetime profit compared to the traditional approach.
* **Strategic Value:** Successfully segmented the market into Micro (Imarika), Standard (Fanaka), and Premier (Dhahabu) tiers, expanding coverage to **76 additional families** while reducing claims risk.

#### **2. The Business Problem**
Traditional underwriting relies on linear scorecards that often:
* **Overprice healthy applicants:** Leading to high lapse rates as good customers leave for cheaper competitors.
* **Underprice complex risks:** Failing to catch interactions (e.g., Obesity is significantly riskier for older applicants than younger ones).
* **Limit market reach:** "One-size-fits-all" pricing excludes low-income demographics.

#### **3. Methodology**

**Phase 1: Data Simulation (The "Digital Twin")**
We generated a synthetic dataset of 10,000 applicants calibrated to **Kenya Demographic and Health Survey (KDHS 2022)** statistics.
* *Key Features:* Age, BMI, Smoking Status (17% Male vs <1% Female), Hypertension (24% prevalence), Occupation (Office vs. Jua Kali).

**Phase 2: Feature Engineering**
We created actuarial interaction terms to capture complex risk:
* `Comorbidity_Burden_Index`: Weighted score of multiple diseases.
* `High_Risk_Cluster`: Identifies applicants with >2 simultaneous risk factors.

**Phase 3: The "Ground Truth"**
We simulated a realistic 20-year mortality risk using a non-linear function that penalizes:
* **The Deadly Triad:** (Smoking + HTN + Diabetes) = 55% risk penalty.
* **The Obesity Cliff:** High BMI is only penalized heavily if Age > 50.

**Phase 4-6: The Modeling Tournament**
We trained and compared four models:
1.  **GLM (ElasticNet):** The industry baseline.
2.  **Random Forest:** Robust but prone to overfitting.
3.  **LightGBM:** Fast gradient boosting.
4.  **XGBoost (Champion):** Tuned with *Monotonic Constraints* to ensure actuarial safety (risk never decreases as age increases).

**Phase 7: Explainability (SHAP)**
We used SHAP values to "open the black box":
* **Global Importance:** Confirmed that `Comorbidity_Burden` and `Age` are the top drivers.
* **Interaction Plots:** Visually proved the AI found the "Obesity Cliff" (non-linear BMI risk).
* **Reason Codes:** Generated individual explanations for every declined applicant.

**Phase 9: Financial Simulation (The "Kenyan Advantage")**
We simulated a portfolio of 3,000 applicants under three strategies:
* **Flat Pricing:** Everyone pays KSh 25,000.
* **GLM Strategy:** Traditional risk scoring.
* **AI Strategy:** Dynamic pricing (KSh 15k - 75k) and 3-tier product segmentation.

#### **4. Key Results**

| Metric | Traditional (GLM) | AI-Enhanced (XGBoost) | Impact |
| :--- | :--- | :--- | :--- |
| **Policies Sold** | 2,202 | **2,339** | **+6% Growth** |
| **Net Profit (Lifetime)** | KSh 481M | **KSh 655M** | **+36% Profit** |
| **Profit per Customer** | KSh 218k | **KSh 280k** | **+28% Efficiency** |
| **Loss Ratio** | 8.4% | **7.1%** | **-15% Risk** |

#### **5. Fairness & Ethics Audit**
* **Gender Bias:** The model predicts higher risk for males (1.2% vs 0.7%), but this is entirely explained by the 17x higher smoking prevalence in males. It is *not* gender bias; it is medical risk assessment.
* **Socioeconomic Fairness:** There is negligible correlation (0.02) between Education Level and Predicted Risk, ensuring fair access regardless of income.

#### **6. How to Run This Project**
1.  **Prerequisites:** Python 3.8+, Scikit-Learn, XGBoost, SHAP, Pandas, NumPy, Matplotlib, Seaborn.
2.  **Installation:** `pip install -r requirements.txt`
3.  **Execution:** Run the Jupyter Notebook `AI_Enhanced_Life_Insurance.ipynb` sequentially.

#### **7. Future Work**
* Integration with M-Pesa APIs for real-time premium collection.
* Incorporating IoT (wearable) data to refine the `ExerciseFrequency` feature.
* Expanding the model to cover Critical Illness riders.

---
**Author:** Issa
**Role:** Actuary & Data Scientist
**Date:** November 2025
