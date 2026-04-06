1: Ethical Business Plan (minimum 1500 words FOR section C + words for section A&B)
Business plans do not typically address potential ethical issues for the company. You are going to create an "Ethical Business Plan" which does address ethical issues (see section 1.C). (you must keep these section/sub-section names exactly to facilitate peer reviewing).

# WhosHome: Project Overview & Vision

## 1.A. Company Name
**WhosHome**

---

## 1.B. Long-Term Vision Statement

### 1.B.1 Goals
Our primary ambition is to help people share living spaces better by providing a smart-home product that is genuinely useful without becoming invasive. We aim to leverage secure location tools to foster trust and clarity in everyday life, significantly improving household coordination while strictly minimizing unnecessary data collection. 

Beyond the product itself, we are committed to building an ethically responsible company that prioritizes integrity in both its outward market presence and its inward corporate culture.

### 1.B.2 Idea Origination
WhosHome originated from academic discussions regarding technology ethics, shaped by growing concerns over privacy, unethical data distribution, and the vulnerabilities of modern cybersecurity. 

We recognized a critical gap in the market: while people living together have a real need for coordination and awareness, most existing "optimization" solutions exploit user information or over-collect personal data. In response, we developed our core product—a **smart-home visual bucketed location display**—designed to provide housemates with the "where" without compromising the "who" or the "why."

### 1.B.3 Purpose / Values / Mission
> **“We’re here to help people share space better using secure location tools designed for trust, clarity, and everyday life.”**

At WhosHome, our mission is anchored by three distinct ethical pillars:

#### 🟢 Outward Ethics
* **Accessibility:** Technology should be usable by everyone, regardless of technical ability.
* **Sustainability:** Products must be recyclable and designed for longevity.
* **Maintainability:** We combat planned obsolescence by ensuring our tools are easy to repair and update.

#### 🔵 Inward Ethics
* **Employee Influence:** We foster an environment where employees have a genuine voice in the company’s trajectory.
* **Decentralization:** Decision-making is distributed, ensuring multiple perspectives guide our milestones.

#### 🔒 Data Ethics
* **Encrypted Location:** All location data is encrypted at rest and in transit.
* **Voluntary Consent:** We operate solely on a model of voluntary data surrender and explicit user consent.
* **Transparency:** We maintain total clarity regarding what is shared versus what remains private.
* **Data Integrity:** We have a strict "No-Sell" policy; personal data is never used as a commodity.

---

### 1.B.4 Key Questions
As we grow, we use these three questions as our moral and operational compass:

1. **How can we help people coordinate shared living spaces without turning the home into a surveillance environment?**
2. **How can we design useful smart-home tools while ensuring data is shared only with meaningful consent and transparency?**
3. **How can our company grow without sacrificing privacy, maintainability, sustainability, or employee voice?**


1.C. Strategy with Ethical Impacts AND Ethical Safeguards: for the next 3 to 5 years you will create a list of OKRs w/ metrics, Experiments, Ethical impacts/issues and Ethical Safeguards. You should have a minimum of 3 OKRs . The documentation for EACH OKR is 500 words minimum (total for 3 OKRs is 1500 words minimum)

### Objective

Ensure that WhosHome maintains a verifiably secure, privacy-preserving system architecture that prevents the storage or leakage of sensitive user data.

### Key Result

WhosHome will conduct a comprehensive quarterly audit, supported by Software Bills of Materials (SBOMs), to verify that no system components collect, store, or transmit logs related to user location or activity. The goal is to achieve 100% compliance across all software components and dependencies.

This OKR involves several stakeholders. The primary stakeholders are users, particularly young adults and renters (ages 18–35) who value both convenience and privacy. These users may come from diverse socioeconomic backgrounds and rely on shared living environments. Secondary stakeholders include the WhosHome development team, third-party software vendors whose components are included in the SBOM, and regulatory bodies concerned with data protection and cybersecurity standards.

The SBOM plays a critical role by documenting every software component used in the system, including third-party libraries. This ensures that hidden or indirect data collection mechanisms cannot be introduced without detection. The quarterly audits will analyze these SBOMs alongside system behavior to confirm compliance. The relationship between stakeholders is centered on trust: users rely on the company to protect their data, while the company relies on transparent supply chains and audits to maintain that trust and meet regulatory expectations.

---

## 1.C.1: Metric(s) with Experimentation

To evaluate the success of this OKR, the following metrics and experiments will be used:

### Metric 1: Audit Compliance Rate

Defined as the percentage of software components verified to be free of location or activity logging.

