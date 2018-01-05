:octocat: **This describes the resources that make up the Gibolt API.** :octocat:

All API access from the https://giboltapi.kozea.fr. All data is sent and received as JSON.

## GitHub related routes

* ### [Repositories](The-Gibolt-API#repositories-1)
  * #### [List repositories](The-Gibolt-API#repositories---list-repositories)
  * #### [Get a single repository](The-Gibolt-API#repositories---get-a-single-repository)
* ### [Milestones](The-Gibolt-API#milestones-1)
  * #### [List milestones](The-Gibolt-API#milestones---list-milestones)
  * #### [Get a single milestone](The-Gibolt-API#milestones---get-a-single-milestone)
  * #### [Update a single milestone](The-Gibolt-API#milestones---update-a-single-milestone)
  * #### [Create a single milestone](The-Gibolt-API#milestones---create-a-single-milestone)
* ### [Tickets](The-Gibolt-API#tickets-1)
  * #### [List tickets](The-Gibolt-API#tickets---list-tickets)
  * #### [Get a single ticket](The-Gibolt-API#tickets---get-a-single-ticket)
  * #### [Update a single ticket](The-Gibolt-API#tickets---update-a-single-ticket)
  * #### [Create a single ticket](The-Gibolt-API#tickets---create-a-single-ticket)
* ### [Comments](The-Gibolt-API#comments-1)
  * #### [List ticket's comments](The-Gibolt-API#comments---list-tickets-comments)
  * #### [Get a single ticket's comments](The-Gibolt-API#comments---get-a-single-tickets-comments)
  * #### [Update a single comment](The-Gibolt-API#comments---update-a-single-comment)
  * #### [Create a single comment](The-Gibolt-API#comments---create-a-single-comment)
  * #### [Delete a single comment](The-Gibolt-API#comments---delete-a-single-comment)
* ### [Labels](The-Gibolt-API#labels-1)
  * #### [List labels](The-Gibolt-API#labels---list-labels)
  * #### [Get a single label](The-Gibolt-API#labels---get-a-single-label)
  * #### [Update a single label](The-Gibolt-API#labels---update-a-single-label)
  * #### [Create a single label](The-Gibolt-API#labels---create-a-single-label)
  * #### [Delete a single label](The-Gibolt-API#labels---delete-a-single-label)
* ### [Users](The-Gibolt-API#users-1)
  * #### [Get authenticated user](The-Gibolt-API#user---get-authenticated-user)
  * #### [List users](The-Gibolt-API#users---list-users)
  * #### [Get a single user](The-Gibolt-API#users---get-a-single-user)

## Holacracy related routes

* ### [Circles](The-Gibolt-API#circles-1)
  * #### [List circles](The-Gibolt-API#circles---list-circles)
  * #### [Get a single circle](The-Gibolt-API#circles---get-a-single-circle)
  * #### [Update a single circle](The-Gibolt-API#circles---update-a-single-circle)
  * #### [Create a single circle](The-Gibolt-API#circles---create-a-single-circle)
  * #### [Delete a single circle](The-Gibolt-API#circles---delete-a-single-circle)
* ### [Roles](The-Gibolt-API#roles-1)
  * #### [List roles](The-Gibolt-API#roles---list-roles)
  * #### [Get a single role](The-Gibolt-API#roles---get-a-single-role)
  * #### [Update a single role](The-Gibolt-API#roles---update-a-single-role)
  * #### [Create a single role](The-Gibolt-API#roles---create-a-single-role)
  * #### [Delete a single role](The-Gibolt-API#roles---delete-a-single-role)
* ### [Reports](The-Gibolt-API#reports-1)
  * #### [List reports](The-Gibolt-API#reports---list-reports)
  * #### [Get a single report](The-Gibolt-API#reports---get-a-single-report)
  * #### [Update a single report](The-Gibolt-API#reports---update-a-single-report)
  * #### [Create a single report](The-Gibolt-API#reports---create-a-single-report)
  * #### [Delete a single report](The-Gibolt-API#reports---delete-a-single-report)

---

---

### Repositories

#### Repositories - List repositories

