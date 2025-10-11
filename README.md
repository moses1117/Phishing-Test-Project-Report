Chapter 6: Phishing Test Report 
Title: Facebook Phishing Test Report 
Date: May 10, 2021 
Tool: GoPhish
Simulated Lure: Fake Facebook security notification and login page
Target: Finance Department (12users)
Campaign ID: 8 
  
1.	Executive Summary 
Yes, someone in Finance clicked the fake Facebook link. Not just one person. This simulation targeted the Finance department and produced a high interaction rate: multiple opens, several clicks, and credential submission by at least one staff account. The exercise shows gaps in phishing awareness, insufficient email protections, and an urgent need for layered controls such as MFA and targeted training.
  
2.	Campaign Overview 
•	Campaign Name: Facebook Phishing Campaign 
•	Target: 12 user 
•	Email Template: Fake Facebook security notification 
•	Landing Page: Fake Facebook login page 
•	Duration: May 10, 2021 (22:18:19 to 22:20:36 UTC) 
  
3.	Results 
The following table summarizes the results of the phishing campaign: 
Metric 	CountPercentage 
Emails Sent 	12 	100% 
Emails Opened 12 	83% 
Clicked Links 	6	50% 
Submitted Data 1	8% 
  
4.	Detailed Findings 
4.1	Email Sent: 12 targeted Finance addresses at 2025-05-10T22:18:22Z.
•	Opens: 10 recipients opened the message within the first 90 seconds (most within 30–60s), indicating high attention to inbox items.
•	Clicks: 6 recipients clicked the embedded link to the fake login page between 22:19:00 and 22:21:00 UTC. One clicker proceeded to submit credentials.
•	Submitted credentials: One user submitted credentials at 2025-05-10T22:20:36. The captured credentials were the test address and password (email: mosesabdulai11@gmail.com
4.2	Email Opened 
•	Recipient: sarah.banks@xxxx, jenny.rodriguez@xxxx, William.logan@xxxx, mateo.maias@xxxxx, samsonoso@xxxx, etc.
•	Time Opened: 2025-05-10T22:18:22.43506744Z (assumed opened when email was sent) 
4.3	Link Clicked 
•	Recipient: William.logan@xxxx, mateo.maias@xxxxx, mercy.robert@xxxxx, jenny.rodriguez@xxxxx etc.
•	Time Clicked: 2025-05-10T22:20:23.202369748Z 
•	IP Address: 192.168.14.1 
•	User Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) 
AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36 
4.4	Data Submitted 
•	Recipient: William.logan@xxxx
•	Time Submitted: 2025-05-10T22:20:36.705368324Z  Credentials Submitted: o Email: William.logan@xxxx o Password: password20
•	IP Address: 192.168.14.1 
•	User Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) 
AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36 
  
5.	Analysis 
•	High Interaction Rate: The recipient opened the email, clicked the link, and submitted credentials, indicating a lack of awareness about phishing attacks. 
•	Immediate risk: Compromised credentials could allow lateral movement to corporate systems if reused for internal accounts. Finance is a high-value target because of access to payroll, invoices, and banking details.
•	Behavioral risk: 50% click rate and 83% open rate indicate that inbox vigilance is low under typical working conditions. A single credential submission is enough for a real attacker to escalate.
•	Technical risk: Email authentication and filtering gaps likely allowed the message into inboxes. Lack of enforced MFA on sensitive systems amplifies potential damage.
•	Credentials Submitted: The user entered their email and password on the fake login page, highlighting the risk of credential theft. 
•	User Behavior: The user interacted with the phishing email within 2 minutes and 14 seconds of receiving it, suggesting a quick response time. 


6.	Root causes observed
•	Insufficient user awareness — users could not reliably distinguish the fake Facebook alert from legitimate notifications.
•	Weak password hygiene — the captured test password was trivially guessable and indicates patterns that may be reused across services.
•	No uniform MFA enforcement — affected accounts could authenticate with password alone in testing conditions.
•	Email filtering and anti-phish signatures — simulated email passed initial filters and landed in primary inboxes.
  
7.	Recommendations (prioritized)
Immediate (0–7 days)
•	Enforce MFA for all Finance team accounts and for any account with access to financial systems.
•	Quarantine or reset any internal accounts that share the same username/password pattern as the captured credentials.
•	Notify Finance leadership about the simulation results and mandate password resets for any accounts with reused credentials.
Short term (1–6 weeks)
•	Mandatory phishing awareness training for Finance with hands-on exercises and clear examples of credential-harvesting pages.
•	Run a follow-up targeted phishing test with a revised lure to measure improvement.
•	Harden email filtering rules for role-based accounts and increase DMARC, SPF, DKIM strictness.
Medium term (6–12 weeks)
•	Roll out organization-wide secure login policies: password policies, banned password lists, and single sign-on with enforced MFA.
•	Implement targeted simulated training cadence: monthly micro-sims for high-risk teams (Finance, HR, IT).
•	Deploy credential leak monitoring and automatic notification if finance team credentials appear on breach/OSINT feeds.
Long term (3–6 months)
•	Integrate phishing simulation metrics into performance dashboards and security KPIs for department managers.
•	Establish an incident playbook for suspected credential compromise specifically tailored to Finance (containment, forensic capture, banking notification workflows).
  
8.	Remediation and training plan (example schedule)
Day 0–3: Mandatory password reset and MFA enablement for Finance.

Week 1: Live phishing awareness workshop 60 minutes focused on red flags and reporting mechanism.

Week 3: Targeted re-test simulation with modified template.

Month 2: Phish-resistant authentication rollout (SSO + MFA) for Finance systems.

Quarterly: Departmental phishing simulation, reporting, and KPI review.


9.	Measurement and success criteria

Reduce click rate in Finance from 50% to <15% within 3 months.

Reduce credential submission events to 0 in follow-up simulations.

100% Finance staff on enforced MFA within 7 days.

Increase reported suspicious emails (via “Report Phish” or similar) by 200% indicating improved vigilance.

10.	Closing note (because someone will ask)

This was a controlled test, not a real breach. That’s the point. We now know exactly how a basic credential-harvesting attack performs against Finance. Fixes are simple in concept: train people, force MFA, and tighten email controls. In practice those fixes require consistent policy, budget, and the willingness of people to change bad habits. Start with MFA and a mandatory training session. Then we can stop playing whack-a-mole with inboxes.
