# AMLR Gap Analysis: from the German GwG to the EU Anti-Money Laundering Regulation

**Example bank:** Musterbank eG (fictional regional retail and SME bank in Germany)
**Status of the law:** 29 December 2026
**Author:** Preetwanti Thakur | self-directed project, public sources only, drafted with AI support

> This is a desk study. It is not legal advice and does not describe a real bank. "Today" means the legal minimum under German rules, not the actual practice of any institution.

## 1. Summary

The EU Anti-Money Laundering Regulation (Regulation (EU) 2024/1624, "AMLR") applies directly from **10 July 2027**. The Federal Ministry of Finance published a draft law on 28 October 2026. It would repeal the GwG on the same day and replace it with a new act, the GwBG. The cabinet had not adopted the draft by the last session of the year on 16 December 2026, so it is still a ministerial draft and can change.

I compared 11 topics. Result: **4 high, 6 medium and 1 low priority gap.**

The four high priority gaps:

1. **Beneficial owners:** the threshold changes from "more than 25%" to "25% or more".
2. **Customer data:** banks must collect more data, such as all nationalities and, where available, tax numbers.
3. **Risk assessment:** it must also cover the risk that financial sanctions are not implemented or are evaded.
4. **Outsourcing:** some decisions may no longer be outsourced.

One common topic is a smaller gap than expected: the shorter review cycles for customer data. BaFin already introduced them in February 2025.

## Latest developments: November and December 2026

| Date | What happened | Effect on this analysis |
|---|---|---|
| 26 November | AMLA opened a consultation on draft outsourcing guidelines; comments until 26 February 2027 | Gap 4 |
| 30 November | AMLA sent the final draft of a common EU format for suspicious activity reports to the Commission; proposed start 2031 and 2032 | Gap 8 |
| 2 December | AMLA published final guidelines on the risk assessment and on ongoing monitoring; they apply from 1 January 2028 | Gaps 3 and 11 |
| 7 December | The Commission adopted a new high-risk country list: Iraq, Kuwait and Papua New Guinea added; Algeria, Côte d'Ivoire, DR Congo, Monaco and Namibia removed. In the source I used (10 December) it was not yet published in the Official Journal | Not covered, but relevant for customer risk |
| 16 December | Planned cabinet decision on the GwBG draft; the draft is not on the published results list of that session | It remains a ministerial draft at year-end |
| 18 and 29 December | The Bundesrat approved the Customs Financial Justice Act (Zollfinanzgerechtigkeitsgesetz, ZFG) on 18 December; it was published in the Federal Law Gazette on 29 December (BGBl. 2026 I No. 432). It also changes the GwG; most rules start on 1 January 2027 | Gap 8 |
| 18 December | AMLA opened a consultation on risk factor guidelines; comments until 19 March 2027 | Customer risk rating |

## 2. Method

1. Identify the current rule (GwG and BaFin guidance).
2. Identify the new rule (AMLR article).
3. Describe the difference and its effect on the bank.
4. Rate the priority and suggest an action.

| Priority | Meaning |
|---|---|
| High | New duty or changed decision rule; affects many customers, IT systems or contracts |
| Medium | Existing process must be changed |
| Low | Mostly covered today; check only |

The ratings are my own judgement for a small regional bank.

## 3. Gap overview

| No. | Topic | Today (GwG / BaFin) | From 10 July 2027 (AMLR) | Priority |
|---|---|---|---|---|
| 1 | Beneficial owner threshold | More than 25% (s. 3(2)) | 25% or more (Art. 52) | High |
| 2 | Identification data | Core data (s. 11(4)) | Extended data (Art. 22) | High |
| 3 | Risk assessment | ML/TF risks (s. 5) | Also sanctions risks (Art. 10) | High |
| 4 | Outsourcing | Allowed after notice to the supervisor (s. 6(7)) | Allowed after notice, but with a list of banned tasks (Art. 18) | High |
| 5 | Due diligence for occasional transactions | EUR 15,000 in general; EUR 1,000 for money and crypto transfers (s. 10(3) no. 2) | EUR 10,000 in general; EUR 1,000 for money and crypto transfers; basic identification for cash from EUR 3,000 (Art. 19) | Medium |
| 6 | Compliance roles | Money laundering officer and deputy (s. 7) | Compliance manager and compliance officer (Art. 11) | Medium |
| 7 | Sanctions checks | Based on EU sanctions regulations and the Foreign Trade and Payments Act (AWG); not listed as a due diligence step in the GwG | Part of customer due diligence (Art. 20(1)(d) and Art. 26(4)) | Medium |
| 8 | Suspicious activity reports | Report without delay (s. 43) | Also: answer FIU requests within 5 working days (Art. 69) | Medium |
| 9 | Differences in the beneficial ownership register | Report without delay (s. 23a) | Report without delay and within 14 calendar days (Art. 24) | Medium |
| 10 | Record keeping | 5 years, longer if other law requires it; destroy after 10 years at the latest (s. 8(4)) | 5 years, then delete personal data (Art. 77) | Medium |
| 11 | Updating customer data | 5 years; 1 year for high risk (BaFin) | Maximum 5 years; 1 year for higher risk (Art. 26) | Low |

