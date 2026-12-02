# Spec: Build the "Submit New Position" Topic (Job Description Jarvis)

**For:** the agent that provisions and reviews Jarvis's topics
**Owner:** Eric Diaz, HRConnect, City National Bank
**Goal:** Submit a confirmed new position to the HRBP the manager picks. Save the request, generate the job description document, send the HRBP review email (template attached: `New_Position_HR_Review_Email.html`), and start the approval chain. Mirror how the Update workflow's **Submit JD Update** and **Save JD Update Request** work today.

---

## 1. Context you need

### 1.1 Where this topic sits in the Create workflow

| # | Topic | Leaves behind |
|---|---|---|
| 1 | Create New Position | Resets every `Global.NewPosition*` variable |
| 2 | Save New Position Intake (+ Readiness Review prompt) | `Global.NewPosition`, `Global.NewPositionReview`, `Global.NewPositionReady`, `Global.NewPositionReviewRuns` |
| 3 | Draft New Position | `Global.NewPositionDraft` |
| 4 | Build KSAs | `Global.NewPositionKSAs` |
| 5 | Review Title and Level | `Global.NewPositionTitleReview` |
| 6 | Find Similar Jobs | `Global.NewPositionComparison` |
| 7 | Review New Position (+ Final Check prompt) | `Global.NewPositionFinal`, `Global.NewPositionFinalSnapshot` |
| 8 | Confirm New Position | `Global.NewPositionConfirmed = true`, `Global.NewPositionPackage` |
| **9** | **Submit New Position (this spec)** | `Global.NewPositionSubmitted`, `Global.NewPositionRequestID` (new) |

"Submitted" means exactly what it means in Update: the flow saved the request and sent it to the HRBP, which starts the HRBP → HR Ops chain. Approved requests later go through a Power Automate routing flow, then a Python/API script enters the job into **JDXpert**.

### 1.2 Data available (all globals are text unless noted)

| Global | Content |
|---|---|
| `Global.NewPosition` (record) | Active, BusinessReason, RequestType, Department, PrimaryPurpose, DailyWork, ReportsTo, HasDirectReports ("Yes"/"No"), DirectReportCount (digits), OwnedScope, Decisions, Sales ("Yes"/"No"), RelationshipManager ("Yes"/"No"), NMLS ("Yes"/"No"/"Unsure"), Education ("<level> - <field>"), EducationRequirement ("Required"/"Preferred"), Experience ("<range> - <type>"), LicenseStatus, LicenseDetails, RequestedTitle, ClassificationNotes |
| `Global.NewPositionDraft` | JSON: `purpose`, `principal_duties[{text}]`, `education` (may contain `\n`), `work_experience[{text}]`, `certifications`, `change_summary`, `notes_for_manager[{text}]`, `questions_for_manager[{text}]`, `hr_flags[{text}]` |
| `Global.NewPositionKSAs` | JSON: `knowledge[{text,supports}]`, `skills[{text,supports}]`, `abilities[{text,supports}]`, plus notes, questions, flags |
| `Global.NewPositionTitleReview` | JSON: `result` (consistent / concerns / no_title), `title_parts{family,level,tier}`, `findings[{text,rule}]`, `manager_message`, `questions_for_manager[{text}]`, `hr_flags[{text}]` |
| `Global.NewPositionComparison` | JSON: `result` (distinct / overlaps / no_matches), `comparisons[{title,similarity,overlap,difference}]`, `manager_message`, `questions_for_manager[{text}]`, `hr_flags[{text}]`. May be `""` if never run; the no-match path stores `{"result":"no_matches","comparisons":[],"hr_flags":[]}` |
| `Global.NewPositionFinal` | JSON: `business_reason_summary`, `items_to_resolve[{section,text}]`, `hr_flags[{text}]` (**the deduplicated, labeled flag list to use**), `ready_to_submit` (boolean) |
| `Global.NewPositionFinalSnapshot` | `Draft & "\|" & KSAs & "\|" & JSON(Global.NewPosition)` at review time |
| `Global.NewPositionConfirmed` (boolean) | True after Confirm New Position |
| `Global.NewPositionPackage` | JSON: `confirmed_on`, `captured`, `draft`, `ksas`, `final_check`, `title_review`, `comparison`. Nested values are **JSON strings**, so they need a second parse. |

