# NuageSec Complete Step-by-Step Outreach Guide 🚀

---

## STEP 1: Before Sending ANY Email — Get Your House in Order

### 1A. Fix Your Own Domain First
Before approaching any client, check nuagesec.com yourself:
- Go to **mxtoolbox.com**
- Check your SPF, DKIM, DMARC records
- If missing, fix them immediately
- **Why?** — Clients WILL check your domain. If NuageSec itself has DMARC issues, you lose all credibility instantly

### 1B. Set Up Your Email Properly
- Use **you@nuagesec.com** — never Gmail
- Email signature must include:
  - Your full name + designation
  - NuageSec | nuagesec.com
  - Phone number
  - Your stats: *7,864+ Vulnerabilities | 70+ Assessments | $2M+ Saved*
  - LinkedIn profile link

---

## STEP 2: What Documents to Prepare BEFORE Outreach

### Do You Need to Send PDF With Every Email?

**NO — not with the first email.**

Here is the exact document strategy:

```
First Email      → NO attachment (just email text)
                   Why? Attachments trigger spam filters
                   
They Reply       → NOW send 2 documents:
                   1. DMARC Finding Report PDF
                   2. NuageSec Company Profile PDF
                   
They Want More   → Send:
                   3. Sample VAPT Report (redacted)
                   4. Service + Pricing PDF
                   
They Say Proceed → Send:
                   5. Full Proposal PDF
                   6. Agreement/Contract
```

---

## STEP 3: Prepare All 6 Documents

---

### 📄 Document 1: DMARC Finding Report PDF

**This is your most important document. Make one per company.**

**Page 1 — Cover:**
```
[NuageSec Logo]
SECURITY FINDING ADVISORY
Confidential | Prepared for: [Company Name]
Date: [Date]
Prepared by: NuageSec Security Team
nuagesec.com
```

**Page 2 — Executive Summary:**
```
Finding Title:   DMARC Policy Misconfiguration
Severity:        HIGH
Domain Affected: [theirdomain.com]
Risk:            Email Spoofing / Phishing / BEC Attack
Status:          Unresolved (as of [date])

What This Means in Simple Terms:
Anyone on the internet can send an email that 
appears to come from @theirdomain.com — your 
customers, partners, and employees cannot tell 
the difference between a real and fake email 
from your domain.
```

**Page 3 — Technical Details:**
```
Current DNS Record Found:
[paste their actual TXT record or "No DMARC record found"]

What It Should Look Like:
v=DMARC1; p=reject; rua=mailto:dmarc@theirdomain.com

Gap Identified:
- No DMARC record exists        [or]
- Policy set to "none" (monitor only, no protection)
- No reporting configured

Attack Scenario:
Attacker sends email → From: ceo@theirdomain.com
→ Lands in victim inbox with NO spam warning
→ Victim trusts email → Clicks link → Data stolen
```

**Page 4 — Business Impact:**
```
Financial Risk:    BEC attacks average $125,000 per incident
Compliance Risk:   GDPR / HIPAA / PCI-DSS violations possible
Reputation Risk:   Customer trust permanently damaged
Legal Risk:        Liability if customers defrauded via spoofed email
```

**Page 5 — Recommendation:**
```
Immediate Fix (Free, takes 1 hour):
Step 1: Add DMARC TXT record to DNS
Step 2: Set policy to p=quarantine initially
Step 3: Monitor reports for 2 weeks
Step 4: Move to p=reject

NuageSec Can Help:
✓ Full Email Security Assessment
✓ SPF / DKIM / DMARC implementation
✓ Ongoing monitoring setup
✓ Staff phishing simulation training
```

**Page 6 — About NuageSec:**
```
[Logo]
7,864+ Vulnerabilities Discovered
70+ Security Assessments Completed
$2M+ Saved in Potential Losses
98% Customer Satisfaction

Services: Web VAPT | API VAPT | Network VAPT | 
Cloud Security | LLM Security | Security Awareness Training

Contact: [email] | [phone] | nuagesec.com
```

