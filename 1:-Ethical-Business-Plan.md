Jeremy Bridgeman

Jordan Walker

Maria Martinez

Edvin Pandzic

# WhosHome: Project Overview & Vision

## 1.A. Company Name
**WhosHome**

---

Here’s a clean **GitHub Wiki–ready Markdown version** (formatted, readable, and slightly tightened for documentation style):

---

# 1.B Long-Term Vision Statement

## 1.B.1 Goals

Our primary ambition at WhosHome is to help people share living spaces more effectively by creating a smart-home product that is genuinely useful without becoming invasive. We aim to design a system that simplifies everyday coordination—answering questions like who is home, who is away, and how shared spaces are being used—without relying on intrusive tracking or excessive data collection. By leveraging secure, privacy-conscious location tools, we seek to foster trust and clarity among housemates, families, and co-living communities.

In the long term, WhosHome aims to set a standard for ethical smart-home design. We believe it is possible to build intelligent, responsive technology without compromising user privacy, and our goal is to demonstrate that balance in practice. As we grow, we plan to expand our product ecosystem in ways that remain aligned with this philosophy—prioritizing minimal data use, clear user control, and transparent functionality—while continuously improving usability, reliability, and accessibility across a wide range of living situations.

Beyond the product itself, we are committed to building a company that reflects these same values internally. WhosHome strives to operate with integrity in both its outward market presence and its inward corporate culture, ensuring that ethical considerations guide every stage of growth, from product development to organizational decision-making.

---

## 1.B.2 Idea Origination

WhosHome originated from academic discussions centered on technology ethics, particularly concerns surrounding privacy, unethical data distribution, and the growing vulnerabilities within modern cybersecurity. Through these discussions, it became clear that many existing smart-home and “optimization” technologies rely heavily on collecting and monetizing personal data, often exceeding what is necessary to deliver their intended functionality.

We identified a meaningful gap in the market: people who share living spaces have a real need for coordination and awareness, yet available solutions frequently undermine trust by over-collecting sensitive information. In response, we developed our core concept—a **smart-home visual bucketed location display**.

This system is intentionally designed to communicate the “where” (e.g., home, nearby, away) without exposing deeper personal details such as precise movements, sensitive identity data, or behavioral patterns. By focusing on abstraction rather than precision, WhosHome provides a practical solution that aligns both with user needs and ethical responsibility.

---

## 1.B.3 Purpose / Values / Mission

> **“We’re here to help people share space better using secure location tools designed for trust, clarity, and everyday life.”**

At WhosHome, our mission is grounded in a commitment to ethical design across every dimension of the company. Externally, we prioritize accessibility by ensuring our technology is intuitive and usable regardless of technical background. We also emphasize sustainability through recyclable materials and long-lasting product design, while actively resisting planned obsolescence by building systems that are maintainable, repairable, and adaptable over time.

Internally, we believe ethical products come from ethical organizations. We foster a culture where employees have a meaningful voice in shaping the company’s direction, encouraging open dialogue and shared ownership of ideas. Decision-making is intentionally decentralized, allowing diverse perspectives to influence key milestones and ensuring that no single viewpoint dominates the development process.

Our approach to data is central to everything we build. All location information is encrypted both at rest and in transit, and participation is based entirely on voluntary, informed user consent. We are committed to full transparency, clearly communicating what data is shared, how it is used, and what remains private. Most importantly, we uphold a strict **no-sell policy**—personal data is never treated as a commodity.

---

### 1.B.4 Key Questions
As we grow, we use these three questions as our moral and operational compass:

1. **How can we help people coordinate shared living spaces without turning the home into a surveillance environment?**
2. **How can we design useful smart-home tools while ensuring data is shared only with meaningful consent and transparency?**
3. **How can our company grow without sacrificing privacy, maintainability, sustainability, or employee voice?**


1.C.1

### Objective

Ensure that WhosHome maintains a verifiably secure, privacy-preserving system architecture that prevents the storage or leakage of sensitive user data.

### Key Result

WhosHome will conduct a comprehensive quarterly audit, supported by Software Bills of Materials (SBOMs), to verify that no system components collect, store, or transmit logs related to user location or activity. The goal is to achieve 100% compliance across all software components and dependencies.

This OKR involves several stakeholders. The primary stakeholders are users, particularly young adults and renters (ages 18–35) who value both convenience and privacy. These users may come from diverse socioeconomic backgrounds and rely on shared living environments. Secondary stakeholders include the WhosHome development team, third-party software vendors whose components are included in the SBOM, and regulatory bodies concerned with data protection and cybersecurity standards.