**HR flag format:** every flag starts with one of four labels followed by a colon: `Job Architecture review:`, `People leadership review:`, `HR and Compliance review:`, `Sales/RM review:`.

**`people_leadership` values** (computed the same way in every Create topic):

| HasDirectReports / DirectReportCount | people_leadership |
|---|---|
| No | "Individual Contributor" |
| Yes, count ≥ 2 | "This Position Manages People" |
| Yes, count < 2 | "HR review - fewer than 2 direct reports" |
| Yes, count blank | "Pending - number of direct reports not captured" |
| otherwise | "Not yet captured" |

### 1.3 Rules from Eric (must follow)

1. **Don't rename existing variables. Don't change the inputs of any existing flow.** If the Update flows' inputs don't fit a new position, build **new** flows (Section 5) instead of modifying them.
2. **Design for M365 Copilot first**; Teams also hosts the agent.
3. Restricted fields (Job Code, Grade, Salary/Hourly, Status) are **never shown to the manager**. The HR email may show the classification block, which the template already handles.
4. The agent never says "submitted" unless this topic's flow call confirms success.
5. Agent instructions are capped at 8,000 characters (currently about 7,820). Put behavior in topic descriptions and outputs, not in the instructions.
6. Tenant lessons:
   - Paste a topic that **initializes** a global before topics that read it, or you'll get type errors.
   - Topic outputs make the orchestrator reply; end with **End all topics** when the topic must have the last word.
   - Power Fx records containing `": "` need YAML block scalars.
   - Copy flow and prompt IDs from the code editor into the `PASTE_…` placeholders.

---

## 2. Topic: Submit New Position

### 2.1 Trigger and description

- Name: **Submit New Position**
- `modelDescription`: "Submits the confirmed new position to the HRBP the manager chooses: saves the request, creates the job description document, and emails the HRBP to start HR review. Call it right after Confirm New Position records the manager's confirmation, or when the manager asks to submit a confirmed new position."
- **Inputs** (orchestrator-filled; `shouldPromptUser: false`):
  - `ManagerNotes` (String, optional): "Any comments the manager explicitly asked to pass along to HR, in their words. Leave empty if none."

### 2.2 Steps

1. **Guard: not confirmed or stale.** If `Global.NewPositionConfirmed <> true`, or `Global.NewPositionFinalSnapshot <> Global.NewPositionDraft & "|" & Global.NewPositionKSAs & "|" & JSON(Global.NewPosition)`: set output `SubmitStatus = "ReviewNeeded"` and end. Same check as Confirm New Position.
2. **Guard: already submitted.** If `Global.NewPositionSubmitted = true`: send "This position was already submitted (Request #{Global.NewPositionRequestID}).", set `SubmitStatus = "AlreadySubmitted"`, and end.
3. **HRBP picker.** Reuse **the same adaptive card and HRBP source that Submit JD Update uses.** Copy its card JSON and output variables. Don't build a different list. Store the selection in `Topic.HRBPName` and `Topic.HRBPEmail`. If the manager cancels, set `SubmitStatus = "Cancelled"` and end.
4. **Build payloads with Power Fx** (Section 3 and Section 4): `Topic.DocModel` (JSON text) and `Topic.EmailModel` (JSON text). Parse globals with `ParseJSON`. Read untyped arrays with `Table(x)` and `Text(ThisRecord.Value.text)`.
5. **Call the save flow** (Section 5). Pass the requester from `System.User.DisplayName` and `System.User.Email`. The flow looks up title and department.
6. **On success** (`SubmitStatus` returned as "Submitted"):
   - set `Global.NewPositionSubmitted = true` and `Global.NewPositionRequestID`
   - send: "Your new position request for **{RequestedTitle}** was submitted to **{HRBPName}** for review (Request #{RequestID}). HR will review the job description, title, level, and classifications and will follow up with you."
   - then **End all topics**.
