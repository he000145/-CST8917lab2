# Lab 2: Smart Image Analyzer with Durable Functions

## Course

CST8917 - Serverless Applications  

## Requirements

Before running the project locally, install:

- Python 3.11 or Python 3.12
- Azure Functions Core Tools
- Visual Studio Code
- Azure Functions extension for VS Code
- Azurite extension for VS Code
- REST Client extension for VS Code
- Git

## Local Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd CST8917LAB2
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

The main dependencies are:

```text
azure-functions
azure-functions-durable
azure-data-tables
Pillow
```

### 4. Create local settings

Create a `local.settings.json` file in the project root.

Example:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "python",
    "ImageStorageConnection": "UseDevelopmentStorage=true"
  },
  "Host": {
    "CORS": "*"
  }
}
```

`local.settings.json` should not be committed to GitHub because it can contain real connection strings.

A safe template is included in:

```text
local.settings.example.json
```

## Running the Project Locally

### 1. Start Azurite

In VS Code:

```text
Ctrl + Shift + P
→ Azurite: Start
```

Azurite should start Blob, Queue, and Table services.

### 2. Start the Function App

Run:

```bash
func start
```

The terminal should show all functions, including:

```text
blob_trigger
image_analyzer_orchestrator
analyze_colors
analyze_objects
analyze_text
analyze_metadata
generate_report
store_results
get_results
```

### 3. Create the Blob container

In VS Code Azure panel or Azure Storage Explorer, create a local Blob container named:

```text
images
```

The name must be exactly `images` because the Blob Trigger uses:

```python
path="images/{name}"
```

### 4. Upload a test image locally

Upload a `.png` or `.jpg` image into the local `images` container.

After upload, the terminal should show orchestration logs. The four activity functions should run close to the same time:

```text
Analyzing colors...
Analyzing objects...
Analyzing text...
Analyzing metadata...
```

This shows the Fan-Out/Fan-In pattern.

### 5. Retrieve local results

Open the following URL in a browser:

```text
http://localhost:7071/api/results
```

To get a specific result, use:

```text
http://localhost:7071/api/results/<result-id>
```

You can also use `test-function.http` with the REST Client extension.
