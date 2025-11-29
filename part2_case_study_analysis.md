# Part 2: Case Study Analysis (40%)

## Case 1: Biased Hiring Tool

### Scenario
Amazon's AI recruiting tool penalized female candidates by systematically downranking resumes that contained indicators of gender, such as the word "women's" (e.g., "women's chess club captain") or graduation from all-women's colleges. The tool was trained on 10 years of resumes submitted to Amazon, predominantly from male candidates in a male-dominated tech industry.

---

### Task 1: Identify the Source of Bias

The bias in Amazon's hiring tool stemmed from multiple interconnected sources:

#### 1. **Historical Training Data Bias (Primary Source)**
- **Problem**: The model was trained on resumes submitted to Amazon over 10 years, during which the company's technical workforce was predominantly male
- **Mechanism**: The AI learned to associate successful hiring outcomes with patterns found in male resumes
- **Impact**: The system essentially learned that "being male" correlated with "being hired," creating a discriminatory feedback loop

#### 2. **Sample Selection Bias**
- **Problem**: The training dataset was not representative of the qualified candidate pool, only of those who previously applied
- **Mechanism**: Women may have been underrepresented in applications due to Amazon's reputation or industry perception
- **Impact**: The model optimized for historical patterns rather than actual job performance potential

#### 3. **Proxy Variable Discrimination**
- **Problem**: The algorithm identified and penalized gender proxies it discovered in the data
- **Mechanism**: Words like "women's" in activities, all-women's colleges, or even linguistic patterns associated with female communication styles
- **Impact**: Even without explicit gender labels, the model learned to discriminate based on correlated features

#### 4. **Model Design Flaw**
- **Problem**: The objective function rewarded matching historical hiring patterns without fairness constraints
- **Mechanism**: The model was optimized for prediction accuracy based on past decisions, not for equitable outcomes
- **Impact**: The system amplified existing human biases rather than correcting them

#### 5. **Lack of Bias Testing and Validation**
- **Problem**: Insufficient pre-deployment testing for gender bias
- **Mechanism**: No fairness metrics or disaggregated performance evaluation by gender
- **Impact**: The bias went undetected until the system was already in use

---

### Task 2: Propose Three Fixes to Make the Tool Fairer

#### **Fix 1: Data Rebalancing and Augmentation**

**Implementation:**
- **Stratified Sampling**: Create a balanced training set with equal representation of successful male and female candidates
- **Synthetic Data**: Generate synthetic resumes for underrepresented groups using controlled variations
- **Temporal Weighting**: Give more weight to recent data when gender diversity improved
- **Outcome Relabeling**: Instead of using "hired/not hired" as labels, use post-hiring performance metrics that are validated to be unbiased

**Technical Approach:**
```python
# Pseudocode
def rebalance_dataset(data):
    male_resumes = data[data['gender'] == 'M']
    female_resumes = data[data['gender'] == 'F']

    # Undersample majority class or oversample minority class
    min_size = min(len(male_resumes), len(female_resumes))
    balanced_data = pd.concat([
        male_resumes.sample(n=min_size),
        female_resumes.sample(n=min_size)
    ])

    return balanced_data
```

**Expected Impact:**
- Removes historical imbalance that taught the model to favor male candidates
- Ensures the model learns job-relevant patterns rather than gender correlations

---

#### **Fix 2: Adversarial Debiasing and Fairness Constraints**

**Implementation:**
- **Adversarial Training**: Use a dual-model approach where one model tries to predict hiring success while an adversarial model tries to predict gender from the first model's internal representations
- **Fairness Constraints**: Add mathematical constraints to the optimization function requiring demographic parity or equalized odds
- **Remove Proxy Features**: Identify and remove or neutralize features highly correlated with gender

**Technical Approach:**
```python
# Using AI Fairness 360 framework
from aif360.algorithms.inprocessing import AdversarialDebiasing

# Train with adversarial debiasing
debiased_model = AdversarialDebiasing(
    privileged_groups=[{'sex': 1}],  # male
    unprivileged_groups=[{'sex': 0}],  # female
    scope_name='debiased_classifier',
    debias=True
)

# Add fairness constraint: equal opportunity
# P(Y=1|A=male,qualified) ≈ P(Y=1|A=female,qualified)
```

**Expected Impact:**
- Model cannot easily use gender (or proxies) to make predictions
- Ensures similar qualification levels receive similar scores regardless of gender

---

#### **Fix 3: Human-in-the-Loop Review with Explainability**

**Implementation:**
- **Explainable AI Integration**: Implement SHAP or LIME to explain why each resume received its score
- **Blind Review Option**: Allow removal of gender-identifying information before AI scoring
- **Human Override**: Require human recruiters to review AI recommendations, especially for borderline cases
- **Diverse Review Panels**: Ensure review panels have gender diversity to catch residual biases