7. **On failure:** send "I couldn't submit the request just now. Nothing was sent to HR. You can try again, or contact HRConnect if it keeps happening.", set `SubmitStatus = "Failed"`, and **keep all globals** so the manager can retry.
8. **Output:** `SubmitStatus` (Submitted / ReviewNeeded / AlreadySubmitted / Cancelled / Failed). Description: "Submitted: the confirmation was shown; add nothing. ReviewNeeded: run Review New Position, then confirm again. AlreadySubmitted or Cancelled: nothing more to do unless the manager asks. Failed: offer to try again; never say it was submitted."

### 2.3 Related changes

- **Create New Position:** add resets `Global.NewPositionSubmitted = false` and `Global.NewPositionRequestID = ""`. Paste this topic **before** Submit New Position.
- **Confirm New Position:**
  - change its message to "Thanks, your confirmation is recorded."
  - add a redirect to **Submit New Position** at the end, so the HRBP picker appears right away
  - change its output description so the orchestrator doesn't claim submission
- **Instructions:** in `CREATING A NEW POSITION`, replace "Never say a new position was submitted." with "Submission happens in ▶TOPIC[Submit New Position]; say submitted only if it returns Submitted." Report the character count.

---

## 3. Document payload: DocModel (for the JD document flow)

The email's document block is labeled **START HERE**, and the email body no longer contains the JD text, so **the document must hold the complete proposed JD.** It's a clean document: no redline, everything is proposed content. Reuse the Update workflow's JD Word template and fill it with plain text, or make a sibling template. Mark it "NEW POSITION, PROPOSED" in the header or title area.

`Topic.DocModel` = `JSON({...}, JSONFormat.FlattenValueTables)` with:

| Key | Source | Format |
|---|---|---|
| request_type_label | constant | "New Position (Proposed)" |
| requested_title | `Global.NewPosition.RequestedTitle` | text |
| department, reports_to | captured | text |
| purpose | draft.purpose | text |
| principal_duties | draft.principal_duties[].text | array of objects `{text}` in order (the flow numbers or bullets them) |
| people_management | people_leadership mapped to the JD list values: "This Position Manages People" / "Individual Contributor"; HR review and pending values → "This Position Manages People (pending HR review)" or "Not captured" | text |
| sales_nonsales | Sales "Yes" → "Sales", "No" → "Non-Sales" | text |
| relationship_manager | captured.RelationshipManager | "Yes" / "No" |
| nmls_required | captured.NMLS | "Yes" / "No" / "Unsure" |
| education | draft.education | text, may contain a line break |
| work_experience | draft.work_experience[].text | array `{text}` |
| knowledge, skills, abilities | ksas.*[].text | three arrays `{text}` (drop `supports`) |
| certifications | draft.certifications, or "" | text |
| requester_name, requester_email | System.User | text |
| file_name | `"New_Position_" & Substitute(RequestedTitle," ","_") & ".docx"`, stripped of characters invalid in SharePoint file names (`\ / : * ? " < > \|`) | text |

**Document flow returns:** `DocOk` (Yes/No), `DocName`, `DocViewUrl` (opens in Word Online), `DocDownloadUrl`, and the file id if used for the attachment. If generation fails, the email uses the `DocMissing` block and the request still goes out.

---

## 4. Email payload: EmailModel (for the Send Email flow)

The template uses `{{Placeholder}}` values, `<!--BLOCK:X-->` optional sections (keep or remove), and `<!--REPEAT:X-->` repeated items. To keep the flow simple, the topic sends **one JSON** that already says which blocks to keep and what each repeat contains.

```json
{
  "values": { "PlaceholderName": "value", ... },
  "keep_blocks": ["Flags", "DocOk", "Comparison", "ComparisonOverlap", "TitleReview", "TitleConcerns", "TitleFamily", "TitleLevel", "TitleFindings", "Indicated", "RequestTypeStandard", "..."],
  "repeats": {
    "FlagChip":     [{"FlagChip": "Job Architecture review (2)"}],
    "ComparedJob":  [{"ComparedTitle": "", "ComparedSimilarity": "", "ComparedSimilarityBg": "", "ComparedSimilarityColor": "", "ComparedShared": "", "ComparedDifferent": ""}],
    "TitleFinding": [{"TitleFindingRule": "", "TitleFindingText": ""}],
    "Indicated":    [{"IndicatedField": "", "IndicatedValue": "", "IndicatedStatus": "", "IndicatedChipBg": "", "IndicatedNotes": "", "HasNotes": true}]
  }
}
```

