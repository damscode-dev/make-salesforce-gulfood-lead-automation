# Automated Lead Capture & CRM Routing (Make.com)

An automated workflow built in Make that ingests webhook payloads, processes data via external HTTP APIs, and routes structured leads into Salesforce.

## Workflow Architecture
1. **Webhook Trigger:** Receives incoming JSON payloads.
2. **HTTP Request:** Enriches/parses payload data (replace `YOUR_API_KEY_HERE` with your own key).
3. **Salesforce CRM:** Creates or updates lead records with mapped fields.

## How to Use
1. Download `blueprint.json` from this repository.
2. In Make.com, create a new scenario, click **More (`...`) > Import Blueprint**, and upload the file.
3. Reconnect your Webhook, HTTP API credentials, and Salesforce account.