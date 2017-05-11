_____This describes the resources that make up the Gibolt API._____
***
***
## Schema
All API access from the https://giboltapi.kozea.fr. All data is sent and received as JSON.
***
***
## Summary
* ### [Repositories](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#_edit#repositories)
* ### [Milestones](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API/_edit#milestones)
* ### [Tickets](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#_edit#tickets)
* ### [Comments](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#_edit#comments)
* ### [Labels](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#_edit#labels)
* ### [Users](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#_edit#users)
* ### [Circles](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#_edit#circles)
* ### [Roles](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#_edit#roles)
* ### [Reports](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#_edit#reports)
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
	"id": 1851271,
	"name": "Multicorn",
	"description": "Data Access Library"
}]
```
***
#### Repositories - Get a single repository 
![get](https://i.imgur.com/19sGqFi.png)

_Get a single ticket from Kozea :_

`/repos/:name`

#### Response 

```json
{
	"id": 1851271,
	"name": "Multicorn",
	"description": "Data Access Library"
}
```

***
***
### Milestones
#### Milestones - List milestones
![get](https://i.imgur.com/19sGqFi.png)

_List all milestones from a repository :_

`/:repo/milestones`

#### Parameters 

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| state | string | Indicates the state of the milestones to return. Can be either `open`, `closed`, or `all`. Default: `open` || sort | string  | What to sort results by. Can be either `created`, `updated`, `comments`. Default: `created`  |

#### Response 

```json
[

	{
		"html_url": "https://github.com/Kozea/gibolt/milestone/5",
		"id": 2238860,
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

`/:repo/milestones/:number`

#### Response 

```json
{
	"html_url": "https://github.com/Kozea/gibolt/milestone/5",
	"id": 2238860,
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

`/:repo/milestones/:number`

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
	"html_url": "https://github.com/Kozea/gibolt/milestone/5",
	"id": 2238860,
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
		"html_url": "https://github.com/Kozea/gibolt/tickets/44",
		"id": 211734332,
		"number": 44,
		"title": "L'API est codée",
		"body": "",
		"user": {
			"login": "liZe",
			"id": 952243,
			"avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3",
			"html_url": "https://github.com/liZe"
		},
		"labels": [{
			"id": 514462113,
			"name": "Bientôt",
			"color": "f1c40f"
		}],
		"state": "open",
		"locked": false,
		"assignee": {
			"login": "Romlie",
			"id": 25310926,
			"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
			"html_url": "https://github.com/Romlie"

		},
		"assignees": [{
			"login": "Romlie",
			"id": 25310926,
			"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
			"html_url": "https://github.com/Romlie"
		}],
		"milestone": {
			"url": "https://giboltapi.kozea.fr/gibolt/milestones/5",
			"html_url": "https://github.com/Kozea/gibolt/milestone/5",
			"id": 2238860,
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
			"id": 33362563,
			"name": "gibolt",
			"html_url": "https://github.com/Kozea/gibolt",
			"description": "Git for Usain Bolt"
		}
	}

]
```
***
#### Tickets - Get a single ticket
![get](https://i.imgur.com/19sGqFi.png)

_Get a single ticket from Kozea :_

`/tickets/:number`

#### Response 

```json
{
	"html_url": "https://github.com/Kozea/gibolt/tickets/44",
	"id": 211734332,
	"number": 44,
	"title": "L'API est codée",
	"body": "",
	"user": {
		"login": "liZe",
		"id": 952243,
		"avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3",
		"html_url": "https://github.com/liZe"
	},
	"labels": [{
		"id": 514462113,
		"name": "Bientôt",
		"color": "f1c40f"
	}],
	"state": "open",
	"assignee": {
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
		"html_url": "https://github.com/Romlie"

	},
	"assignees": [{
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
		"html_url": "https://github.com/Romlie"
	}],
	"milestone": {
		"url": "https://giboltapi.kozea.fr/gibolt/milestones/5",
		"html_url": "https://github.com/Kozea/gibolt/milestone/5",
		"id": 2238860,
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
		"id": 33362563,
		"name": "gibolt",
		"html_url": "https://github.com/Kozea/gibolt",
		"description": "Git for Usain Bolt"
	}
}
```
***
#### Tickets - Update a single ticket
![put](https://i.imgur.com/LrJWD3J.png)

_Update a single ticket from Kozea :_

`/tickets/:number`

#### Parameters

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| title | string  |  	The title of the issue. |
| body | string  | The contents of the issue..|
| assignee | string  | The number of the milestone to associate this issue with or null to remove current. |
| state | string  | State of the issue. Either open or closed.|
| milestone | integer  | The number of the milestone to associate this issue with.|
| labels | array of strings  | Labels to associate with this issue. Pass one or more Labels to replace the set of Labels on this Issue. Send an empty array ([]) to clear all Labels from the Issue. .|
| assignees | array of strings  | Logins for Users to assign to this issue. Pass one or more user logins to replace the set of assignees on this Issue. Send an empty array ([]) to clear all assignees from the Issue.|

#### Example
```json
{
	"title": "L'API est codée",
	"body": "",
	"assignee": "Romlie",
	"assignees": [{
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
		"html_url": "https://github.com/Romlie"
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
	"html_url": "https://github.com/Kozea/gibolt/tickets/44",
	"id": 211734332,
	"number": 44,
	"title": "L'API est codée",
	"body": "",
	"user": {
		"login": "liZe",
		"id": 952243,
		"avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3",
		"html_url": "https://github.com/liZe"
	},
	"labels": [{
		"id": 514462113,
		"name": "Bientôt",
		"color": "f1c40f"
	}],
	"state": "open",
	"assignee": {
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
		"html_url": "https://github.com/Romlie"

	},
	"assignees": [{
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
		"html_url": "https://github.com/Romlie"
	}],
	"milestone": {
		"url": "https://giboltapi.kozea.fr/gibolt/milestones/5",
		"html_url": "https://github.com/Kozea/gibolt/milestone/5",
		"id": 2238860,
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
		"id": 33362563,
		"name": "gibolt",
		"html_url": "https://github.com/Kozea/gibolt",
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
| assignee | string  | The number of the milestone to associate this issue with or null to remove current. |
| state | string  | State of the issue. Either open or closed.|
| milestone | integer  | The number of the milestone to associate this issue with.|
| labels | array of strings  | Labels to associate with this issue. Pass one or more Labels to replace the set of Labels on this Issue. Send an empty array ([]) to clear all Labels from the Issue. .|
| assignees | array of strings  | Logins for Users to assign to this issue. Pass one or more user logins to replace the set of assignees on this Issue. Send an empty array ([]) to clear all assignees from the Issue.|

#### Example
```json
{
	"title": "L'API est codée",
	"body": "",
	"assignee": "Romlie",
	"assignees": [{
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
		"html_url": "https://github.com/Romlie"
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
	"html_url": "https://github.com/Kozea/gibolt/tickets/44",
	"id": 211734332,
	"number": 44,
	"title": "L'API est codée",
	"body": "",
	"user": {
		"login": "liZe",
		"id": 952243,
		"avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3",
		"html_url": "https://github.com/liZe"
	},
	"labels": [{
		"id": 514462113,
		"name": "Bientôt",
		"color": "f1c40f"
	}],
	"state": "open",
	"assignee": {
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
		"html_url": "https://github.com/Romlie"

	},
	"assignees": [{
		"login": "Romlie",
		"id": 25310926,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
		"html_url": "https://github.com/Romlie"
	}],
	"milestone": {
		"url": "https://giboltapi.kozea.fr/gibolt/milestones/5",
		"html_url": "https://github.com/Kozea/gibolt/milestone/5",
		"id": 2238860,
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
		"id": 33362563,
		"name": "gibolt",
		"html_url": "https://github.com/Kozea/gibolt",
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

`/:repo/tickets/comments`

#### Response 

```json
[

	{
		"html_url": "https://github.com/Kozea/gibolt/issues/44#issuecomment-282739049",
		"id": 282734049,
		"issue_id": 211734332,
		"user": {
			"login": "JordanKozea",
			"id": 25582218,
			"avatar_url": "https://avatars2.githubusercontent.com/u/25582218?v=3",
			"html_url": "https://github.com/JordanKozea"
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

`/:repo/tickets/comments/:id`

#### Response 
```json
{
	"html_url": "https://github.com/Kozea/gibolt/issues/44#issuecomment-282739049",
	"id": 282734049,
	"issue_id": 211734332,
	"user": {
		"login": "JordanKozea",
		"id": 25582218,
		"avatar_url": "https://avatars2.githubusercontent.com/u/25582218?v=3",
		"html_url": "https://github.com/JordanKozea"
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

`/:repo/milestones/:number/labels`

#### Response 

```json
[

	{
		"id": 514462113,
		"url": "https://api.github.com/repos/Kozea/gibolt/labels/Bient%C3%B4t",
		"name": "Bientôt",
		"color": "f1c40f"
	}

]
```
***
#### Labels - Get a single label
![get](https://i.imgur.com/19sGqFi.png)

_Get a single label from a milestone :_

`/:repo/labels/:name`

#### Response 

```json
{
	"id": 514462113,
	"url": "https://api.github.com/repos/Kozea/gibolt/labels/Bient%C3%B4t",
	"name": "Bientôt",
	"color": "f1c40f"
}
```
***
#### Labels - Update a single label
![put](https://i.imgur.com/LrJWD3J.png)

_Update a label from Kozea :_

`/:repo/labels/:name`

#### Inputs 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| name | string  | The name of the label. |
| state | string  | A 6 character hex code, without the leading #, identifying the color.|

#### Example
```json
{
	"name": "Bientôt",
	"color": "f1c40f"
}
```
#### Response 
```json
{
	"id": 514462113,
	"url": "https://api.github.com/repos/Kozea/gibolt/labels/Bient%C3%B4t",
	"name": "Bientôt",
	"color": "f1c40f"
}
```
***
#### Labels - Create a single label
![post](https://i.imgur.com/NtGNajW.png)

_Create a label from Kozea :_

`/:repo/labels`

#### Parameters 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| name | string  | **Required**. The name of the label. |
| color | string  | **Required**. A 6 character hex code, without the leading #, identifying the color.|

#### Example
```json
{
	"name": "Bientôt",
	"color": "f1c40f"
}
```
#### Response 
```json
{
	"id": 514462113,
	"url": "https://api.github.com/repos/Kozea/gibolt/labels/Bient%C3%B4t",
	"name": "Bientôt",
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
		"id": 5,
		"name": "1er lien"
	}]
}]
```
***
#### Users - Get a single user
![get](https://i.imgur.com/19sGqFi.png)

_Get a single user from Kozea :_

`/users/:login`

#### Response 

```json
{
	"login": "liZe",
	"id": 952243,
	"roles": [{
		"id": 5,
		"name": "1er lien"
	}]
}
```
***
#### Users - Update a single user
![put](https://i.imgur.com/LrJWD3J.png)

_Update a single user from Kozea :_

`/users/:login`

#### Inputs 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| roles.id | int  | The id roles of the user. |
| roles.name | string  | The name roles of the user. |

#### Example
```json
{
	"roles": [{
		"name": "2nd lien"
	}]
}
```
#### Response 
```json
{
	"login": "liZe",
	"id": 952243,
	"roles": [{
		"id": 6,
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
	"id": 2,
	"name": "DevOp's",
	"parent": "1er cercle",
	"roles": [{
		"id": 5,
		"name": "1er lien"
	}]
}]
```
***
#### Circles - Get a single circle
![get](https://i.imgur.com/19sGqFi.png)

_Get a single circle from Kozea :_

`/circles/:id`

#### Response 

```json
{
	"id": 2,
	"name": "DevOp's",
	"parent": "1er cercle",
	"roles": [{
		"id": 5,
		"name": "1er lien"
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
	"id": 5,
	"name": "1er lien",
	"circle": {
		"id": 2,
		"name": "DevOp's",
		"parent": "1er cercle"
	}
}]
```
***
#### Roles - Get a single role
![get](https://i.imgur.com/19sGqFi.png)

_Get a single role from Kozea :_

`/roles/:id`

#### Response 

```json
{
	"id": 5,
	"name": "1er lien",
	"circle": {
		"id": 2,
		"name": "DevOp's",
		"parent": "1er cercle"
	}
}
```
***
#### Roles - Update a role
![put](https://i.imgur.com/LrJWD3J.png)

_Update a role from Kozea :_

`/roles/:id`

#### Inputs 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| name | string   | Name of the role. |
| circle.name | string  | Name of the circle's role. |
| circle.parent | string  | The name parent's circle. |

#### Example
```json
{
	"name": "1er lien",
	"circle": {
		"name": "DevOp's",
		"parent": "1er cercle"
	}
}
```
#### Response 
```json
{
	"id": 5,
	"name": "1er lien",
	"circle": {
		"id": 2,
		"name": "DevOp's",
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
| name | string  | **Required**. Name of the role. |
| circle.name | string  | Name of the circle's role. |
| circle.parent | string  | The name parent's circle. |

#### Example
```json
{
	"name": "1er lien",
	"circle": {
		"name": "DevOp's",
		"parent": "1er cercle"
	}
}
```
#### Response 
```json
{
	"id": 5,
	"name": "1er lien",
	"circle": {
		"id": 2,
		"name": "DevOp's",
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
	"id": 10,
	"circle": {
		"id": 2,
		"name": "DevOp's",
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

`/reports/:id`

#### Response 

```json
{
	"id": 10,
	"circle": {
		"id": 2,
		"name": "DevOp's",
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

`/reports/:id`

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
	"id": 10,
	"circle": {
		"id": 2,
		"name": "DevOp's",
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
		"name": "DevOp's",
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
	"id": 10,
	"circle": {
		"id": 2,
		"name": "DevOp's",
		"parent": "1er cercle"
	},
	"type": "Gouvernance",
	"created_at": "2017-02-27T14:42:46Z",
	"content": "Architecture Backoffice"
}
```