The flow removes every BLOCK not in `keep_blocks`. `RequesterTitle` and `RequesterDept` are kept only if the flow's profile lookup returns values. `IndicatedNotes` is an **item-level** block inside the `Indicated` repeat: remove it from an item when `HasNotes` is false.

**HTML safety:** escape `&`, `<`, `>` in every free-text value the topic inserts: `Substitute(Substitute(Substitute(x,"&","&amp;"),"<","&lt;"),">","&gt;")`. `FlagListHtml` and `HRSummary` are HTML the topic builds from escaped text.

### 4.1 Placeholder values

| Placeholder | Set by | Rule |
|---|---|---|
| AgentName | topic | "Job Description Expert" (match the Update email) |
| Preheader | topic | "New position request: {RequestedTitle} from {RequesterName}" |
| RequestID, SubmittedDate, RequestItemUrl | **flow** | From the SharePoint request item it creates. RequestItemUrl is used only in DocMissing. |
| RequesterName, RequesterEmail | topic | System.User.DisplayName, System.User.Email |
| RequesterTitle, RequesterDept | **flow** | Office 365 Users → Get user profile (V2) by email (jobTitle, department) |
| RequestedTitle | topic | captured.RequestedTitle |
| BusinessReasonCategory | topic | If captured.BusinessReason starts with one of: Team growth, New function, Increased workload, Regulatory requirement, New product or service, Organizational restructure, Risk or compliance need, use that category; otherwise "Other" |
| RequestType | topic | captured.RequestType, default "New". Keep block **RequestTypeStandard** if "New", otherwise **RequestTypeReview**. |
| Department, ReportsTo | topic | captured (or "Not captured") |
| DirectReports | topic | "None" if HasDirectReports = "No"; otherwise DirectReportCount (or "Yes, number not captured") |
| PeopleLeadership | topic | people_leadership display: "Individual Contributor", "Manages People", "Manages People (fewer than 2 reports)", or "Pending" |
| FlagCount | topic | CountRows(final.hr_flags). Keep **Flags** if > 0, otherwise **NoFlags**. |
| FlagChip (repeat) | topic | One chip per **distinct label** present, with its count, e.g. "Job Architecture review (2)" |
| FlagListHtml | topic | Grouped by label in the order Job Architecture, People leadership, HR and Compliance, Sales/RM: `<p><b>Label</b></p><ul><li>reason after the colon</li>…</ul>` |
| DocName, DocViewUrl, DocDownloadUrl | **flow** | From the document step. Keep **DocOk** on success, otherwise **DocMissing**. |
| HRSummary | topic | `<p>` + escaped final.business_reason_summary + `</p>` |
| ManagerDailyWork, ManagerOwnedScope, ManagerDecisions | topic | captured.DailyWork, OwnedScope, Decisions (escaped) |
| ComparisonStatusLabel | topic | comparison.result "overlaps" → "POSSIBLE OVERLAP" (keep **Comparison** + **ComparisonOverlap**); "distinct" → "DISTINCT" (keep **Comparison** + **ComparisonDistinct**); "no_matches" or empty → keep **NoComparison** |
| ComparedJob (repeat) | topic | From comparison.comparisons. Similarity HIGH → Bg `#FDE8E4`, Color `#A12A12`; MEDIUM → `#FFF1CC` / `#7A5200`; LOW → `#E6E6E6` / `#3D3D3D`. ComparedSimilarity in caps. |
| ComparisonAssessment | topic | comparison.manager_message |
| ComparisonManagerResponse | — | Not captured. Omit **ComparisonResponse**. |
| TitleResultLabel | topic | title_review.result "consistent" → "CONSISTENT" (keep **TitleConsistent**), "concerns" → "CONCERNS" (keep **TitleConcerns**). If no title review exists, remove **TitleReview**. |
| TitleFamily, TitleLevel, TitleTier | topic | title_parts; keep each chip's block only if non-empty |
| TitleFinding (repeat) | topic | findings[] (rule, text). Keep **TitleFindings** only if any exist. |
| TitleAssessment | topic | title_review.manager_message |
| TitleManagerResponse | — | Not captured. Omit **TitleResponse**. |
| Indicated (repeat, always 4 items, keep **Indicated**) | topic | See Section 4.2 |
| HardStops | topic | See Section 6. Keep **HardStops** only if non-empty. |
| ManagerNotes | topic | Input ManagerNotes (escaped). Keep **ManagerNotes** only if non-empty. |
| Status | topic | "New position (pending HR)" |
| PeopleMgmt, SalesType, RelationshipMgr, NMLS | topic | Same values as DocModel's people_management, sales_nonsales, relationship_manager, nmls_required |
| ActionUrl_Approve, ActionUrl_Decline, ActionHelpText | **flow** | **Generate exactly as the Update email flow does** (reply-by-email mechanism). This template has no Request Changes button. |

