# Cyber Risk Quantification using the FAIR model

Applying the FAIR (Factor Analysis of Information Risk) model to Cyber Risk Quantification translates cyber threats into financial terms, helping organisations estimate potential monetary losses from incidents such as ransomware attacks, data breaches, and system outages.

---

# Fictional Case Study: FAIR (Factor Analysis of Information Risk) Model application for Cyber Risk Quantification

## Background

A Governance, Risk, and Compliance consulting firm, specialises in managing sensitive client data for multiple corporate clients.

After several phishing attempts targeting staff members, the leadership team wanted to determine whether investing in a new Security Awareness and Simulation Program ($80,000 per year) was financially justified.

To support this decision, The consultancy’s risk management unit applied the FAIR (Factor Analysis of Information Risk) model, following guidelines from the FAIR Institute. The analysis was performed using Excel to track calculations and visualise outcomes.

---

## FAIR Analysis Steps

| Steps | FAIR Step | Description | Formulas | Value |
|------|----------|-------------|----------|-------|
| 1 | Define the Risk Scenario | “The first step is to clearly describe the risk event being analszed.  <br><br>Example:  <br><br>‘A phishing attack could compromise client project data.’  <br><br>This sets the scope. What asset could be affected, what threat might exploit it, and what form the loss could take.” | – | – |
| 2 | Identify Assets & Threats | “Asset: The valuable resource being protected (e.g., client files, systems, or credentials).  <br>Threat: The event or actor that could cause harm (e.g., a cyber-criminal sending phishing emails).” | – | – |
| 3 | Threat Event Frequency (TEF) | “TEF represents how often a threat event occurs within a given timeframe.  <br><br>Example:  <br>25 phishing attempts per year.” | TEF = 25 | 25 |
| 4 | Susceptibility (Probability of Success) | “Susceptibility is the chance that a threat event actually results in a loss.  <br><br>Example:  <br>20% of phishing emails are successful.” | Susceptibility = 0.20 (20%) | 0.20 |
| 5 | Loss Event Frequency (LEF) | “LEF represents how often a loss is expected to occur per year.  <br><br>Formula:  <br>LEF = TEF × Susceptibility” | TEF × Susceptibility → 25 × 0.20 = 5 | 5.0 |
| 6 | Primary Loss (Direct Costs) | “FAIR distinguishes between Primary Loss (direct costs) and Secondary Loss (indirect or downstream costs).  <br><br>Primary Loss:  <br>Direct response and recovery costs  <br>$40,000 per incident” | $40,000 per event | $40,000 |
| 7 | Secondary Loss (Indirect Costs) | “Secondary Loss:  <br>Legal fees, reputational loss, client compensation, etc.  <br>$60,000 per incident” | $60,000 per event | $60,000 |
| 8 | Calculate Total Loss per Event | Total Loss per Event = Primary Loss + Secondary Loss | $40,000 per event + $60,000 per event | $100,000 |
| 9 | Annualised Loss Exposure (ALE) | “ALE is the total expected annual financial loss from that risk scenario.  <br><br>Formula:  <br>ALE = Total Loss × LEF” | (40,000 + 60,000) × 5 = $500,000 per year | $500,000 |

---

## Worksheet Example

| Cell | Description | Formula | Value |
|------|------------|---------|-------|
| 1 | Threat Event Frequency (TEF) | 25 | 25 |
| 2 | Susceptibility | 0.2 | 0.2 |
| 3 | Primary Loss ($) | $40,000 | $40,000 |
| 4 | Secondary Loss ($) | $60,000 | $60,000 |
| 5 | Loss Event Frequency (LEF) | TEF * Vul, A34*A35 | 5 |
| 6 | Annualised Loss Exposure (ALE) | (PL + SL)* LEF , (A36+A37)*A38 → $500,000 | $500,000.00 |
| 7 | Reduction in success rate (control) | Program reduces phishing success by 60% | 60% |
| 8 | New LEF after control | LEF * Control, A38*(1-A40) → 1.92 | 2 |
| 9 | New ALE after control | (PL + SL) * ALE, (A36+A37)*A41 → $200,000 | $200,000.00 |
| 10 | Control Cost ($) | $80,000.00 | $80,000.00 |
| 11 | Total Annual Cost with Control | New ALE + Control, A42 + A43 → $280,000 | $280,000.00 |
| 12 | Savings | ALE - Total Control, A39-A44 → $220,000 | $220,000.00 |

---

## Summary

| Option | Annual Loss | Control Cost | Total Cost | Net Savings |
|-------|-------------|--------------|------------|-------------|
| Without Control | $500,000 | $0 | $500,000 | – |
| With Control | $200,000 | $80,000 | $280,000 | $220,000 |

---

## Result

Implementing the Security Awareness Program saves $208,000 annually, offering a positive return on security investment (ROSI) of 275%.

