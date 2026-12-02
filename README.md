# Jarvis Create (New Position) Workflow: Build Package

Everything built for the Create workflow in Job Description Jarvis (Copilot Studio, standard harness, generative orchestration, Claude Opus 4.8).

## 1_Topics: paste into each topic's code editor (… → Open code editor → Ctrl+A → paste → Save)

| # | File | Topic name | Placeholders to replace before pasting |
|---|---|---|---|
| 1 | Create_New_Position.yaml | Create New Position | none (**paste first**; it defines the globals) |
| 2 | Save_New_Position_Intake.yaml | Save New Position Intake | PASTE_READINESS_PROMPT_ID |
| 3 | Draft_New_Position.yaml | Draft New Position | PASTE_DRAFT_PROMPT_ID |
| 4 | Build_KSAs.yaml | Build KSAs | PASTE_KSA_PROMPT_ID |
| 5 | Review_Title_and_Level.yaml | Review Title and Level | PASTE_TITLE_PROMPT_ID |
| 6 | Find_Similar_Jobs.yaml | Find Similar Jobs | PASTE_CATALOG_FLOW_ID, PASTE_DETAILS_FLOW_ID, PASTE_SHORTLIST_PROMPT_ID, PASTE_COMPARE_PROMPT_ID (also confirm the flow binding names `catalog`, `text`, `jobs`) |
| 7 | Review_New_Position.yaml | Review New Position | PASTE_FINAL_CHECK_PROMPT_ID |
| 8 | Confirm_New_Position.yaml | Confirm New Position | none |

When re-pasting a topic that already exists, copy its current IDs from the code editor first.

## 2_Prompts: AI Builder prompts (Model: Claude Opus 4.8 · Output: JSON · Temperature: 0)

Replace each `{InputName}` placeholder with a Text input of the same name.

| File | Prompt name | Used in topic | Inputs |
|---|---|---|---|
| Readiness_Review_prompt.txt | Readiness Review | Save New Position Intake | IntakeJSON |
| Draft_New_Position_prompt.txt | Draft New Position JD | Draft New Position | IntakeJSON, CurrentDraft, RevisionRequest |
| Build_KSAs_prompt.txt | Build New Position KSAs | Build KSAs | IntakeJSON, DraftJSON, CurrentKSAs, RevisionRequest |
| Title_Level_Review_prompt.txt | Title and Level Review | Review Title and Level | IntakeJSON, DraftJSON, KSAsJSON |
| Shortlist_Similar_Jobs_prompt.txt | Shortlist Similar Jobs | Find Similar Jobs | NewPositionJSON, Catalog |
| Compare_With_Existing_Jobs_prompt.txt | Compare With Existing Jobs | Find Similar Jobs | NewPositionJSON, ExistingJobsJSON, MatchesJSON |
| Final_Check_prompt.txt | New Position Final Check | Review New Position | IntakeJSON, DraftJSON, KSAsJSON, ReviewsJSON |

## 3_Flows

Part7A_Flow_Build_Guide.md is the click-by-click build guide for:
- **JD Agent - Get Job Title Catalog**: no input → `Catalog` (text: `Job Code | Title | People Management`, one line per job)
- **JD Agent - Get JD Details for Codes**: `JobCodes` (comma-separated) → `Jobs` (JSON text; no Job Code, Grade, Salary/Hourly, or Status)

Remember: use `concat(...)` expressions in Select (not mixed text and dynamic content), and keep Select out of any For each.

## 4_Instructions_and_Knowledge

- jarvis_instructions.txt: the full agent instructions (Update + Create), about 7,821 of 8,000 characters. Paste into Overview → Instructions.
- JD_Agent_Playbook.md: knowledge file (name: JD Agent Playbook). [Practice] items await HR confirmation.

## 5_Tests

- Create_Workflow_Test_Script.md: end-to-end conversation tests (happy path, governance flags, edge cases).
- *_test_inputs.txt: sample inputs and expected results for each prompt.

## 6_Handoff

- Jarvis_Update_Workflow_Review_Spec.md: spec for the next chat (Update workflow review plus Create/Update switching).

## Manual steps not captured in files

- **Conversation Start** topic: add quick replies `Create a new position` and `Update an existing job description`.
- The Save New Position Intake file **already includes** the request-type note that offers to switch to Update (Replacement/Expanded/Restructured/Reduced). If you made that edit by hand, re-pasting this file keeps it.

## Not built yet

- **Submit to HR** for new positions (send `Global.NewPositionPackage` through the HR review email chain).