**Experiment:**  
Each quarter, a full system audit will be conducted using automated tools and manual review. The SBOM will be analyzed to identify all components. Each component will be tested for data collection behavior through static code analysis and runtime monitoring. Compliance is achieved if 100% of components show no evidence of logging sensitive data.

---

### Metric 2: SBOM Coverage Completeness

Defined as the percentage of software components fully documented in the SBOM.

**Experiment:**  
An internal verification process will compare deployed software against the SBOM. Any undocumented component will be flagged. The target is 100% SBOM completeness. Random sampling audits will also be conducted to ensure no hidden dependencies exist.

---

### Metric 3: User Trust Score (Privacy Confidence)

Measured through a user survey question:

> “On a scale of 1–10, how confident are you that WhosHome does not track or store your location or activity data?”

**Experiment:**  
A study of 300 users across target demographics will be conducted every six months. Users will be informed about the audit process and SBOM transparency features. A score of 8 or higher will indicate strong trust. The goal is for at least 85% of users to report high confidence.

## 3: Ethical Impact(s) / Issue(s)

A key ethical issue related to this OKR is the potential failure of audits or SBOM processes to detect hidden data collection, especially within third-party software components. Even with strong intentions, supply chain vulnerabilities can introduce unethical data practices.

This concern is supported by real-world cases involving software supply chain attacks and hidden data collection. As noted in discussions of software transparency, incomplete knowledge of dependencies can lead to unintended privacy violations [1]. A relevant example of unintended data exposure is the Equifax data breach, where a failure to properly manage and update a third-party software component resulted in the exposure of sensitive personal information of millions of users, demonstrating the risks associated with insufficient software supply chain transparency [2].

### Scenario

A third-party library included in the system contains hidden telemetry features that log user behavior. If this component is not properly documented in the SBOM or not thoroughly audited, user data could be collected without consent, violating WhosHome’s core principles.

---

### Expected Ethical Impact Risk Table

| Stakeholder             | Financial Risk | Privacy Risk | Conflicting Interest | Violation of Rights |
|------------------------|---------------|--------------|----------------------|---------------------|
| Users                  | Low           | High         | Mid                  | High                |
| Company                | High          | Mid          | High                 | Mid                 |
| Third-Party Vendors    | Mid           | Low          | High                 | Low                 |
| Government/Regulators  | Low           | Mid          | Low                  | Low                 |

---

### Analysis of Ethical Impact Risk

**Users:**  
Privacy risk is high because any failure in the system could expose sensitive behavioral patterns. Violation of rights is also high if users are unknowingly tracked. Financial risk is low, but trust damage could indirectly affect users’ well-being.

**Company:**  
Financial risk is high due to potential reputational damage and legal consequences. Conflict of interest is high because the company may face pressure to adopt convenient third-party tools that are not fully transparent.

**Third-Party Vendors:**  
Conflict of interest is high because vendors may prioritize functionality or analytics over strict privacy requirements. Their financial risk is moderate if they lose contracts due to non-compliance.

**Government / Regulators:**  
Privacy risk is moderate as they are responsible for enforcing standards. Other risks are low due to their oversight role.

---

## 4: Ethical Safeguards

To address these risks, WhosHome will implement several safeguards:

### 1. Mandatory SBOM Verification and Transparency

All software components must be included in a continuously updated SBOM. The SBOM will be reviewed quarterly and made partially accessible to users for transparency.

- **Who is involved:** cybersecurity experts, software engineers, and external auditors  
- **Implementation:** automated SBOM generation tools integrated into the development pipeline  
- **Measurement:** percentage of components accurately documented and verified  

---

### 2. Independent Third-Party Audits

External cybersecurity firms will conduct independent audits to validate internal findings.

- **Who is involved:** third-party security auditors and compliance experts  
- **Implementation:** scheduled quarterly audits with publicly summarized results  
- **Measurement:** audit pass/fail rates and number of detected issues  

---

### 3. Zero-Logging Architecture Enforcement

The system will be designed so that logging of sensitive data is technically impossible rather than simply prohibited.

- **Who is involved:** system architects and privacy engineers  
- **Implementation:** enforce strict data schemas and prohibit storage endpoints for sensitive data  
- **Measurement:** runtime monitoring to confirm absence of log generation  

---

### 4. Vendor Compliance Requirements

All third-party vendors must meet strict privacy and transparency standards before inclusion.

- **Who is involved:** legal teams and procurement specialists  
- **Implementation:** contractual requirements and pre-integration security reviews  
- **Measurement:** number of compliant vs rejected components  

---

Research shows that transparency mechanisms such as SBOMs significantly improve software security and accountability [3].

## 1.C.2

## 1.C.3

## 1.C.4
