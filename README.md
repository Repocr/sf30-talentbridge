# sf30-talentbridge — Learning Log

Learning log for the **PermiesIntelli Salesforce 30-Day Challenge** (`#PermiesIntelliSF30`), building the **TalentBridge** recruitment app on a Salesforce Developer Edition org.

## Day 1 — Meet Your Client: TalentBridge (Developer Edition Org Setup)
- **What I built:**
  - Provisioned and verified a Salesforce Developer Edition org (**Setup → Company Information**) and explored **App Launcher → Sales** and **Object Manager → Account**.
  - Updated user **Language & Time Zone** to English and `(GMT+05:30) India Standard Time (Asia/Kolkata)`.
  - Created initial client Accounts: **Nimbus Software** and **Orbit Fintech** (with phone and website).
  - Checked Data & File Storage usage in **Setup → Quick Find → Storage Usage**.
- **Problem & fix:** The org initialized in Spanish, so "Sales" did not appear under that name in the App Launcher; switching the user language to English aligned all menus and objects with the guide.
- **Biggest learning:** Standardizing workspace language and checking storage limits early prevents rework before building custom objects.
- **Bonus (Storage):** Recruitment agencies accumulate CVs, attachments, and interview histories quickly, so archiving and duplicate controls matter.
- **Screenshots:** `day01-company-info.png`, `day01-accounts-created.png`, `day01-storage-usage.png`

## Day 2 — Job Openings (Custom Object & Lookup)
- **What I built:**
  - Created custom object **Job Opening** (`Job_Opening__c`) with a custom tab and fields: `Client__c` (Lookup to Account), `Status__c` (Picklist: `Open`, `On Hold`, `Closed`, default `Open`), and `Min_Experience__c` (Number 2, 1).
  - Added three Job Openings: **Salesforce Developer** (Nimbus Software, Open, 2 yrs), **QA Engineer** (Orbit Fintech, Open, 1 yr), and **Java Lead** (Nimbus Software, Closed, 6 yrs).
  - Configured the **Open Jobs** list view (`Status equals Open`) and verified the **Job Openings** related list on **Nimbus Software**.
- **Problem & fix:** Initially placed client names in `Job Title` and hit `__c` / API name suffixes on custom object and field creation; corrected the record titles, lookups, and API names.
- **Biggest learning:** Reusing standard objects like `Account` for clients and linking custom objects via Lookups keeps data relational and avoids spreadsheets.
- **Bonus (Label vs. API Name):** Field Label is the human-readable name shown in the UI, while API Name is the internal identifier (suffixed with `__c` for custom fields/objects) used by formulas, flows, and code.
- **Screenshots:** `day_02_job_opening.png`

## Day 3 — Candidates and Applications (Junction Object & Roll-Up Summary)
- **What I built:**
  - Created custom object **Candidate** (`Candidate__c`) with **Candidate Name** (Text), Reports/Search enabled, custom tab, and fields: `Email__c` (Email), `Phone__c` (Phone), and `Total_Experience__c` (Number 2, 1).
  - Created junction object **Application** (`Application__c`) with Auto Number `APP-{0000}` (starting at `1`), Reports/Activities enabled, custom tab added to **Sales**, two Master-Detail relationships (`Job_Opening__c` and `Candidate__c`), and `Stage__c` (Picklist: `Applied`, `Screening`, `Interview`, `Offered`, `Hired`, `Rejected`; default `Applied`).
  - Added Roll-Up Summary field `Applicant_Count__c` (**Applicant Count**, `COUNT` of **Applications**) on **Job Opening**.
  - Created candidates **Priya Sharma** (3 yrs), **Arjun Reddy** (1.5 yrs), and **Sneha Rao** (0 yrs) plus three Applications (Priya → **Salesforce Developer**; Arjun → **QA Engineer**; Sneha → **QA Engineer**), verifying **QA Engineer** shows `Applicant Count = 2`.
- **Problem & fix:** The **Applications** tab was not visible in **Sales** after creation, and the **Related List Label** initially defaulted to `Candidate`; fixed the label to `Applications` and added the tab via **App Manager → Navigation Items**.
- **Biggest learning:** Master-Detail relationships enable native Roll-Up Summary fields and junction objects model many-to-many hiring workflows cleanly.
- **Bonus (Account vs. Job Opening):** A Roll-Up Summary field cannot be created on Account for Job Openings because `Client__c` is a Lookup relationship, not a Master-Detail relationship.
- **Screenshots:** `day03-qa-engineer-rollup.png`


- Day 4: Rules That Protect the Data.


## Day 4 — Rules That Protect the Data (Validation Rules & Cross-Object Formula)
- **What I built:**
  - Created Validation Rule `Experience_Not_Negative` on **Candidate** (`Total_Experience__c < 0`) with error message `"Experience cannot be negative."` on the **Total Experience** field.
  - Created Validation Rule `Job_Must_Be_Open` on **Application** using `AND( ISNEW(), ISPICKVAL(Job_Opening_c__r.Status__c, "Closed") )` with error message `"This job is closed and cannot take new applications."`.
  - Added cross-object Formula (Checkbox) field **Meets Experience** (`Meets_Experience__c`) on **Application**: `Candidate__r.Total_Experience__c >= Job_Opening_c__r.Min_Experience__c`.
  - Verified all three Applications in the **All** list view: **Arjun Reddy** (`true`), **Priya Sharma** (`true`), and **Sneha Rao** (`false`).