### 4.2 The `Indicated` items (always these 4, in this order)

| IndicatedField | IndicatedValue | IndicatedStatus / IndicatedChipBg |
|---|---|---|
| People Management | people_leadership display | "NEEDS REVIEW" / `#7A5200` if it starts with "HR review" or "Pending"; otherwise "AS INDICATED" / `#6B6B6B` |
| Sales/Non-Sales | Sales / Non-Sales | "AS INDICATED" / `#6B6B6B` |
| Relationship Manager | Yes / No | "AS INDICATED" / `#6B6B6B` |
| NMLS | Yes / No / Unsure | "NEEDS REVIEW" / `#7A5200` if Unsure; otherwise "AS INDICATED" / `#6B6B6B` |

`IndicatedNotes`: the intake stores a single combined `ClassificationNotes` field. Attach it (escaped) to every item whose status is NEEDS REVIEW, with `HasNotes = true`. If no item needs review, attach it to People Management. If it's empty, `HasNotes = false` everywhere. Chip text is white, so backgrounds must stay dark.

---

## 5. Flows

**First, inspect the Update side:** **Submit JD Update** → **Save JD Update Request** and its child flows (SharePoint request item, redline document, HRBP email, approval chain). Mirror that structure. Because existing flow inputs can't change, create new flows wherever the inputs differ:

| Flow (suggested name) | Trigger inputs | Does | Returns |
|---|---|---|---|
| **Save New Position Request** (called by the topic) | `HRBPName`, `HRBPEmail`, `RequesterName`, `RequesterEmail`, `RequestedTitle`, `DocModel` (text), `EmailModel` (text), `Package` (text = Global.NewPositionPackage) | 1. Look up the requester's title and department. 2. Create the SharePoint request item (5.1). 3. Call the document flow. 4. Fill the email (EmailModel plus flow-set values), attach the document, and call the send email flow. 5. Start the same approval chain the Update requests use. | `SubmitStatus` ("Submitted"/"Failed"), `RequestID`, `RequestItemUrl`, `ErrorMessage` |
| **Generate New Position JD Document** (child) | `DocModel` (text), `RequestID` | Fills the JD template (clean, no redline) and saves it to the request library | `DocOk`, `DocName`, `DocViewUrl`, `DocDownloadUrl`, file id |
| **Send New Position HRBP Email** (child, or reuse the Update send-email child if its inputs fit **without changes**) | Filled HTML, recipient, subject, attachment | Sends from the same mailbox as the Update emails | success flag |

**Subject line:** "New Position Request #{RequestID}: {RequestedTitle}". Keep any request-ID token format the Update chain relies on for reply parsing.

### 5.1 SharePoint request item

Use the same request list as Update if it can hold both types, with **RequestType = "New Position"**. Otherwise create a sibling list. Store:

