# Intent: the Accountable MVP

## Problem

A small business keeps track of its customers and sales in spreadsheets, inboxes and people's heads. Nobody can see at a glance which companies we deal with, who our contacts are, what's in the sales pipeline, what happened last with a customer or what needs doing next.

## Proposed outcome

Accountable is a business management system: a sales CRM that will grow into a full Business OS, including ERP. This first version, the MVP, is a complete sales CRM for one person, running on their own computer. Think of it as a private Salesforce that does the everyday CRM essentials really well. It should feel sharp, modern and professional, and be a pleasure to use.

### Five sections

These five sections cover the day-to-day sales workflows identified for the first release.

- **Dashboard**, the landing page: the first thing the salesperson sees is the current open pipeline, with the deal count and total dollar value at each open stage. The dashboard also shows deals won and revenue won month by month, the open pipeline and its expected revenue (each deal's value times its probability of close), a sales funnel showing how much value reaches each stage, recent activity, and the follow-ups that are coming up or overdue. The funnel counts a deal once in each open stage up to the furthest open stage it has reached, including any stages it skipped. Marking a deal Won or Lost adds its value to that outcome and preserves its credit through the furthest open stage it reached. It should be visually stunning, with at least a line chart, a bar chart and a visual of the pipeline. Which figures each one shows, and how, is the designer's call.
- **Organizations**: the companies we do business with. Open one to see its contacts and deals.
- **Contacts**: the people we deal with, including leads and customers, with a filter by status. Open one to see their organization and a timeline of everything that has happened with them.
- **Deals**: the potential sales, with each one's stage, value and close date. Open one to see its details and its timeline. A deal still open after its expected close date stands out, in the table and on its pipeline card.
- **Pipeline**: the deals as cards on a board, one column per stage. Drag a card to another column to change the deal's stage, or within a column to change its place; a card can be dropped anywhere in a column, and it stays where it was dropped. A new deal can be added straight into a column, at that stage. The board shows the total value and expected revenue of the deals still open, each column shows its own, and the figures change as soon as a card moves.

Every table has a search box, columns you can sort by clicking their headings, a way to add a new record, and edit and delete on each row. That's how we add a new deal, a new lead or a new customer. Deleting asks first, and says what will happen to the records linked to the one being deleted. If an organization still has contacts or deals, Accountable keeps the organization and shows which contacts and deals must be moved or removed before it can be deleted. For a contact or deal, the confirmation shows which of its activities and follow-ups will be deleted with it. When deleting a contact, it also identifies the deals that will have their main-contact link cleared. Those deals and their own activities are kept.

From any contact or deal you can log an activity (a note, call or email) and give it a follow-up date. An activity logged on a deal appears only on that deal's record timeline. The dashboard groups unfinished follow-ups by due date. Past dates appear under Overdue, today's date under Due today, and tomorrow through seven calendar days from today under Upcoming. Later tasks appear when they enter that window. Marking a follow-up done removes it from the dashboard. Activities can be edited and deleted too. When a deal moves to another stage, including Won or Lost, an entry such as "Moved from Proposal to Negotiation" appears in its timeline and in the dashboard's recent activity by itself.

### Four kinds of record

- **Organization**: a company we do business with. Name, website, industry and notes. An organization has many contacts and many deals.
- **Contact**: a person we deal with. Name, email, phone, job title, the organization they belong to, and a status (lead, qualified or customer). A lead is a contact with the lead status, so there's no separate list of leads. Saving a lead requires only the person's name and organization.
- **Deal**: a potential sale. Name, the organization it is with and, if known, its main contact, its stage (New, Qualified, Proposal, Negotiation, Won or Lost), its value in US dollars, its probability of close, and its expected or actual close date. Saving a deal requires its name, organization, stage and value. The main contact and expected close date are optional. The default probabilities of close are 5% for New, 15% for Qualified, 35% for Proposal, 60% for Negotiation, 100% for Won and 0% for Lost. A deal takes its new stage's default when it moves. The salesperson can override the probability on an open deal until its stage changes. Won is fixed at 100% and Lost at 0%. Marking a deal Won automatically sets its actual close date to today's date on the salesperson's computer. Reopening a Won deal removes its win and revenue from the original close month. Winning it again counts it once in the new close month.
- **Activity**: something that happened, or needs to happen, with a contact or deal. Type (note, call or email), the contact or deal it relates to, a description and when it happened, and optionally a follow-up date and whether it's done.

### Sample data

Accountable comes with realistic sample data, so every screen looks alive the first time it starts: organizations across several industries, contacts at every status, deals at every stage (including deals won and lost over the past months, deals expected to close in the months ahead and a few running late), and activities with some follow-ups due soon and some overdue.

### Look and feel

The look follows Accountable's brand guidelines, which take priority over any general design guidance. The MVP is light mode, designed for a laptop or desktop screen.

## Affected users and systems

- One dedicated salesperson, using Accountable on their own computer every day. The rest of the sales team joins later.
- No other systems are involved yet.

## Constraints

- The technology in `docs/TECH_STACK.md`.
- One-time setup may use the internet to install prerequisites and dependencies. After setup, one documented command starts Accountable locally on Mac, Linux and Windows. Startup and daily use work offline.
- Every change is kept: it's still there after a browser refresh, and every time the app starts it shows every change made before.
- One documented command resets the data to the sample data, to start again from scratch.
- Not in the MVP: sign-in, user accounts or several users; a dark mode or a layout for phones; AI features; email, calendar or phone integrations; currencies other than US dollars; reports beyond the dashboard; tags or custom fields; changing the pipeline stages; importing or exporting data.

## Success criteria

1. Someone non-technical can start Accountable with the one documented command, open it in a browser and land on the dashboard, with sample data on every screen.
2. Organizations, contacts (leads, qualified contacts and customers) and deals can each be added, found by searching, sorted, edited and deleted from their tables, and every change is still there after a refresh and after a restart. A lead can be saved with just a name and organization. A deal can be saved with just its name, organization, stage and value. Omitting any required field prevents saving. Canceling deletion keeps the record and its links. Confirming deletion of a contact or deal removes its activities and clears its follow-ups from the dashboard. After deleting a main contact, the linked deal still opens with its own history and an empty main-contact field. The reset command brings back the sample data.
3. Contacts can be filtered by status, and each record's page shows the records it's linked to.
4. Dragging a deal to another column on the pipeline changes its stage and its probability of close, and the deals list shows both. Closing a deal with a manual probability sets it to 100% for Won or 0% for Lost. That value is read-only while the deal is closed. A card dropped anywhere in a column, including higher or lower in its own column, stays there after a refresh. The board's and the columns' totals and expected revenue change as soon as the card moves. A deal added in a column starts at that stage, and late deals stand out.
5. An activity or follow-up logged on a contact or deal appears in its timeline, newest first, and so does an entry for each change of stage. A call logged on a deal with a main contact appears on the deal timeline and is absent from the contact timeline. With today set to June 10, unfinished follow-ups due June 9, June 10 and June 17 appear under Overdue, Due today and Upcoming respectively. A June 18 follow-up enters Upcoming on June 11. Marking it done removes it from the dashboard.
6. On opening the dashboard, the salesperson can see how many deals are in each open stage (New, Qualified, Proposal and Negotiation) and their total US dollar value at each stage. These totals use the full deal values. The dashboard also shows the probability-weighted forecast. Its figures match the data and reflect a deal marked won or a new follow-up. Moving a USD 10,000 deal directly from New to Proposal counts USD 10,000 in each of New, Qualified and Proposal in the funnel. In the current open pipeline, that deal contributes USD 10,000 only to Proposal. At Proposal’s default of 35%, it contributes USD 3,500 to the open forecast. A deal that moves from New to Qualified and then to Lost counts only in New, Qualified and Lost in the funnel. A deal that goes from New to Qualified to Won counts only in New, Qualified and Won. Marking a USD 10,000 deal Won on March 31 with an expected close date of April 1 adds one win and USD 10,000 to March. Reopen that deal and both amounts come out of March. Win it again in April and it contributes one win and USD 10,000 to April.
7. Every screen is sharp, modern and professional, and follows the brand. The dashboard is visually stunning, with a line chart, a bar chart and a visual of the pipeline.
8. Before it's called done, someone has used it end to end in a real browser, the way a salesperson would: every section and every action above, each screen checked by eye, with no errors in the browser's console. Passing tests is necessary, but it isn't enough.

## Open questions

- Sign-in, several people sharing the same data, and a record of who did what are for a later intent.
- Making Accountable available to people beyond the computer it runs on is for later too.
