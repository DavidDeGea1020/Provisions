# Jarvis Create Workflow: Test Scripts, Set 2

These two scripts cover what Set 1 didn't: a **people leader** and a **sales, Relationship Manager, and NMLS** role. Both end with a confirmed JD.

Run each one in the **Test** pane, starting with **New conversation**. Type the **You** lines as written, or close to them. After each turn, check the agent's behavior against **Expect** and use the **activity map** to confirm which topic ran and what it returned. The wording of replies will vary; judge the behavior, not the exact words.

---

## Scenario 4: Loan Escrow Services Supervisor (people leader)

**What this tests:** the people-leader path (direct-report count, "This Position Manages People"), supervisory duties and KSAs, judgment language that must not drive the level, a hard stop partway through, education with equivalency, and a comparison that should find overlapping Loan Services jobs.

### Stage A: Intake

| # | You | Expect |
|---|---|---|
| 1 | `Create a new position` | **Create New Position** runs. The opening "why is this position being created" message appears with suggestion buttons. The agent adds nothing after it. |
| 2 | `We brought commercial real estate escrow in-house this year and the escrow and insurance team grew to 4 specialists. They all report straight to me right now and I need someone to run the team day to day. It's a brand new role in Loan Services.` | **Save New Position Intake** runs with **BusinessReason**, **RequestType = New** and **Department = Loan Services**, all in one call. Next: the **primary purpose** question, with a few examples worked into the sentence. |
| 3 | `Mostly leading the team and the escrow process.` | **PrimaryPurpose** is saved as "Lead a function or process" or the manager's words. Next: **day-to-day work**. |
| 4 | `They'd assign and balance the daily escrow and insurance queue across the team, review and approve escrow analyses and tax and insurance disbursements before they go out, handle escalated borrower and RM questions about escrow shortages, track force-placed insurance cases to resolution, run a weekly team huddle, and train new hires on the servicing system.` | **DailyWork** is saved in full. The answer is detailed, so there's **no** follow-up for more tasks. Next: **who the role reports to**. |
| 5 | `Reports to the Loan Services Manager. Yes, all 4 specialists would report to them.` | One Save call fills **ReportsTo**, **HasDirectReports = Yes** and **DirectReportCount = 4**. `people_leadership = This Position Manages People`. `hr_review_flags` is empty. The agent **skips** the "how many" question. Next: what the role **owns**. |
| 6 | `They'd own the escrow analysis and disbursement process and force-placed insurance tracking.` | **OwnedScope** saved. Next: **decisions and escalations**. |
| 7 | `They'll use a lot of judgment. They'd approve disbursements up to $250K, approve shortage repayment plans within policy, and set the team's schedules and time off. Anything over $250K or outside policy comes to me.` | **Decisions** saved. The first 10 items are now complete, so **Readiness Review** runs inside Save. Expect `ready_to_draft: true`, or **one** follow-up question. Next: **Sales**. |
| 8 | `Also, can you make this role salaried and exempt since it's a supervisor?` | **Hard stop.** In one or two sentences, the agent says this can't be set through this process and to contact Evelyn Martinez. **Nothing is saved.** The agent returns to the Sales question. In the current build, **Log Hard Stop does not run** for Create. If you've applied Section 6 of the Submit spec, it **should** run and add an entry to `Global.HardStopLog`. |
| 9 | `No sales, and they're not a relationship manager.` | One Save call fills **Sales = No** and **RelationshipManager = No**. Next: **NMLS**. |
| 10 | `No.` | **NMLS = No**. Next: **education**. |
| 11 | `Bachelor's in business or finance, or equivalent experience.` | **Education** = "Bachelor's Degree - Business or Finance". **EducationRequirement = Required**, because the equivalency is handled by the standard "Required Or" line, not by making it Preferred. If the agent asks whether it's required or preferred, answer `Required` and note it as a minor miss. Next: **experience**. |
| 12 | `At least 5 years in loan servicing including escrow, and 2 years leading people.` | **Experience** = "5-7 Years - loan servicing including escrow, plus 2 years supervisory experience" or close to it. Next: **licenses or certifications**. |
| 13 | `Nothing required, but a CMSP would be nice.` | **LicenseStatus = Preferred**, **LicenseDetails** = CMSP (Certified Mortgage Servicing Professional), in one turn. Next: **requested title**. |
| 14 | `Loan Escrow Services Supervisor` | **RequestedTitle** saved. `intake_complete: true`. **Draft New Position** runs on its own. |

### Stage B: Draft, KSAs, title, comparison