**Technical Approach:**
```python
import shap

# Generate explanations for predictions
explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(resume_features)

# Flag resumes where gender-proxy features are highly influential
def flag_biased_predictions(shap_values, resume):
    gender_proxy_features = ['women', 'womens', 'college_name']

    for feature in gender_proxy_features:
        if abs(shap_values[feature]) > threshold:
            return "HUMAN_REVIEW_REQUIRED"

    return "AI_APPROVED"
```

**Expected Impact:**
- Provides accountability and transparency in AI decisions
- Catches edge cases where algorithmic bias persists
- Builds trust through human oversight

---

### Task 3: Suggest Metrics to Evaluate Fairness Post-Correction

#### **Metric 1: Demographic Parity (Statistical Parity)**
**Formula:**
```
P(Ŷ=1|A=male) ≈ P(Ŷ=1|A=female)
```

**Interpretation**: The probability of receiving a positive recommendation should be approximately equal for male and female candidates

**Threshold**: Ratio should be between 0.8 and 1.25 (80% rule from disparate impact analysis)

**Limitations**: Doesn't account for potential qualification differences between groups

---

#### **Metric 2: Equalized Odds**
**Formula:**
```
P(Ŷ=1|A=male,Y=1) = P(Ŷ=1|A=female,Y=1)  [True Positive Rate equality]
P(Ŷ=1|A=male,Y=0) = P(Ŷ=1|A=female,Y=0)  [False Positive Rate equality]
```

**Interpretation**: Among truly qualified candidates, male and female applicants should have equal probability of positive recommendations. Among unqualified candidates, both groups should have equal false positive rates.

**Threshold**: Difference should be < 0.05 (5 percentage points)

**Advantages**: More robust than demographic parity; accounts for actual qualifications

---

#### **Metric 3: Equal Opportunity Difference**
**Formula:**
```
EOD = |P(Ŷ=1|A=male,Y=1) - P(Ŷ=1|A=female,Y=1)|
```

**Interpretation**: Focuses specifically on true positive rates—ensuring qualified candidates from all groups have equal chances

**Threshold**: EOD < 0.1 (10% difference)

**Use Case**: Most relevant for hiring where we want to ensure we don't miss qualified candidates from any group

---

#### **Metric 4: Calibration Across Groups**
**Formula**:
```
P(Y=1|Ŷ=p,A=male) ≈ P(Y=1|Ŷ=p,A=female) for all score values p
```

**Interpretation**: A score of 0.7 should mean "70% chance of success" for both male and female candidates

**Implementation**: Calculate actual success rates within score bins for each demographic

---

#### **Metric 5: Individual Fairness Metric**
**Formula**:
```
If candidate_i ≈ candidate_j in qualifications, then |score_i - score_j| < ε
```

**Interpretation**: Similar candidates should receive similar scores regardless of gender

**Implementation**: Use distance metrics on resume features (excluding gender) and ensure score differences correlate with qualification differences, not demographic differences

---

#### **Comprehensive Evaluation Framework**

```python
def evaluate_fairness(model, test_data):
    """
    Comprehensive fairness evaluation
    """
    results = {}

    # 1. Demographic Parity
    male_positive_rate = (test_data[test_data['gender']=='M']['prediction']==1).mean()
    female_positive_rate = (test_data[test_data['gender']=='F']['prediction']==1).mean()
    results['demographic_parity_ratio'] = female_positive_rate / male_positive_rate

    # 2. Equal Opportunity Difference
    male_tpr = true_positive_rate(test_data[test_data['gender']=='M'])
    female_tpr = true_positive_rate(test_data[test_data['gender']=='F'])
    results['equal_opportunity_diff'] = abs(male_tpr - female_tpr)

    # 3. Equalized Odds (TPR and FPR)
    male_fpr = false_positive_rate(test_data[test_data['gender']=='M'])
    female_fpr = false_positive_rate(test_data[test_data['gender']=='F'])
    results['fpr_difference'] = abs(male_fpr - female_fpr)

    # 4. Calibration
    results['calibration_by_group'] = check_calibration(test_data)

    return results
```

---

## Case 2: Facial Recognition in Policing

### Scenario
A facial recognition system deployed by police departments shows significantly higher error rates when identifying minorities, particularly Black and Asian individuals, compared to White individuals. This has led to documented cases of wrongful arrests and detention.

---

### Task 1: Discuss Ethical Risks

#### **1. Wrongful Arrests and Detention**

**Risk Description:**
- False positives disproportionately affect minority communities, leading to innocent people being arrested, detained, and potentially charged
- Real-world example: Robert Williams (Detroit, 2020) was wrongfully arrested based on facial recognition misidentification—he is Black

