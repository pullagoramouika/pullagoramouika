# A visitor’s guide to my GitHub profile

I’m Mounika Pullagora. This repository holds the [README](./README.md) you see on [my GitHub profile](https://github.com/pullagoramouika). It introduces my work with Microsoft Power Platform and SharePoint Online. You can read everything here in your browser without installing anything.

## Where to start

| If you want to… | Start here |
| --- | --- |
| Review my background | [Professional experience](./README.md#professional-experience) breaks down my 9.5 years across Power Platform and SharePoint Online. |
| Understand how I design an approval process | [How I approach business workflows](./README.md#how-i-approach-business-workflows) explains the questions I ask before choosing tools. |
| Browse my other public work | [Repositories](https://github.com/pullagoramouika?tab=repositories) lists the repositories available on my account. |

## How the tools work together

Imagine an employee needs approval to attend a training course. The employee wants to know whether the request was approved, and the manager needs the course details and cost to make a decision.

1. **Submit the request.** The employee enters the course name, date and cost in a Power Apps form. The app saves the request in a SharePoint list with the status **Pending**.
2. **Ask for a decision.** A Power Automate flow starts when the list item is created. It sends the details to the manager for approval.
3. **Record the outcome.** When the manager responds, the flow updates the same SharePoint item to **Approved** or **Rejected**, saves any comments and notifies the employee.
4. **Check progress.** The employee can reopen the app to see the latest status without searching through email.

The key design choice is to keep one SharePoint item per request. The app reads the same record that the flow updates, so the employee and manager can refer to the same decision.

This example illustrates my approach. It doesn’t include a downloadable app or flow.

[Back to my profile README](./README.md)
