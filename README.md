# Automate Email Bounce and Invalid Detection with Gmail and Google Sheets

This n8n workflow automates email bounce and invalid address detection using Gmail and Google Sheets. It helps maintain clean contact lists by automatically identifying undelivered emails and updating their status in a connected sheet.

---

## Features

- Automatically detects bounced and invalid emails from Gmail.  
- Extracts undelivered addresses from message content.  
- Matches emails with contact records in Google Sheets.  
- Updates contact status and timestamps automatically.  
- Optionally sends daily status summaries to Slack.  
- Requires no external paid tools or scripts.

---

![Bounced Email Example](./bounced%20back.JPG)

The image above illustrates an example of a bounced email notification captured by the workflow.

---

## Workflow Overview

1. **Trigger**  
   - Manual execution or daily schedule (7 PM optional).  

2. **Bounce Detection**  
   - Fetches Gmail messages from `mailer-daemon@googlemail.com`.  
   - Parses each bounce message to extract failed email addresses.  

3. **Contact Matching**  
   - Reads all contact records from a Google Sheet.  
   - Matches bounced addresses and updates their status as **Not Found** or **Not Sent**.  
   - Adds timestamps for each update.  

4. **Reporting (Optional)**  
   - Calculates invalid and inactive contact counts.  
   - Sends a formatted summary message to Slack.  

---

## Requirements

- n8n (self-hosted or cloud)  
- Gmail API credentials connected to n8n  
- Google Sheets API credentials connected to n8n  
- (Optional) Slack API credentials for reporting  

---

## Setup Instructions

1. Import the JSON workflow file into n8n.  
2. Connect Gmail, Google Sheets, and optional Slack credentials.  
3. Update Google Sheet document ID and sheet name in the nodes.  
4. Test by running manually, then enable the daily trigger if desired.  

---

## Example Sheet Format

| Name | Email | Status | Last Updated | Return Status Time |
|------|--------|---------|---------------|--------------------|
| John Doe | john@example.com | Not Sent | 2025-10-21T18:00:00Z | 2025-10-21 23:00:00 |

---

## Notes

- The workflow does not delete Gmail or Sheet data.  
- Ensure bounce emails are not filtered out in Gmail.  
- Default timezone is Asia/Karachi but can be changed in the code node.  

---

## License

### MIT License

Copyright (c) 2025 [Your Name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights 
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell 
copies of the Software, and to permit persons to whom the Software is 
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included 
in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS 
OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, 
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL 
THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER 
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, 
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN 
THE SOFTWARE.