**Ethical Implications:**
- **Violation of Justice**: Unfair distribution of harm, with marginalized communities bearing disproportionate costs
- **Violation of Non-maleficence**: Direct harm to innocent individuals (trauma, lost wages, criminal records)
- **Amplification of Systemic Racism**: Technology reinforces existing patterns of discriminatory policing

**Cascading Effects:**
- Legal costs for wrongfully accused individuals
- Psychological trauma from false arrest
- Damage to reputation and employment prospects
- Erosion of community trust in law enforcement
- Potential for violence during wrongful arrests

---

#### **2. Privacy Violations**

**Risk Description:**
- Mass surveillance through facial recognition creates comprehensive tracking of individuals' movements and associations
- Particularly problematic in minority neighborhoods that are already over-policed
- No meaningful consent or opt-out mechanism

**Ethical Implications:**
- **Violation of Autonomy**: Individuals cannot control collection and use of their biometric data
- **Chilling Effect**: People may avoid public spaces, protests, or religious gatherings if they know they're being tracked
- **Asymmetric Power**: Government surveillance of citizens without reciprocal accountability

**Specific Concerns:**
- Tracking of protesters and political activists
- Religious profiling (e.g., identifying attendees at mosques)
- Creating databases of individuals without warrants or probable cause
- Potential for function creep (expanded use beyond original purpose)

---

#### **3. Reinforcement of Discriminatory Policing**

**Risk Description:**
- Facial recognition systems are often deployed in high-crime areas, which are disproportionately minority neighborhoods
- This creates feedback loops: more surveillance → more arrests → justification for more surveillance

**Ethical Implications:**
- **Intersectional Discrimination**: Combines racial bias in algorithms with racial bias in policing practices
- **Predictive Bias**: Systems may encode existing disparities in who police look for
- **Erosion of Due Process**: Over-reliance on technology may reduce human judgment and investigation

**Systemic Impact:**
- Deepens racial disparities in criminal justice system
- Normalizes surveillance of minority communities
- Reduces resources for community policing and prevention

---

#### **4. Lack of Accountability and Transparency**

**Risk Description:**
- Many facial recognition systems are proprietary "black boxes"
- Police departments often lack technical expertise to evaluate system accuracy
- Limited judicial oversight or public knowledge of deployment

**Ethical Implications:**
- **Opacity**: Defendants may not know facial recognition was used in their arrest
- **Irrefutability**: Technology seen as objective, making it hard to challenge
- **Vendor Unaccountability**: Private companies face limited liability for errors

---

#### **5. Technical Accuracy Disparities**

**Risk Description:**
- NIST study (2019) found facial recognition systems had false positive rates up to 100x higher for Asian and Black faces compared to White faces
- Error rates higher for women than men
- Particularly poor performance on Black women (intersectional bias)

**Root Causes:**
- Training datasets predominantly feature White faces
- Lighting and camera settings optimized for lighter skin tones
- Less diverse development teams with homogeneous testing

**Implications:**
- Technology not ready for high-stakes deployment
- Violates medical ethics principle: "first, do no harm"

---

### Task 2: Recommend Policies for Responsible Deployment

#### **Policy 1: Mandatory Accuracy Thresholds and Disaggregated Testing**

**Policy Requirements:**

1. **Minimum Accuracy Standards**:
   - No deployment unless system achieves <0.1% false positive rate across ALL demographic groups
   - Performance must be tested on representative datasets including diverse ages, genders, races, and skin tones
   - Annual recertification required

2. **Disaggregated Performance Reporting**:
   - Vendors must publicly report accuracy metrics broken down by:
     - Race/ethnicity
     - Gender
     - Age group
     - Skin tone (Fitzpatrick scale)
   - Independent third-party validation required

3. **Limitations on Use**:
   - Cannot be sole basis for arrest or search warrant
   - Must be corroborated with additional evidence
   - Results should only generate investigative leads, not probable cause

**Implementation:**
```
Any facial recognition system must achieve:
- False Positive Rate < 0.1% for each demographic group
- Disparity ratio between highest and lowest FPR < 1.5x
- True Positive Rate > 99% for each demographic group

Vendors must submit to NIST or equivalent testing annually.
```

**Enforcement**: Department funding contingent on compliance; civil liability for violations

---

#### **Policy 2: Strict Warrant Requirements and Judicial Oversight**

**Policy Requirements:**

1. **Warrant Requirement**:
   - Facial recognition use requires court-issued warrant based on probable cause
   - Exception only for imminent threat to life (with subsequent judicial review within 24 hours)
   - Warrants must specify:
     - Individual(s) being sought
     - Time frame for surveillance
     - Geographic limits
     - Data retention period

