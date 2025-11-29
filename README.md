# AI Ethics Assignment: Designing Responsible and Fair AI Systems

## Theme
"Designing Responsible and Fair AI Systems" 🌍⚖️

## Project Overview

This repository contains a comprehensive exploration of AI ethics principles, bias detection and mitigation, and ethical frameworks applied to real-world scenarios. The assignment evaluates understanding of AI ethics through theoretical analysis, case studies, practical bias auditing, and policy development.

---

## 📁 Repository Structure

```
AI-week7-project/
├── README.md                           # This file
├── requirements.txt                    # Python dependencies
├── part1_theoretical_understanding.md  # Part 1: Theory and principles
├── part2_case_study_analysis.md       # Part 2: Amazon hiring & facial recognition
├── part3_bias_audit.ipynb             # Part 3: COMPAS dataset analysis (Jupyter Notebook)
├── part4_ethical_reflection.md        # Part 4: Personal project reflection
└── bonus_healthcare_ai_policy.md      # Bonus: Healthcare AI guidelines
```

---

## 📚 Assignment Components

### Part 1: Theoretical Understanding (30%)
**File**: `part1_theoretical_understanding.md`

- **Short Answer Questions**:
  - Definition and examples of algorithmic bias
  - Difference between transparency and explainability
  - GDPR's impact on AI development

- **Ethical Principles Matching**:
  - Justice, Non-maleficence, Autonomy, Sustainability

**Key Topics**: Algorithmic bias, GDPR compliance, ethical AI principles

---

### Part 2: Case Study Analysis (40%)
**File**: `part2_case_study_analysis.md`

#### Case 1: Amazon's Biased Hiring Tool
- **Analysis**: Identified sources of bias (training data, proxy variables, model design)
- **Solutions**: Three comprehensive fixes including data rebalancing, adversarial debiasing, and human-in-the-loop review
- **Metrics**: Demographic parity, equalized odds, equal opportunity difference, calibration, and individual fairness

#### Case 2: Facial Recognition in Policing
- **Ethical Risks**: Wrongful arrests, privacy violations, reinforcement of discriminatory policing
- **Policy Recommendations**:
  - Mandatory accuracy thresholds with disaggregated testing
  - Warrant requirements and judicial oversight
  - Community transparency and accountability
  - Moratorium on high-risk uses
  - Technical safeguards and human review

**Key Focus**: Bias identification, remediation strategies, and policy frameworks

---

### Part 3: Practical Bias Audit (25%)
**File**: `part3_bias_audit.ipynb` (Jupyter Notebook)

#### Objective
Analyze the COMPAS Recidivism Dataset for racial bias using IBM's AI Fairness 360 toolkit.

#### What's Included

1. **Dataset Analysis**:
   - COMPAS recidivism risk scores
   - Racial distribution and recidivism rates
   - Feature exploration

2. **Bias Metrics**:
   - Statistical Parity Difference
   - Disparate Impact Ratio
   - Equal Opportunity Difference
   - False Positive/Negative Rate Disparities
   - Confusion matrix analysis by race

3. **Visualizations**:
   - Race distribution and recidivism rates
   - Performance metrics by demographic group
   - Confusion matrices comparison
   - Before/after bias mitigation comparison

4. **Bias Mitigation**:
   - Reweighing algorithm implementation
   - Comparative analysis of original vs. mitigated model
   - Evaluation of fairness improvements

5. **Report** (300+ words):
   - Summary of findings
   - Key insights on algorithmic bias
   - Remediation recommendations
   - Policy implications

#### Running the Notebook

```bash
# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook part3_bias_audit.ipynb
```

**Key Technologies**: Python, Pandas, Matplotlib, Seaborn, Scikit-learn, AI Fairness 360

---

### Part 4: Ethical Reflection (5%)
**File**: `part4_ethical_reflection.md`

#### Personal Project: AI-Powered Student Learning Assistant

**Reflection Areas**:
- **Justice**: Ensuring fair access across socioeconomic backgrounds
- **Non-maleficence**: Preventing over-reliance, mental health impacts, and misinformation
- **Autonomy**: Informed consent, user control, and transparency
- **Privacy**: GDPR/COPPA compliance and data minimization
- **Sustainability**: Environmental responsibility in AI deployment