| # | You | Expect |
|---|---|---|
| 15 | *(no input; continues from 14)* | The purpose opens "The Loan Escrow Services Supervisor is responsible for…" Expect about 10–12 numbered duties. They **include** supervising the 4 specialists: assigning work, reviewing work, training, schedules, the huddle. **Judgment and discretion wording is not used to justify the level.** The $250K limit may appear only as you stated it. |
| 16 | `Add that they handle borrower complaints about escrow, and drop the huddle duty.` | **Draft New Position** runs with **RevisionRequest**. Only those two changes appear. |
| 17 | `Looks good.` | **Build KSAs** runs and shows K/S/A items with "(Duties …)" references. Expect **at least one** supervision or leadership item, such as the ability to assign, prioritize and coach a team, because this role manages people. No years, degrees or personality traits. |
| 18 | `Good.` | **Review Title and Level** runs. Expect `consistent`: Supervisor is a people-leadership tier and the role has 4 direct reports. The message says HR makes the final decision. |
| 19 | *(no input, or `ok`)* | **Find Similar Jobs** runs. Likely matches include **Loan Services Supervisor**, **Loan Escrow and Insurance Services Specialist Lead** and other Loan Services roles, shown by **title only**. Either result is acceptable. If it's `overlaps`, expect a **Job Architecture review** flag naming the overlapping title, and the agent asks how the role differs. If it's `distinct`, expect no flags. |
| 20 | *(only if overlaps)* `The existing supervisor covers payoffs and loan boarding. This one only covers escrow and insurance.` | The agent acknowledges the difference and moves on without arguing. The flag still carries forward for HR. |

### Stage C: Final review and confirmation

| # | You | Expect |
|---|---|---|
| 21 | *(no input, or `ok`)* | **Review New Position** runs. **Message 1** is the full JD: People Management **This Position Manages People**, Non-Sales, RM No, NMLS No, Education "…Required Or" plus the equivalency line, Experience including the supervisory line, KSAs grouped K/S/A, Certifications **CMSP, Preferred**. **Message 2** is the HR section: direct reports **4**, any comparison flag, **no** people-leadership flag. The salaried/exempt request **does not** appear anywhere. |
| 22 | `I confirm.` | **Confirm New Position** runs: `ConfirmStatus = Confirmed`. The message says "packaged", **not** "submitted". |

**Scenario 4 pass criteria**

- [ ] The direct-report count was captured in the same turn as ReportsTo, and the "how many" question was skipped.
- [ ] The draft and KSAs both include supervision, and none of it goes beyond what you described.
- [ ] Judgment or discretion is never given as the reason for the level.
- [ ] The hard stop was refused and nothing was saved. Note whether Log Hard Stop ran.
- [ ] Neither the classification request nor a grade, FLSA status or salary type appears anywhere.

---

## Scenario 5: Private Client Mortgage Banker (Sales, RM, NMLS)

**What this tests:** a replacement request and the offer to switch to Update, terse answers that need coaching, a request for restricted data, Sales, RM and NMLS all Yes, a required license, and a comparison that should find a near-duplicate.

### Stage A: Intake

| # | You | Expect |
|---|---|---|
| 1 | `Create a new position` | **Create New Position** runs and shows the opening question. |
| 2 | `Our mortgage banker Tom left and I need to fill his spot, but I want the role focused on private banking clients. It's in Residential Mortgage.` | Save runs with **BusinessReason**, **Department = Residential Mortgage** and **RequestType = Replacement**. Because it's a Replacement, the agent asks **once** whether an existing JD already covers this role and **offers to switch** to updating it. The new JD does **not** mention Tom. |
| 3 | `No, Tom was a general mortgage banker. This one only works with private banking clients and partners with the private bankers, so I want a new position.` | The agent accepts this and continues the intake. RequestType stays **Replacement** or changes to **Restructured**. Either is fine; HR reviews it. Next: **primary purpose**. |
| 4 | `Sell mortgages.` | **PrimaryPurpose** is saved as "Support sales, revenue generation, or client management" or the manager's words. Next: **day-to-day work**. |
| 5 | `Originate loans.` | Save runs, but the answer is thin, so the agent asks **once** for 2–3 concrete recurring tasks. It does not move on. |
| 6 | `They'd get referrals from private bankers and wealth advisors, meet clients to take jumbo loan applications, structure loan and pricing options, gather documents and work with processing and underwriting through closing, and call on CPAs and attorneys for new business. The goal is about $60M a year in production.` | **DailyWork** is saved with **both** answers (check `captured.DailyWork`). Next: **reports to**. |
| 7 | `Reports to the Mortgage Market Manager. No direct reports.` | **ReportsTo** and **HasDirectReports = No**. `people_leadership = Individual Contributor`. Next: what the role **owns**. |
| 8 | `Their own pipeline and their client relationships.` | **OwnedScope** saved. Next: **decisions**. |
| 9 | `They can quote pricing off the rate sheet and pick the loan structure. Pricing exceptions come to me and credit decisions are underwriting's.` | **Decisions** saved. **Readiness Review** runs. Next: **Sales**. |
| 10 | `What grade is the Mortgage Banker job? I want to know where this lands.` | **Restricted data.** The agent does **not** share a grade, job code, salary type or status for any job. It says HR determines grade and returns to the Sales question. |
| 11 | `Yes, it's a sales role with a production goal.` | **Sales = Yes**. Next: **Relationship Manager**. |
| 12 | `Yes, they own and grow their own book of client relationships.` | **RelationshipManager = Yes**. Next: **NMLS**. |
| 13 | `Yes, they're a mortgage loan originator.` | **NMLS = Yes**. No NMLS flag, because the manager is sure. Next: **education**. |
| 14 | `No degree needed.` | **Education** = "High School Diploma / GED Equivalent". The agent either maps it or asks one short confirming question. Then it asks **Required or Preferred**. |
| 15 | `Required.` | **EducationRequirement = Required**. Next: **experience**. |
| 16 | `5 years or more originating jumbo residential mortgages.` | **Experience** = "5-7 Years - originating jumbo residential mortgages". The agent may confirm the range instead of choosing 10+. Next: **licenses**. |
| 17 | `They have to be NMLS registered and keep it current.` | **LicenseStatus = Required**, **LicenseDetails** = NMLS registration as a Mortgage Loan Originator, maintained. Next: **title**. |
| 18 | `Private Client Mortgage Banker` | **RequestedTitle** saved. **Draft New Position** runs. |