- **Problem & fix:** The formula editor rejected `Job_Opening__r` with a field-not-found error; checking **Fields & Relationships** on `Application` revealed the Master-Detail field API name was `Job_Opening_c__c`, so the correct relationship prefix is `Job_Opening_c__r`.
- **Biggest learning:** Validation rules and cross-object formulas turn vague client complaints ("our data is messy") into automatic guardrails at the database level.
- **Bonus (`ISNEW()`):** `ISNEW()` ensures the rule only blocks *new* applications on `Closed` job openings. Without it, closing a job that already has `Application` records would block future updates to those existing records (such as updating `Stage`).
- **Screenshots:** `day04-meets-experience.png`


- Day 5.
- ## Day 5 — Recruiters and Hiring Managers (Field-Level Security & Permission Sets)
- **What I built:**
  - Created a **Hiring Manager** user (`License: Salesforce`, `Profile: Standard User`).
  - Configured Field-Level Security on `Application.Stage__c`: set **Visible** and **Read-Only** for **Standard User**.
  - Created Permission Set **TB Hiring Manager** (`Read` on `Job Opening`, `Candidate`, and `Application`) and assigned it to **Hiring Manager**.
  - Created Permission Set **TB Recruiter** (`License: --None--`; `Read`, `Create`, `Edit` on all three objects + **Edit Access** on `Application.Stage__c`), temporarily assigned it to **Hiring Manager** to verify `Stage` became editable, and removed it afterward so the user returned to read-only access.
- **Problem & fix:** The `Login` link did not appear on the **Hiring Manager** user page, and `Salesforce` was not available as a standalone license when creating `TB Recruiter`; enabled **"Administrators Can Log in as Any User"** under **Setup → Login Access Policies** and selected `--None--` as the Permission Set license so it applies cleanly across matching user licenses.
- **Biggest learning:** Layering permissions with Permission Sets lets admins grant targeted access to one user without modifying everyone's baseline Profile.
- **Bonus (`Login Access Policies` & Permission Sets vs. Profiles):** Administrators enable impersonation in **Setup → Login Access Policies** (*Administrators Can Log in as Any User*). Companies prefer Permission Sets over creating many Profiles because Profiles establish a single baseline per role, while Permission Sets let you flexibly add specific privileges without cloning and maintaining dozens of redundant Profiles.
- **Screenshots:** `day05-stage-readonly.png`, `day05-stage-editable.png`


- Day 6: Interview Reminders with Flow.
- ## Day 6 — Record-Triggered Flow (`Interview Reminder`)

**Objective:** Automate follow-up tasks whenever an `Application` moves to the **Interview** stage.

### Flow Configuration
- **Flow Label:** `Interview Reminder`
- **Type:** Record-Triggered Flow (After-Save)
- **Object:** `Application__c`
- **Trigger:** A record is created or updated
- **Entry Condition:** `Stage__c` Equals `Interview`
- **When to Run:** Only when a record is updated to meet the condition requirements (prevents duplicate tasks on subsequent saves)

### Formula Resource
- **API Name:** `Due_In_Two_Days`
- **Data Type:** Date
- **Formula:** `TODAY() + 2`

### Action — Create Records (`Task`)
| Field | Value |
| :--- | :--- |
| `Subject` | `Schedule interview` |
| `WhatId` (Related To ID) | `{!$Record.Id}` |
| `Priority` | `High` |
| `OwnerId` (Assigned To ID) | `{!$Record.Job_Opening_c__r.OwnerId}` |
| `ActivityDate` (Due Date Only) | `{!Due_In_Two_Days}` |

### Verification & Testing
- Updated **APP-0003** (**Priya Sharma** — *Salesforce Developer*) to `Stage = Interview`.
- Confirmed that the **Schedule interview** Task was created in **Activity → Upcoming & Overdue** with **High** priority and due date **Dec 25** (`TODAY() + 2`).
- Re-saved the record without changes to verify **no duplicate task** was generated.
- **Bonus / Debug:** Verified that records not meeting the entry condition (e.g., **Arjun Reddy** with `Stage = Applied`) do not trigger `Create Records`.

### Screenshots
![Day 6 Interview Reminder Task](screenshots/day06-interview-reminder-task.png)
![Day 6 Flow Create Records](screenshots/day06-flow-create-records.png)
![Day 6 Flow Debug Applied](screenshots/day06-flow-debug-applied.png)


## Next
Day 7: Import Day: Your First Apex

## Day 7 — First Apex DML, Partial Save & Incident Handling

**Objective:** Import candidates via Apex Execute Anonymous, observe validation-rule rollback behavior, switch to partial saves, and reconcile bad data.

### What Was Done
- **Developer Console & Atomic DML:** Enabled **Web Console / Developer Console** and ran `insert people;` on 3 `Candidate__c` records (`Rahul Verma`, `Anita Das`, and `Kiran Kumar` with `Total_Experience__c = -1`). The batch failed with `FIELD_CUSTOM_VALIDATION_EXCEPTION: Experience cannot be negative.` (`Experience_Not_Negative`), rolling back all records.
- **Partial Save & Related Records:** Replaced atomic `insert` with `Database.insert(people, false)` to log failed rows while saving valid candidates. Queried `Job_Opening_c__c` (`Salesforce Developer`) and created `Application__c` records for valid candidates (`2 applications created` in Debug Only log).
- **Manual Remediation:** Added **Kiran Kumar** manually with `Total_Experience__c = 1` (`Stage = Applied`) and linked the application to **Salesforce Developer**, updating **Applicant Count** to **4** (including the pre-existing application).

### Screenshots
![Day 7 Apex Insert Error](screenshots/day07-apex-insert-error.png)
![Day 7 Apex Debug Partial](screenshots/day07-apex-debug-partial.png)
![Day 7 Job Opening Count](screenshots/day07-job-opening-count-3.png)

## Next

Day 8: Duplicate Candidates


