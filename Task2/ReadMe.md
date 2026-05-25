Task 2 – n8n API Integration Workflow

Workflow Name:
Task2_GitHub_Morning_Brief_Rajesh

Overview:
This workflow was created using n8n Cloud to automate a GitHub repository monitoring process. The workflow runs every hour and generates a simple “GitHub Morning Brief” using public GitHub APIs.

APIs Used:

1. GitHub Search Repositories API
2. GitHub Repository README API

Workflow Logic:

1. A Schedule Trigger starts the workflow every hour.
2. The first HTTP Request node fetches popular JavaScript repositories from GitHub.
3. A Code node filters and transforms the response, keeping only the top 5 repositories with useful fields such as repository name, stars, URL, and description.
4. A second HTTP Request node enriches the workflow by fetching README information for the selected repositories.
5. An IF node checks whether the repository has more than 1000 stars.
6. If the condition is true, a Gmail node sends a formatted digest email containing repository details.

Transformation Performed:
The Code node reshapes the GitHub API response and extracts only relevant information required for reporting.

Error Handling:
HTTP Request nodes were configured with “Continue On Fail” enabled so the workflow does not crash silently if an API request fails. This allows the workflow to continue execution and improves reliability.

Output:
The final output is delivered through Gmail as an automated repository summary email.
