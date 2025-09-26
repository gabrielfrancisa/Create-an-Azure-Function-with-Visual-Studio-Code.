# Create-an-Azure-Function-with-Visual-Studio-Code.
This project, I learn how to create a C# function that responds to HTTP requests. After creating and testing the code locally in my Visual Studio Code, I then deploy and test the function in Azure.

Tasks performed in this exercise:
1. Create your local project
2. Run the function locally
3. Deploy and execute the function in Azure


>>> Create your local project

In this section, you use Visual Studio Code to create a local Azure Functions project in C#. Later in this exercise, you publish your function code to Azure.

1. In your Visual Studio Code, press (Ctrl + shift + P) to open the command palette and search for and run the command Azure Functions: Create New Project….
2. Select the directory location for your project workspace and choose Select. 
3. You should either create a new folder or choose an empty folder for the project workspace. Don't choose a project folder that is already part of a workspace.

>>> Provide the following information at the prompts:

1. Select the folder that will contain your function project	Select Browse… to select a folder for your app.
2. Select a language:	Select C#.
3. Select a .NET runtime	Select .NET 8.0 Isolated
4. Select a template for your project's first function	Select HTTP trigger.1
5. Provide a function name: HttpExample.
6. Provide a namespace: My.Function.
7. Authorization level:	Select Anonymous, which enables anyone to call your function endpoint.
8. Depending on your VS Code settings, you might need to use the Change template filter option to see the full list of templates.

Visual Studio Code uses the provided information and generates an Azure Functions project with an HTTP trigger. You can view the local project files in the Explorer.

Note: If VS Code displays a popup with the title Do you trust the authors of the files in this folder?, select the Yes, I trust the authors button.

1. Run the function locally
Visual Studio Code integrates with Azure Functions Core tools to let you run this project on your local development computer before you publish to Azure.

2. Make sure the terminal is open in Visual Studio Code. 
You can open the terminal by selecting Terminal and then New Terminal in the menu bar.

3. Press F5 to start the function app project in the debugger. Output from Core Tools is displayed in the Terminal panel. Your app starts in the Terminal panel. You can see the URL endpoint of your HTTP-triggered function running locally.



>>> With Core Tools running, open the Azure extension. 
>> In the Workspace section of the extension, expand Local Project > Functions. Right-click the HttpExample function and select Execute Function Now….


#STEP 2
1. In Enter request body type the request message body value of { "name": "Azure" }. Press Enter to send this request message to your function. When the function executes locally and returns a response, a notification is raised in Visual Studio Code.

2. select the notification bell icon to view the notification. Information about the function execution is shown in Terminal panel.

3. Press Shift + F5 to stop Core Tools and disconnect the debugger.

4. After verifying that the function runs correctly on your local computer, it's time to use Visual Studio Code to publish the project directly to Azure.


>>> Deploy and execute the function in Azure
In this section you create an Azure Function App resource and deploy the function to the resource.

1. Sign in to Azure
Before you can publish your app, you must sign in to Azure. If you already signed in, go to the next section.

2. If you aren't already signed in, choose the Azure icon in the Activity bar, then in the Azure: Resources area, choose Sign in to Azure….

3. When prompted in the browser, choose your Azure account and sign in using your Azure account credentials.

4. After successfully signing in, you can close the new browser window. The subscriptions that belong to your Azure account are displayed in the Side bar.


>>> Create resources in Azure
In this section, you create the Azure resources you need to deploy your local function app.

1. Choose the Azure icon in the Activity bar, then in the Resources area select the Create resource… button.

>>> Provide the following information at the prompts:

1. Select a resource to create	Select Create Function App in Azure…
2. Select subscription	Select the subscription to use. You won't see this if you only have one subscription.
3. Enter a globally unique name for the function app	Use name myfunctionapp55022062
4. Select a location for new resources	For better performance, select a region near you.
5. Select a runtime stack	Select .NET 8.0 Isolated.
6. Select resource authentication type	Select Secrets
The extension shows the status of individual resources as they're being created in the AZURE area of the terminal window.

When completed, the following Azure resources are created in your subscription, using names based on your function app name:
```
A resource group, which is a logical container for related resources.
A standard Azure Storage account, which maintains state and other information about your projects.
A Flex consumption plan, which defines the underlying host for your serverless function app.
A function app, which provides the environment for executing your function code. A function app lets you group functions as a logical unit for easier management, deployment, and sharing of resources within the same hosting plan.
An Application Insights instance connected to the function app, which tracks usage of your serverless function.
Deploy the project to Azure
! Important: Publishing to an existing function overwrites any previous deployments.
```
#STEP 3
In the command palette, search for and run the command Azure Functions: Deploy to Function App….

1. Select the subscription you used when creating the resources.

2. Select the function app you created. When prompted about overwriting previous deployments, select Deploy to deploy your function code to the new function app resource.

3. After deployment completes, select View Output to view the details of the deployment results. If you miss the notification, select the notification bell icon in the lower right corner to see it again.



>>> Run the function in Azure

1. Back in the Resources area in the side bar, expand your subscription, your new function app, and Functions. Right-click the HttpExample function and choose Execute Function Now….

2. In Enter request body you see the request message body value of { "name": "Azure" }. Press Enter to send this request message to your function.

3. When the function executes in Azure and returns a response, a notification is raised in Visual Studio Code. select the notification bell icon to view the notification.


Always Clean up resources
Now that you finished the project, you should delete the cloud resources you created to avoid unnecessary resource usage.

In your browser navigate to the Azure portal https://portal.azure.com, signing in with your Azure credentials if prompted.
Navigate to the resource group you created and view the contents of the resources used in this exercise.
On the toolbar, select Delete resource group.
Enter the resource group name and confirm that you want to delete it.

CAUTION: Deleting a resource group deletes all resources contained within it. If you chose an existing resource group for this exercise, any existing resources outside the scope of this exercise will also be deleted.

Congratulations
You have successfully completed this lab. Click End to mark the lab as Complete.