The SBOM plays a critical role by documenting every software component used in the system, including third-party libraries. This ensures that hidden or indirect data collection mechanisms cannot be introduced without detection. The quarterly audits will analyze these SBOMs alongside system behavior to confirm compliance. The relationship between stakeholders is centered on trust: users rely on the company to protect their data, while the company relies on transparent supply chains and audits to maintain that trust and meet regulatory expectations.

---

## 1.C.1.1: Metric(s) with Experimentation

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

This concern is supported by real-world cases involving software supply chain attacks and hidden data collection. As noted in discussions of software transparency, incomplete knowledge of dependencies can lead to unintended privacy violations [4]. A relevant example of unintended data exposure is the Equifax data breach, where a failure to properly manage and update a third-party software component resulted in the exposure of sensitive personal information of millions of users, demonstrating the risks associated with insufficient software supply chain transparency [2].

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

## 1.C.1.2

**OKR: Maria M.** - Data is distributed with consent, and the company must inform users about which data is shared and which data remains private. Companies may not sell or misuse users’ personal data.

Main stakeholders include roommates, families, businesses, and users who share a space. WhosHome ensures that the system works appropriately, correctly, and follows privacy laws. Demographics include young adults to adults, between the ages of 19 and up. Income includes middle-class users and low-income families that qualify to a certain extent. Stakeholders are affected because some people may not understand our system enough, which can cause people to feel unsafe about sharing their location. The company is also affected because it must protect data at all times. Government regulators include privacy laws that protect user information. The company must be responsible and patient, ensuring that questions are answered. The relationships between stakeholders include users depending on the company for safety and privacy, while the company follows government regulations.

---

# 2: Metrics with Experimentation

## Metric 1
**Goal:** 85% of users who say “Yes” and are part of WhosHome will understand the privacy concerns.  
**Measured:** Survey, questions, and yes or no responses.

### Experiment 1
To test this, I will ask every customer who uses our app to take a survey for a free month.

**Participants:** 100 users, roommates, young adults, and appropriate-age families.

**Sample Survey Questions:**
- Do you trust that your information will be private and not shared with other users who are part of this company?
- Do you feel informed? What questions do you have about our company?
- Do you think that your roommates or the people around you will use this device for safety purposes?

We want 85% to answer positively with a “Yes”.

---

## Metric 2
**Goal:** 95% of users who correctly give informed consent will have to read and understand the laws.

### Experiment 2
To test this, I will ask every customer to take a quiz or survey on information that involves permission.

**Participants:** 30 users who will read the quiz and surveys carefully and understand the information.

**Success Definition:** 95% or higher  
**Failure target:** incidents should be as close to 0% as possible.

---

# 3: Ethical Impacts / Issues

After reflecting on my group's company, I noticed that people are afraid of their information being used by others without their consent, misused for personal benefit, or in ways that violate their privacy. A real-world issue related to this was the Cambridge Analytica scandal [1], which was inappropriate as Facebook users' personal data was taken without consent. For example, personal information was unlawfully taken without consent. The unauthorized data was used to inform them about politics and influence their decisions based on emotions.

Therefore, this relates to WhosHome as users may believe that their information will be stolen or used inappropriately without their consent. For example, if a user shared their information with us and we mistakenly used it without their consent, that would be unethical and damaging to trust. This leads to them feeling unsafe because they may have agreed to it accidentally.

Another important protection is the California Consumer Privacy Act [5], as it protects users’ data in a strong manner to prevent illegal issues.

---

## Stakeholder Table

| Stakeholder | Financial | Privacy | Conflicting Interest | Violation of Rights |
|-------------|----------|---------|----------------------|---------------------|
| Users       | low      | high    | mid                  | high                |
| Company     | high     | low     | mid                  | low                 |
| Government  | low      | low     | mid                  | low                 |

---

### Users
This part of the table explains important information, including how financial risk is low because users will not lose money, privacy is high because their data may be exposed, conflicting interest is mid because they are protected safely, and it allows the company to take action, violation of rights is high because they can be put at risk for exposure.

### Company
This part of the table explains the company, which includes how financial risk is high because the company can lose money, privacy risk is low because the company will not be exposed, conflicting interest is mid because it is protected, and violation of rights is low as it cannot be publicly shared.

