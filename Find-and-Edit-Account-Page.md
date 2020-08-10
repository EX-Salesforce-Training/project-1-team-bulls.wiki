# User Guide
This tab will allow you to search your account by the name. You will see several items that can be edited/changed if you wish to update them by changing the information and clicking the update button at the top or bottom of the page. You will only be able to see your account and will not be able to see or edit another users account.


# Developers Guide
This is a visual force page that takes advantage of a custom controller. There are several input field which contain information about the user account when the user clicks the search button.

The account object is used for retrieving the account information. This information is retrieved through a SOQL query which enforces the `WITH SECURITY_ENFORCED` that searches by a name which the user defines. [AccountClass](https://github.com/EX-Salesforce-Training/project-1-team-bulls/blob/master/CommunityProject/force-app/main/default/classes/AccountInformationController.cls)