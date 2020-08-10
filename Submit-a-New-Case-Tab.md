# User Guide
This tab allows you to create a new case and asks you to fill out specific fields. After creating this case, you will receive an email with the Case ID letting you know your case has been submitted.

# Developers Guide
This tab is a Visual Force page that utilizes the Web-to-Case feature of Service Cloud. The Visual Force page is a HTML format page and contains CSS for styling on the page. [SubmitNewCase](https://github.com/EX-Salesforce-Training/project-1-team-bulls/blob/master/CommunityProject/force-app/main/default/pages/WebToCaseImplementation.page)

* Assignment rules - the case will be assigned to a queue (Web-to-Case Queue) which has the System Admin as the user.
* Auto Response Rule - when a customer submits the case, they receive an automated email that lets them know the ticket has been create and gives them the Case ID also.
* Escalation Rule - after 30 minutes, cases with priority of _High_ will be escalated. After 2 hours, cases with priority of _Medium_ will be escalated. After 3 hours, cases with priority of _Low_ will be escalated.