## 4. Details and actions

### Gap 1: Beneficial owner threshold (High)

**Difference:** Today a person counts as beneficial owner with *more than* 25% of capital or votes. In future, *exactly* 25% is enough. Indirect holdings are multiplied along each chain, and the results of all chains are added together. Art. 51 to 67 contain the full rules on beneficial owners, including trusts and nominees. This analysis covers only the threshold.

**Example:** A GmbH has four shareholders with 25% each. Today, none of them passes the capital threshold. From July 2027, all four are beneficial owners.

**Actions:**
- Search the customer base for companies with holdings of exactly 25%.
- Change the calculation rule in the IT system and in the forms.
- Train the corporate customer teams with worked examples.

### Gap 2: Identification data (High)

**Difference:** For individuals, Art. 22 asks for *all* nationalities and, where available, the tax identification number. For companies, it adds the tax number and the LEI where available, the principal place of business if different, the country of creation, and nominee shareholders or directors. Beneficial owner data must also be checked against the central registers.

**Effect:** Forms, account opening systems and data fields must change. AMLA sent detailed final draft standards to the European Commission on 1 October 2026. They were not yet adopted in the sources I checked.

**Actions:**
- Compare every data field in the system with Art. 22.
- Create new mandatory and optional fields.
- For existing customers, collect missing data at the next regular review. Confirm this approach once the final standards are adopted.

### Gap 3: Business-wide risk assessment (High)

**Difference:** The assessment must also cover the risk that targeted financial sanctions are not implemented or are evaded. The compliance officer drafts it and the management body approves it. New products, new technologies and new customer groups need a risk assessment *before* launch.

**New since 2 December 2026:** The final AMLA guidelines set four minimum parts: business overview, inherent risks, quality of controls, and residual risks with an action plan. The bank must set a review date every calendar year. The guidelines apply from 1 January 2028, and the first full assessment should be finished by 31 December 2028. The duty in Art. 10 itself still starts on 10 July 2027.

**Actions:**
- Build the assessment in the four parts from the start.
- Add a sanctions chapter: customers, countries, products, payment channels.
- Add an AML check to the new product process.
- Record drafting, approval and review dates.

### Gap 4: Outsourcing (High)

**Difference:** Outsourcing stays possible, but the bank stays fully liable. These tasks may not be outsourced:
- proposing and approving the business-wide risk assessment
- approving internal policies, procedures and controls
- deciding a customer's risk profile
- deciding whether to start a business relationship
- reporting suspicious activity to the FIU (exception: another obliged entity in the same group and the same country)
- approving the criteria for detecting suspicious transactions

**Open question:** The German banking associations have asked how far the complete outsourcing of the money laundering officer role remains possible. AMLA published draft guidelines on 26 November 2026 and expects the final text in the second quarter of 2027.

**Actions:**
- List all outsourced AML tasks and check each one against this list.
- Move banned tasks back into the bank or change the contract.
- Plan regular checks of every provider.
- Read the draft guidelines and compare them with the final text.

### Gap 5: Occasional transactions (Medium)

**Difference:** The general threshold for full due diligence falls from EUR 15,000 to EUR 10,000, including linked transactions. For money transfers and crypto transfers, Germany already applies EUR 1,000. The AMLR keeps this amount, so there is no gap there. For occasional cash transactions from EUR 3,000, the customer must at least be identified and verified.

**Actions:** Change the system limits, update the cash desk instructions, and test the detection of linked transactions.

### Gap 6: Compliance roles (Medium)

**Difference:** A member of the management body becomes *compliance manager*. The *compliance officer* runs the daily work and reports suspicious activity to the FIU. The management body receives a report at least once a year. One person may hold both roles if the size and risk of the bank justify it.