**Framework**: Continuous ethical evaluation with bias audits, ethics review boards, and incident response planning

---

### Bonus Task: Healthcare AI Policy Proposal (Extra 10%)
**File**: `bonus_healthcare_ai_policy.md`

#### Comprehensive Ethical Framework for AI in Healthcare

**Three Main Pillars**:

1. **Patient Consent Protocols**:
   - Informed consent requirements
   - Tiered consent options
   - Special protections for vulnerable populations
   - Documentation standards

2. **Bias Mitigation Strategies**:
   - Algorithmic fairness requirements (5% accuracy disparity threshold)
   - Training data diversity mandates
   - Continuous bias monitoring
   - Health Equity Impact Assessments

3. **Transparency Requirements**:
   - Clinical transparency (real-time confidence scores, explanations)
   - Patient-facing transparency (right to explanation)
   - Institutional transparency (public reporting)
   - Regulatory compliance (FDA, HIPAA)

**Additional Safeguards**:
- Human-in-the-loop requirements
- Data privacy and security (HIPAA-Plus)
- Liability and accountability frameworks
- Continuous improvement protocols

**Implementation Roadmap**: Phased approach from immediate actions to long-term goals

---

## 🛠️ Installation and Setup

### Prerequisites
- Python 3.8+
- Jupyter Notebook
- pip package manager

### Installation Steps

```bash
# Clone the repository
git clone <repository-url>
cd AI-week7-project

# Install required packages
pip install -r requirements.txt

# Launch Jupyter Notebook for Part 3
jupyter notebook part3_bias_audit.ipynb
```

### Required Python Packages

```
aif360==0.5.0          # AI Fairness 360 toolkit
pandas==2.0.3          # Data manipulation
numpy==1.24.3          # Numerical computing
matplotlib==3.7.2      # Plotting
seaborn==0.12.2        # Statistical visualization
scikit-learn==1.3.0    # Machine learning
jupyter==1.0.0         # Jupyter environment
notebook==7.0.2        # Notebook interface
```

---

## 📊 Key Findings and Insights

### From COMPAS Bias Audit (Part 3)

1. **Significant Racial Disparities**:
   - African-American defendants had substantially higher false positive rates
   - Disparate impact ratios exceeded fairness thresholds
   - Unequal true positive rates across racial groups

2. **Successful Bias Mitigation**:
   - Reweighing algorithm reduced false positive rate disparity
   - Improved statistical parity and equal opportunity
   - Small accuracy trade-off acceptable for fairness gains

3. **Policy Implications**:
   - Current algorithmic risk assessment tools violate equal treatment principles
   - Strict fairness standards needed (FPR difference < 5%)
   - Human oversight essential for high-stakes decisions

### From Case Studies (Part 2)

1. **Amazon Hiring Tool**:
   - Historical bias in training data perpetuates discrimination
   - Proxy variables enable indirect discrimination
   - Multiple mitigation layers needed (data, model, process)

2. **Facial Recognition**:
   - Technical bias + deployment context = severe civil liberties risks
   - Accuracy disparities up to 100x for certain demographics
   - Strong policy frameworks essential before deployment

---

## 🎯 Learning Outcomes

This assignment demonstrates:

✅ **Theoretical Knowledge**: Understanding of algorithmic bias, fairness metrics, ethical principles, and regulatory frameworks (GDPR)

✅ **Critical Analysis**: Ability to identify bias sources, evaluate ethical risks, and propose comprehensive solutions

✅ **Technical Skills**: Hands-on experience with AI Fairness 360, bias detection, and mitigation algorithms

✅ **Policy Development**: Creation of practical, enforceable guidelines for responsible AI deployment

✅ **Ethical Reasoning**: Balancing competing values (accuracy vs. fairness, personalization vs. privacy)

---

## 📖 References and Resources

