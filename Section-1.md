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
<h1 data-section-id="10avgtp" data-start="130" data-end="147">Company Summary</h1>
<p data-start="149" data-end="437"><strong data-start="149" data-end="161">WhosHome</strong> is a system that enables people to share living spaces and locations for specific purposes. Data collection is limited because people need privacy to live comfortably. The system allows users to view others' locations related to household improvements and property ownership.</p>
<p data-start="439" data-end="721">Key stakeholders include roommates, families, businesses, and people who share a space and need a safe system. The system collects necessary data, including house location, the status of each person in the house or another location, and tracks the people who are part of the system.</p>
<p data-start="723" data-end="879">In addition, the data is stored in an encrypted cloud, as it is personal information. Computation occurs on the device, and the ethical focus is on privacy.</p>
<hr data-start="881" data-end="884">
<h1 data-section-id="ylcn04" data-start="886" data-end="921">1. Objective and Key Result (OKR)</h1>
<p data-start="923" data-end="1125"><strong data-start="923" data-end="941">OKR (Maria M.)</strong><br data-start="941" data-end="944">
Data is distributed with consent, and the company must inform users about which data is shared and which data remains private. Companies may not sell or misuse users’ personal data.</p>
<h3 data-section-id="1pwru79" data-start="1127" data-end="1143">Stakeholders</h3>
<ul data-start="1144" data-end="1213">
<li data-section-id="4k7aih" data-start="1144" data-end="1157">
Roommates
</li>
<li data-section-id="sfmtzs" data-start="1158" data-end="1170">
Families
</li>
<li data-section-id="8evzi0" data-start="1171" data-end="1185">
Businesses
</li>
<li data-section-id="1fj1bsi" data-start="1186" data-end="1213">
Users who share a space
</li>
</ul>
<p data-start="1215" data-end="1425">WhosHome ensures the system works appropriately, correctly, and follows privacy laws. Target demographics include young adults to adults (19+), including middle-class users and low-income families that qualify.</p>
<h3 data-section-id="wujwus" data-start="1427" data-end="1449">Stakeholder Impact</h3>
<p data-start="1450" data-end="1625">Some users may not understand the system well, which could cause feelings of insecurity about sharing location data. The company must also ensure data protection at all times.</p>
<p data-start="1627" data-end="1783">Government regulators enforce privacy laws that protect user information. The company must remain responsible, transparent, and responsive to user concerns.</p>
<p data-start="1785" data-end="1895">Users depend on the company for safety and privacy, while the company must comply with government regulations.</p>
<hr data-start="1897" data-end="1900">
<h1 data-section-id="1vy03ei" data-start="1902" data-end="1934">2. Metrics and Experimentation</h1>
<h2 data-section-id="1s0ar2o" data-start="1936" data-end="1947">Metric 1</h2>
<p data-start="1948" data-end="2117"><strong data-start="1948" data-end="1957">Goal:</strong> 85% of users who say “Yes” and are part of WhosHome will understand privacy concerns.<br data-start="2043" data-end="2046">
<strong data-start="2046" data-end="2062">Measurement:</strong> Surveys with yes/no responses and follow-up questions.</p>
<h3 data-section-id="18a9i0m" data-start="2119" data-end="2135">Experiment 1</h3>
<ul data-start="2136" data-end="2264">
<li data-section-id="13viz2q" data-start="2136" data-end="2198">
Ask users to complete a survey in exchange for a free month.
</li>
<li data-section-id="pyxyu4" data-start="2199" data-end="2264">
<strong data-start="2201" data-end="2218">Participants:</strong> 100 users (roommates, young adults, families)
</li>
</ul>
<h4 data-start="2266" data-end="2287">Sample Questions</h4>
<ul data-start="2288" data-end="2532">
<li data-section-id="1a87qbo" data-start="2288" data-end="2380">
Do you trust that your information will remain private and not be shared with other users?
</li>
<li data-section-id="1nfmavx" data-start="2381" data-end="2450">
Do you feel informed? What questions do you have about our company?
</li>
<li data-section-id="t8qqa4" data-start="2451" data-end="2532">
Do you think your roommates or others will use this device for safety purposes?
</li>
</ul>
<p data-start="2534" data-end="2586"><strong data-start="2534" data-end="2556">Success condition:</strong> 85% positive “Yes” responses.</p>
<hr data-start="2588" data-end="2591">
<h2 data-section-id="1s0ar2r" data-start="2593" data-end="2604">Metric 2</h2>
<p data-start="2605" data-end="2698"><strong data-start="2605" data-end="2614">Goal:</strong> 95% of users will correctly give informed consent after understanding the policies.</p>
<h3 data-section-id="18a9i0l" data-start="2700" data-end="2716">Experiment 2</h3>
<ul data-start="2717" data-end="2856">
<li data-section-id="1bqfdi2" data-start="2717" data-end="2778">
Users complete a quiz/survey about permissions and consent.
</li>
<li data-section-id="1swc1u9" data-start="2780" data-end="2856">
<strong data-start="2782" data-end="2799">Participants:</strong> 30 users who carefully read and understand the material.
</li>
</ul>
<p data-start="2858" data-end="2987"><strong data-start="2858" data-end="2880">Success condition:</strong> 95% or higher correct understanding.<br data-start="2917" data-end="2920">
<strong data-start="2920" data-end="2939">Failure target:</strong> incidents should be as close to 0% as possible.</p>
<hr data-start="2989" data-end="2992">
<h1 data-section-id="gsbu6t" data-start="2994" data-end="3025">3. Ethical Impacts and Issues</h1>
<p data-start="3027" data-end="3159">After reflecting on our company, we identified concerns about users fearing misuse of their personal information or lack of consent.</p>
<p data-start="3161" data-end="3326">A real-world example is the <strong data-start="3189" data-end="3220">Cambridge Analytica scandal</strong>, where Facebook user data was collected without proper consent and used to influence political decisions.</p>
<p data-start="3328" data-end="3505">This relates to WhosHome because users may fear that their location data could be misused. If data is shared or used without consent, it becomes unethical and breaks user trust.</p>
<p data-start="3507" data-end="3643">Another important regulation is the <strong data-start="3543" data-end="3585">California Consumer Privacy Act (CCPA)</strong>, which protects user data and strengthens privacy rights.</p>
<hr data-start="3645" data-end="3648">
<h2 data-section-id="119h4qh" data-start="3650" data-end="3679">Stakeholder Analysis Table</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-0e935152-7fff-b911-657d-2296f91150c3"><div dir="ltr" style="margin-left:0pt;" align="left">
| Stakeholder | Financial | Privacy | Conflicting Interest | Violation of Rights |
| ------------ | --------- | -------- | -------------------- | -------------------- |
| Users        | Low       | High      | Mid                  | High                 |
| Company      | High      | Low       | Mid                  | Low                  |
| Government   | Low       | Low       | Mid                  | Low                  |
</div></b>