**Actions:** Decide who holds each role, update job descriptions and fix the date of the annual report.

### Gap 7: Sanctions checks (Medium)

**Difference:** Checking customers and beneficial owners against targeted financial sanctions becomes part of due diligence (Art. 20(1)(d)). For companies, the bank must also check whether sanctioned persons control the company or hold more than 50% of it, alone or together. Banks must repeat the check regularly and whenever new persons or companies are listed (Art. 26(4)). The separate sanctions laws continue to apply.

**Example:** Two sanctioned persons each hold 30% of a company. Together they hold 60%, so the bank must detect this. A sanctioned person with only 20% does not reach the threshold, but the bank must still check whether this person controls the company in another way.

**Actions:** Test how quickly new listings reach the screening system, and document ownership and control checks.

### Gap 8: Suspicious activity reports (Medium)

**Difference:** FIU requests must be answered within 5 working days (Art. 69(1)). In urgent cases the FIU can shorten this to less than 24 hours. Attempted transactions must be reported too, and so must suspicions that arise because due diligence could not be completed.

**New since November 2026:** AMLA proposes a common EU report format. Transaction records would follow it from 10 July 2031 and suspicion reports from 10 July 2032. This is not urgent and not yet adopted. In Germany, the ZFG lets the FIU pass findings on suspicious assets directly to customs.

**Actions:** Set up a process with a deputy and a deadline tracker, and run a 24-hour test case.

### Gap 9: Register differences (Medium)

**Difference:** Differences between the bank's data and the beneficial ownership register must be reported without delay and within 14 calendar days. Today, section 23a GwG also requires a report without delay, but names no fixed number of days.

**Exception:** For minor differences, such as typing errors or outdated data where the owners are known from another reliable source, the bank may first ask the customer for clarification. If the register is wrong, the customer has 14 calendar days to correct it. If this does not happen, the bank must report. The exception does not apply to high-risk customers.

**Actions:** Start the deadline automatically when a difference is found, name a responsible person, and define what counts as a minor difference.

### Gap 10: Record keeping (Medium)

**Difference:** Under the GwG, the 5 years start at the end of the calendar year in which the relationship ends. Other laws, such as tax or commercial law, can require longer storage, but the records must be destroyed after 10 years at the latest. Under the AMLR, the 5 years start when the relationship itself ends, on the date of an occasional transaction, or on the date when the bank refuses a customer or a transaction (Art. 77(3)). Personal data must then be deleted, unless other law requires longer storage. Authorities can extend the period in single cases by up to 5 years.

**Transition rule:** If legal proceedings on suspected money laundering or terrorist financing are pending on 10 July 2027, the bank may keep the related records for 5 years from that date. Member States can allow or require up to 5 more years (Art. 77(4)).

**Data protection:** Art. 76 limits the use of the data. It may be used only to prevent money laundering and terrorist financing, not for commercial purposes.

**Example:** A relationship ends on 15 March 2028. The AMLR period ends on 15 March 2033. Counted by the GwG method, it would end on 31 December 2033.

**Actions:** Change the deletion rules, record the date of refusals, mark records that belong to pending proceedings, and check tax and commercial law periods together with data protection.

### Gap 11: Updating customer data (Low)

**Difference:** Since 1 February 2025, BaFin has expected updates every year for high risk and every 5 years for normal risk. For customers with simplified due diligence, BaFin allows a risk-based interval. The AMLR sets a maximum of 5 years for them too. Art. 33 allows less frequent updates for low-risk customers, but Art. 26(2) contains no exception from the 5-year maximum. My reading: a bank can use the full 5 years, but not more.

**New since 2 December 2026:** Under the AMLA guidelines, only a full review restarts the 1-year or 5-year period. A review of a single point does not.

**Actions:** Check low-risk customers for intervals above 5 years. Record in the system whether a review was full or partial. Make sure that changes in the customer's situation and new relevant facts also start a review (Art. 26(3)). In my reading, this includes a difference found in the beneficial ownership register (see Gap 9).

## 5. Action plan

| Period | Steps |
|---|---|
| January to February 2027 | Confirm the gaps with the specialist teams; list outsourced tasks; search for exact 25% holdings |
| March to April 2027 | Order IT changes; update the risk assessment; draft new policies |
| May to June 2027 | Management approval; staff training; test limits, screening and deadlines |
| From 10 July 2027 | Apply the new rules; first control after 3 months; start preparing for the AMLA guidelines |
| 2028 | AMLA guidelines apply from 1 January; finish the full risk assessment by 31 December |