---

### 📄 Document 2: NuageSec Company Profile PDF

**Page 1 — Cover:**
```
[NuageSec Logo + tagline]
"Securing Businesses Before Attackers Do"
Company Profile 2024
nuagesec.com
```

**Page 2 — Who We Are:**
```
NuageSec is a specialized cybersecurity firm 
providing end-to-end Vulnerability Assessment 
and Penetration Testing (VAPT) services to 
IT, Healthcare, Fintech, and E-Commerce companies 
across Australia, India, UAE, and beyond.

Our Mission:
To identify vulnerabilities before attackers do — 
protecting businesses, their data, and their customers.
```

**Page 3 — Our Numbers:**
```
🔴 7,864+    Vulnerabilities Found
💰 $2M+      Saved in Potential Losses  
📋 70+       Assessments Completed
⭐ 98%       Customer Satisfaction Rate
```

**Page 4 — Our Services:**
```
1. Web Application VAPT
   → OWASP Top 10, business logic flaws, auth bypass

2. API Security Testing
   → REST/GraphQL testing, OWASP API Top 10

3. Network Penetration Testing
   → Internal/external, firewall review, lateral movement

4. Cloud Security Assessment
   → AWS/Azure/GCP misconfiguration, IAM review

5. LLM / AI Security Testing
   → Prompt injection, data leakage, model abuse

6. Security Awareness Training
   → Phishing simulation, staff workshops, policy review
```

**Page 5 — Our Process:**
```
Step 1: Scoping Call (Free)
Step 2: Reconnaissance & Scanning
Step 3: Manual Exploitation & Testing
Step 4: Report Writing (Executive + Technical)
Step 5: Debrief Call with Your Team
Step 6: Remediation Support
Step 7: Free Retest After Fixes
```

**Page 6 — Why NuageSec:**
```
✓ Detailed reports — not just automated scan dumps
✓ Executive summary for management
✓ Technical details for your dev/IT team
✓ Free retest included
✓ NDA signed before every engagement
✓ Results within agreed timeline — always
```

**Page 7 — Contact:**
```
[Your Name] | Founder / Security Lead
📧 you@nuagesec.com
📱 [Phone]
🌐 nuagesec.com
💼 linkedin.com/company/nuagesec
```

---

### 📄 Document 3: Sample VAPT Report (Redacted)

- Take any past report you have
- Black out client name, domain, IPs
- Replace with "Client A — E-Commerce Platform"
- This shows clients exactly what they will receive
- **This alone closes many deals** — clients want to see the deliverable before buying

---

### 📄 Document 4: Services + Pricing PDF

**Keep this simple — one page:**

```
NuageSec — Service Packages

WEB VAPT
Basic:          $500–800    (up to 10 pages/endpoints)
Standard:       $1,200–1,800 (full application)
Comprehensive:  $2,500+     (with source code review)

API VAPT
Basic:          $400–600
Standard:       $900–1,400
Comprehensive:  $2,000+

NETWORK VAPT
Basic:          $600–900
Standard:       $1,500–2,000
Comprehensive:  $3,000+

CLOUD SECURITY
Basic:          $800–1,200
Standard:       $2,000–3,000
Comprehensive:  $5,000+

LLM SECURITY
Basic:          $1,000–1,500
Standard:       $2,500–3,500
Comprehensive:  $6,000+

SECURITY AWARENESS TRAINING
Per Session:    $300–500
Monthly:        $700–1,000
Annual Program: $1,500+

All packages include:
✓ Executive + Technical Report
✓ Debrief Call
✓ Free Retest
✓ NDA Before Engagement
✓ Remediation Guidance

Custom quotes available for enterprise clients.
Contact: you@nuagesec.com | nuagesec.com
```

---

### 📄 Document 5: Proposal PDF (Send When They Say "Send Proposal")

