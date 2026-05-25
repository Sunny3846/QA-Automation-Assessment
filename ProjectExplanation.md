Task 1 – Web App QA & Debug Report

Project used:
React RealWorld frontend + Node.js/Express backend.

What I was trying to do:
Test a partially working web app and find real-world issues that would actually matter in production.

What I tested:

    User signup

    User login

    Browsing GlobalFeed

Problems I found:

    The frontend would crash completely if an API request failed – not just show an error, but actually break.

    Signup validation messages were wrong when the browser auto-filled details.

    Backend wouldn’t start because DATABASE_URL was missing – no clear error at launch.

    Internal backend error details were leaking in the browser console (not great for security).

    Saw some warnings about deprecated React lifecycle methods and dependencies.

Root cause analysis example:
The backend issue was simple: Prisma needed DATABASE_URL, but the app didn’t check for it properly at startup. So instead of telling you what was wrong, it just failed in a confusing way.
Task 2 – n8n API Integration Workflow

Workflow name:
Task2_GitHub_Morning_Brief_Rajesh

What I wanted to do:
Build an automated workflow using n8n that pulls from GitHub APIs, processes the data, and sends a summary email – without manual intervention.

APIs used:

    GitHub Search Repositories

    GitHub README API

How it works (step by step):

    A schedule trigger kicks it off every hour.

    First HTTP call grabs popular JavaScript repos from GitHub.

    A Code node filters that list down to the top 5 repos.

    Second HTTP call pulls the README for each of those repos.

    An IF node checks if a repo has more than 1000 stars.

    Gmail sends a nicely formatted digest email.

Data transformation:
The Code node cleans up the GitHub response – I kept only the useful stuff: repo name, star count, URL, and description.

Error handling:
I used "Continue On Fail" on the HTTP nodes. That way, if GitHub has a hiccup, the whole workflow doesn't just die silently.

Final output:
An automated email with a morning summary of popular GitHub repos – ready to read right from Gmail.
Final note

This assessment let me show a mix of debugging, QA thinking, API integration, conditional logic, and automation – using tools you'd actually see in a real dev or automation role.