![get](https://i.imgur.com/19sGqFi.png)

_List all repositories from Kozea :_

`/api/repos`

#### Response

```json
{
  "primary_keys": ["repo_name"],
  "occurences": 105,
  "objects": [
    {
      "repo_id": 33362563,
      "repo_name": "gibolt",
      "description": "Git for Usain Bolt"
    }
  ]
}
```

---

#### Repositories - Get a single repository

![get](https://i.imgur.com/19sGqFi.png)

_Get a single repository from Kozea :_

`/api/repos/:repo_name`

#### Response

```json
{
  "primary_keys": ["repo_name"],
  "occurences": 1,
  "objects": [
    {
      "repo_id": 33362563,
      "repo_name": "gibolt",
      "description": "Git for Usain Bolt"
    }
  ]
}
```

---

---

### Milestones

#### Milestones - List milestones

![get](https://i.imgur.com/19sGqFi.png)

_List all milestones from a repository :_

`/api/repos/:repo_name/milestones`

#### Parameters

| Name  | Type   | Description                                                                                                |
| ----- | ------ | ---------------------------------------------------------------------------------------------------------- |
| state | string | Indicates the state of the milestones to return. Can be either `open`, `closed`, or `all`. Default: `open` |
| sort  | string | What to sort results by. Can be either `created`, `updated`, `comments`. Default: `created`                |

#### Response

```json
{
  "primary_keys": ["milestone_number", "repo_name"],
  "occurences": 1,
  "objects": [
    {
      "closed_at": null,
      "closed_issues": 6,
      "description": "",
      "due_on": "2017-08-31T07:00:00Z",
      "repo_name": "Gibolt",
      "milestone_id": 2238860,
      "milestone_number": 5,
      "milestone_title":
        "Une version permettant de gérer certains concepts de l'holacratie est en production",
      "open_issues": 7,
      "state": "open",
      "updated_at": "2017-05-22T10:02:57Z"
    }
  ]
}
```

---

#### Milestones - Get a single milestone

![get](https://i.imgur.com/19sGqFi.png)

_Get a single milestone from Kozea :_

`/api/repos/:repo_name/milestones/:milestone_number`

#### Response

```json
{
  "primary_keys": ["milestone_number", "repo_name"],
  "occurences": 1,
  "objects": [
    {
      "closed_at": null,
      "closed_issues": 6,
      "description": "",
      "due_on": "2017-08-31T07:00:00Z",
      "repo_name": "Gibolt",
      "milestone_id": 2238860,
      "milestone_number": 5,
      "milestone_title":
        "Une version permettant de gérer certains concepts de l'holacratie est en production",
      "open_issues": 7,
      "state": "open",
      "updated_at": "2017-05-22T10:02:57Z"
    }
  ]
}
```

---

#### Milestones - Update a single milestone

![put](https://i.imgur.com/LrJWD3J.png)

_Update a single milestone from Kozea :_

`/api/repos/:repo_name/milestones/:milestone_number`

#### Inputs

| Name            | Type   | Description                                                                           |
| --------------- | ------ | ------------------------------------------------------------------------------------- |
| milestone_title | string | The title of the milestone.                                                           |
| state           | string | The state of the milestone. Either open or closed. Default: open                      |
| description     | string | A description of the milestone.                                                       |
| due_on          | string | The milestone due date. This is a timestamp in ISO 8601 format: YYYY-MM-DDTHH:MM:SSZ. |

#### Example

```json
{
  "milestone_id": 2238860,
  "milestone_title":
    "Une version permettant de gérer certains concepts de l'holacratie est en production",
  "description": "",
  "state": "open",
  "due_on": "2017-04-30T07:00:00Z"
}
```

#### Response

```json
{
  "primary_keys": ["milestone_number", "repo_name"],
  "occurences": 1,
  "objects": [
    {
      "closed_at": null,
      "closed_issues": 6,
      "description": "",
      "due_on": "2017-08-31T07:00:00Z",
      "repo_name": "Gibolt",
      "milestone_id": 2238860,
      "milestone_number": 5,
      "milestone_title":
        "Une version permettant de gérer certains concepts de l'holacratie est en production",
      "open_issues": 7,
      "state": "open",
      "updated_at": "2017-05-22T10:02:57Z"
    }
  ]
}
```

#### Milestones - Create a single milestone

![post](https://i.imgur.com/NtGNajW.png)

_Create a single milestone for Kozea :_

`/api/repos/:repo_name/milestones`

#### Parameters

| Name            | Type   | Description                                                                           |
| --------------- | ------ | ------------------------------------------------------------------------------------- |
| milestone_title | string | The title of the milestone.                                                           |
| state           | string | The state of the milestone. Either open or closed. Default: open                      |
| description     | string | A description of the milestone.                                                       |
| due_on          | string | The milestone due date. This is a timestamp in ISO 8601 format: YYYY-MM-DDTHH:MM:SSZ. |

#### Example

```json
{
  "milestone_title":
    "Une version permettant de gérer certains concepts de l'holacratie est en production",
  "description": "",
  "state": "open",
  "due_on": "2017-04-30T07:00:00Z"
}
```

#### Response

```json
{
  "primary_keys": ["milestone_number", "repo_name"],
  "occurences": 1,
  "objects": [
    {
      "closed_at": null,
      "closed_issues": 6,
      "description": "",
      "due_on": "2017-08-31T07:00:00Z",
      "repo_name": "Gibolt",
      "milestone_id": 2238860,
      "milestone_number": 5,
      "milestone_title":
        "Une version permettant de gérer certains concepts de l'holacratie est en production",
      "open_issues": 7,
      "state": "open",
      "updated_at": "2017-05-22T10:02:57Z"
    }
  ]
}
```

---

---

### Tickets

#### Tickets - List tickets

![get](https://i.imgur.com/19sGqFi.png)

_List all tickets for the authenticated user from Kozea :_

`/api/tickets`

#### Parameters

| Name      | Type   | Description                                                                                                                                                                                                                                                                  |
| --------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| filter    | string | Indicates which sorts of issues to return. Can be one of: <ul><li>`assigned`: Issues assigned to you</li><li>`created`: Issues created by you</li><li>`all`: All issues the authenticated user can see, regardless of participation or creation</li></ul>Default: `assigned` | See the list | from the first column |
| state     | string | Indicates the state of the issues to return. Can be either `open`, `closed`, or `all`. Default: `open`                                                                                                                                                                       |
| creator   | string | The user that created the issue                                                                                                                                                                                                                                              |
| mentioned | string | A user that's mentioned in the issue                                                                                                                                                                                                                                         |
| labels    | string | A list of comma separated label names. Example: Urgent, Dévops                                                                                                                                                                                                               |
| sort      | string | What to sort results by. Can be either `created`, `updated`, `comments`. Default: `created`                                                                                                                                                                                  |
| since     | string | Only issues updated at or after this time are returned. This is a timestamp in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ`                                                                                                                                                       |
| repo      | string | A list of comma separated repo names. Example: gibolt, hydra                                                                                                                                                                                                                 |

#### Response

```json
{
	"primary_keys": [
	    "ticket_number",
	    "repo_name"
	],
	"occurences": 3,
	"objects": [{
		"assignees": [{
				"user_id": 25310926,
                                "user_name": "MaellePnt",
                                "avatar_url": "http...."
			},
			{
				"user_id": 27198899,
                                "user_name": "Romlie",
                                "avatar_url": "http...."
			}
		],
		"body": "",
		"closed_at": null,
		"labels": [{
				"label_id": 514462139
			},
			{
				"label_id": 514462112
			}
		],
		"milestone_id": 2238860,
                "milestone_title": "Une version permettant de gérer certains concepts de l'holacratie est en production"
		"repo_name": "gibolt",
                "html_url": "https://github.com/Kozea/gibolt/issues/52",
		"state": "open",
		"ticket_id": 229043027,
		"ticket_number": 52,
		"ticket_title": "Le modèle de la base de données est réalisé",
		"updated_at": "2017-05-18T12:04:28Z",
		"user": {
			"user_name": "Romlie",
			"user_id": 952243
		}
	}]
}
```

---

#### Tickets - Get a single ticket

![get](https://i.imgur.com/19sGqFi.png)

_Get a single ticket for a repository from Kozea :_

`/api/repos/:repo_name/tickets/:ticket_number`

#### Response

```json
{
	"primary_keys": [
	    "ticket_number",
	    "repo_name"
	],
	"occurences": 1,
	"objects": [{
		"assignees": [{
				"user_id": 25310926,
                                "user_name": "MaellePnt",
                                "avatar_url": "http...."
			},
			{
				"user_id": 27198899,
                                "user_name": "Romlie",
                                "avatar_url": "http...."
			}
		],
		"body": "",
		"closed_at": null,
		"labels": [{
				"label_id": 514462139
			},
			{
				"label_id": 514462112
			}
		],
		"milestone_id": 2238860,
                "milestone_title": "Une version permettant de gérer certains concepts de l'holacratie est en production"
		"repo_name": "gibolt",
		"state": "open",
		"ticket_id": 229043027,
		"ticket_number": 52,
		"ticket_title": "Le modèle de la base de données est réalisé",
                "html_url": "https://github.com/Kozea/gibolt/issues/52",
		"updated_at": "2017-05-18T12:04:28Z",
		"user": {
			"user_name": "Romlie",
			"user_id": 952243
		}
	}]
}
```

---

#### Tickets - Update a single ticket

![put](https://i.imgur.com/LrJWD3J.png)

_Update a single ticket from Kozea :_

`/api/repos/:repo_name/tickets/:ticket_number`

#### Inputs

| Name             | Type             | Description                                                                                                                                                                         |
| ---------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ticket_title     | string           | The title of the issue.                                                                                                                                                             |
| body             | string           | The contents of the issue..                                                                                                                                                         |
| state            | string           | State of the issue. Either open or closed.                                                                                                                                          |
| milestone_number | integer          | The number of the milestone to associate this issue with.                                                                                                                           |
| labels           | array of strings | Labels to associate with this issue. Pass one or more Labels to replace the set of Labels on this Issue. Send an empty array ([]) to clear all Labels from the Issue. .             |
| assignees        | array of strings | Names for Users to assign to this issue. Pass one or more user names to replace the set of assignees on this Issue. Send an empty array ([]) to clear all assignees from the Issue. |

#### Example

```json
{
  "ticket_title": "L'API est codée",
  "body": "",
  "milestone_number": 5,
  "assignees": ["Romlie", "MaellePnt"],
  "state": "open",
  "labels": ["Dévops", "Urgent"]
}
```

#### Response

```json
{
	"primary_keys": [
	    "ticket_number",
	    "repo_name"
	],
	"occurences": 1,
	"objects": [{
		"assignees": [{
				"user_id": 25310926,
                                "user_name": "Romlie",
                                "avatar_url": "http...."
			}
		],
		"body": "",
		"closed_at": null,
		"labels": [{
				"label_id": 514462139
			},
			{
				"label_id": 514462112
			}
		],
		"milestone_id": 2238860,
                "milestone_title": "Une version permettant de gérer certains concepts de l'holacratie est en production"
		"repo_name": "gibolt",
		"state": "open",
		"ticket_id": 229043027,
		"ticket_number": 52,
		"ticket_title": "L'API est codée",
                "html_url": "https://github.com/Kozea/gibolt/issues/52",
		"updated_at": "2017-05-18T12:04:28Z",
		"user": {
			"user_name": "Romlie",
			"user_id": 952243
		}
	}]
}
```

---

#### Tickets - Create a single ticket

![post](https://i.imgur.com/NtGNajW.png)

_Create a single ticket for Kozea :_

`/api/repos/:repo_name/tickets`

#### Parameters

| Name             | Type             | Description                                                                                                                                                                         |
| ---------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ticket_title     | string           | **Required**. The title of the issue.                                                                                                                                               |
| body             | string           | The contents of the issue..                                                                                                                                                         |
| state            | string           | State of the issue. Either open or closed.                                                                                                                                          |
| milestone_number | integer          | The number of the milestone to associate this issue with.                                                                                                                           |
| labels           | array of strings | Labels to associate with this issue. Pass one or more Labels to replace the set of Labels on this Issue. Send an empty array ([]) to clear all Labels from the Issue. .             |
| assignees        | array of strings | Names for Users to assign to this issue. Pass one or more user names to replace the set of assignees on this Issue. Send an empty array ([]) to clear all assignees from the Issue. |

#### Example

```json
{
  "ticket_title": "L'API est codée",
  "body": "",
  "milestone_number": 5,
  "assignees": ["Romlie"],
  "state": "open",
  "labels": ["Dévops", "Urgent"]
}
```

#### Response

```json
{
	"primary_keys": [
	    "ticket_number",
	    "repo_name"
    ],
	"occurences": 1,
	"objects": [{
		"assignees": [{
				"user_id": 25310926,
                                "user_name": "Romlie",
                                "avatar_url": "http...."
			}
		],
		"body": "",
		"closed_at": null,
		"labels": [{
				"label_id": 514462139
			},
			{
				"label_id": 514462112
			}
		],
		"milestone_id": 2238860,
                "milestone_title": "Une version permettant de gérer certains concepts de l'holacratie est en production"
		"repo_name": "gibolt",
		"state": "open",
		"ticket_id": 229043027,
		"ticket_number": 52,
		"ticket_title": "L'API est codée",
                "html_url": "https://github.com/Kozea/gibolt/issues/52",
		"updated_at": "2017-05-18T12:04:28Z",
		"user": {
			"user_name": "Romlie",
			"user_id": 952243
		}
	}]
}
```

---

---

### Comments

#### Comments - List ticket's comments

![get](https://i.imgur.com/19sGqFi.png)

_List all comments from a ticket :_

`/api/repos/:repo_name/tickets/:ticket_number/comments`

#### Response

```json
{
  "primary_keys": ["comment_id", "repo_name"],
  "occurences": 1,
  "objects": [
    {
      "body":
        "\r\n![database_diagram](https://cloud.githubusercontent.com/assets/25310926/26201267/70d1637c-3bd2-11e7-9edc-417241e3f572.png)\r\n\r\n\r\n",
      "comment_id": 302079284,
      "created_at": "2017-05-17T12:47:58Z",
      "repo_name": "Gibolt",
      "ticket_number": "52",
      "updtated_at": "2017-05-18T12:04:28Z",
      "user": {
        "avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
        "user_id": 25310926
      }
    }
  ]
}
```

---

#### Comments - Get a single ticket's comments

![get](https://i.imgur.com/19sGqFi.png)

_Get a single comments from a repository :_

`/api/repos/:repo_name/tickets/comments/:comment_id`

#### Response

```json
{
  "primary_keys": ["comment_id", "repo_name"],
  "occurences": 1,
  "objects": [
    {
      "body":
        "\r\n![database_diagram](https://cloud.githubusercontent.com/assets/25310926/26201267/70d1637c-3bd2-11e7-9edc-417241e3f572.png)\r\n\r\n\r\n",
      "comment_id": 302079284,
      "created_at": "2017-05-17T12:47:58Z",
      "repo_name": "Gibolt",
      "ticket_number": "52",
      "updtated_at": "2017-05-18T12:04:28Z",
      "user": {
        "avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
        "user_id": 25310926
      }
    }
  ]
}
```

---

#### Comments - Update a single comment

![put](https://i.imgur.com/LrJWD3J.png)

_Update a single comment for a ticket from Kozea :_

`/api/repos/:repo_name/tickets/comments/:comment_id`

#### Parameters

| Name | Type   | Description                           |
| ---- | ------ | ------------------------------------- |
| body | string | **Required** The body of the comment. |

#### Example

```json
{
  "body": "comment"
}
```

#### Response

```json
{
  "primary_keys": ["comment_id", "repo_name"],
  "occurences": 1,
  "objects": [
    {
      "body": "comment",
      "comment_id": 302079284,
      "created_at": "2017-05-17T12:47:58Z",
      "repo_name": "Gibolt",
      "ticket_number": "52",
      "updtated_at": "2017-05-18T12:04:28Z",
      "user": {
        "avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
        "user_id": 25310926
      }
    }
  ]
}
```

---

#### Comments - Create a single comment

![post](https://i.imgur.com/NtGNajW.png)

_Create a comment for a ticket from Kozea :_

`/api/repos/:repo_name/tickets/:ticket_number/comments`

#### Inputs

| Name | Type   | Description                           |
| ---- | ------ | ------------------------------------- |
| body | string | **Required** The body of the comment. |

#### Example

```json
{
  "body": "comment"
}
```

#### Response

```json
{
  "primary_keys": ["comment_id", "repo_name"],
  "occurences": 1,
  "objects": [
    {
      "body": "comment",
      "comment_id": 302079284,
      "created_at": "2017-05-17T12:47:58Z",
      "repo_name": "Gibolt",
      "ticket_number": "52",
      "updtated_at": "2017-05-18T12:04:28Z",
      "user": {
        "avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
        "user_id": 25310926
      }
    }
  ]
}
```

---

#### Comments - Delete a single comment

![delete](https://i.imgur.com/K6P14hF.png)

_Delete a single comment from Kozea :_

`/api/repos/:repo_name/tickets/comments/:comment_id`

#### Response

```json
{
  "primary_keys": ["comment_id", "repo_name"],
  "occurences": 1,
  "objects": [
    {
      "body": "comment",
      "comment_id": 302079284,
      "created_at": "2017-05-17T12:47:58Z",
      "repo_name": "Gibolt",
      "ticket_number": "52",
      "updtated_at": "2017-05-18T12:04:28Z",
      "user": {
        "avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
        "user_id": 25310926
      }
    }
  ]
}
```

---

---

### Labels

#### Labels - List labels

![get](https://i.imgur.com/19sGqFi.png)

_List all labels from a milestone :_

`/api/repos/:repo_name/milestones/:milestone_number/labels`

#### Response

```json
{
  "primary_keys": ["label_name", "repo_name"],
  "occurences": 5,
  "objects": [
    {
      "repo_name": "Gibolt",
      "color": "f1c40f",
      "label_id": 514462113,
      "label_name": "Bientôt"
    }
  ]
}
```

---

#### Labels - Get a single label

![get](https://i.imgur.com/19sGqFi.png)

_Get a single label from a milestone :_

`/api/repos/:repo_name/labels/:label_name`

#### Response

```json
{
  "primary_keys": ["label_name", "repo_name"],
  "occurences": 1,
  "objects": [
    {
      "repo_name": "Gibolt",
      "color": "f1c40f",
      "label_id": 514462113,
      "label_name": "Bientôt"
    }
  ]
}
```

---

#### Labels - Update a single label

![put](https://i.imgur.com/LrJWD3J.png)

_Update a single label from Kozea :_

`/api/repos/:repo_name/labels/:label_name`

#### Inputs

| Name       | Type   | Description                                                           |
| ---------- | ------ | --------------------------------------------------------------------- |
| label_name | string | The name of the label.                                                |
| state      | string | A 6 character hex code, without the leading #, identifying the color. |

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
  "primary_keys": ["label_name", "repo_name"],
  "occurences": 1,
  "objects": [
    {
      "repo_name": "Gibolt",
      "color": "f1c40f",
      "label_id": 514462113,
      "label_name": "Bientôt"
    }
  ]
}
```

---

#### Labels - Create a single label

![post](https://i.imgur.com/NtGNajW.png)

_Create a label from Kozea :_

`/api/repos/:repo_name/labels`

#### Parameters

| Name       | Type   | Description                                                                         |
| ---------- | ------ | ----------------------------------------------------------------------------------- |
| label_name | string | **Required**. The name of the label.                                                |
| color      | string | **Required**. A 6 character hex code, without the leading #, identifying the color. |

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
  "primary_keys": ["label_name", "repo_name"],
  "occurences": 1,
  "objects": [
    {
      "repo_name": "Gibolt",
      "color": "f1c40f",
      "label_id": 514462113,
      "label_name": "Bientôt"
    }
  ]
}
```

---

#### Labels - Delete a single label

![delete](https://i.imgur.com/K6P14hF.png)

_Delete a single label from Kozea :_

`/api/repos/:repo_name/labels/:label_name`

#### Response

```json
{
  "primary_keys": ["label_name", "repo_name"],
  "occurences": 1,
  "objects": [
    {
      "repo_name": "Gibolt",
      "color": "f1c40f",
      "label_id": 514462113,
      "label_name": "Bientôt"
    }
  ]
}
```

---

---

### Users

#### User - Get authenticated user

![get](https://i.imgur.com/19sGqFi.png)

_Get the authenticated user :_

`/api/user`

#### Response

```json
{
  "login": "octocat",
  "id": 1,
  "avatar_url": "https://github.com/images/error/octocat_happy.gif",
  "gravatar_id": "",
  "url": "https://api.github.com/users/octocat",
  "html_url": "https://github.com/octocat",
  "followers_url": "https://api.github.com/users/octocat/followers",
  "following_url":
    "https://api.github.com/users/octocat/following{/other_user}",
  "gists_url": "https://api.github.com/users/octocat/gists{/gist_id}",
  "starred_url": "https://api.github.com/users/octocat/starred{/owner}{/repo}",
  "subscriptions_url": "https://api.github.com/users/octocat/subscriptions",
  "organizations_url": "https://api.github.com/users/octocat/orgs",
  "repos_url": "https://api.github.com/users/octocat/repos",
  "events_url": "https://api.github.com/users/octocat/events{/privacy}",
  "received_events_url": "https://api.github.com/users/octocat/received_events",
  "type": "User",
  "site_admin": false,
  "name": "monalisa octocat",
  "company": "GitHub",
  "blog": "https://github.com/blog",
  "location": "San Francisco",
  "email": "octocat@github.com",
  "hireable": false,
  "bio": "There once was...",
  "public_repos": 2,
  "public_gists": 1,
  "followers": 20,
  "following": 0,
  "created_at": "2008-01-14T04:33:35Z",
  "updated_at": "2008-01-14T04:33:35Z",
  "total_private_repos": 100,
  "owned_private_repos": 100,
  "private_gists": 81,
  "disk_usage": 10000,
  "collaborators": 8,
  "two_factor_authentication": true,
  "plan": {
    "name": "Medium",
    "space": 400,
    "private_repos": 20,
    "collaborators": 0
  }
}
```

---

#### Users - List users

![get](https://i.imgur.com/19sGqFi.png)

_List all users from Kozea :_

`/api/users`

#### Response

```json
{
  "primary_keys": ["user_name"],
  "occurences": 56,
  "objects": [
    {
      "avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
      "user_id": 25310926,
      "user_name": "Romlie"
    }
  ]
}
```

---

#### Users - Get a single user

![get](https://i.imgur.com/19sGqFi.png)

_Get a single user from Kozea :_

`/api/users/:user_name`

#### Response

```json
{
  "primary_keys": ["user_name"],
  "occurences": 1,
  "objects": [
    {
      "avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
      "user_id": 25310926,
      "user_name": "Romlie"
    }
  ]
}
```

---

---

### Circles

#### Circles - List circles

![get](https://i.imgur.com/19sGqFi.png)

_List all circles from Kozea :_

`/api/circles`

#### Parameters

| Name                    | Type             | Description                   |
| ----------------------- | ---------------- | ----------------------------- |
| circle_purpose          | string           | Purpose of the circle.        |
| circle_domain           | string           | Domain of the circle.         |
| circle_accountabilities | string           | Accountability of the circle. |
| roles                   | array of strings | Id associate to roles.        |

#### Response

```json
{
  "primary_keys": ["circle_id"],
  "occurences": 1,
  "objects": [
    {
      "circle_id": 1,
      "circle_name": "devops",
      "circle_purpose": "purpose",
      "circle_domain": "domain",
      "circle_accountabilities": "accoutabilitruc",
      "roles": [
        {
          "role_id": 1
        },
        {
          "role_id": 2
        },
        {
          "role_id": 3
        }
      ]
    }
  ]
}
```

---

#### Circles - Get a single circle

![get](https://i.imgur.com/19sGqFi.png)

_Get a single circle from Kozea :_

`/circles/:circle_id`

#### Response

```json
{
  "primary_keys": ["circle_id"],
  "objects": [
    {
      "circle_id": 1,
      "circle_name": "devops",
      "circle_purpose": "purpose",
      "circle_domain": "domain",
      "circle_accountabilities": "accoutabilities",
      "roles": [
        {
          "role_id": 1
        },
        {
          "role_id": 2
        },
        {
          "role_id": 3
        }
      ]
    }
  ],
  "occurences": 1
}
```

---

#### Circles - Update a single circle

![put](https://i.imgur.com/LrJWD3J.png)

_Update a single circle from Kozea :_

`/circles/:circle_id`

#### Inputs

| Name                    | Type             | Description                   |
| ----------------------- | ---------------- | ----------------------------- |
| circle_name             | string           | Name of the circle.           |
| circle_purpose          | string           | Purpose of the circle.        |
| circle_domain           | string           | Domain of the circle.         |
| circle_accountabilities | string           | Accountability of the circle. |
| role_id                 | array of strings | Id associate to role.         |

#### Example

```json
{
  "circle_name": "DevOp's",
  "circle_purpose":
    "Apporter les solutions techniques aux problèmes qu’on peut nous proposer.",
  "circle_domain": "Support informatique interne.",
  "circle_accountabilities": "Fournir : Assistance à l’outil informatique.",
  "roles": [
    {
      "role_id": 5
    }
  ]
}
```

#### Response

```json
{
  "primary_keys": ["circle_id"],
  "objects": [
    {
      "circle_id": 1,
      "circle_name": "DevOp's",
      "circle_purpose":
        "Apporter les solutions techniques aux problèmes qu’on peut nous proposer.",
      "circle_domain": "Support informatique interne.",
      "circle_accountabilities": "Fournir : Assistance à l’outil informatique.",
      "roles": [
        {
          "role_id": 5
        }
      ]
    }
  ],
  "occurences": 1
}
```

---

#### Circles - Create a single circle

![post](https://i.imgur.com/NtGNajW.png)

_Create a single circle for Kozea :_

`/api/circles`

#### Parameters

| Name                    | Type             | Description                   |
| ----------------------- | ---------------- | ----------------------------- |
| circle_name             | string           | Name of the circle.           |
| circle_purpose          | string           | Purpose of the circle.        |
| circle_domain           | string           | Domain of the circle.         |
| circle_accountabilities | string           | Accountability of the circle. |
| role_id                 | array of strings | Id associate to role.         |

#### Example

```json
{
  "circle_name": "DevOp's",
  "circle_purpose":
    "Apporter les solutions techniques aux problèmes qu’on peut nous proposer.",
  "circle_domain": "Support informatique interne",
  "circle_accountabilities": "Fournir : Assistance à l’outil informatique.",
  "roles": [
    {
      "role_id": 5
    }
  ]
}
```

#### Response

```json
{
  "primary_keys": ["circle_id"],
  "objects": [
    {
      "circle_id": 1,
      "circle_name": "DevOp's",
      "circle_purpose":
        "Apporter les solutions techniques aux problèmes qu’on peut nous proposer.",
      "circle_domain": "Support informatique interne.",
      "circle_accountabilities": "Fournir : Assistance à l’outil informatique.",
      "roles": [
        {
          "role_id": 5
        }
      ]
    }
  ],
  "occurences": 1
}
```

---

#### Circles - Delete a single circle

![delete](https://i.imgur.com/K6P14hF.png)

_Delete a single circle from Kozea :_

`/api/circles/:circle_id`

#### Response

```json
{
  "primary_keys": ["circle_id"],
  "objects": [
    {
      "circle_id": 1,
      "circle_name": "devops2",
      "circle_purpose": "purpose2",
      "circle_domain": "domain2",
      "circle_accountabilities": "accountabilitititititites",
      "roles": [
        {
          "role_id": 1
        },
        {
          "role_id": 2
        },
        {
          "role_id": 3
        }
      ]
    }
  ],
  "occurences": 1
}
```

---

---

### Roles

#### Roles - List roles

![get](https://i.imgur.com/19sGqFi.png)

_List all roles from Kozea :_

`/api/roles`

#### Parameters

| Name                  | Type   | Description                 |
| --------------------- | ------ | --------------------------- |
| user_id               | int    | Id associate to the user.   |
| role_purpose          | string | Purpose of the role.        |
| role_domain           | string | Domain of the role.         |
| role_accountabilities | string | Accountability of the role. |
| role_checklist        | string | Checklist of the role.      |

#### Response

```json
{
  "primary_keys": ["role_id"],
  "occurences": 4,
  "objects": [
    {
      "role_id": 1,
      "user_id": 1057114,
      "circle_id": null,
      "role_name": "Développeur",
      "role_purpose": "purpose",
      "role_domain": "domain",
      "role_accountabilities": "accoutabilitruc",
      "role_checklist": "checklist"
    }
  ]
}
```

---

#### Roles - Get a single role

![get](https://i.imgur.com/19sGqFi.png)

_Get a single role from Kozea :_

`/api/roles/:role_id`

#### Response

```json
{
  "primary_keys": ["role_id"],
  "objects": [
    {
      "role_id": 1,
      "user_id": 1057114,
      "circle_id": null,
      "role_name": "Développeur",
      "role_purpose": "purpose",
      "role_domain": "domain",
      "role_accountabilities": "accoutabilitruc",
      "role_checklist": "checklist"
    }
  ],
  "occurences": 1
}
```

---

#### Roles - Update a single role

![put](https://i.imgur.com/LrJWD3J.png)

_Update a single role from Kozea :_

`/api/roles/:role_id`

#### Inputs

| Name                  | Type   | Description                 |
| --------------------- | ------ | --------------------------- |
| role_name             | string | Name of the role.           |
| user_id               | int    | Id of the user.             |
| role_purpose          | string | Purpose of the role.        |
| role_domain           | string | Domain of the role.         |
| role_accountabilities | string | Accountability of the role. |
| role_checklist        | string | Checklist of the role.      |

#### Example

```json
{
  "role_name": "dev",
  "user_id": "25310926",
  "role_purpose": "purpose",
  "role_domain": "domain",
  "role_accountabilities": "accountabilities",
  "role_checklist": "checklist"
}
```

#### Response

```json
{
  "primary_keys": ["role_id"],
  "objects": [
    {
      "role_id": 1,
      "user_id": 25310926,
      "circle_id": null,
      "role_name": "dev",
      "role_purpose": "purpose",
      "role_domain": "domain",
      "role_accountabilities": "accountabilities",
      "role_checklist": "checklist"
    }
  ],
  "occurences": 1
}
```

---

#### Roles - Create a single role

![post](https://i.imgur.com/NtGNajW.png)

_Create a single role for Kozea :_

`/api/roles`

#### Parameters

| Name                  | Type   | Description                 |
| --------------------- | ------ | --------------------------- |
| role_name             | string | Name of the role.           |
| user_id               | int    | Id of the user.             |
| role_purpose          | string | Purpose of the role.        |
| role_domain           | string | Domain of the role.         |
| role_accountabilities | string | Accountability of the role. |
| role_checklist        | string | Checklist of the role.      |

#### Example

```json
{
  "role_name": "dev2",
  "user_id": "25310926",
  "role_purpose": "purpose",
  "role_domain": "domain",
  "role_accountabilities": "accountabilities",
  "role_checklist": "checklist"
}
```

#### Response

```json
{
  "primary_keys": ["role_id"],
  "objects": [
    {
      "role_id": 5,
      "user_id": 25310926,
      "circle_id": null,
      "role_name": "dev2",
      "role_purpose": "purpose",
      "role_domain": "domain",
      "role_accountabilities": "accountabilities",
      "role_checklist": "checklist"
    }
  ],
  "occurences": 1
}
```

---

#### Roles - Delete a single role

![delete](https://i.imgur.com/K6P14hF.png)

_Delete a single role from Kozea :_

`/api/roles/:role_id`

#### Response

```json
{
  "primary_keys": ["role_id"],
  "objects": [
    {
      "role_id": 1,
      "user_id": 25310926,
      "circle_id": null,
      "role_name": "dev",
      "role_purpose": "purpose",
      "role_domain": "domain",
      "role_accountabilities": "accountabilities",
      "role_checklist": "checklist"
    }
  ],
  "occurences": 1
}
```

---

---

### Reports

#### Reports - List reports

![get](https://i.imgur.com/19sGqFi.png)

_List all reports from Kozea :_

`/api/reports`

#### Parameters

| Name       | Type   | Description                                                                 |
| ---------- | ------ | --------------------------------------------------------------------------- |
| circle_id  | int    | Id associate to circle.                                                     |
| type       | string | Indicates the type of the meeting. Can be either `GOUVERNANCE` or `TRIAGE`. |
| created_at | string | This is a timestamp in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ`              |

#### Response

```json
{
  "primary_keys": ["report_id"],
  "occurences": 1,
  "objects": [
    {
      "report_id": 1,
      "circle_id": "1",
      "type": "Triage",
      "created_at": "2000-01-01T01:01:01"
    }
  ]
}
```

---

#### Reports - Get a single report

![get](https://i.imgur.com/19sGqFi.png)

_Get a single report from Kozea :_

`/api/reports/:report_id`

#### Response

```json
{
  "primary_keys": ["report_id"],
  "objects": [
    {
      "report_id": 1,
      "circle_id": "1",
      "type": "Triage",
      "created_at": "2000-01-01T01:01:01"
    }
  ],
  "occurences": 1
}
```

---

#### Reports - Update a single report

![put](https://i.imgur.com/LrJWD3J.png)

_Update a single report from Kozea :_

`/api/reports/:report_id`

#### Inputs

| Name      | Type   | Description              |
| --------- | ------ | ------------------------ |
| type      | string | The type of the meeting. |
| circle_id | int    | The id of the circle.    |

#### Example

```json
{
  "type": "triage",
  "circle_id": "1"
}
```

#### Response

```json
{
  "primary_keys": ["report_id"],
  "objects": [
    {
      "report_id": 1,
      "circle_id": "1",
      "type": "triage",
      "created_at": null
    }
  ],
  "occurences": 1
}
```

---

#### Reports - Create a single report

![post](https://i.imgur.com/NtGNajW.png)

_Create a single report for Kozea :_

`/api/reports`

#### Parameters

| Name       | Type   | Description                                                                 |
| ---------- | ------ | --------------------------------------------------------------------------- |
| circle_id  | int    | Id associate to the circle.                                                 |
| type       | string | Indicates the type of the meeting. Can be either `GOUVERNANCE` or `TRIAGE`. |
| created_at | string | This is a timestamp in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ`              |

#### Example

```json
{
  "type": "triage",
  "circle_id": "1"
}
```

#### Response

```json
{
  "primary_keys": ["report_id"],
  "objects": [
    {
      "report_id": 3,
      "circle_id": "1",
      "type": "triage",
      "created_at": null
    }
  ],
  "occurences": 1
}
```

---

#### Reports - Delete a single report

![delete](https://i.imgur.com/K6P14hF.png)

_Delete a single report from Kozea :_

`/api/reports/:report_id`

#### Response

```json
{
  "primary_keys": ["report_id"],
  "objects": [
    {
      "report_id": 3,
      "circle_id": "1",
      "type": "triage",
      "created_at": null
    }
  ],
  "occurences": 1
}
```

---

---
