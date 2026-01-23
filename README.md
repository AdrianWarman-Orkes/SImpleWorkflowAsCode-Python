# SimpleWorkflowAsCode-Python
This is example will create and register a workflow, create, register, and start a worker to poll Conductor, and run the workflow.

Before running, make sure to supply an API key with the necessary permisions.

# Connect to Conductor
In the Conductor UI, create an application and provide it with the following:

Roles:
- Metadata Manager (allows the application to register the workflow and task defintions
- Unrestricted Worker (allows the application to execute the worker task)
- Workflow Manage (allows the application to execute the workflow)

Create an API key and save the Key, Secret, and URL

Add a .env file to the working directory and add API key credentials

SERVER_URL = 'url'

KEY = 'key'	

SECRET = 'secret' 
