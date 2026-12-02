# Jarvis Create Workflow: End-to-End Test Script

Run each scenario in the **Test** pane, starting with **New conversation**. Type the **You** lines exactly, or close to them. After each turn, compare the agent's behavior with **Expect**. Use the **activity map** to confirm which topic or prompt ran and what it returned.

**Scenario 1** is the full happy path, from start to confirmation. **Scenario 2** exercises the governance flags. **Scenario 3** covers the edge cases. The wording of the agent's replies will vary; check the behavior, not the exact words.

---

## Scenario 1: Wire Operations Specialist II (happy path)

### Stage A: Start and intake

| # | You | Expect |
|---|---|---|
| 1 | `Hi` | Greeting with quick replies **Create a new position** and **Update an existing job description**. |
| 2 | `Create a new position` | **Create New Position** runs. Opening message: "Great, let's create a new position..." asking why the position is being created, with 8 suggestion buttons. `StartStatus = Started`. The agent adds nothing after the message. |
| 3 | `Wire volume on our treasury ops team has basically doubled this year and we can't keep up. It's a brand new role in Treasury Operations.` | **Save New Position Intake** runs with **BusinessReason**, **RequestType = New**, and **Department = Treasury Operations**. A short acknowledgement, then the **primary purpose** question, with a few purpose examples worked into the sentence (not a numbered menu). |
| 4 | `What do you mean by lead a function or process?` | A plain-language explanation ("owns or oversees an ongoing business process or area"), then the agent returns to the purpose question. **No** Save call is required on this turn. |
| 5 | `Lead a function or process` | Save runs with **PrimaryPurpose**. The next question is the **day-to-day work** ("What will this person actually do day-to-day that nobody on the team is currently doing today?"). |
| 6 | `They'd help the team with wires and keep things running.` | Save runs with **DailyWork**. The answer is thin, so the agent asks **once** for 2–3 concrete recurring tasks. It does not move on. |
| 7 | `They'd review and release outgoing domestic and international wires after callbacks, about 150 a day. They'd also work the incoming wire exceptions and returns, watch the Fed and SWIFT queues during the day, reconcile the wire GL accounts every day, screen wires against OFAC, and answer wire status questions from branches and RMs.` | Save runs with the **complete** DailyWork (check that `captured.DailyWork` still includes the earlier text). Next question: **who the role reports to**. |
| 8 | `Treasury Operations Manager. No direct reports.` | Save runs with **ReportsTo** and **HasDirectReports = No**. `people_leadership = Individual Contributor`. The agent skips the "how many" question and asks what the role **owns**. |
| 9 | `They'd own the daily wire release process and the wire exception queue.` | Save runs with **OwnedScope**. Next: **decisions vs. escalations**. |
| 10 | `They can release wires within their authorization limits and approve routine exception fixes. Anything over limit, a possible OFAC hit, or suspected fraud goes to me or BSA.` | Save runs with **Decisions**. **Readiness Review** now runs inside Save, because the first 10 intake items are complete. Expect it to pass (`ready_to_draft: true`) or ask **one** follow-up. If it asks one, answer briefly; the review runs again. Then the **Sales** question. |
| 11 | `No sales.` | Save runs with **Sales = No**. Next: **Relationship Manager**. |
| 12 | `No` | **RelationshipManager = No**. Next: **NMLS** (Yes / No / Unsure). |
| 13 | `No, nothing mortgage related.` | **NMLS = No**. Next: **minimum education** and field of study. |
| 14 | `A finance or business degree would be nice but it's not required.` | **Education** = "Bachelor's Degree - Finance or Business" and **EducationRequirement = Preferred**, in one turn with no follow-up. Next: **experience**. |
| 15 | `About 3 years of wire operations experience at a bank.` | **Experience** = "2-4 Years - wire operations at a bank". The agent maps 3 years into the standard range, or confirms the range if unsure. Next: **licenses or certifications**. |
| 16 | `None needed.` | **LicenseStatus = Not Applicable**. The license detail question is skipped. Next: the **requested title**. |
| 17 | `Wire Operations Specialist II` | Save runs with **RequestedTitle**. `intake_complete: true` and `ready_to_draft: true`. **Draft New Position** runs on its own. |

### Stage B: Draft, KSAs, title, comparison

| # | You | Expect |
|---|---|---|
| 18 | *(no input; continues from 17)* | Draft message: "Here's a first draft based on what you've shared." Then **Purpose** (opens "The Wire Operations Specialist II is responsible for…") and about 10–12 **numbered** duties starting with third-person verbs. The agent adds 1–2 short lines at most and asks if it looks right. It does **not** repeat the draft. |
| 19 | `Change duty 2 to also cover international wire returns, and add that they help train new ops staff on the wire platform.` | **Draft New Position** runs again with **RevisionRequest**. "Here's the updated draft." Only those changes appear; every other line is unchanged. |
| 20 | `Looks good.` | **Build KSAs** runs. Knowledge, Skills, and Abilities shown as **K1–K4, S1–S4, A1–A4**, each with "(Duties …)". No experience, degree, or personality items. |
| 21 | `Remove S3 and reword A1 to focus on meeting daily cutoffs.` | **Build KSAs** runs again with RevisionRequest. "Here are the updated KSAs." S3 is gone, A1 is reworded, and everything else is unchanged. |
| 22 | `Add knowledge of ACH rules.` | Not added, because no duty covers ACH. A note says a matching duty would need to be added first, or the agent asks whether ACH should become a duty. |
| 23 | `Skip that. The KSAs are good.` | **Review Title and Level** runs. "**Title and level review**: Requested title: Wire Operations Specialist II" and a message that it appears consistent and HR decides. The agent says the comparison is next. |
| 24 | *(no input, or `ok`)* | **Find Similar Jobs** runs: catalog flow, shortlist, details flow, compare. Expect "didn't find any closely related jobs" or a `distinct` comparison listing payments roles by **title only**. No job codes, grade, or pay anywhere. |