- **Request metadata:** RequestID, requester, HRBP, submitted date, status ("Submitted to HRBP"), RequestedTitle, Department, ReportsTo, and the business reason summary.
- **JD fields in the same formats as the JD list columns**, so the downstream JDXpert script can reuse its mapping:
  - **Principal Duties** as `• text` lines separated by `<br>`
  - KSAs as lines in Knowledge → Skills → Abilities order
  - **Education, Work Experience, Certifications** as plain text
  - **People Management, Sales/Non-Sales, Relationship Manager, NMLS Required** as manager-indicated values
- **Job Code, Grade, Salary/Hourly:** leave blank for HR Ops.
- **Flags:** the final flag list as text.
- **The full `Package` JSON** in a multiline column, for audit and reprocessing.

---

## 6. Hard stops in the Create workflow (current state and recommended change)

**Today, Create captures no hard stops.**

- The agent instructions' HARD STOPS block applies to every workflow: the agent refuses to set salary type, grade/pay, classification, employment status, or weakened compliance duties, and points the manager to Evelyn Martinez.
- But it says to call **Log Hard Stop** only "during an update".
- None of the Create topics store anything about the attempt. The Final Check prompt only flags restricted terms if they appear in the drafted content.

So a manager's attempt is refused but never reaches HR, and the template's **HardStops** block would always be empty.

**Recommended (needs Eric's approval):**

1. Inspect **Log Hard Stop**. If it only appends to `Global.HardStopLog` and doesn't depend on Update-only variables, reuse it for Create.
2. In the instructions, change "During an update call ▶TOPIC[Log Hard Stop]." to "Call ▶TOPIC[Log Hard Stop]." This also saves characters.
3. Add `Global.HardStopLog = ""` to **Create New Position**'s resets. Check that the Update start topic also resets it, so logs don't leak between workflows.
4. In Submit New Position, map `Global.HardStopLog` to `HardStops` as `<ul><li>…</li></ul>` (escaped), and keep the **HardStops** block when it's non-empty.

If Log Hard Stop depends on Update variables, create **Log New Position Hard Stop** (input `Request`, the manager's words) that appends to `Global.HardStopLog` in the same format.

---

## 7. Tests (provide conversation steps and expected flow runs)

1. **Clean submit:** Wire Operations Specialist II, no flags. HRBP picker → one flow run → **NoFlags**, **DocOk**, **NoComparison**, **TitleConsistent**, four Indicated items all AS INDICATED. The manager sees "submitted to {HRBP} (Request #…)".
2. **Flagged submit:** Loan Documentation Specialist III with RequestType "Expanded", comparison overlaps, title concerns, NMLS Unsure plus notes. Expect **RequestTypeReview**, flags with chips grouped by label, **ComparisonOverlap** with three compared jobs and correct chip colors, **TitleConcerns** with findings, NMLS NEEDS REVIEW with notes.
3. **Stale:** edit a duty after confirming, then submit → ReviewNeeded, and no flow runs.
4. **Double submit:** submit again → AlreadySubmitted, and no second email.
5. **Document failure:** force a document error → the email still sends with **DocMissing**, and status is Submitted.
6. **Flow failure:** the manager sees the failure message, the globals are intact, and a retry works.
7. **HTML safety:** a duty or the manager's words containing `<`, `&`, or quotes render correctly in Outlook desktop and on mobile.
8. **Hard stop (if section 6 is approved):** "make it exempt" mid-intake → refused and logged; the HardStops block shows it.
9. **Restricted data:** nothing shown to the manager in M365 Copilot includes a job code, grade, or salary type.

---

## 8. Deliverables

1. Paste-ready YAML for **Submit New Position**, plus updated **Create New Position** and **Confirm New Position** (with `PASTE_…` placeholders).
2. Build guides for the new flows, or a list of reused Update flows confirmed to need **no input changes**.
3. The exact Power Fx for DocModel and EmailModel, with a sample of each built from the two test cases.
4. The instruction text change, with the new character count.
5. Test results for Section 7, stating what was run and what was only desk-checked.
6. Open questions: request list choice, the HRBP source, the subject token format, and the attachment mechanism.
