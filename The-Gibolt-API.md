 :octocat: _____This describes the resources that make up the Gibolt API._____  :octocat:
***
***
## Schema
All API access from the https://giboltapi.kozea.fr. All data is sent and received as JSON.
***
***
## Summary
* ### [Repositories](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#repositories-1)
   * #### [List repositories](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#repositories---list-repositories)
   * #### [Get a single repository](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#repositories---get-a-single-repository)   
* ### [Milestones](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#milestones-1)
   * #### [List milestones](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#milestones---list-milestones)
   * #### [Get a single milestone](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#milestones---get-a-single-milestone)
   * #### [Update a single milestone](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#milestones---update-a-single-milestone)
   * #### [Create a single milestone](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#milestones---create-a-single-milestone)
* ### [Tickets](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#tickets-1)
   * #### [List tickets](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#tickets---list-tickets)
   * #### [Get a single ticket](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#tickets---get-a-single-ticket)
   * #### [Update a single ticket](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#tickets---update-a-single-ticket)
   * #### [Create a single ticket](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#tickets---create-a-single-ticket)
* ### [Comments](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#comments-1)
   * #### [List ticket's comments](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#comments---list-tickets-comments)
   * #### [Get a single ticket's comments](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#comments---get-a-single-tickets-comments)
* ### [Labels](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#labels-1)
   * #### [List labels](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#labels---list-labels)
   * #### [Get a single label](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#labels---get-a-single-label)
   * #### [Update a single label](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#labels---update-a-single-label)
   * #### [Create a single label](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#labels---create-a-single-label)
   * #### [Delete a single label](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#labels---delete-a-single-label)
* ### [Users](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#users-1)
   * #### [List users](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#users---list-users)
   * #### [Get a single user](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#users---get-a-single-user)
* ### [Circles](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#circles-1)
   * #### [List circles](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#circles---list-circles)
   * #### [Get a single circle](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#circles---get-a-single-circle)
   * #### [Update a single circle](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#circles---update-a-single-circle)
   * #### [Create a single circle](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#circles---create-a-single-circle)
   * #### [Delete a single circle](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#circles---delete-a-single-circle)
* ### [Roles](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#roles-1)
   * #### [List roles](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#roles---list-roles)
   * #### [Get a single role](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#roles---get-a-single-role)
   * #### [Update a single role](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#roles---update-a-single-role)
   * #### [Create a single role](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#roles---create-a-single-role)
   * #### [Delete a single role](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#roles---delete-a-single-role)
* ### [Reports](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#reports-1)
   * #### [List reports](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#reports---list-reports)
   * #### [Get a single report](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#reports---get-a-single-report)
   * #### [Update a single report](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#reports---update-a-single-report)
   * #### [Create a single report](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#reports---create-a-single-report)
   * #### [Delete a single report](https://github.com/Kozea/gibolt/wiki/The-Gibolt-API#reports---delete-a-single-report)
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

`/repos/:repo_id`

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

`/repos/:repo_id/milestones`

#### Parameters 

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| state | string | Indicates the state of the milestones to return. Can be either `open`, `closed`, or `all`. Default: `open` |
| sort | string  | What to sort results by. Can be either `created`, `updated`, `comments`. Default: `created`  |

#### Response 

