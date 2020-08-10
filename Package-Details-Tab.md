# User Guide
The user is immediately presented with two lists. The first list is named "List of Packages in Shipping" and displays all packages that are currently in shipping whether they are en route or missing. The second list is named "List of Delivered Packages" and displays all packages that have been delivered.


# Developer Guide
This tabs is a Visual Force page that utilizes a custom controller on the custom Mail Object. The Visual Force page is made-up of two tables that each make call outs to the custom controller. 

In the controller, there are two SOQL queries. The first query pulls Mail information based off of a Mail's delivery status being "En Route" or "Missing". The second query pulls Mail delivery status information based off the Mail being delivered.