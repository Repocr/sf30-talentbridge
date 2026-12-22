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
- **Screenshots:** `day01-company-info.png`, `day01-accounts-created.png.png`, `day01-storage-usage.png.png`

## Day 2 — Job Openings (Custom Object & Lookup)
- **What I built:**
  - Created custom object **Job Opening** (`Job_Opening__c`) with a custom tab and fields: `Client__c` (Lookup to Account), `Status__c` (Picklist: `Open`, `On Hold`, `Closed`, default `Open`), and `Min_Experience__c` (Number 2, 1).
  - Added three Job Openings: **Salesforce Developer** (Nimbus Software, Open, 2 yrs), **QA Engineer** (Orbit Fintech, Open, 1 yr), and **Java Lead** (Nimbus Software, Closed, 6 yrs).
  - Configured the **Open Jobs** list view (`Status equals Open`) and verified the **Job Openings** related list on **Nimbus Software**.
- **Problem & fix:** Initially placed client names in `Job Title` and hit `__c` / API name suffixes on custom object and field creation; corrected the record titles, lookups, and API names.
- **Biggest learning:** Reusing standard objects like `Account` for clients and linking custom objects via Lookups keeps data relational and avoids spreadsheets.
- **Bonus (Label vs. API Name):** Field Label is the human-readable name shown in the UI, while API Name is the internal identifier (suffixed with `__c` for custom fields/objects) used by formulas, flows, and code.
- **Screenshots:** `day_02_job_opening.png`

## Next
- Day 3: Candidates and Applications.