```json
[

	{
		"milestone_id": 2238860,
		"milestone_title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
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

`/repos/:repo_id/milestones/:milestone_id`

#### Response 

```json
{
	"milestone_id": 2238860,
	"milestone_title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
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

`/repos/:repo_id/milestones/:milestone_id`

#### Inputs 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| milestone_title | string  | The title of the milestone. |
| state | string  | The state of the milestone. Either open or closed. Default: open |
| description | string  |  A description of the milestone. |
| due_on | string  | The milestone due date. This is a timestamp in ISO 8601 format: YYYY-MM-DDTHH:MM:SSZ. |

#### Example
```json
{
	"milestone_title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
	"description": "",
	"state": "open",
	"due_on": "2017-04-30T07:00:00Z"
}
```
#### Response 
```json
{
	"milestone_id": 2238860,
	"milestone_title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
	"description": "",
	"open_issues": 8,
	"closed_issues": 2,
	"state": "open",
	"updated_at": "2017-03-27T15:46:56Z",
	"due_on": "2017-04-30T07:00:00Z",
	"closed_at": null
}
```
#### Milestones - Create a single milestone
![post](https://i.imgur.com/NtGNajW.png)

_Create a single milestone for Kozea :_

`/repos/:repo_id/milestones`

#### Parameters

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| milestone_title | string  | The title of the milestone. |
| state | string  | The state of the milestone. Either open or closed. Default: open |
| description | string  |  A description of the milestone. |
| due_on | string  | The milestone due date. This is a timestamp in ISO 8601 format: YYYY-MM-DDTHH:MM:SSZ. |

#### Example
```json
{
	"milestone_title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
	"description": "",
	"state": "open",
	"due_on": "2017-04-30T07:00:00Z"
}
```
#### Response 
```json
{
	"milestone_id": 2238860,
	"milestone_title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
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
		"ticket_title": "L'API est codée",
		"body": "",
		"user": {
			"user_id": 952243,
			"avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3"
		},
		"state": "open",
                "labels":    [{
		        "label_id": 514462113
	        }],
		"assignees": [{
			"user_id": 25310926
		}],
		"milestone_id": 2238860,
		"updated_at": "2017-05-02T11:50:17Z",
		"closed_at": null,
		"repo_id": 33362563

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
	"ticket_title": "L'API est codée",
	"body": "",
	"user": {
		"user_id": 952243,
		"avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3"
	},
	"state": "open",
	"labels": [{
		"label_id": 514462113
	}],
	"assignees": [{
		"user_id": 25310926
	}],
	"milestone_id": 2238860,
	"updated_at": "2017-05-02T11:50:17Z",
	"closed_at": null,
	"repo_id": 33362563

}
```
***
#### Tickets - Update a single ticket
![put](https://i.imgur.com/LrJWD3J.png)

_Update a single ticket from Kozea :_

`/tickets/:ticket_id`

#### Inputs

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| ticket_title | string  |  	The title of the issue. |
| body | string  | The contents of the issue..|
| state | string  | State of the issue. Either open or closed.|
| milestone | integer  | The number of the milestone to associate this issue with.|
| labels | array of strings  | Labels to associate with this issue. Pass one or more Labels to replace the set of Labels on this Issue. Send an empty array ([]) to clear all Labels from the Issue. .|
| assignees | array of strings  | Names for Users to assign to this issue. Pass one or more user names to replace the set of assignees on this Issue. Send an empty array ([]) to clear all assignees from the Issue.|

#### Example
```json
{
	"ticket_title": "L'API est codée",
	"body": "",
	"assignees": [{
		"user_id": 25310926
	}],
	"state": "open"
}
```
#### Response
```json
{
	"ticket_id": 211734332,
	"ticket_title": "L'API est codée",
	"body": "",
	"user": {
		"user_id": 952243,
		"avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3"
	},
	"state": "open",
	"labels": [{
		"label_id": 514462113
	}],
	"assignees": [{
		"user_id": 25310926
	}],
	"milestone_id": 2238860,
	"updated_at": "2017-05-02T11:50:17Z",
	"closed_at": null,
	"repo_id": 33362563

}
```
***
#### Tickets - Create a single ticket
![post](https://i.imgur.com/NtGNajW.png)

_Create a single ticket for Kozea :_

`/tickets`

#### Parameters

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| ticket_title | string  |  **Required**. The title of the issue. |
| body | string  | The contents of the issue..|
| state | string  | State of the issue. Either open or closed.|
| milestone | integer  | The number of the milestone to associate this issue with.|
| labels | array of strings  | Labels to associate with this issue. Pass one or more Labels to replace the set of Labels on this Issue. Send an empty array ([]) to clear all Labels from the Issue. .|
| assignees | array of strings  | Names for Users to assign to this issue. Pass one or more user names to replace the set of assignees on this Issue. Send an empty array ([]) to clear all assignees from the Issue.|

#### Example
```json
{
	"ticket_title": "L'API est codée",
	"body": "",
	"assignees": [{
		"user_id": 25310926
	}],
	"state": "open"
}
```
#### Response
```json
{
	"ticket_id": 211734332,
	"ticket_title": "L'API est codée",
	"body": "",
	"user": {
		"user_id": 952243,
		"avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3"
	},
	"state": "open",
	"labels": [{
		"label_id": 514462113
	}],
	"assignees": [{
		"user_id": 25310926
	}],
	"milestone_id": 2238860,
	"updated_at": "2017-05-02T11:50:17Z",
	"closed_at": null,
	"repo_id": 33362563

}
```

***
***
### Comments
#### Comments - List ticket's comments
![get](https://i.imgur.com/19sGqFi.png)

_List all comments from a ticket :_

`/repos/:repo_id/tickets/:ticket_id/comments`

#### Response 

```json
[

	{
		"comment_id": 282734049,
		"ticket_id": 211734332,
		"user": {
			"user_id": 25582218,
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

`/repos/:repo_id/tickets/:ticket_id/comments/:comment_id`

#### Response 
```json
{
	"comment_id": 282734049,
	"ticket_id": 211734332,
	"user": {
		"user_id": 25582218,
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

`/repos/:repo_id/milestones/:milestone_id/labels`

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

`/repos/:repo_id/labels/:milestone_id`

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

_Update a single label from Kozea :_

`/repos/:repo_id/labels/:label_id`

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

`/repos/:repo_id/labels`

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
#### Labels - Delete a single label 
![delete](https://i.imgur.com/K6P14hF.png)

_Delete a single label from Kozea :_

`/repos/:repo_id/labels/:label_id`

***
***
### Users
#### Users - List users
![get](https://i.imgur.com/19sGqFi.png)

_List all users from Kozea :_

`/users`

#### Response 

```json
[{
	"user_id": 952243,
	"user_name": "liZe",
        "avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3"
}]
```
***
#### Users - Get a single user
![get](https://i.imgur.com/19sGqFi.png)

_Get a single user from Kozea :_

`/users/:user_id`

#### Response 

```json
{
	"user_id": 952243,
	"user_name": "liZe",
        "avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3"
}
```

***
***
### Circles
#### Circles - List circles
![get](https://i.imgur.com/19sGqFi.png)

_List all circles from Kozea :_

`/circles`

#### Parameters

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| purpose | string  | Purpose of the circle. |
| domain | string  | Domain of the circle. |
| accountabilities | string  | Accountability of the circle. |
| skills | string  | Skills for the circle. |
| role | array of strings  | Name, id associate to role. |

#### Response 

```json
[{
	"circle_id": 2,
	"circle_name": "DevOp's",
        "purpose": "Apporter les solutions techniques aux problèmes qu’on peut nous proposer.",,
        "domain": "Support informatique interne",
        "accountabilities": "Fournir : Assistance à l’outil informatique.",
        "skills": "HTML, CSS, JS, Python",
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
        "purpose": "Apporter les solutions techniques aux problèmes qu’on peut nous proposer.",
        "domain": "Support informatique interne",
        "accountabilities": "Fournir : Assistance à l’outil informatique.",
        "skills": "HTML, CSS, JS, Python",
	"roles": [{
		"role_id": 5,
		"role_name": "1er lien"
	}]
}
```
***
#### Circles - Update a single circle
![put](https://i.imgur.com/LrJWD3J.png)

_Update a single circle from Kozea :_

`/circles/:circle_id`

#### Inputs 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| circle_name | string  | Name of the circle. |
| purpose | string  | Purpose of the circle. |
| domain | string  | Domain of the circle. |
| accountabilities | string  | Accountability of the circle. |
| skills | string  | Skills for the circle. |
| role_id | int | Id associate to role. |

#### Example
```json
{ 
	"circle_name": "DevOp's",
        "purpose": "Apporter les solutions techniques aux problèmes qu’on peut nous proposer.",
        "domain": "Support informatique interne",
        "accountabilities": "Fournir : Assistance à l’outil informatique.",
        "skills": "HTML, CSS, JS, Python",
        "role_id": 5
}
```
#### Response 
```json
{
	"circle_id": 2,
	"circle_name": "DevOp's",
        "purpose": "Apporter les solutions techniques aux problèmes qu’on peut nous proposer.",
        "domain": "Support informatique interne",
        "accountabilities": "Fournir : Assistance à l’outil informatique.",
        "skills": "HTML, CSS, JS, Python",
	"roles": [{
		"role_id": 5,
		"role_name": "1er lien"
	}]
}
```
***
#### Circles - Create a single circle
![post](https://i.imgur.com/NtGNajW.png)

_Create a single circle for Kozea :_

`/circles`

#### Parameters 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| circle_name | string  | Name of the circle. |
| purpose | string  | Purpose of the circle. |
| domain | string  | Domain of the circle. |
| accountabilities | string  | Accountability of the circle. |
| skills | string  | Skills for the circle. |
| role_id | int | Id associate to role. |

#### Example
```json
#### Example
```json
{ 
	"circle_name": "DevOp's",
        "purpose": "Apporter les solutions techniques aux problèmes qu’on peut nous proposer.",
        "domain": "Support informatique interne",
        "accountabilities": "Fournir : Assistance à l’outil informatique.",
        "skills": "HTML, CSS, JS, Python",
        "role_id": 5
}
```
#### Response 
```json
{
	"circle_id": 2,
	"circle_name": "DevOp's",
        "purpose": "Apporter les solutions techniques aux problèmes qu’on peut nous proposer.",
        "domain": "Support informatique interne",
        "accountabilities": "Fournir : Assistance à l’outil informatique.",
        "skills": "HTML, CSS, JS, Python",
	"roles": [{
		"role_id": 5,
		"role_name": "1er lien"
	}]
}
```
***
#### Circles - Delete a single circle 
![delete](https://i.imgur.com/K6P14hF.png)

_Delete a single circle from Kozea :_

`/circles/:circle_id`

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
| user_id | int  | Id associate to the user. |
| purpose | string  | Purpose of the role. |
| domain | string  | Domain of the role. |
| accountabilities | string  | Accountability of the role. |
| checklist | string  | Checklist of the role. |
| skills | string  | Skills for the role. |
| circle | array of strings  | Name, id associate to circle. |

#### Response 

```json
[{
        "user_id": 952243,
        "role_id": 5,
	"role_name": "1er lien",
        "purpose": "Le 1er Lien hérite de la Mission du Sous-Cercle définie par son Super-Cercle.",
        "domain": "Le 1er Lien hérite de toute portion du Périmètre de l’ensemble du Sous-Cercle, comme définie par son Super-Cercle, qui n’a pas encore été déléguée via le Processus de Gouvernance à un Rôle du Sous-Cercle ; à condition toutefois, que le 1er Lien ne puisse définir des Politiques qui gouvernent plus avant ce Périmètre que via le Processus de Gouvernance du Sous-Cercle.",
        "accountabilities": "Affecter et retirer des Rôles Définis les Partenaires et autre Personne.
Nommer des Personnes pour servir comme Membres de Cercle du Sous-Cercle, et les retirer lorsque nécessaire.",
        "checklist": null,
        "skills": null,
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's"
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
        "user_id": 952243,
	"role_id": 5,
	"role_name": "1er lien",
        "purpose": "Le 1er Lien hérite de la Mission du Sous-Cercle définie par son Super-Cercle.",
        "domain": "Le 1er Lien hérite de toute portion du Périmètre de l’ensemble du Sous-Cercle, comme définie par son Super-Cercle, qui n’a pas encore été déléguée via le Processus de Gouvernance à un Rôle du Sous-Cercle ; à condition toutefois, que le 1er Lien ne puisse définir des Politiques qui gouvernent plus avant ce Périmètre que via le Processus de Gouvernance du Sous-Cercle.",
        "accountabilities": "Affecter et retirer des Rôles Définis les Partenaires et autre Personne.
Nommer des Personnes pour servir comme Membres de Cercle du Sous-Cercle, et les retirer lorsque nécessaire.",
        "checklist": null,
        "skills": null,
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's"
	}
}
```
***
#### Roles - Update a single role
![put](https://i.imgur.com/LrJWD3J.png)

_Update a single role from Kozea :_

`/roles/:role_id`

#### Inputs 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| role_name | string | Name of the role. |
| user_id | int | Id of the user. |
| purpose | string  | Purpose of the role. |
| domain | string  | Domain of the role. |
| accountabilities | string  | Accountability of the role. |
| checklist | string  | Checklist of the role. |
| skills | string  | Skills for the role. |
| circle_id | string  | Name of the circle's role. |

#### Example
```json
{ 
	"role_name": "1er lien",
        "user_id": 952243,
        "purpose": "Le 1er Lien hérite de la Mission du Sous-Cercle définie par son Super-Cercle.",
        "domain": "Le 1er Lien hérite de toute portion du Périmètre de l’ensemble du Sous-Cercle, comme définie par son Super-Cercle, qui n’a pas encore été déléguée via le Processus de Gouvernance à un Rôle du Sous-Cercle ; à condition toutefois, que le 1er Lien ne puisse définir des Politiques qui gouvernent plus avant ce Périmètre que via le Processus de Gouvernance du Sous-Cercle.",
        "accountabilities": "Affecter et retirer des Rôles Définis les Partenaires et autre Personne.
Nommer des Personnes pour servir comme Membres de Cercle du Sous-Cercle, et les retirer lorsque nécessaire.",
        "checklist": null,
        "skills": null,
        "circle_id": 2
}
```
#### Response 
```json
{
	"role_id": 5,
        "user_id": 952243,
	"role_name": "1er lien",
        "purpose": "Le 1er Lien hérite de la Mission du Sous-Cercle définie par son Super-Cercle.",
        "domain": "Le 1er Lien hérite de toute portion du Périmètre de l’ensemble du Sous-Cercle, comme définie par son Super-Cercle, qui n’a pas encore été déléguée via le Processus de Gouvernance à un Rôle du Sous-Cercle ; à condition toutefois, que le 1er Lien ne puisse définir des Politiques qui gouvernent plus avant ce Périmètre que via le Processus de Gouvernance du Sous-Cercle.",
        "accountabilities": "Affecter et retirer des Rôles Définis les Partenaires et autre Personne.
Nommer des Personnes pour servir comme Membres de Cercle du Sous-Cercle, et les retirer lorsque nécessaire.",
        "checklist": null,
        "skills": null,
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's"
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
| role_name | string  | Name of the role. |
| user_id | int  | Id of the user. |
| purpose | string  | Purpose of the role. |
| domain | string  | Domain of the role. |
| accountabilities | string  | Accountability of the role. |
| checklist | string  | Checklist of the role. |
| skills | string  | Skills for the role. |
| circle_id | string  | Name of the circle's role. |

#### Example
```json
{
	"role_name": "1er lien",
        "user_id": 952243,
        "purpose": "Le 1er Lien hérite de la Mission du Sous-Cercle définie par son Super-Cercle.",
        "domain": "Le 1er Lien hérite de toute portion du Périmètre de l’ensemble du Sous-Cercle, comme définie par son Super-Cercle, qui n’a pas encore été déléguée via le Processus de Gouvernance à un Rôle du Sous-Cercle ; à condition toutefois, que le 1er Lien ne puisse définir des Politiques qui gouvernent plus avant ce Périmètre que via le Processus de Gouvernance du Sous-Cercle.",
        "accountabilities": "Affecter et retirer des Rôles Définis les Partenaires et autre Personne.
Nommer des Personnes pour servir comme Membres de Cercle du Sous-Cercle, et les retirer lorsque nécessaire.",
        "checklist": null,
        "skills": null,
        "circle_id": 2
}
```
#### Response 
```json
{
	"role_id": 5,
        "user_id": 952243,
	"role_name": "1er lien",
        "purpose": "Le 1er Lien hérite de la Mission du Sous-Cercle définie par son Super-Cercle.",
        "domain": "Le 1er Lien hérite de toute portion du Périmètre de l’ensemble du Sous-Cercle, comme définie par son Super-Cercle, qui n’a pas encore été déléguée via le Processus de Gouvernance à un Rôle du Sous-Cercle ; à condition toutefois, que le 1er Lien ne puisse définir des Politiques qui gouvernent plus avant ce Périmètre que via le Processus de Gouvernance du Sous-Cercle.",
        "accountabilities": "Affecter et retirer des Rôles Définis les Partenaires et autre Personne.
Nommer des Personnes pour servir comme Membres de Cercle du Sous-Cercle, et les retirer lorsque nécessaire.",
        "checklist": null,
        "skills": null,
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's"
	}
}
```
***
#### Roles - Delete a single role 
![delete](https://i.imgur.com/K6P14hF.png)

_Delete a single role from Kozea :_

`/roles/:role_id`

***
***
### Reports
#### Reports - List reports
![get](https://i.imgur.com/19sGqFi.png)

_List all reports from Kozea :_

`/circles/:circle_id/reports`

#### Parameters 

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| circle | array of strings  | Name, id associate to circle. |
| type | string |  Indicates the type of the meeting. Can be either `GOUVERNANCE` or `TRIAGE`. |
| created_at | string  | This is a timestamp in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ` |
#### Response 

```json
[{
	"report_id": 10,
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's"
	},
	"type": "GOUVERNANCE",
	"created_at": "2017-02-27T14:42:46Z",
	"content": ""
}]
```
***
#### Reports - Get a single report
![get](https://i.imgur.com/19sGqFi.png)

_Get a single report from Kozea :_

`/circles/:circle_id/reports/:report_id`

#### Response 

```json
{
	"report_id": 10,
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's"
	},
	"type": "GOUVERNANCE",
	"created_at": "2017-02-27T14:42:46Z",
	"content": ""
}
```
***
#### Reports - Update a single report
![put](https://i.imgur.com/LrJWD3J.png)

_Update a single report from Kozea :_

`/circles/:circle_id/reports/:report_id`

#### Inputs 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| content |  string  |  The content of the report. |
| type |  string  |  The type of the meeting. |
| circle_id | int |  The id of the circle. |

#### Example
```json
{
	"content": "Architecture Backoffice",
        "type": "GOUVERNANCE",
        "circle_id": 2
}
```
#### Response 
```json
{
	"report_id": 10,
	"circle": {
		"circle_id": 2,
		"circle_name": "DevOp's"
	},
	"type": "GOUVERNANCE",
	"created_at": "2017-02-27T14:42:46Z",
	"content": "Architecture Backoffice"
}
```
***
#### Reports - Create a single report
![post](https://i.imgur.com/NtGNajW.png)

_Create a single report for Kozea :_

`/circles/:circle_id/reports`

#### Parameters 

 Name  | Type | Description |
| ------------- | ------------- | ------------- |
| circle | array of strings  | Name, id associate to circle. |
| type | string |  Indicates the type of the meeting. Can be either `GOUVERNANCE` or `TRIAGE`. |
| created_at | string  | This is a timestamp in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ` |
| content |  string  |  The content of the report. |

#### Example
```json
{
	"type": "GOUVERNANCE",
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
	},
	"type": "GOUVERNANCE",
	"created_at": "2017-02-27T14:42:46Z",
	"content": "Architecture Backoffice"
}
```
***
#### Reports - Delete a single report 
![delete](https://i.imgur.com/K6P14hF.png)

_Delete a single report from Kozea :_

`/circles/:circle_id/reports/:report_id`
***
***