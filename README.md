# SimpleWorkflowAsCode-Python
This is example will create and register a workflow, create, register, and start a worker to poll Conductor, and run the workflow.

Before running, 

- make sure to supply an API key with the necessary permisions.
- install the necessary libraries

## Prerequisites

- Python **3.8**
- Access to an **Orkes Conductor** cluster
- An **Application Access Key** (Key ID + Secret)

---

## 1. Create and activate a virtual environment

### macOS / Linux
```bash
python3 -m venv venv
source venv/bin/activate
```

### Windows (PowerShell)
```bash
python -m venv venv
venv\Scripts\activate
```

## 2. Install Dependencies
```bash
pip install -r requirements.txt
```

## 3. Connect to Conductor
In the Conductor UI, create an application and provide it with the following:

Roles:
- Metadata Manager (allows the application to register the workflow and task defintions
- Unrestricted Worker (allows the application to execute the worker task)
- Workflow Manage (allows the application to execute the workflow)

Create an API key and save the Key, Secret, and URL

Add a .env file to the working directory and add API key credentials
```bash
SERVER_URL = 'url'
KEY = 'key'	
SECRET = 'secret'
```