2. **Prohibition on Mass Surveillance**:
   - Ban on continuous, suspicionless surveillance of public spaces
   - Ban on real-time facial recognition at protests or First Amendment activities
   - Cannot be used to create databases of individuals without criminal warrants

3. **Exculpatory Evidence**:
   - When facial recognition excludes a suspect, that evidence must be shared with defense
   - Full disclosure to defendants when FR was used in their investigation

**Model Language:**
```
"No law enforcement agency shall use facial recognition technology
without a warrant issued by a judge based on probable cause, except
in cases of imminent threat to life. Any evidence derived from
warrantless facial recognition use shall be inadmissible in court."
```

---

#### **Policy 3: Transparency, Community Input, and Accountability Mechanisms**

**Policy Requirements:**

1. **Public Transparency**:
   - Public notice before deployment of facial recognition systems
   - Annual reports detailing:
     - Number of searches conducted
     - Demographic breakdown of individuals identified
     - Match accuracy and error rates
     - How FR contributed to arrests/prosecutions
     - False positive incidents and remediation

2. **Community Consent**:
   - Community forums and public comment periods before adoption
   - Elected body (city council) must approve deployment and budget
   - Ongoing community advisory board with power to recommend restrictions

3. **Accountability Mechanisms**:
   - **Audit Requirements**: Independent annual audits of FR use and accuracy
   - **Impact Assessments**: Mandatory algorithmic impact assessment before procurement
   - **Complaint Process**: Clear process for individuals to challenge FR identifications
   - **Liability**: Civil liability for departments and vendors in cases of wrongful arrest due to FR errors
   - **Officer Training**: Mandatory training on FR limitations, bias, and proper use

4. **Data Governance**:
   - Strict limits on data retention (e.g., 30 days for non-matches)
   - Ban on sharing FR databases with immigration enforcement or other agencies without separate warrants
   - Cybersecurity requirements to prevent breaches

**Community Oversight Structure:**
```
Establish Facial Recognition Oversight Board with:
- Community members (majority)
- Technical experts
- Civil liberties advocates
- Law enforcement representative

Powers:
- Review all FR deployments
- Access to system performance data
- Recommend policy changes to elected officials
- Investigate complaints
```

---

#### **Policy 4: Moratorium on High-Risk Uses**

**Immediate Bans:**

1. **Real-time surveillance** of protests, demonstrations, or religious gatherings
2. **Identification of children** under 18 (except for missing child cases with parental consent)
3. **Immigration enforcement** use of FR systems
4. **Employment and housing decisions** based on FR in public spaces
5. **Cross-referencing** with non-criminal databases (e.g., DMV photos, social media)

**Justification**: These uses pose unacceptable risks to civil liberties and disproportionately harm vulnerable populations

---

#### **Policy 5: Technical Safeguards and Human Review**

**Requirements:**

1. **Confidence Thresholds**: Only matches above 95% confidence shown to officers
2. **Multiple-Match Display**: Show top 5 candidates, not just top match
3. **Mandatory Human Verification**: Trained human analyst must review and confirm before investigative action
4. **Documentation**: Each FR use must be logged with justification
5. **Metadata**: Preserve system confidence scores and alternative matches for defense discovery

**Training Requirements:**
- Officers must complete bias training
- Technical training on FR limitations
- Understanding of higher error rates for minorities
- Prohibition on mentioning FR in affidavits without full accuracy disclosure

---

### Summary of Recommendations

| Policy | Primary Goal | Enforcement Mechanism |
|--------|-------------|----------------------|
| Accuracy Thresholds | Ensure technical reliability | Funding, certification, liability |
| Warrant Requirements | Protect constitutional rights | Exclusionary rule, judicial review |
| Transparency & Oversight | Democratic accountability | Public reporting, community boards |
| Moratorium on High-Risk Uses | Prevent worst harms | Legal prohibition |
| Technical Safeguards | Reduce errors in practice | Procedural requirements, training |

---

## Conclusion

Both case studies illustrate how AI systems can perpetuate and amplify societal biases:

- **Amazon's hiring tool** shows how historical discrimination in training data creates algorithmic bias, requiring technical fixes (debiasing, fairness constraints) and process changes (human oversight, explainability)

- **Facial recognition in policing** demonstrates how technical bias combines with deployment context to create severe civil liberties risks, requiring strong policy guardrails and community oversight

The solutions emphasize a **multi-layered approach**:
1. **Technical interventions** (balanced data, fairness algorithms)
2. **Process safeguards** (human review, explainability)
3. **Policy frameworks** (accuracy standards, warrant requirements)
4. **Democratic governance** (transparency, community input)

Ethical AI isn't just about better algorithms—it requires addressing the sociotechnical systems in which AI operates.