### Government
This part of the table explains the government, which includes financial risk is low because the government is powerful, privacy risk is low because it cannot be exposed, conflicting interest is mid because it is protected, and violation of rights is low because it is a serious issue to expose information.

---

# 4: Ethical Safeguards

This company will implement safe, secure benefits that help users feel confident as they choose which data is used, and not sell their information. This will be designed by professional software engineers, technological experts, and UX designers. This will be implemented by users taking a quiz about our policies and signing.

This safeguard will be measured by our metrics that include 85% of users comprehending privacy through surveys. However, 95% of users need to give consent before they use the system as a way of permission.

---


## 1.C.1.3

### Objective
Improve the efficiency and ethical quality of WhosHome’s shared-home coordination system.

### Key Result
Reduce unnecessary energy use, excessive location-data storage, and redundant system updates through a lower-power modular display and a privacy-preserving bucketed location pipeline.

This OKR mainly affects residents, the company, and regulators. Residents want useful coordination without feeling watched. The company wants a product that is efficient and trustworthy. The likely customer base is roommates, couples, and small families that value convenience, organization, and privacy-conscious technology. It should also be designed for a broad range of races and genders, since expectations around privacy and safety differ across communities.

---

## 2: Metrics with Experimentation
WhosHome would use three metrics: energy efficiency, data minimization, and usefulness.

### Metric 1: Average device energy consumption
**Experiment:** Test a baseline display against a lower-power version over two weeks in simulated household conditions. Measure average daily power use. Success means the improved version uses less energy while still giving clear status updates.

### Metric 2: Amount of location data stored per user
**Experiment:** Compare a raw-location storage model against a bucketed-state model over one month. Record how much data each version stores per user. Success means the bucketed model stores much less data while keeping the coordination function intact.

### Metric 3: User satisfaction with clarity and usefulness
**Experiment:** Run a usability study with roommates, couples, and small families. After using the system, participants would answer:

- “On a scale of 1–10, how clear was the home-status information?”
- “On a scale of 1–10, how comfortable were you with the privacy level of the system?”
- “Would you use this product in your own household? Yes or No.”

Success means strong clarity and comfort scores without hurting usability.

## 3: Ethical Impact(s) / Issue(s)

The main ethical issue in this OKR is that a tool meant for coordination could still become a form of surveillance inside the home. Even if WhosHome uses bucketed states instead of exact tracking, it still turns private household behavior into information other people can interpret. That matters because shared homes often involve uneven power dynamics.

A relevant real-world case is the FTC’s action against Rite Aid. The FTC stated that “Rite Aid’s use of facial recognition technology in hundreds of retail stores was flawed from the start, leaving consumers vulnerable to false positive matches and resulting harms” [6]. The same lesson applies here.

One scenario is a roommate using the display to pressure or judge another resident. Another is a breach or misuse of stored home-status data, which could expose patterns about when people are home or away. A third is a conflict of interest between users, who want minimal data collection, and the company, which may want more data for analytics or optimization.

### Expected Ethical Impact Risk Table

| Stakeholder | Financial Risk | Privacy Risk | Conflicting Interest | Violation of Rights |
|---|---|---|---|---|
| Residents / Customers | low | high | high | high |
| WhosHome Company | high | low | mid | mid |
| Household Visitors / Guests | low | mid | low | mid |
| Cloud / Infrastructure Providers | low | low | low | low |
| Government / Regulators | low | low | mid | low |

### Analysis of Ethical Impact Risk

**Residents / Customers:** Financial risk is low, but privacy risk is high because the system deals with presence and absence inside the home. Conflicting-interest risk is high because one resident may want more visibility while another wants more privacy. Violation-of-rights risk is high because people could lose autonomy in their own living space.

**WhosHome Company:** Financial risk is high because trust failures could lead to reputational damage, customer loss, or legal consequences. Privacy risk is low for the company itself, but conflicting-interest and rights risks are medium because careless design could push the product toward invasive monitoring.

**Household Visitors / Guests:** Financial risk is low. Privacy and violation-of-rights risks are medium because they may be affected by the system without fully understanding or consenting to it.

**Cloud / Infrastructure Providers:** All risks are low because they mainly support the infrastructure rather than directly experiencing the social effects of the system.

**Government / Regulators:** Financial and privacy risks are low, but conflicting-interest risk is medium because regulators must balance innovation with consumer protection.

## 4: Ethical Safeguards