### Frameworks and Guidelines
- [EU Ethics Guidelines for Trustworthy AI](https://digital-strategy.ec.europa.eu/en/library/ethics-guidelines-trustworthy-ai)
- [GDPR (General Data Protection Regulation)](https://gdpr.eu/)

### Tools and Libraries
- [AI Fairness 360 (IBM)](https://github.com/Trusted-AI/AIF360)
- [AI Fairness 360 Documentation](http://aif360.mybluemix.net/)

### Datasets
- [COMPAS Recidivism Dataset (ProPublica)](https://github.com/propublica/compas-analysis)
- [ProPublica's COMPAS Analysis](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing)

### Academic Resources
- Barocas, S., Hardt, M., & Narayanan, A. (2019). *Fairness and Machine Learning*
- O'Neil, C. (2016). *Weapons of Math Destruction*
- Noble, S. U. (2018). *Algorithms of Oppression*

---

## 🤝 Contributing and Collaboration

This project was developed as part of the PLP Academy AI Ethics Assignment. For peer group discussions and collaboration:

- Join the **#AIEthicsAssignment** discussion on PLP Academy Community
- Share insights and learnings with your peer group
- Contribute to the broader conversation on ethical AI development

---

## 📝 Grading Rubric Alignment

| Criteria | Weight | Coverage in This Project |
|----------|--------|--------------------------|
| **Theoretical Accuracy** | 30% | Part 1: Comprehensive answers with real-world examples |
| **Case Study Depth & Solutions** | 40% | Part 2: Detailed analysis of both cases with actionable solutions |
| **Technical Audit Execution** | 25% | Part 3: Complete bias audit with visualizations and code |
| **Reflection & Creativity** | 5% | Part 4: Thoughtful ethical reflection on personal project |
| **Bonus** | 10% | Bonus: Professional healthcare AI policy document |

**Total Possible**: 110% (with bonus)

---

## 🌟 Why This Matters

### Societal Impact
Ethical AI prevents harm and fosters trust in technology. Biased algorithms can perpetuate discrimination in hiring, criminal justice, healthcare, and beyond. This work contributes to building fair, transparent, and accountable AI systems.

### Career Skill
Employers increasingly prioritize ethical competency in AI roles. Understanding fairness metrics, bias mitigation, and regulatory compliance is essential for responsible AI practitioners.

### Human-Centric Technology
The goal is not just smarter AI, but AI that serves all people fairly and safely. This assignment demonstrates commitment to building technology that respects human dignity, rights, and equity.

---

## 📧 Contact and Support

For questions or issues:
- Review the [AI Fairness 360 GitHub Repository](https://github.com/Trusted-AI/AIF360)
- Join discussions on PLP Academy Community
- Consult course materials and resources

---

## 📅 Timeline

**Assignment Duration**: 7 days
**Submission Components**:
- ✅ Written Answers: All markdown files (Parts 1, 2, 4, Bonus)
- ✅ Code & Visualizations: Jupyter Notebook (Part 3)
- ✅ Bonus Article: Healthcare AI Policy for community sharing

---

## 🔍 Pro Tips for Using This Repository

1. **Start with Part 1** to build theoretical foundation
2. **Read Part 2 case studies** to see principles applied
3. **Run Part 3 notebook** to gain hands-on experience
4. **Reflect with Part 4** to apply learnings to your own work
5. **Study the Bonus policy** to see how ethics translates to governance

### For the Practical Audit (Part 3):
- Ensure all dependencies are installed before running cells
- Execute cells sequentially (some depend on previous outputs)
- Visualizations are automatically saved as PNG files
- Modify code to experiment with different fairness metrics
- Try additional mitigation algorithms from AIF360

---

## 📜 License and Attribution

This project is created for educational purposes as part of the PLP Academy AI Ethics Assignment.

**Dataset Attribution**: COMPAS dataset compiled by ProPublica for investigative reporting on algorithmic bias.

**Framework Attribution**: AI Fairness 360 developed by IBM Research.

---

## 🎓 Acknowledgments

- **PLP Academy** for the comprehensive AI ethics curriculum
- **IBM Research** for the AI Fairness 360 toolkit
- **ProPublica** for investigative work on algorithmic bias and public datasets
- **Peer group members** for collaborative learning and discussion

---

**Build AI that's fair, transparent, and human-centric! 🌟**

---

*Last Updated: November 2025*
*Version: 1.0*
*Repository: AI-week7-project*
