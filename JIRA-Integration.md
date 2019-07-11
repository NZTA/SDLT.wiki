# Summary
The SDLT integrates with JIRA to manage security controls. Specifically the SDLT
* Creates tickets in JIRA with controls for different technological components (e.g. Relational Database, Containers)
* Reads the ticket contents to see what the implementation status of each ticket is

# JIRA On-Prem vs Cloud
The SDLT has been designed to integrate with JIRA Cloud using the Version 3 API and Atlassian Document Format (ADF). The Version 3 API and ADF were required mid-2019 for the SDLT when Atlassian pushed an "issue view change" that broken the version 2 API issue creation and editing. NZTA was advised by Atlassian to migrate to Version 3 to resolve this.

# The Atlassian Document Format (ADF)
Link to ADF Reference material: [Atlassian Document Format](https://developer.atlassian.com/cloud/jira/platform/apis/document/structure/)

The ADF unfortunately is an XML-like, verbose JSON format that builds the content of a ticket from a tree like structure of specifications. The SDLT uses headings, panels, paragraphs, text and emojis to create/read issues. It's important to read the ADF documentation to understand the "top-level-blocks" and "inline" group nodes as the ADF document has specific locations in the hierarchy that each node type can exist.

# API Calls from SDLT to JIRA
## Creating a Ticket
The SDLT calls /rest/api/3/issue with a POST to create the issue. The SDLT is using an Atlassian API Token on a dedicated JIRA user account to create/read issues. The login credentials of the API account will be denoted as <userid> and <apitoken> in the wiki.

To test the API calls you can use curl with the command:

`curl -D- -u <userid>:<apitoken> -X POST --data @issue.json -H "Content-Type: application/json" https://mysite.atlassian.net/rest/api/3/issue/`

This will load details from a file issue.json. An example issue.json is:

`
{
  "fields": {
    "project": {
      "key": "<JIRA_PROJECT_KEY>"
    },
    "summary": "Test SDLT Ticket",
    "description": {
      "type": "doc",
      "version": 1,
      "content": [
        {
          "type": "paragraph",
          "content": [
            {
              "type": "text",
              "text": "some random text"
            }
          ]
        }
      ]
    },
    "issuetype": {
      "name": "Task"
    }
  }
}
`

A success message will return you the URL of your new ticket. `{"id":"21971","key":"MYPROJECT-10","self":"https://mysite.atlassian.net/rest/api/3/issue/21971"}`

## Reading a Ticket
The SDLT calls /rest/api/3/issue/<issue_id/key> with a GET to create the issue. The SDLT is using an Atlassian API Token on a dedicated JIRA user account to create/read issues. 

To test the API calls you can use curl with the command:

`curl -D- -u <userid>:<apitoken> -X GET -H "Content-Type: application/json" https://mysite.atlassian.net/rest/api/3/issue/MYPROJECT-10`

This will return a complete JSON block containing all information in the ticket. The field we're interested in is the 'description' field. The contents of this field will be formatted the same as the creation.

# Building the JSON To Create a Ticket