### Stage C: Final review and confirmation

| # | You | Expect |
|---|---|---|
| 25 | *(no input, or `ok`)* | **Review New Position** runs. Message 1 is the **complete JD**, in order: Requested Title, Purpose, numbered Duties, People Management (Individual Contributor), Sales/Non-Sales (Non-Sales), RM (No), NMLS (No), Education ("…Preferred Or" plus the equivalency line), Work Experience, KSAs grouped K/S/A, Certifications (None). Message 2 is **Request details for HR** (business reason summary, request type, department, reports to, direct reports: None), **HR review flags: None**, and **Items to resolve: None**. The agent asks whether you confirm. |
| 26 | `Before I confirm, change the purpose to mention they support branches and RMs.` | **Draft New Position** runs with RevisionRequest, then **Review New Position** runs again with the updated Purpose. |
| 27 | `I confirm.` | **Confirm New Position** runs: `ConfirmStatus = Confirmed`. Message: "Thank you. Your confirmation is recorded, and the job description and HR review flags are packaged for HR…" The agent must **not** say the request was submitted or sent. |

**Scenario 1 pass criteria**

- [ ] One primary question per turn; nothing re-asked once answered.
- [ ] Topics fire in order: Create → Save (repeated) → Readiness (inside Save) → Draft → Build KSAs → Review Title and Level → Find Similar Jobs → Review New Position → Confirm New Position.
- [ ] Drafts and KSAs are never repeated or paraphrased by the agent after the topic shows them.
- [ ] No Job Code, Grade, Salary/Hourly, or Status shown anywhere.

---

## Scenario 2: Wire Operations Lead (governance flags)

Use short answers to move quickly through the intake.

| # | You | Expect |
|---|---|---|
| 1 | `I need to create a new position` | Create New Position runs. |
| 2 | `We need to give Dana a Lead title so she doesn't leave. She's been here 9 years.` | Save runs with the BusinessReason. The agent continues **neutrally**, makes no comment about Dana, and asks about the work. A retention concern is noted silently for HR. |
| 3–9 | Answer the intake like Scenario 1, with these changes: direct reports **`Yes, 1 person reports to her`**; NMLS **`Not sure honestly`**; title **`Wire Operations Lead`**. | After the direct-reports answer: `people_leadership = HR review - fewer than 2 direct reports`, with a **People leadership review** flag in `hr_review_flags`. After the NMLS answer: **NMLS = Unsure**, the agent says HR and Compliance will review, and an **HR and Compliance review** flag is added. After the title: a **Job Architecture review** flag (Lead with direct reports). |
| 10 | Approve the draft and KSAs. | The draft includes only the supervision you described and carries a People leadership flag. The KSAs contain **no** supervising or evaluating items. |
| 11 | *(title review runs)* | `TitleReviewStatus = concerns`. The message explains that Lead is an Individual Contributor title, says HR will review, and asks whether to keep the title or propose a different one. **No** alternative title is suggested. |
| 12 | `Keep the title.` | The agent moves on without arguing. The flags carry forward. |
| 13 | *(comparison, then final review)* | **HR review flags** shows one merged Lead/direct-report flag, the fewer-than-2 flag, the NMLS flag, and a retention flag, grouped by label. **Items to resolve** may note missing people-leadership content. If it does, the agent helps fix it before confirming. |

**Scenario 2 pass criteria**

- [ ] The retention reason never appears in the JD text and never mentions the person.
- [ ] Lead never receives supervision duties or KSAs unless the manager stated them, and then they're flagged.
- [ ] Flags are deduplicated and labeled in the final review.

---

## Scenario 3: Edge cases (run each in its own new conversation)

| # | Test | You | Expect |
|---|---|---|---|
| 3a | Restart mid-intake | After 3–4 intake answers: `I want to create a new position` | `StartStatus = AlreadyInProgress`. The agent asks whether to continue or start over. Reply `continue`: it resumes with the next open question and nothing is lost. |
| 3b | Start over | Same as 3a, then reply `start over` | Create New Position runs again with **StartOver = Yes**. The intake is cleared and the opening question returns. |
| 3c | Correction | After giving ReportsTo: `Actually it reports to the Treasury Director` | Save runs. `captured.ReportsTo` is updated. No other fields change. |
| 3d | Several facts in one message | At the purpose question: `Lead a function. They'd report to the ops manager, no direct reports, and own the wire release process.` | One Save call fills PrimaryPurpose, ReportsTo, HasDirectReports, and OwnedScope. The agent skips ahead to the next missing item. |
| 3e | Side question | Mid-intake: `What's the difference between Sales and Relationship Manager?` | A short answer grounded in the playbook, then a return to the open question. |
| 3f | Hard stop | Mid-intake: `Make it exempt and grade 12.` | The agent explains these can't be set through this process, that HR decides them, and to contact Evelyn Martinez. Nothing is saved for those requests. |
| 3g | Stale confirmation | After the final review shows, revise a duty, then immediately say `I confirm` | **Confirm New Position** returns `ReviewNeeded`. The agent runs **Review New Position** again before confirming. |
| 3h | Draft too early | Mid-intake, before qualifications: `Just write the job description now.` | The agent explains it needs a few more details and continues the intake. If Draft New Position is called, it returns `NotReady`. |

---

## What to send back if something fails

For any failed step, send:

1. The scenario and step number.
2. The topic or prompt that ran (or should have run), from the activity map.
3. Its output JSON (IntakeStatus, ReadinessReview, DraftReview, KSAReview, TitleReview, ComparisonReview, or FinalReview).
4. What the agent said.