## 6. Open points and limits

- The GwBG is still a ministerial draft. No new date for the cabinet decision was found.
- AMLA standards and guidelines are not all final.
- The GwG references were checked against the official version of 22 December 2026. The changes made by the ZFG from 1 January 2027 are not included in that version.
- How Art. 33 and the 5-year maximum in Art. 26(2) work together is my own reading. The final AMLA standards may clarify it.
- I checked Art. 20(1)(d), Art. 69(1) and Art. 77 in the original text. For the other AMLR articles I used published article summaries.
- Not covered: politically exposed persons, high-risk third countries, crypto, group rules, fines.

## 7. Sources

- AMLR, Official Journal: https://eur-lex.europa.eu/eli/reg/2024/1624
- AMLR by article (Art. 10, 11, 18, 19, 20, 22, 24, 26, 33, 69, 76, 77): https://www.springlex.eu/en/packages/aml/amlr-regulation/article-26/
- EY summary of the AMLR (Art. 19, 20, 52), in German: https://ey.com/content/dam/ey-unified-site/ey-com/de-de/insights/strategy-transactions/documents/ey-lay-folder-zusammenfassung-der-wichtigsten-aenderungen-der-eu-geldwaesche-verordnung-2024-v2.pdf
- GwG, official version of 22 December 2026: https://www.gesetze-im-internet.de/gwg_2017/GwG.pdf
- Cabinet results, 16 December 2026, in German: https://www.bundesregierung.de/breg-de/aktuelles/bundeskabinett-ergebnisse-2466770
- Publication of the ZFG, in German: https://www.anwalt.de/rechtstipps/neue-zollbefugnisse-folgen-fuer-vermoegenswerte-296097.html
- Osborne Clarke on the GwBG draft (also Art. 24 AMLR): https://www.osborneclarke.com/de/insights/das-gwg-geht-das-geldwaeschebekaempfungsgesetz-gwbg-kommt-was-der-entwurf-fuer-den
- Deutsche Bundesbank on financial sanctions, in German: https://www.bundesbank.de/de/service/finanzsanktionen
- EY on the BaFin guidance of 2025: https://www.ey.com/de_de/insights/financial-services/aktualisierung-beim-geldwaeschegesetz
- HSF Kramer on the BaFin guidance: https://www.hsfkramer.com/de/notes/fsrandcorpcrime/2025-posts/key-changes-bafin-aml
- AMLA standards, status: https://www.amlr-monitor.com/instruments/rts-cdd
- Transition for existing customers (draft standard): https://aml-agent.com/regulatory-tracker/amla-rts-customer-due-diligence/
- German Banking Industry Committee on Art. 18: https://www.lobbyregister.bundestag.de/media/de/39/717053/Stellungnahme-Gutachten-SG2603310021.pdf
- AMLA press release, 2 December 2026 (guidelines): https://www.amla.europa.eu/press-release-amla-publishes-guidelines-assessing-and-monitoring-money-laundering-risks_en
- Details of the two guidelines: https://regreportingdesk.com/amla-business-wide-risk-assessment-monitoring-guidelines/
- AMLA press release, 26 November 2026 (outsourcing): https://www.amla.europa.eu/press-release-amla-consults-draft-guidelines-reliance-outsourcing-and-third-party-arrangements_en
- Dates of the outsourcing consultation: https://www.caml.lt/post/fund-aml-outsourcing-amla-guidelines
- AMLA press release, 30 November 2026 (reporting format): https://www.amla.europa.eu/press-release-amla-finalises-standards-common-eu-format-reporting-suspicions_en
- Dates of the reporting format: https://fintechpassport.eu/reporting-of-suspicions-amlr-article-69/
- Risk factor guidelines, consultation of 18 December 2026: https://regreportingdesk.com/amla-risk-factor-guidelines-consultation-obliged-entities/
- Kerberos overview (GwBG timetable, high-risk countries, ZFG), in German: https://www.kerberos-compliance.com/wissen/blog/geldwaeschepraevention-was-sich-im-herbst-2026-getan-hat-und-was-sie-jetzt-tun-sollten
- Bundesrat vote on the ZFG, in German: https://bundestagszusammenfasser.de/details?docid=1169
- Effect of the ZFG on suspicious activity reports, in German: https://winheller.com/blog/zollfinanzgerechtigkeitsgesetz-zoll-vermoegen-einziehen/
