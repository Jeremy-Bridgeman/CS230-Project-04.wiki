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
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-5cd25596-7fff-b818-7bcb-d58c909f52a4"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#252525;background-color:#00ffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">0: Company Summary:&nbsp;</span></p><p dir="ltr" style="line-height:1.38;text-indent: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">WhosHome is a system that enables people to share living spaces and locations for specific purposes. Data collection is limited because people need privacy to live comfortably. The system allows users to view others' locations related to household improvements and property ownership. Key stakeholders include roommates, families, businesses, and people who share a space and need a safe system. The system collects the necessary data, including the house location, the status of each person in the house, or another location, and tracks the people who are part of the system. In addition, the data is stored in an encrypted cloud, as it is personal information. The computation occurs on the device, and the ethical focus is on privacy.</span></p><br /><h3 dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:0pt 0pt 18.75pt 0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#252525;background-color:#00ffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">1:ONE Objective and Key Result:</span></h3><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">OKR: Maria M. - Data is distributed with consent, and the company must inform users about which data is shared and which data remains private. Companies may not sell or misuse users&rsquo; personal data.</span></p><br /><p dir="ltr" style="line-height:1.38;text-indent: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Main stakeholders include roommates, families, businesses, and users who share a space. WhosHome ensures that the system works appropriately, correctly, and follows privacy laws. Demographics include young adults to adults, between the ages of 19 and up. Income includes middle-class users and low-income families that qualify to a certain extent. Stakeholders are affected because some people may not understand our system enough, which can cause people to feel unsafe about sharing their location. The company is also affected because it must protect data at all times. Government regulators include privacy laws that protect user information. The company must be responsible and patient, ensuring that questions are answered. The relationships between stakeholders include users depending on the company for safety and privacy, while the company follows government regulations.&nbsp;</span></p><br /><h3 dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:0pt 0pt 18.75pt 0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#252525;background-color:#33ffff;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">2: Metric(s) with Experimentation.</span></h3><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Metric 1: 85% of users who say &ldquo;Yes&rdquo; and are part of WhosHome will understand the privacy concerns.&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Measured: Survey, questions, and yes or no responses!</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Experiment 1: To test this, I will ask every customer who uses our app to take a survey for a free month.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Participants: 100 users, roommates, young adults, and appropriate-age families.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Sample Survey Questions:&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-Do you trust that your information will be private and not shared with other users who are part of this company?&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-Do you feel informed? What questions do you have about our company?&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-Do you think that your roommates or the people around you will use this device for safety purposes?</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-We want 85% to answer positively with a &ldquo;Yes!&rdquo;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Metric 2: 95% of users who correctly give informed consent will have to read and understand the laws.&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Experiment 2: To test this, I will ask every customer to take a quiz or survey on information that involves permission.</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Participants: 30 users who will read the quiz, surveys carefully, and understand the information!</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-Success will be defined as 95% or higher; meanwhile, incidents should be as close to 0% as possible.</span></p><br /><h3 dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:0pt 0pt 18.75pt 0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#252525;background-color:#33ffff;font-weight:700;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3: Ethical Impact(s)/Issue(s).</span><span style="font-size:12pt;font-family:Times,serif;color:#252525;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></h3><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">After reflecting on my group's company, I noticed that people are afraid of their information being used by others without their consent, misused for personal benefit, or in ways that violate their privacy. A real-world issue related to this was the Cambridge Analytica scandal [1], which was inappropriate as Facebook users' personal data was taken without consent. For example, personal information was unlawfully taken without consent. The unauthorized data was used to inform them about politics and influence their decisions based on emotions. Therefore, this relates to WhosHome as users may believe that their information will be stolen or used inappropriately without their consent. For example, if a user shared their information with us and we mistakenly used it without their consent, that would be unethical and damaging to trust. This leads to them feeling unsafe because they may have agreed to it accidentally. Another important protection is the California Consumer Privacy Act [2], as it protects users&rsquo; data in a strong manner to prevent illegal issues.&nbsp;</span></p><br /><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Stakeholder | Financial | Privacy | Conflicting Interest | Violation of Rights
-- | -- | -- | -- | --
Users | low | high | mid | high
Company | high | low | mid | low
Government | low | low | mid | low

