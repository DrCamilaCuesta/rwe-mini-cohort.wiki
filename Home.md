# 🧪 RWE Mini Cohort — Home

Welcome to the documentation of the **RWE Mini Cohort Project**, developed as part of a professional portfolio by **Maria Camila Cuesta**.  

This project illustrates how to design, simulate, and analyze a small **observational cohort study** using **synthetic data**, with a focus on methods widely applied in **Real-World Evidence (RWE), Health Economics and Outcomes Research (HEOR), and Drug Safety Analytics**.

---

## 🎯 Purpose

The aim of this project is to showcase a compact but rigorous workflow that demonstrates:
- How to **generate synthetic patients** with realistic clinical characteristics.  
- How to **model outcomes** using multivariable logistic regression.  
- How to present results in terms of **Odds Ratios with 95% Confidence Intervals**.  
- How to evaluate model discrimination with **ROC curves and AUC**.  
- How to ensure reproducibility, reliability, and clarity with **unit tests** and structured documentation.  

This workflow mirrors the type of tasks carried out by analysts and scientists in the pharmaceutical industry and healthcare research settings.

---

## 🔬 What You Will Find Here

The wiki is organized into several sections that expand on different aspects of the project:

1. **[Methodology](Methodology)**  
   Explains the statistical model, the design of the synthetic cohort, how logistic regression works in this context, and how to interpret ORs and AUC.

2. **[Dataset & Ethics](Dataset_and_ethics)**  
   Describes the structure of the synthetic dataset, its variables, and the rationale for using synthetic data. Clarifies ethical considerations: no real patients, no PHI/PII, purely demonstrative.

3. **[Reproduction Guide](Reproduction_guide)**  
   Step-by-step instructions to install dependencies, run the notebook, generate outputs, and execute tests. This section ensures anyone can reproduce results with minimal setup.

4. **[Interpretation & Limits](Interpretation_and_limits)**  
   Provides guidance on interpreting the outputs responsibly. Explains the boundaries of what synthetic simulations can and cannot capture, and warns against over-interpretation.

---

## 📊 Key Features

- **Synthetic Cohort Generation**: Patients are created with variables such as age, sex, comorbidity, exposure status, and outcome.  
- **Adjusted Logistic Regression**: Models account for covariates and interactions, reporting ORs with 95% confidence intervals.  
- **Model Validation**: ROC AUC and visualizations provide evidence of discriminative performance.  
- **Professional Visuals**: Figures (ROC curve, OR plots) are designed for clarity and portfolio presentation.  
- **Reproducibility**: Includes unit tests, clear folder structure, and reproducible code with dependencies pinned in `requirements.txt`.  

---

## ⚖️ Why This Matters

In healthcare and pharmaceutical research, **observational studies** are key to understanding treatment effects outside of randomized clinical trials. This project reflects how data scientists and medical researchers:
- Structure **cohorts** and handle covariates.  
- Use **statistical modeling** to estimate associations.  
- Communicate results in a format suitable for decision-making.  

By simulating this workflow, the project demonstrates skills that are highly valued in roles bridging **medicine, data science, and pharma analytics**.

---

## 🚀 How to Use this Wiki

- Start with **Methodology** to understand the statistical foundation.  
- Explore **Dataset & Ethics** to see how data is created and why.  
- Follow the **Reproduction Guide** if you want to run the analysis yourself.  
- Review **Interpretation & Limits** to learn how to correctly communicate and contextualize the findings.  

---

## 📌 Note

All data used in this project is **synthetic**. The code, methodology, and documentation are designed for **educational and portfolio purposes only**.  