</div></div>
<hr data-start="4093" data-end="4096">
<h3 data-section-id="78nrhg" data-start="4098" data-end="4107">Users</h3>
<ul data-start="4108" data-end="4340">
<li data-section-id="c0ced0" data-start="4108" data-end="4155">
Financial risk: Low (users do not lose money)
</li>
<li data-section-id="uzojko" data-start="4156" data-end="4197">
Privacy risk: High (data exposure risk)
</li>
<li data-section-id="qpa8hc" data-start="4198" data-end="4282">
Conflicting interest: Medium (system aims to protect them but may create concerns)
</li>
<li data-section-id="1e3ncv" data-start="4283" data-end="4340">
Violation of rights: High if data is exposed or misused
</li>
</ul>
<h3 data-section-id="1ob2sip" data-start="4342" data-end="4353">Company</h3>
<ul data-start="4354" data-end="4483">
<li data-section-id="14ibpih" data-start="4354" data-end="4405">
Financial risk: High (loss of trust or penalties)
</li>
<li data-section-id="13390sj" data-start="4406" data-end="4425">
Privacy risk: Low
</li>
<li data-section-id="5zfdfj" data-start="4426" data-end="4456">
Conflicting interest: Medium
</li>
<li data-section-id="z3kqn1" data-start="4457" data-end="4483">
Violation of rights: Low
</li>
</ul>
<h3 data-section-id="5m3wmr" data-start="4485" data-end="4499">Government</h3>
<ul data-start="4500" data-end="4599">
<li data-section-id="1m309ws" data-start="4500" data-end="4521">
Financial risk: Low
</li>
<li data-section-id="13390sj" data-start="4522" data-end="4541">
Privacy risk: Low
</li>
<li data-section-id="5zfdfj" data-start="4542" data-end="4572">
Conflicting interest: Medium
</li>
<li data-section-id="z3kqn1" data-start="4573" data-end="4599">
Violation of rights: Low
</li>
</ul>
<hr data-start="4601" data-end="4604">
<h1 data-section-id="17q9asl" data-start="4606" data-end="4629">4. Ethical Safeguards</h1>
<p data-start="4631" data-end="4755">The company will implement systems that allow users to control what data is shared and ensure their information is not sold.</p>
<p data-start="4757" data-end="4846">This system will be designed by software engineers, technology experts, and UX designers.</p>
<p data-start="4848" data-end="4872">Implementation includes:</p>
<ul data-start="4873" data-end="4946">
<li data-section-id="11sytuv" data-start="4873" data-end="4910">
User consent quizzes about policies
</li>
<li data-section-id="9syg6b" data-start="4911" data-end="4946">
Digital agreement/signing process
</li>
</ul>
<p data-start="4948" data-end="4960">Measurement:</p>
<ul data-start="4961" data-end="5066">
<li data-section-id="jasu8k" data-start="4961" data-end="5019">
85% user comprehension of privacy policies (via surveys)
</li>
<li data-section-id="kro1hy" data-start="5020" data-end="5066">
95% valid informed consent before system use
</li>
</ul>
<hr data-start="5068" data-end="5071">
<h1 data-section-id="rzs4lh" data-start="5073" data-end="5088">5. References</h1>
<p data-start="5090" data-end="5343">[1] Carole Cadwalladr and Emma Graham-Harrison (2018).<br data-start="5144" data-end="5147">
<em data-start="5147" data-end="5243">Revealed: 50 million Facebook profiles harvested for Cambridge Analytica in major data breach.</em><br data-start="5243" data-end="5246">
<a data-start="5246" data-end="5341" rel="noopener" target="_new" class="decorated-link" href="https://www.theguardian.com/news/2018/mar/17/cambridge-analytica-facebook-influence-us-election">https://www.theguardian.com/news/2018/mar/17/cambridge-analytica-facebook-influence-us-election<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-dd80ba6x.svg#304883" fill="currentColor"></use></svg></span></a></p>
<p data-start="5345" data-end="5456">[2] State of California (2018).<br data-start="5376" data-end="5379">
<em data-start="5379" data-end="5420">California Consumer Privacy Act (CCPA).</em><br data-start="5420" data-end="5423">
<a data-start="5423" data-end="5454" rel="noopener" target="_new" class="decorated-link" href="https://oag.ca.gov/privacy/ccpa">https://oag.ca.gov/privacy/ccpa</a></p>


## 1.C.3

## 1.C.4
