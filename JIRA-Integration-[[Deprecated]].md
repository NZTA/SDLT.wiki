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

```curl -D- -u <userid>:<apitoken> -X POST --data @issue.json -H "Content-Type: application/json" https://mysite.atlassian.net/rest/api/3/issue/```

This will load details from a file issue.json. An example issue.json is:

```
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
```

A success message will return you the URL of your new ticket. ```{"id":"21971","key":"MYPROJECT-10","self":"https://mysite.atlassian.net/rest/api/3/issue/21971"}```

## Reading a Ticket
The SDLT calls /rest/api/3/issue/<issue_id/key> with a GET to create the issue. The SDLT is using an Atlassian API Token on a dedicated JIRA user account to create/read issues. 

To test the API calls you can use curl with the command:

```curl -D- -u <userid>:<apitoken> -X GET -H "Content-Type: application/json" https://mysite.atlassian.net/rest/api/3/issue/MYPROJECT-10```

This will return a complete JSON block containing all information in the ticket. The field we're interested in is the 'description' field. The contents of this field will be formatted the same as the creation.

# Building the JSON To Create a Ticket
The SDLT breaks the ticket down into four logical areas.
* The heading that says "Instructions"
* The panel that containt the instructions
* The heading that says "Controls"
* The list of controls and their descriptions

## Skeleton JSON
JIRA requires a skeleton JSON block to be used to build the ticket request. For the SDLT we use:

```
{
  "fields": {
    "project": {
      "key": "<JIRA_PROJECT_KEY>"
    },
    "summary": "<TICKET_TITLE>",
    "description": {
      "type": "doc",
      "version": 1,
      "content": [
      ]
    },
    "issuetype": {
      "name": "Task"
    }
  }
}
```

From this skeleton, everything goes inside the ```[ and ]``` tags as part of the description's content node. 

The SDLT by default, names each ticket as "SDLT Controls - <COMPONENT_NAME>" where the component name is the technological component being used (e.g. Relational Database)

## The "Instructions" Heading
To create the heading at the top of the ticket that says "Instructions" we will use a Level 1 Heading (H1). This is done by adding this block to content (_Note: Including the content field here to show exactly how it should be laid out_).
```
"content": [
{
  "type": "heading",
  "attrs": {
    "level": 1
  },
  "content": [
  {
    "type": "text",
    "text": "Instructions"
  }
  ]
}
]
```

## The Instructions Panel
Next we want to create a warning panel with the instructions for the user. The text we use as a default in the SDLT is:
```
Below is a list of the security controls that should be implemented for this product. Those marked as 
(cross_mark) have been designated as intended by the solution designer and should be implemented. 
Those marked as (link) have been marked as not-applicable and do not need to be implemented. When a 
control has been implemented, it moves from intended (cross_mark) to realised (check_mark). Please 
update this ticket description with the new emoji when you have implemented a control.

If you have any questions about this process, please contact the security architects 
(security.architects@nzta.govt.nz)
```

When creating the JIRA ticket we need to break the text into multiple areas.
- Paragraph for top section
- Paragraph for blank line
- Paragraph for bottom section

This is quite a long piece of JSON, you can view the entire thing at: [JSON for ADF Panel](https://github.com/NZTA/SDLT/wiki/JIRA-Integration-ADF-Panel)

## The "Controls" Heading
This is the same as the Instructions Heading, just the text has been changed.

## The list of Controls and Descriptions
While we could've used built-in list types for the controls, we decided to keep things simple and just use paragraph nodes. Each control has two paragraph nodes (status + name, description). The paragraph nodes are chained together within the ticket's description field.

When reading the tickets for updating the control implementation information, the SDLT looks for a paragraph that starts with one of the emojis (cross_mark, check_mark or link). The SDLT will parse the control status (emoji) and control name to update the SDLT's Control Implementation Status task.

When building the JSON for creating the issue, the SDLT will use the following template.
```
{
          "type": "paragraph",
          "content": [
            {
              "type": "emoji",
              "attrs": {
                "shortName": ":cross_mark:"
              }
            },
            {
              "type": "text",
              "text": " <CONTROL NAME>",
              "marks": [
                {
                  "type": "strong"
                }
              ]
            }
          ]
        },
        {
          "type": "paragraph",
          "content": [
            {
              "type": "text",
              "text": "    "
            },
            {
              "type": "text",
              "text": "<CONTROL DESCRIPTION>"
            }
          ]
        },

```

# A Full Example
The following link is a full JSON example that creates a ticket with 3 controls (intended, not-applicable and realised).
[Full SDLT JIRA Example](https://github.com/NZTA/SDLT/wiki/JIRA-Integration-Full-Example)