</div><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Users:</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">This part of the table explains important information, including how financial risk is low because users will not lose money, privacy is high because their data may be exposed, conflicting interest is mid because they are protected safely, and it allows the company to take action, violation of rights is high because they can be put at risk for exposure.&nbsp;&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Company:&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">This part of the table explains the company, which includes how financial risk is high because the company can lose money, privacy risk is low because the company will not be exposed, conflicting interest is mid because it is protected, and violation of rights is low as it cannot be publicly shared.&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Government:</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">This part of the table explains the government, which includes financial risk, is low because the government is powerful, privacy risk is low because it cannot be exposed, conflicting interest is mid because it is protected, and violation of rights is low because it is a serious issue to expose information.&nbsp;</span></p><br /><h3 dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:0pt 0pt 18.75pt 0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#252525;background-color:#33ffff;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4: Ethical Safeguards:</span></h3><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">This company will implement safe, secure benefits that help users feel confident as they choose which data is used, and not sell their information. This will be designed by professional software engineers, technological experts, and UX designers. This will be implemented by users taking a quiz about our policies and signing. This safeguard will be measured by our metrics that include 85% of users comprehending privacy through surveys. However, 95% of users need to give consent before they use the system as a way of permission.&nbsp;</span></p><br /><h3 dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><br /></h3><h3 dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><br /></h3><h3 dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#252525;background-color:#33ffff;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">5: References:</span></h3><h3 dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Times,serif;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">[1] Carole Cadwalladr and Emma Graham-Harrison. 2018. </span><span style="font-size:12pt;font-family:Times,serif;color:#434343;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Revealed: 50 million Facebook profiles harvested for Cambridge Analytica in major data breach</span><span style="font-size:12pt;font-family:Times,serif;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">. The Guardian. </span><a href="https://www.theguardian.com/news/2018/mar/17/cambridge-analytica-facebook-influence-us-election" style="text-decoration:none;"><span style="font-size:12pt;font-family:Times,serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">https://www.theguardian.com/news/2018/mar/17/cambridge-analytica-facebook-influence-us-election</span></a></h3><span style="font-size:12pt;font-family:Times,serif;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">[2]</span><span style="font-size:12pt;font-family:Times,serif;color:#434343;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> </span><span style="font-size:12pt;font-family:Times,serif;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">State of California. 2018. </span><span style="font-size:12pt;font-family:Times,serif;color:#434343;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">California Consumer Privacy Act (CCPA)</span><span style="font-size:12pt;font-family:Times,serif;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">.</span><a href="https://oag.ca.gov/privacy/ccpa" style="text-decoration:none;"><span style="font-size:12pt;font-family:Times,serif;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> </span><span style="font-size:12pt;font-family:Times,serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">https://oag.ca.gov/privacy/ccpa</span></a></b>0: Company Summary: 
WhosHome is a system that enables people to share living spaces and locations for specific purposes. Data collection is limited because people need privacy to live comfortably. The system allows users to view others' locations related to household improvements and property ownership. Key stakeholders include roommates, families, businesses, and people who share a space and need a safe system. The system collects the necessary data, including the house location, the status of each person in the house, or another location, and tracks the people who are part of the system. In addition, the data is stored in an encrypted cloud, as it is personal information. The computation occurs on the device, and the ethical focus is on privacy.

1:ONE Objective and Key Result:
OKR: Maria M. - Data is distributed with consent, and the company must inform users about which data is shared and which data remains private. Companies may not sell or misuse users’ personal data.

