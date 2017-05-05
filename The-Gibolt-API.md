# THE GIBOLT API
_____This describes the resources that make up the Gibolt API._____
***
***
## Schema
All API access from the https://giboltapi.kozea.fr. All data is sent and received as JSON.
***
***
## Summary
* Issues
* Assignees
* Comments
* Labels
* Milestones
* Organization
* Repositories
* Collaborators
* Search

![get](https://i.imgur.com/19sGqFi.png)
![put](https://i.imgur.com/LrJWD3J.png)
![post](https://i.imgur.com/NtGNajW.png)
![delete](https://i.imgur.com/K6P14hF.png)


***
***
### Issues
#### Issues - List Issues 
![get](https://i.imgur.com/19sGqFi.png)

_List all issues for Kozea assigned to the authenticated user:_

`/tickets`

#### Parameters 


| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| filter | string  | Indicates which sorts of issues to return. Can be one of: <ul><li>`assigned`: Issues assigned to you</li><li>`created`: Issues created by you</li><li>`all`: All issues the authenticated user can see, regardless of participation or creation</li></ul>Default: `assigned`| See the list | from the first column |
| state | string | Indicates the state of the issues to return. Can be either `open`, `closed`, or `all`. Default: `open` |
| labels | string  | A list of comma separated label names. Example: Urgent,Dévops |
| sort | string  | What to sort results by. Can be either `created`, `updated`, `comments`. Default: `created`  |


```json
"labels": [
      {
        "id": 514462113,
        "url": "https://api.github.com/repos/Kozea/gibolt/labels/Bient%C3%B4t",
        "name": "Bientôt",
        "color": "f1c40f",
        "default": false
      },
      {
        "id": 514462139,
        "url": "https://api.github.com/repos/Kozea/gibolt/labels/D%C3%A9vops",
        "name": "Dévops",
        "color": "6e6186",
        "default": false
      }
    ],

```
***
***
### Assignees
***
***
### Comments
***
***
### Labels
***
***
### Milestones
***
***
### Organization
***
***
### Repositories
***
***
### Collaborators
***
***
### Search