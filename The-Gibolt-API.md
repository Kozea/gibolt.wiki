 :octocat: _____This describes the resources that make up the Gibolt API._____  :octocat:
***
***
## Schema
All API access from the https://giboltapi.kozea.fr. All data is sent and received as JSON.
***
***
## Summary
* ### [Repositories](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#repositories-1)
* ### [Milestones](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#milestones-1)
* ### [TIckets](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#tickets-1)
* ### [Comments](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#comments-1)
* ### [Labels](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#labels-1)
* ### [Users](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#users-1)
* ### [Circles](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#circles-1)
* ### [Roles](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#roles-1)
* ### [Reports](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#reports-1)
***
***
### Repositories
#### Repositories - List repositories 
![get](https://i.imgur.com/19sGqFi.png)

_List all repositories from Kozea :_

`/repos`

#### Response 

```json
[{
	"repo_id": 1851271,
	"repo_name": "Multicorn",
	"description": "Data Access Library"
}]
```
***
#### Repositories - Get a single repository 
![get](https://i.imgur.com/19sGqFi.png)

_Get a single repository from Kozea :_

`/repos/:repo_name`

#### Response 

```json
{
	"repo_id": 1851271,
	"repo_name": "Multicorn",
	"description": "Data Access Library"
}
```

***
***
### Milestones
#### Milestones - List milestones
![get](https://i.imgur.com/19sGqFi.png)

_List all milestones from a repository :_

`/repos/:repo_name/milestones`

#### Parameters 

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| state | string | Indicates the state of the milestones to return. Can be either `open`, `closed`, or `all`. Default: `open` || sort | string  | What to sort results by. Can be either `created`, `updated`, `comments`. Default: `created`  |

#### Response 

```json
[

	{
		"milestone_id": 2238860,
		"number": 5,
		"title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
		"description": "",
		"open_issues": 8,
		"closed_issues": 2,
		"state": "open",
		"updated_at": "2017-03-27T15:46:56Z",
		"due_on": "2017-04-30T07:00:00Z",
		"closed_at": null
	}

]
```
***
#### Milestones - Get a single milestone 
![get](https://i.imgur.com/19sGqFi.png)

_Get a single milestone from Kozea :_

`/repos/:repo_name/milestones/:milestone_id`

#### Response 

```json
{
	"milestone_id": 2238860,
	"number": 5,
	"title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
	"description": "",
	"open_issues": 8,
	"closed_issues": 2,
	"state": "open",
	"updated_at": "2017-03-27T15:46:56Z",
	"due_on": "2017-04-30T07:00:00Z",
	"closed_at": null
}
```
***
#### Milestones - Update a single milestone
![put](https://i.imgur.com/LrJWD3J.png)

_Update a single milestone from Kozea :_

`/repos/:repo_name/milestones/:milestone_id`

#### Inputs 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| title | string  | The title of the milestone. |
| state | string  | The state of the milestone. Either open or closed. Default: open |
| description | string  |  	A description of the milestone. |
| due_on | string  | The milestone due date. This is a timestamp in ISO 8601 format: YYYY-MM-DDTHH:MM:SSZ. |

#### Example
```json
{
	"title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
	"description": "",
	"state": "open",
	"due_on": "2017-04-30T07:00:00Z"
}
```
#### Response 
```json
{
	"milestone_id": 2238860,
	"number": 5,
	"title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
	"description": "",
	"open_issues": 8,
	"closed_issues": 2,
	"state": "open",
	"updated_at": "2017-03-27T15:46:56Z",
	"due_on": "2017-04-30T07:00:00Z",
	"closed_at": null
}
```
***
***
### Tickets
#### Tickets - List tickets 
![get](https://i.imgur.com/19sGqFi.png)

_List all tickets from Kozea :_

`/tickets`

#### Parameters 

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| filter | string  | Indicates which sorts of issues to return. Can be one of: <ul><li>`assigned`: Issues assigned to you</li><li>`created`: Issues created by you</li><li>`all`: All issues the authenticated user can see, regardless of participation or creation</li></ul>Default: `assigned`| See the list | from the first column |
| state | string | Indicates the state of the issues to return. Can be either `open`, `closed`, or `all`. Default: `open` |
| creator | string | The user that created the issue |
| mentioned | string | A user that's mentioned in the issue |
| labels | string  | A list of comma separated label names. Example: Urgent, Dévops |
| sort | string  | What to sort results by. Can be either `created`, `updated`, `comments`. Default: `created`  |
| since | string  | Only issues updated at or after this time are returned. This is a timestamp in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ` |
| repo | string  | A list of comma separated repo names. Example: gibolt, hydra  |

#### Response 

```json
[

	{
		"ticket_id": 211734332,
		"number": 44,
		"title": "L'API est codée",
		"body": "",
		"user": {
			"login": "liZe",
			"id": 952243,
			"avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3"
		},
		"labels": [{
			"label_id": 514462113,
			"label_name": "Bientôt",
			"color": "f1c40f"
		}],
		"state": "open",
		"locked": false,
		"assignee": {
			"login": "Romlie",
			"id": 25310926,
			"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3"

		},
		"assignees": [{
			"login": "Romlie",
			"id": 25310926,
			"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3"
		}],
		"milestone": {
			"milestone_id": 2238860,
			"number": 5,
			"title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
			"description": "",
			"state": "open",
			"updated_at": "2017-03-27T15:46:56Z",
			"due_on": "2017-04-30T07:00:00Z",
			"closed_at": null
		},
		"updated_at": "2017-05-02T11:50:17Z",
		"closed_at": null,
		"repository": {
			"repo_id": 33362563,
			"repo_name": "gibolt",
			"description": "Git for Usain Bolt"
		}
	}

]
```
***
#### Tickets - Get a single ticket
![get](https://i.imgur.com/19sGqFi.png)

_Get a single ticket from Kozea :_

`/tickets/:ticket_id`

#### Response 

```json
{
	"ticket_id": 211734332,
	"number": 44,
	"title": "L'API est codée",
	"body": "",
	"user": {
		"login": "liZe",
		"id": 952243,
		"avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3"
	},
	"labels": [{
		"label_id": 514462113,
		"label_name": "Bientôt",
		"color": "f1c40f"
	}],
	"state": "open",
	"assignee": {
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3"

	},
	"assignees": [{
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3"
	}],
	"milestone": {
		"milestone_id": 2238860,
		"number": 5,
		"title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
		"description": "",
		"state": "open",
		"updated_at": "2017-03-27T15:46:56Z",
		"due_on": "2017-04-30T07:00:00Z",
		"closed_at": null
	},
	"comments": 0,
	"updated_at": "2017-05-02T11:50:17Z",
	"closed_at": null,
	"repository": {
		"repo_id": 33362563,
		"repo_name": "gibolt",
		"description": "Git for Usain Bolt"
	}
}
```
***
#### Tickets - Update a single ticket
![put](https://i.imgur.com/LrJWD3J.png)

_Update a single ticket from Kozea :_

`/tickets/:ticket_id`

#### Parameters

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| title | string  |  	The title of the issue. |
| body | string  | The contents of the issue..|
| state | string  | State of the issue. Either open or closed.|
| milestone | integer  | The number of the milestone to associate this issue with.|
| labels | array of strings  | Labels to associate with this issue. Pass one or more Labels to replace the set of Labels on this Issue. Send an empty array ([]) to clear all Labels from the Issue. .|
| assignees | array of strings  | Logins for Users to assign to this issue. Pass one or more user logins to replace the set of assignees on this Issue. Send an empty array ([]) to clear all assignees from the Issue.|

#### Example
```json
{
	"title": "L'API est codée",
	"body": "",
	"assignees": [{
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3"
	}],

	"milestone": 5,
	"labels": [
		"Bientôt"
	],
	"state": "open"
}
```
#### Response
```json
{
	"ticket_id": 211734332,
	"number": 44,
	"title": "L'API est codée",
	"body": "",
	"user": {
		"login": "liZe",
		"id": 952243,
		"avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3"
	},
	"labels": [{
		"label_id": 514462113,
		"label_name": "Bientôt",
		"color": "f1c40f"
	}],
	"state": "open",
	"assignees": [{
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3"
	}],
	"milestone": {
		"milestone_id": 2238860,
		"number": 5,
		"title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
		"description": "",
		"state": "open",
		"updated_at": "2017-03-27T15:46:56Z",
		"due_on": "2017-04-30T07:00:00Z",
		"closed_at": null
	},
	"comments": 0,
	"updated_at": "2017-05-02T11:50:17Z",
	"closed_at": null,
	"repository": {
		"repo_id": 33362563,
		"repo_name": "gibolt",
		"description": "Git for Usain Bolt"
	}
}
```
***
#### Tickets - Create a single ticket
![post](https://i.imgur.com/NtGNajW.png)

_Create a single ticket for Kozea :_

`/tickets`

#### Response

#### Parameters

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| title | string  |  **Required**. The title of the issue. |
| body | string  | The contents of the issue..|
| state | string  | State of the issue. Either open or closed.|
| milestone | integer  | The number of the milestone to associate this issue with.|
| labels | array of strings  | Labels to associate with this issue. Pass one or more Labels to replace the set of Labels on this Issue. Send an empty array ([]) to clear all Labels from the Issue. .|
| assignees | array of strings  | Logins for Users to assign to this issue. Pass one or more user logins to replace the set of assignees on this Issue. Send an empty array ([]) to clear all assignees from the Issue.|

#### Example
```json
{
	"title": "L'API est codée",
	"body": "",
	"assignees": [{
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3"
	}],

	"milestone": 5,
	"labels": [
		"Bientôt"
	],
	"state": "open"
}
```
#### Response
```json
{
	"ticket_id": 211734332,
	"number": 44,
	"title": "L'API est codée",
	"body": "",
	"user": {
		"login": "liZe",
		"id": 952243,
		"avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3"
	},
	"labels": [{
		"label_id": 514462113,
		"label_name": "Bientôt",
		"color": "f1c40f"
	}],
	"state": "open",
	"assignees": [{
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3"
	}],
	"milestone": {
		"milestone_id": 2238860,
		"number": 5,
		"title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
		"description": "",
		"state": "open",
		"updated_at": "2017-03-27T15:46:56Z",
		"due_on": "2017-04-30T07:00:00Z",
		"closed_at": null
	},
	"comments": 0,
	"updated_at": "2017-05-02T11:50:17Z",
	"closed_at": null,
	"repository": {
		"repo_id": 33362563,
		"repo_name": "gibolt",
		"description": "Git for Usain Bolt"
	}
}
```

***
***
### Comments
#### Comments - List Ticket's Comments
![get](https://i.imgur.com/19sGqFi.png)

_List all comments from a ticket :_

`/repos/:repo_name/tickets/:ticket_id/comments`

#### Response 

```json
[

	{
		"comment_id": 282734049,
		"ticket_id": 211734332,
		"user": {
			"login": "JordanKozea",
			"id": 25582218,
			"avatar_url": "https://avatars2.githubusercontent.com/u/25582218?v=3"
		},
		"created_at": "2017-02-27T14:42:46Z",
		"updated_at": "2017-02-27T14:42:46Z",
		"body": "Il serait nécessaire de pouvoir fermer les tickets directement sur Gibolt\r\nLe besoin réside ici dans un aspect pratique qui viserait à empêcher les utilisateurs de Gibolt d'alterner entre différentes plateformes après chaque clôture de tickets. L'équipe développement semble particulièrement intéressée par cette fonctionnalité"
	}

]
```
***
#### Comments - Get a single ticket's comments
![get](https://i.imgur.com/19sGqFi.png)

_Get a single comments from a repository :_

`/repos/:repo_name/tickets/comments/:id`

#### Response 
```json
{
	"comment_id": 282734049,
	"ticket_id": 211734332,
	"user": {
		"login": "JordanKozea",
		"id": 25582218,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25582218?v=3"
	},
	"created_at": "2017-02-27T14:42:46Z",
	"updated_at": "2017-02-27T14:42:46Z",
	"body": "Il serait nécessaire de pouvoir fermer les tickets directement sur Gibolt\r\nLe besoin réside ici dans un aspect pratique qui viserait à empêcher les utilisateurs de Gibolt d'alterner entre différentes plateformes après chaque clôture de tickets. L'équipe développement semble particulièrement intéressée par cette fonctionnalité"
}
```
***
***
### Labels
#### Labels - List labels
![get](https://i.imgur.com/19sGqFi.png)

_List all labels from a milestone :_

`/repos/:repo_name/milestones/:milestone_id/labels`

#### Response 

```json
[

	{
		"label_id": 514462113,
		"label_name": "Bientôt",
		"color": "f1c40f"
	}

]
```
***
#### Labels - Get a single label
![get](https://i.imgur.com/19sGqFi.png)

_Get a single label from a milestone :_

`/repos/:repo_name/labels/:milestone_id`

#### Response 

```json
{
	"label_id": 514462113,
	"label_name": "Bientôt",
	"color": "f1c40f"
}
```
***
#### Labels - Update a single label
![put](https://i.imgur.com/LrJWD3J.png)

_Update a label from Kozea :_

`/repos/:repo_name/labels/:label_id`

#### Inputs 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| label_name | string  | The name of the label. |
| state | string  | A 6 character hex code, without the leading #, identifying the color.|

#### Example
```json
{
	"label_name": "Bientôt",
	"color": "f1c40f"
}
```
#### Response 
```json
{
	"label_id": 514462113,
	"label_name": "Bientôt",
	"color": "f1c40f"
}
```
***
#### Labels - Create a single label
![post](https://i.imgur.com/NtGNajW.png)

_Create a label from Kozea :_

`/repos/:repo_name/labels`

#### Parameters 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| label_name | string  | **Required**. The name of the label. |
| color | string  | **Required**. A 6 character hex code, without the leading #, identifying the color.|

#### Example
```json
{
	"label_name": "Bientôt",
	"color": "f1c40f"
}
```
#### Response 
```json
{
	"label_id": 514462113,
	"label_name": "Bientôt",
	"color": "f1c40f"
}
```
***
***
### Users
#### Users - List users
![get](https://i.imgur.com/19sGqFi.png)

_List all users from Kozea :_

`/users`

#### Parameters 


| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| roles | string  | A list of comma separated role names. Example: 1er lien, Facilitateur |

#### Response 

```json
[{
	"login": "liZe",
	"id": 952243,
	"roles": [{
		"role_id": 5,
		"role_name": "1er lien"
	}]
}]
```
***
#### Users - Get a single user
![get](https://i.imgur.com/19sGqFi.png)

_Get a single user from Kozea :_

`/users/:id`

#### Response 

```json
{
	"login": "liZe",
	"id": 952243,
	"roles": [{
		"role_id": 5,
		"role_name": "1er lien"
	}]
}
```
***
#### Users - Update a single user
![put](https://i.imgur.com/LrJWD3J.png)

_Update a single user from Kozea :_

`/users/:id`

#### Inputs 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| roles.role_id | int  | The id roles of the user. |
| roles.role_name | string  | The name roles of the user. |

#### Example
```json
{
	"roles": [{
		"role_name": "2nd lien"
	}]
}
```
#### Response 
```json
{
	"login": "liZe",
	"id": 952243,
	"roles": [{
		"role_id": 6,
		"name": "2nd lien"
	}]
}
```
***
***
### Circles
#### Circles - List circles
![get](https://i.imgur.com/19sGqFi.png)

_List all circles from Kozea :_

`/circles`

#### Response 

```json
[{
	"circle_id": 2,
	"circle_name": "DevOp's",
	"parent": "1er cercle",
	"roles": [{
		"role_id": 5,
		"role_name": "1er lien"
	}]
}]
```
***
#### Circles - Get a single circle
![get](https://i.imgur.com/19sGqFi.png)

_Get a single circle from Kozea :_

`/circles/:circle_id`

#### Response 

```json
{
	"circle_id": 2,
	"circle_name": "DevOp's",
	"parent": "1er cercle",
	"roles": [{
		"role_id": 5,
		"role_name": "1er lien"
	}]
}
```
***
***
### Roles
#### Roles - List roles
![get](https://i.imgur.com/19sGqFi.png)

_List all roles from Kozea :_

`/roles`

#### Parameters 

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| circle | array of strings  | Name, id and parent associate to circle. |

#### Response 

```json
[{
	"role_id": 5,
	"role_name": "1er lien",
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's",
		"parent": "1er cercle"
	}
}]
```
***
#### Roles - Get a single role
![get](https://i.imgur.com/19sGqFi.png)

_Get a single role from Kozea :_

`/roles/:role_id`

#### Response 

```json
{
	"role_id": 5,
	"role_name": "1er lien",
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's",
		"parent": "1er cercle"
	}
}
```
***
#### Roles - Update a role
![put](https://i.imgur.com/LrJWD3J.png)

_Update a role from Kozea :_

`/roles/:role_id`

#### Inputs 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| role_name | string   | Name of the role. |
| circle.name | string  | Name of the circle's role. |
| circle.parent | string  | The name parent's circle. |

#### Example
```json
{
	"role_name": "1er lien",
	"circle": {
		"circle_name": "DevOp's",
		"parent": "1er cercle"
	}
}
```
#### Response 
```json
{
	"role_id": 5,
	"role_name": "1er lien",
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's",
		"parent": "1er cercle"
	}
}
```
***
#### Roles - Create a single role
![post](https://i.imgur.com/NtGNajW.png)

_Create a single role for Kozea :_

`/roles`

#### Parameters 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| role_name | string  | **Required**. Name of the role. |
| circle.name | string  | Name of the circle's role. |
| circle.parent | string  | The name parent's circle. |

#### Example
```json
{
	"role_name": "1er lien",
	"circle": {
		"circle_name": "DevOp's",
		"parent": "1er cercle"
	}
}
```
#### Response 
```json
{
	"role_id": 5,
	"role_name": "1er lien",
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's",
		"parent": "1er cercle"
	}
}
```
***
***
### Reports
#### Reports - List reports
![get](https://i.imgur.com/19sGqFi.png)

_List all reports from Kozea :_

`/reports`

#### Parameters 

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| circle | array of strings  | Name, id and parent associate to circle. |
| type | string |  Indicates the type of the meeting. Can be either `Gouvernance` or `Triage`. |
| created_at | string  | This is a timestamp in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ` |
#### Response 

```json
[{
	"report_id": 10,
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's",
		"parent": "1er cercle"
	},
	"type": "Gouvernance",
	"created_at": "2017-02-27T14:42:46Z",
	"content": ""
}]
```
***
#### Reports - Get a single report
![get](https://i.imgur.com/19sGqFi.png)

_Get a single report from Kozea :_

`/reports/:report_id`

#### Response 

```json
{
	"report_id": 10,
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's",
		"parent": "1er cercle"
	},
	"type": "Gouvernance",
	"created_at": "2017-02-27T14:42:46Z",
	"content": ""
}
```
***
#### Reports - Update a report
![put](https://i.imgur.com/LrJWD3J.png)

_Update a report from Kozea :_

`/reports/:report_id`

#### Inputs 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| content |  string  |  The content of the report. |

#### Example
```json
{
	"content": "Architecture Backoffice"
}
```
#### Response 
```json
{
	"report_id": 10,
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's",
		"parent": "1er cercle"
	},
	"type": "Gouvernance",
	"created_at": "2017-02-27T14:42:46Z",
	"content": "Architecture Backoffice"
}
```
***
#### Reports - Create a single report
![post](https://i.imgur.com/NtGNajW.png)

_Create a single report for Kozea :_

`/reports`

#### Parameters 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| circle | array of strings  | Name, id and parent associate to circle. |
| type | string |  Indicates the type of the meeting. Can be either `Gouvernance` or `Triage`. |
| created_at | string  | This is a timestamp in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ` |
| content |  string  |  The content of the report. |

#### Example
```json
{
	"circle": {
		"circle_name": "DevOp's",
		"parent": "1er cercle"
	},
	"type": "Gouvernance",
	"created_at": "2017-02-27T14:42:46Z",
	"content": "Architecture Backoffice"
}
```
#### Response 
```json
{
	"report_id": 10,
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's",
		"parent": "1er cercle"
	},
	"type": "Gouvernance",
	"created_at": "2017-02-27T14:42:46Z",
	"content": "Architecture Backoffice"
}
```