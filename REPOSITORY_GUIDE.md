<div align="center">

# A guide to my Power Platform work

**Mounika Pullagora** · [GitHub profile](https://github.com/pullagoramouika) · [Professional experience](./README.md#professional-experience)

</div>

This repository holds my [profile README](./README.md). The example below shows how I’d design a training approval process. You can follow it in your browser without installing anything.

## Build a training request system from scratch

Explore four courses with 48 lessons, interview practice and four assessed projects. Start with the SharePoint workflow or go directly to Dataverse to build a relational version in a separate practice environment.

1. **[SharePoint Online](https://github.com/pullagoramouika/sharepoint-online-for-beginners)** — Build a training portal with indexed views, version history and restricted reviewer access.
2. **[Power Apps](https://github.com/pullagoramouika/power-apps-for-beginners)** — Build a responsive canvas app, test delegation and handle failed saves.
3. **[Power Automate](https://github.com/pullagoramouika/power-automate-for-beginners)** — Automate approvals, prevent duplicate processing and recover stalled requests.
4. **[Microsoft Dataverse](https://github.com/pullagoramouika/dataverse-for-beginners)** — Build a model-driven training app with related tables, role-based access and private reviewer decisions.

## How the tools work together

An employee wants to attend a two-day course. Their manager needs the dates and cost to decide. The employee needs to know whether they can book a place.

![Power Apps collects the request, Power Automate routes it for approval, and SharePoint Online records the decision.](assets/profile-banner.svg)

1. **Submit the request.** The employee enters the course name, date and cost in a Power Apps form. The app saves the request in a SharePoint list with the status **Pending**.
2. **Ask for a decision.** A Power Automate flow starts when the list item is created. It sends the details to the manager for approval.
3. **Record the outcome.** When the manager responds, the flow updates the same SharePoint item to **Approved** or **Rejected**, saves any comments and notifies the employee.
4. **Check progress.** The employee can reopen the app to see the latest status without searching through email.

## Inside the SharePoint list

Here’s how one example request changes after approval.

| Field | At submission | After review |
| --- | --- | --- |
| Request ID | 1042 | 1042 |
| Course | Power Apps fundamentals | Power Apps fundamentals |
| Dates | 10–11 March | 10–11 March |
| Cost | ₹8,000 | ₹8,000 |
| Status | 🟡 Pending | 🟢 Approved |
| Manager’s comments | — | Please share the course notes with the team. |

**Why keep the same ID?** The flow uses the original item ID to update the request. If it created a second item instead, the employee could see both a pending request and an approved copy.

**What if the manager declines?** The flow records **Rejected** and the manager’s comments on item 1042. The employee sees the reason when they reopen the request.

This is a design example. The repository contains the walkthrough and profile materials only.

[Back to my profile README](./README.md) · [Browse my repositories](https://github.com/pullagoramouika?tab=repositories)