The first safeguard is data minimization. WhosHome should reveal only the minimum information needed for coordination. Instead of exact location histories or detailed logs, it should use bucketed states like home, away, or unavailable.

The second safeguard is clear transparency and consent. Residents should be told what data is collected, what is not collected, and how long data is kept. The setup flow should let household members review visibility settings and agree on what is shared.

The third safeguard is strict retention, deletion, and access control. WhosHome should keep synchronized data only for a short period, encrypt stored data, and limit internal access to authorized employees with documented reasons.

The fourth safeguard is interdisciplinary design review. These safeguards should be shaped not just by engineers, but also by privacy experts, UX and accessibility designers, legal or policy advisors, and likely users such as roommates, couples, and small families.

These safeguards can be measured through user surveys, storage audits, and access-log reviews. The ACM Code of Ethics supports this approach by saying computing professionals should “be honest and trustworthy,” “respect privacy,” and “design and implement systems that are robustly and usably secure” [6].

## 1.C.1.4
## 1: Objective and Key Result

### Objective
Design and launch a sustainable lifecycle program for the WhosHome dock that minimizes environmental impact and incentivizes responsible recycling.

### Key Result
Achieve at least 25% customer participation in the dock trade-in program within the first 12 months, with at least 70% of returned devices successfully recycled or refurbished.

The stakeholders include customers, the company, recycling partners, and regulators. Customers want a convenient and rewarding way to dispose of devices responsibly without extra effort or cost. The company wants to build a sustainable and trustworthy brand while managing operational costs. The likely customer base includes tech-savvy households such as roommates, couples, and small families, generally middle- to upper-income, across diverse races and genders, with growing interest in sustainability and smart home technology. However, accessibility may vary for lower-income or rural users if trade-in options are limited. Recycling and refurbishment partners depend on consistent device returns and must handle materials safely, while governments and regulators enforce e-waste and environmental standards. These stakeholders are interconnected, as customer participation drives the system, partners enable processing, and regulations shape how the program operates.

---

## 2: Metrics with Experimentation

### Metric 1: Trade-in Participation Rate
- **Metric:** Percentage of active customers who complete a trade-in  
- **Experiment:** A/B test three incentive models (cash, store credit, tiered rewards) over a 3-month period across randomly assigned user groups  
  - **Participants:** Active WhosHome customers (roommates, couples, and small families across diverse income levels and locations)  
- **Success Threshold:** ≥25% participation  
- **Failure Threshold:** ≤10% participation  

---

### Metric 2: Recycling/Refurbishment Effectiveness
- **Metric:** Percentage of returned devices that are successfully recycled or refurbished  
- **Experiment:** Pilot with two certified recycling partners processing equal batches of returned devices and comparing outcomes  
  - **Participants:** Recycling/refurbishment partners and returned WhosHome devices from participating customers  
- **Success Threshold:** ≥70% of devices properly recycled or refurbished  
- **Failure Threshold:** ≤50% properly processed  

---

### Metric 3: Customer Satisfaction Score
- **Metric:** Average customer satisfaction score from post-trade-in survey (0–100%)  
- **Experiment:** Post-trade-in survey distributed to all users who complete the program, measuring ease, fairness, clarity, and trust  
  - **Participants:** Customers who complete the trade-in process (roommates, couples, and small families across diverse demographics)  
  - **Survey Questions (1–10 scale):**
    - “How easy was the trade-in process?”  
    - “How fair was the reward you received?”  
    - “How confident are you that your device will be properly recycled?”  
    - “How clear were the instructions for completing the trade-in?”  
    - “How likely are you to recommend this program to others?”  
- **Success Threshold:** ≥80% average satisfaction score and ≥70% recommendation rate  
- **Failure Threshold:** ≤60% average satisfaction score or ≤50% recommendation rate  

---

## 3: Ethical Impact(s) / Issue(s)

The main ethical issue in this OKR is whether the sustainability effort is genuinely impactful or misleading. A trade-in program could reduce e-waste, but it could also encourage overconsumption if customers replace devices more frequently just to receive incentives. This creates a tension between environmental goals and business incentives.

Another issue is accessibility. Customers in rural areas or without access to retail locations may have fewer opportunities to participate, which creates unequal benefits. There is also a fairness concern around compensation, as customers may receive rewards that do not reflect the remaining value of their device.

A relevant real-world issue is global e-waste management, where large amounts of discarded electronics are improperly processed. According to the Global E-waste Monitor, “the world generated 53.6 million metric tons of e-waste in 2019, and only 17.4% was formally collected and recycled” [7]. This highlights the importance of designing programs that actually lead to proper recycling.