**Structure:**
```
1. Cover Page
   - Client name, date, prepared by NuageSec

2. Executive Summary
   - What risk they face right now
   - What NuageSec will do about it
   - Expected outcome

3. Findings So Far (DMARC issue)
   - Show them you already found something
   - This builds urgency

4. Proposed Scope of Work
   - Exactly what you will test
   - What is OUT of scope

5. Methodology
   - OWASP / PTES / NIST framework
   - Recon → Scanning → Exploitation → Reporting

6. Deliverables
   - Executive Report
   - Technical Report  
   - Risk Register
   - Remediation Roadmap

7. Timeline
   - Week 1: Scoping + Recon
   - Week 2: Testing
   - Week 3: Report + Debrief

8. Investment
   - Show 2–3 tier options
   - Let them choose

9. Terms
   - Payment: 50% upfront, 50% on delivery
   - NDA included
   - Confidentiality guaranteed

10. About NuageSec
    - Stats, credentials, certs

11. Next Steps
    - Sign proposal
    - Pay deposit
    - Kick off call scheduled
```

---

### 📄 Document 6: NDA + Agreement

- Simple 1-page NDA — get a template from **lawdepot.com**
- Always send NDA before sharing detailed findings
- This protects you AND makes you look more professional

---

## STEP 4: Finding the Right Contact Per Company

**Never email a generic info@ address.**

For each company find:
```
Large Companies (Wipro, TCS, Capgemini):
→ CISO (Chief Information Security Officer)
→ VP of Information Security  
→ Head of IT Risk & Compliance

Mid-size Companies:
→ CTO
→ IT Manager / IT Head
→ Founder (for startups)

Healthcare:
→ CISO or Compliance Officer
→ IT Director

Fintech:
→ CTO
→ Head of Security
→ Risk & Compliance Manager

E-Commerce:
→ CTO or Founder
→ Head of Technology
```

**Where to find them:**
- LinkedIn — search "[Company Name] CISO" or "Head of Security"
- Hunter.io — finds email addresses by domain
- Apollo.io — full lead database with emails + phone
- RocketReach — verified emails

---

## STEP 5: The Exact Email Sequence

### Email 1 — Day 1 (No Attachment)

**Subject:** Security Issue Found on [domain.com] — NuageSec Advisory

> Hi [First Name],
>
> My name is [Your Name] from NuageSec — we're a cybersecurity firm specializing in VAPT for [their industry] companies.
>
> During research, we identified a **DMARC misconfiguration on [domain.com]** that currently allows anyone to send emails impersonating your official domain — a common entry point for phishing and Business Email Compromise attacks.
>
> We've documented the full finding. I'd like to share it with your team at no cost — no strings attached.
>
> NuageSec has discovered 7,864+ vulnerabilities and saved clients $2M+ in potential losses. This is the kind of issue we catch before attackers do.
>
> Are you available for a 20-minute call this week? Or I can simply email the finding report directly if that's easier.
>
> Regards,
> [Your Name]
> NuageSec | nuagesec.com
> 📧 you@nuagesec.com | 📱 [Phone]

---

### Email 2 — Day 5 (If No Reply)

**Subject:** Re: Security Issue on [domain.com] — Quick Follow-up

> Hi [First Name],
>
> Just following up on my previous note about the DMARC vulnerability on [domain.com].
>
> I know inboxes get busy — wanted to make sure this reached the right person as it's a genuine security finding worth reviewing.
>
> Happy to send the 1-page finding report directly to you — takes 2 minutes to review and could save significant headache down the line.
>
> Would this week or next work for a quick call?
>
> Regards,
> [Your Name] | NuageSec

---

### Email 3 — Day 12 (Final Follow-up)

**Subject:** Closing the Loop — [domain.com] Security Finding

> Hi [First Name],
>
> Last follow-up from my end — I don't want to fill your inbox.
>
> The DMARC issue on [domain.com] remains unresolved based on our last check. I'll leave it here, but if your team ever wants the finding details or wants to discuss a security assessment, we're always available at nuagesec.com.
>
> Wishing your team well.
>
> [Your Name] | NuageSec

---

## STEP 6: Full Timeline for All 30 Companies

