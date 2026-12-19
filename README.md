# n8n Daily Leads Report

An n8n workflow that emails a clinic manager one short report every morning: how yesterday's leads did, who replied and needs a call today, and which Hot leads are still waiting.

The demo business is Bright Smile Dental, a dental clinic in Lagos. The leads live in a Google Sheet.

## The problem it solves

To see how leads are doing, a manager has to pull numbers from different places every morning, or doesn't check at all. Then replies go uncalled and Hot leads sit waiting. This workflow puts the numbers and the call list in one email, in the inbox the manager already reads.

## What it does

Every morning at 8:00 (Africa/Lagos) the manager gets one email with:

- New leads yesterday, split into Hot / Warm / Cold
- Follow-up emails sent yesterday
- Replies and unsubscribes yesterday
- Leads still in the follow-up sequence
- **Replied: call them today**: everyone whose status is `Replied`
- **Hot leads still waiting for a reply**: Hot leads whose status is still `New`
- A 2-3 sentence summary at the top, written by AI from those numbers only

## How it works

1. **Every day 8am** (Schedule Trigger). The workflow timezone is Africa/Lagos.
2. **Get leads** (Google Sheets, Get Row(s)). Reads every row of the `Leads` tab. No filters.
3. **Count the day** (Code, Run Once for All Items). Works out the report date (yesterday in Lagos time) and counts everything:
   - a row belongs to a day by converting its timestamp to Lagos time (UTC+1) before comparing dates, so a lead that arrives at 00:30 Lagos time counts on the new day, not the day before
   - new leads use `received_at`, follow-ups use `last_follow_up_at`, replies and unsubscribes use `replied_at` plus `status`
   - "still in the sequence" means Hot or Warm, status `New` (or empty), and fewer than 3 follow-ups sent
4. **Write summary** (Basic LLM Chain with an OpenAI Chat Model, `gpt-4o-mini`, temperature 0.2, plain text). Gets the counted numbers as JSON and writes a 2-3 sentence summary: what needs action today first, then the day in one sentence. The prompt tells it to use only the numbers and names it is given and never to invent, estimate or calculate new numbers.
5. **Build email** (Code). Builds the HTML email. The table and both lists come straight from `Count the day`; the AI text is only the paragraph at the top. If the AI returns nothing, the email still goes out with a fallback line.
6. **Send report** (Gmail). Sends the HTML email to the manager.

## Why every number is counted in code and the AI only writes the summary

A report is only useful if the numbers are right. Code counts the same way every time, so the numbers are exact and repeatable, and you can read the rules in one place.

AI is good with words and unreliable with arithmetic. So it never counts here. It only gets the finished numbers and turns them into a short summary a busy manager can read in a glance. Every number in the table comes from code, not from the AI.

## Google Sheet columns

The workflow reads a tab named `Leads` with these headers in row 1:

| Column | What it holds |
| --- | --- |
| `received_at` | when the lead came in (ISO date and time, e.g. `2026-12-20T09:15:00+01:00`) |
| `name` | full name |
| `first_name` | first name |
| `email` | email address |
| `phone` | phone |
| `service` | service they asked about |
| `budget` | budget range |
| `location` | area |
| `message` | their message |
| `score` | `Hot`, `Warm` or `Cold` |
| `reason` | why they got that score |
| `reply_opening` | first line of the reply they got |
| `status` | empty or `New`, `Replied`, `Unsubscribed`, `Sequence done`, `Closed` |
| `follow_ups_sent` | number of follow-up emails sent |
| `last_follow_up_at` | when the last follow-up was sent (ISO) |
| `replied_at` | when the lead replied or asked to stop (ISO) |

`replied_at` must be written at the same time as `status` becomes `Replied` or `Unsubscribed` (for example by the workflow that watches your inbox for replies). Without it, replies and unsubscribes are not counted for a day.

Keep the date columns as plain text in Google Sheets (Format > Number > Plain text) so they are read exactly as written.

## Setup

1. Create the sheet above (or add `replied_at` to your existing leads sheet).
2. In n8n, import `daily-leads-report.json` (Import from file, or paste the JSON onto an empty canvas).
3. Connect your credentials: Google Sheets OAuth2, Gmail OAuth2 and an OpenAI API key (or your n8n AI credit).
4. In **Get leads**, replace `PASTE_YOUR_SHEET_URL` with your sheet URL and select the `Leads` tab.
5. In **Send report**, replace `YOUR_GMAIL_ADDRESS` with the manager's address.
6. Set the workflow timezone (Workflow settings) to your own. If you are not in a UTC+1 timezone, also change `LAGOS_MS` in **Count the day**.
7. Test: add a `ReportTest` tab, paste `report-test-data.csv` into it, point **Get leads** at that tab and set `REPORT_DATE = '2026-12-20'` in **Count the day**. Run the workflow manually and compare the email with the expected numbers below.
8. Go live: set `REPORT_DATE = ''`, point **Get leads** back at `Leads`, and publish.

## Test results

### Test A: a day with known answers

`report-test-data.csv` holds 10 fictional leads. With `REPORT_DATE = '2026-12-20'`, the correct report is:

| Line | Expected | Result |
| --- | --- | --- |
| New leads | 5 | 5 |
| Hot / Warm / Cold | 2 / 2 / 1 | 2 / 2 / 1 |
| Follow-up emails sent | 2 | 2 |
| Replies | 2 | 2 |
| Unsubscribed | 1 | 1 |
| Leads still in the follow-up sequence | 4 | 4 |
| Replied: call them today | Ngozi Eze, Bola Ade | Ngozi Eze (Braces or aligners), Bola Ade (Dental implants) |
| Hot leads still waiting | Chidi Obi | Chidi Obi (Pain or emergency) |

Timezone edge cases:

- **Night Owl** arrived at `2026-12-19T23:30:00Z`, which is 00:30 on 20 Dec in Lagos. Counted on the 20th, as expected.
- **Late Lead** arrived at `2026-12-20T23:30:00Z`, which is 00:30 on 21 Dec in Lagos. Not counted on the 20th, as expected.

Every number matched. The AI summary was:

> Today, we need to follow up with Ngozi Eze and Bola Ade, as they replied and require a call, and we also have Chidi Obi, a hot lead waiting for attention. Yesterday, we generated 5 new leads, including 2 hot, 2 warm, and 1 cold, with 2 follow-ups sent and 1 unsubscribe.

Every number in the summary appears in the email.

### Test B: a quiet day

With `REPORT_DATE = '2026-12-25'` (no activity in the test data): 0 new leads, 0 / 0 / 0, 0 follow-ups, 0 replies, 0 unsubscribed. The lists still showed Ngozi Eze and Bola Ade to call and Chidi Obi waiting. The summary said there were no new leads, follow-ups or replies, and invented no activity. It mentioned Chidi Obi but not the two people to call; the email's call list still showed them.

## Known limits

- "Replied: call them today" lists every row whose status is `Replied`, whatever the date. Set the status to `Closed` once a lead has been called, so the list stays short.
- Lagos time is fixed at UTC+1 (Nigeria has no daylight saving). Other timezones need `LAGOS_MS` changed.
- A row with an empty `status` counts as `New`.

## Screenshots

The report email from Test A (fictional test leads):

![Report email, Test A](screenshots/2-report-email-test-a.png)

The workflow:

![Workflow canvas](screenshots/1-workflow-canvas.png)

The test data (all addresses are @example.com):

![ReportTest tab](screenshots/3-reporttest-tab.png)