One scenario is a customer trading in a device expecting it to be recycled, but it is instead poorly processed by a third party. Another is customers feeling pressured to upgrade unnecessarily. A third is a conflict between users, who want meaningful sustainability, and the company, which may benefit from increased product turnover.

### Expected Ethical Impact Risk Table

| Stakeholder               | Financial Risk | Privacy Risk | Conflicting Interest |
|--------------------------|---------------|--------------|---------------------|
| Residents / Customers    | Mid           | Low          | High                |
| WhosHome                 | High          | Low          | Mid                 |
| Recycling Partners       | Mid           | Low          | Mid                 |
| Government / Regulators  | Low           | Low          | Mid                 |
| Environment / Society    | High          | Low          | High                |

### Analysis of Ethical Impact Risk

**Residents / Customers:** Financial risk is medium due to potential undervaluation of trade-ins. Privacy risk is low. Conflicting-interest risk is high because customers want sustainability while the company may benefit from faster replacement cycles.  

**WhosHome Company:** Financial risk is high due to costs of materials and incentives. Conflicting-interest risk is medium because sustainability goals may conflict with profit goals.  

**Recycling Partners:** Financial and conflicting-interest risks are medium because they must balance cost efficiency with proper environmental practices.  

**Government / Regulators:** Risks are mostly low, but conflicting-interest risk is medium as they balance innovation and environmental protection.  

**Environment / Society:** Financial risk is high in terms of environmental cost if the system fails. Conflicting-interest risks are high if e-waste is not properly handled.

---

## 4: Ethical Safeguards

The first safeguard is transparency. WhosHome should clearly communicate what materials are recyclable and what happens to returned devices, avoiding exaggerated sustainability claims.  

The second safeguard is responsible recycling verification. The company should work only with certified recycling partners and conduct audits to ensure proper processing of e-waste.  

The third safeguard is equitable access. WhosHome should offer both mail-in and in-store trade-in options so that customers in different locations and income levels can participate.  

The fourth safeguard is fair compensation. Trade-in rewards should be reviewed regularly to ensure they are reasonable and not exploitative.  

The fifth safeguard is lifecycle accountability. WhosHome should track and report how many devices are recycled or refurbished and publish this data to maintain accountability.  

These safeguards can be measured through audits, participation data, and customer feedback. The ACM Code of Ethics supports this approach by emphasizing honesty, avoiding harm, and contributing to society and human well-being [8].

---

# 5: References

[1] Alberts, C.J. & Dorofee, A.J. & Creel, R. & Ellison, Robert & Woody, Carol. (2011). A Systemic Approach for Assessing Software Supply-Chain Risk. 1 - 8. 10.1109/HICSS.2011.36. 

[2] Consolidated Consumer Class Action Complaint, In re Equifax Inc. Customer Data Security Breach Litigation, MDL No. 2800 (N.D. Ga. 2017).

[3] National Telecommunications and Information Administration (NTIA). Software Bill of Materials (SBOM) Guide, 2021.

[4] Carole Cadwalladr and Emma Graham-Harrison. 2018. *Revealed: 50 million Facebook profiles harvested for Cambridge Analytica in major data breach.* The Guardian.  
https://www.theguardian.com/news/2018/mar/17/cambridge-analytica-facebook-influence-us-election  

[5] State of California. 2018. *California Consumer Privacy Act (CCPA).*  
https://oag.ca.gov/privacy/ccpa

[6] Federal Trade Commission. 2023. *FTC bans Rite Aid from using AI facial recognition after finding that the retailer deployed the technology without reasonable safeguards.* Federal Trade Commission, December 19, 2023. Retrieved April 8, 2026 from <https://www.ftc.gov/news-events/news/press-releases/2023/12/ftc-bans-rite-aid-using-ai-facial-recognition-after-finding-retailer-deployed-technology>

[7] V. Forti, C. P. Baldé, R. Kuehr, and G. Bel. 2020. *The Global E-waste Monitor 2020*. United Nations University, International Telecommunication Union, and International Solid Waste Association. Retrieved from https://www.itu.int/en/itu-d/environment/documents/toolbox/gem_2020_def.pdf 

[8] Association for Computing Machinery. 2018. *ACM Code of Ethics and Professional Conduct.* Association for Computing Machinery. Retrieved April 8, 2026 from <https://www.acm.org/code-of-ethics>