```
DAY 1 (Monday)
→ Send Email 1 to Company 1–5 (Tier 2)
→ No attachments
→ Log in tracking sheet

DAY 2 (Tuesday)  
→ Send Email 1 to Company 6–10 (Tier 2)
→ Connect on LinkedIn with Day 1 contacts

DAY 3 (Wednesday)
→ Send Email 1 to Company 11–15 (Tier 3)
→ Check if any Day 1 emails were opened

DAY 4 (Thursday)
→ Send Email 1 to Company 16–20 (Tier 3)
→ LinkedIn follow-up to Day 1–2 contacts

DAY 5 (Friday)
→ Send Email 1 to Company 21–25 (Tier 1 — TCS, Wipro etc.)
→ WhatsApp follow-up for India leads from Day 1

DAY 6–7 (Weekend)
→ Prepare DMARC PDFs for any companies that replied
→ Update tracking sheet

DAY 8 (Monday Week 2)
→ Send Email 1 to remaining Company 26–30
→ Send Email 2 (follow-up) to Day 1 non-replies

DAY 10
→ Email 2 follow-ups to Day 2–4 non-replies
→ Respond to any interested leads with PDF documents

DAY 14
→ Final Email 3 to all non-replies
→ Move non-responders to "60-day re-approach" list

DAY 15+
→ Focus on all replies and active leads
→ Book calls, send proposals, close deals
```

---

## STEP 7: What Happens on the Call

When someone books a call, follow this structure:

```
Minutes 1–3:   Thank them, brief intro of yourself
Minutes 4–8:   Ask THEM questions first:
               "What does your current security setup look like?"
               "Have you done any VAPT before?"
               "What's your biggest security concern right now?"
Minutes 9–15:  Present the DMARC finding on their domain
               Show them the technical evidence
               Explain the risk in business terms
Minutes 16–22: Briefly explain NuageSec services
               Match to what THEY told you they need
Minutes 23–28: Offer next step:
               "Can I send you a proposal this week?"
               or "Would a scoped Web VAPT make sense to start?"
Minutes 29–30: Confirm next action and date
```

---

## STEP 8: After Closing — Deliver + Grow

```
Client signs + pays 50% deposit
        ↓
Send NDA for signing
        ↓
Scoping call — finalize scope
        ↓
Conduct assessment (7–14 days)
        ↓
Deliver Executive + Technical Report
        ↓
Debrief call with client team
        ↓
Client fixes issues
        ↓
Free retest by NuageSec
        ↓
Ask for: Testimonial + LinkedIn Review + Referral
        ↓
Add anonymized case study to nuagesec.com
        ↓
Use case study in next outreach batch
```

---

## 📊 Expected Results from 30 Companies

| Metric | Number |
|---|---|
| Total emails sent | 60–80 (multiple contacts per company) |
| Companies that open email | 18–22 |
| Positive replies | 4–7 |
| Calls booked | 2–4 |
| Proposals sent | 2–3 |
| Deals closed (Month 1) | 1–2 |
| Revenue Month 1 | $1,500–$5,000 |
| Revenue Month 3 (with referrals) | $8,000–$15,000 |

---

## ✅ Your Complete Action Checklist

**This Week:**
- [ ] Verify nuagesec.com SPF/DKIM/DMARC is correctly set
- [ ] Set up email tracking tool (Mailmeteor — free)
- [ ] Design DMARC Finding Report template in Canva
- [ ] Design Company Profile PDF in Canva
- [ ] Set up Calendly free consultation booking link
- [ ] Create tracking spreadsheet with all 30 companies
- [ ] Find correct contact names via LinkedIn/Apollo
- [ ] Segment leads into Tier 1, 2, 3
- [ ] Send first 5 emails Monday morning

**Next Week:**
- [ ] Complete all 30 first emails
- [ ] Start follow-ups on non-replies
- [ ] Send PDFs to anyone who replied
- [ ] Book at least 2 discovery calls
- [ ] Send at least 1 proposal

---