Main stakeholders include roommates, families, businesses, and users who share a space. WhosHome ensures that the system works appropriately, correctly, and follows privacy laws. Demographics include young adults to adults, between the ages of 19 and up. Income includes middle-class users and low-income families that qualify to a certain extent. Stakeholders are affected because some people may not understand our system enough, which can cause people to feel unsafe about sharing their location. The company is also affected because it must protect data at all times. Government regulators include privacy laws that protect user information. The company must be responsible and patient, ensuring that questions are answered. The relationships between stakeholders include users depending on the company for safety and privacy, while the company follows government regulations. 

2: Metric(s) with Experimentation.
Metric 1: 85% of users who say “Yes” and are part of WhosHome will understand the privacy concerns. 
Measured: Survey, questions, and yes or no responses!

Experiment 1: To test this, I will ask every customer who uses our app to take a survey for a free month. 

Participants: 100 users, roommates, young adults, and appropriate-age families. 

Sample Survey Questions: 
-Do you trust that your information will be private and not shared with other users who are part of this company? 
-Do you feel informed? What questions do you have about our company? 
-Do you think that your roommates or the people around you will use this device for safety purposes?
-We want 85% to answer positively with a “Yes!”

Metric 2: 95% of users who correctly give informed consent will have to read and understand the laws. 
Experiment 2: To test this, I will ask every customer to take a quiz or survey on information that involves permission.
Participants: 30 users who will read the quiz, surveys carefully, and understand the information!
-Success will be defined as 95% or higher; meanwhile, incidents should be as close to 0% as possible.

3: Ethical Impact(s)/Issue(s). 
After reflecting on my group's company, I noticed that people are afraid of their information being used by others without their consent, misused for personal benefit, or in ways that violate their privacy. A real-world issue related to this was the Cambridge Analytica scandal [1], which was inappropriate as Facebook users' personal data was taken without consent. For example, personal information was unlawfully taken without consent. The unauthorized data was used to inform them about politics and influence their decisions based on emotions. Therefore, this relates to WhosHome as users may believe that their information will be stolen or used inappropriately without their consent. For example, if a user shared their information with us and we mistakenly used it without their consent, that would be unethical and damaging to trust. This leads to them feeling unsafe because they may have agreed to it accidentally. Another important protection is the California Consumer Privacy Act [2], as it protects users’ data in a strong manner to prevent illegal issues. 


Stakeholder
Financial 
Privacy 
Conflicting Interest
Violation of Rights
Users
low
high
mid
high
Company
high
low
mid
low
Government
low
low
mid
low


Users:
This part of the table explains important information, including how financial risk is low because users will not lose money, privacy is high because their data may be exposed, conflicting interest is mid because they are protected safely, and it allows the company to take action, violation of rights is high because they can be put at risk for exposure.  
Company: 
This part of the table explains the company, which includes how financial risk is high because the company can lose money, privacy risk is low because the company will not be exposed, conflicting interest is mid because it is protected, and violation of rights is low as it cannot be publicly shared. 
Government:
This part of the table explains the government, which includes financial risk, is low because the government is powerful, privacy risk is low because it cannot be exposed, conflicting interest is mid because it is protected, and violation of rights is low because it is a serious issue to expose information. 

4: Ethical Safeguards:
This company will implement safe, secure benefits that help users feel confident as they choose which data is used, and not sell their information. This will be designed by professional software engineers, technological experts, and UX designers. This will be implemented by users taking a quiz about our policies and signing. This safeguard will be measured by our metrics that include 85% of users comprehending privacy through surveys. However, 95% of users need to give consent before they use the system as a way of permission. 





5: References:
[1] Carole Cadwalladr and Emma Graham-Harrison. 2018. Revealed: 50 million Facebook profiles harvested for Cambridge Analytica in major data breach. The Guardian. https://www.theguardian.com/news/2018/mar/17/cambridge-analytica-facebook-influence-us-election
[2] State of California. 2018. California Consumer Privacy Act (CCPA).[ https://oag.ca.gov/privacy/ccpa](https://oag.ca.gov/privacy/ccpa)

## 1.C.3

## 1.C.4
