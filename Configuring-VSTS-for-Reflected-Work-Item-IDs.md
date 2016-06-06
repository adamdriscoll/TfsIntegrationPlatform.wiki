Reflected work item IDs allow for tracking from the target system back to the source system. The integration tools will fill the field in the target system with the source system's ID for the same work item. 

In order to add this new field you should create a new inherited process. 

First go to your team collection settings.

![](https://raw.githubusercontent.com/adamdriscoll/TfsIntegrationPlatform/master/docs/Settings.PNG)

Then click the dropdown for the process you want to inherit form.

![](https://raw.githubusercontent.com/adamdriscoll/TfsIntegrationPlatform/master/docs/createInheritedProcess.PNG)

To add a new field go to the Process tab, then click Work Item Types and select the fields tab for a work item type. You can then create a new field using the New Field button.

![](https://raw.githubusercontent.com/adamdriscoll/TfsIntegrationPlatform/master/docs/NewField.PNG)

For every work item type, add a new field and select the existing field you created in the previous step. 

![](https://raw.githubusercontent.com/adamdriscoll/TfsIntegrationPlatform/master/docs/UseExistingField.PNG)

After the integration tool runs, the field should be populated with the source system's WI ID. 

![](https://raw.githubusercontent.com/adamdriscoll/TfsIntegrationPlatform/master/docs/WIDetails.PNG)