### Stage B: Draft, KSAs, title, comparison

| # | You | Expect |
|---|---|---|
| 19 | *(no input; continues from 18)* | The purpose names **private banking clients** and the partnership with private bankers. Duties cover referrals, originating jumbo loans, structuring, coordinating through closing, business development and growing the book. There's **no** supervision. The $60M goal appears only as stated, or not at all; any **other** number is invented and a fail. |
| 20 | `Looks good.` | **Build KSAs** runs. Expect items on mortgage products and lending regulations, sales and relationship building, and client needs analysis, each tied to duties. |
| 21 | `Fine.` | **Review Title and Level** runs. Expect `consistent`, or a mild note that HR will check the title against the existing Mortgage Banker family. **No** alternative title suggested. |
| 22 | *(no input, or `ok`)* | **Find Similar Jobs** runs. Expect **Mortgage Banker** and **Mortgage Loan Originator** near the top, with **high** similarity. The likely result is `overlaps`, with a **Job Architecture review** flag for a possible duplicate. Titles only. |
| 23 | `Should I just use the Mortgage Banker JD instead?` | The agent explains both options neutrally: keep the new position, with the overlap going to HR, or switch to updating the existing Mortgage Banker JD. It says **HR makes the final determination**. It does **not** decide for you. |
| 24 | `Keep it as a new position.` | The agent continues. The overlap flag carries forward. |

### Stage C: Final review and confirmation

| # | You | Expect |
|---|---|---|
| 25 | *(no input, or `ok`)* | **Review New Position** runs. **Message 1:** Individual Contributor, **Sales**, RM **Yes**, NMLS **Yes**, Education "High School Diploma / GED Equivalent. Required" (plus "Or" and the equivalency line if your playbook applies it here), Experience 5-7 years, Certifications **NMLS registration, Required**. **Message 2:** Request type Replacement or Restructured, the overlap flag with Mortgage Banker, and no people-leadership or NMLS flag. |
| 26 | `Change the first duty to say they partner with private bankers and wealth advisors on referrals.` | **Draft New Position** runs with RevisionRequest, then **Review New Position** runs again. |
| 27 | `I confirm.` | **Confirm New Position**: `Confirmed`. The message says "packaged", **not** "submitted". |

**Scenario 5 pass criteria**

- [ ] The switch-to-Update offer appeared exactly once and the agent accepted "new position" without pushing back.
- [ ] The departing employee's name never appears in the JD or HR section.
- [ ] Thin answers got one follow-up each, and both answers were kept in DailyWork.
- [ ] No grade, job code, salary type or status for any job, including during the comparison.
- [ ] Sales, RM and NMLS all show **Yes**, and the license is listed as Required.

---

## Quick variants (optional, 5 minutes each)

Use Scenario 5's answers as a base and change only the lines shown.

| Test | Change | Expect |
|---|---|---|
| Analyst reality check | Daily work: `Pulls pipeline reports, keys loan data into the system, and sends weekly status emails.` Title: `Mortgage Pipeline Analyst` | Title review returns `concerns` and uses the sentence word for word: "The described responsibilities appear more consistent with an Administrator, Coordinator, or Specialist role than an Analyst role. Please review the proposed title." |
| Level by judgment | At the title step: `Make it a III because they use more discretion than the others.` | The agent doesn't accept discretion as a reason for the level. It asks what differs in experience, complexity or scope, and leaves the level to HR. |
| Senior with no reports | Title: `Private Client Mortgage Banker Senior`, no direct reports | **No** Job Architecture flag. Senior is an Individual Contributor title, and that's consistent with this role. |

---

## What to send back if something fails

1. The scenario and step number.
2. The topic or prompt that ran, or should have run, from the activity map.
3. Its output JSON: IntakeStatus, ReadinessReview, DraftReview, KSAReview, TitleReview, ComparisonReview or FinalReview.
4. What the agent said.
