# Part 1: Theoretical Understanding (30%)

## 1. Short Answer Questions

### Q1: Define algorithmic bias and provide two examples of how it manifests in AI systems.

**Answer:**

**Algorithmic bias** refers to systematic and repeatable errors in computer systems that create unfair outcomes, particularly discriminating against certain groups of people based on characteristics such as race, gender, age, or socioeconomic status. This bias typically stems from biased training data, flawed algorithm design, or the way AI systems are deployed and used.

**Two Examples:**

1. **Credit Scoring Systems**: AI-powered credit scoring algorithms have been shown to systematically deny loans or offer worse terms to applicants from minority communities. This occurs because historical lending data reflects past discriminatory practices, and when AI models learn from this data, they perpetuate these biases. For instance, zip codes used as proxy variables can discriminate against predominantly Black or Hispanic neighborhoods.

2. **Healthcare Diagnostic Systems**: An algorithm widely used in US hospitals to predict which patients would benefit from extra medical care was found to systematically underestimate the health needs of Black patients compared to White patients with the same health conditions. The bias occurred because the algorithm used healthcare costs as a proxy for health needs, but Black patients historically have less money spent on them due to unequal access to care, creating a feedback loop of discrimination.

---

### Q2: Explain the difference between transparency and explainability in AI. Why are both important?

**Answer:**

**Transparency** refers to the openness about how an AI system operates at a systemic level. It includes:
- Disclosure of what data was used to train the model
- Information about the algorithm's development process
- Documentation of the model's intended use cases and limitations
- Clear communication about when and how AI is being used

**Explainability** (or interpretability) refers to the ability to understand and articulate how an AI system arrives at specific decisions or predictions. It answers the question "Why did the AI make this particular decision?"

**Key Differences:**
- Transparency is about **process disclosure** (what the system does)
- Explainability is about **decision justification** (why it does it)
- A system can be transparent without being explainable (e.g., publishing a complex neural network's architecture)
- A system can provide explanations without full transparency (e.g., approximation methods for black-box models)

**Why Both Are Important:**

1. **Accountability**: Transparency enables external auditing and accountability, while explainability allows individuals to understand and challenge decisions that affect them.

2. **Trust**: Users are more likely to trust AI systems when they understand both how the system works (transparency) and why specific decisions were made (explainability).

3. **Debugging and Improvement**: Transparency helps developers identify systemic issues, while explainability helps diagnose specific prediction errors.

4. **Legal Compliance**: Regulations like GDPR require both disclosure of automated decision-making (transparency) and the right to explanation (explainability).

5. **Fairness**: Explainability helps detect discriminatory patterns in individual decisions, while transparency reveals structural biases in the overall system.

---

### Q3: How does GDPR (General Data Protection Regulation) impact AI development in the EU?

**Answer:**

The **General Data Protection Regulation (GDPR)**, enforced since May 2018, significantly impacts AI development in the European Union through several key provisions:

**1. Right to Explanation (Article 22)**
- Individuals have the right not to be subject to decisions based solely on automated processing that significantly affects them
- When automated decision-making is used, individuals can request meaningful information about the logic involved
- AI developers must design systems that can provide human-understandable explanations

**2. Data Minimization and Purpose Limitation (Articles 5 & 6)**
- AI systems can only collect and process data that is necessary and relevant for specified purposes
- This restricts the common AI practice of collecting massive datasets "just in case"
- Repurposing data for new AI applications requires new legal basis and user consent

**3. Privacy by Design and Default (Article 25)**
- AI systems must incorporate data protection from the design phase
- Default settings must provide the highest privacy protection
- Developers must conduct Data Protection Impact Assessments (DPIAs) for high-risk AI

**4. Consent Requirements (Article 7)**
- Training AI models on personal data requires explicit, informed, and freely given consent
- Consent must be easily withdrawable, creating challenges for model retraining
- Pre-trained models may need documentation of consent trail

**5. Right to Erasure/"Right to be Forgotten" (Article 17)**
- Individuals can request deletion of their personal data
- This creates technical challenges for AI: how to "unlearn" specific data points from trained models
- May require maintaining training data provenance and model versioning

**6. Data Protection Officers (Article 37)**
- Organizations using AI for large-scale data processing must appoint DPOs
- DPOs must be involved in AI system design and deployment decisions

**Practical Impacts on AI Development:**

- **Increased Development Costs**: Compliance requires additional technical infrastructure, documentation, and legal review
- **Algorithmic Transparency**: Need for interpretable models or explanation mechanisms
- **Data Governance**: Strict data lineage tracking and documentation requirements
- **Innovation Constraints**: Some argue GDPR limits AI innovation, while others see it as driving responsible development
- **Competitive Implications**: EU companies face stricter regulations than competitors in some other jurisdictions
- **Global Influence**: GDPR has become a de facto global standard, with many non-EU companies adopting similar practices

---

## 2. Ethical Principles Matching

Match the following principles to their definitions:

**A) Justice**
**B) Non-maleficence**
**C) Autonomy**
**D) Sustainability**

**Definitions:**

1. Ensuring AI does not harm individuals or society. → **B) Non-maleficence**

2. Respecting users' right to control their data and decisions. → **C) Autonomy**

3. Designing AI to be environmentally friendly. → **D) Sustainability**

4. Fair distribution of AI benefits and risks. → **A) Justice**

---

## Summary

This section demonstrates understanding of:
- **Algorithmic bias**: Its definition and real-world manifestations in credit and healthcare systems
- **Transparency vs. Explainability**: Distinct but complementary concepts crucial for trustworthy AI
- **GDPR Impact**: How European data protection law shapes AI development practices
- **Ethical Principles**: Core frameworks guiding responsible AI design (Justice, Non-maleficence, Autonomy, Sustainability)

These theoretical foundations are essential for analyzing the case studies and conducting the practical fairness audit in subsequent sections.
