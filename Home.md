## Architecture

The application follows this general workflow:

1. **GitHub event detection:** When a configured event occurs in the GitHub repository, GitHub sends an HTTP webhook request to the application. Depending on the webhook configuration, monitored events may include pushes, pull request activity, issues, or other repository events. The exact list of subscribed events is defined in the GitHub webhook settings.
2. **Webhook reception:** An Azure Function running PowerShell receives and processes the HTTP request.
3. **Event logging:** The relevant event information is stored in Azure Blob Storage for later inspection.

```text
GitHub Repository
        |
        | Configured webhook events
        | (e.g. push, pull request, issues)
        v
Azure Functions
   (PowerShell)
        |
        | Event logging
        v
Azure Blob Storage
```
