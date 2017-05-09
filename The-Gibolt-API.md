# THE GIBOLT API
_____This describes the resources that make up the Gibolt API._____
***
***
## Schema
All API access from the https://giboltapi.kozea.fr. All data is sent and received as JSON.
***
***
## Summary
* ### Tickets
* ### Comments
* ### Milestones
* ### Repositories
* ### Users

![get](https://i.imgur.com/19sGqFi.png)
![put](https://i.imgur.com/LrJWD3J.png)
![post](https://i.imgur.com/NtGNajW.png)
![delete](https://i.imgur.com/K6P14hF.png)


***
***
### Tickets
#### Tickets - List Tickets 
![get](https://i.imgur.com/19sGqFi.png)
![put](https://i.imgur.com/LrJWD3J.png)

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
    "comments_url": "https://gibolapi.kozea.fr/gibolt/tickets/comments",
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
    "labels": [
      {
        "id": 514462113,
        "name": "Bientôt",
        "color": "f1c40f",
        "default": false
      },
      {
        "id": 514462139,
        "name": "Dévops",
        "color": "6e6186",
        "default": false
      }
    ],
    "state": "open",
    "locked": false,
    "assignee": {
      "login": "Romlie",
      "id": 25310926,
      "avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
      "html_url": "https://github.com/Romlie"

    },
    "assignees": [
      {
        "login": "Romlie",
        "id": 25310926,
        "avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
        "html_url": "https://github.com/Romlie"
      },
      {
        "login": "Maellepnt",
        "id": 27198899,
        "avatar_url": "https://avatars1.githubusercontent.com/u/27198899?v=3",
        "html_url": "https://github.com/Maellepnt"
      }
    ],
    "milestone": {
      "url": "https://giboltapi.kozea.fr/gibolt/milestones/5",
      "html_url": "https://github.com/Kozea/gibolt/milestone/5",
      "id": 2238860,
      "number": 5,
      "title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
      "description": "",
      "state": "open",
      "created_at": "2017-01-09T21:47:57Z",
      "updated_at": "2017-03-27T15:46:56Z",
      "due_on": "2017-04-30T07:00:00Z",
      "closed_at": null
    },
    "comments": 0,
    "created_at": "2017-03-03T16:22:23Z",
    "updated_at": "2017-05-02T11:50:17Z",
    "closed_at": null,
    "repository": {
      "id": 33362563,
      "name": "gibolt",
      "full_name": "Kozea/gibolt",
      "private": false,
      "html_url": "https://github.com/Kozea/gibolt",
      "description": "Git for Usain Bolt",
      "created_at": "2015-04-03T12:38:03Z",
      "updated_at": "2016-11-22T09:56:25Z",
      "pushed_at": "2017-03-24T17:28:41Z",
      "language": "JavaScript",
      "open_issues": 9
    }
  }

]

```

***
***
### Comments

#### Comments - List Ticket's comments
![get](https://i.imgur.com/19sGqFi.png)

_List all comments from a repository :_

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
            "html_url": "https://github.com/JordanKozea",
        },
        "created_at": "2017-02-27T14:42:46Z",
        "updated_at": "2017-02-27T14:42:46Z",
        "body": "Il serait nécessaire de pouvoir fermer les tickets directement sur Gibolt\r\nLe besoin réside ici dans un aspect pratique qui viserait à empêcher les utilisateurs de Gibolt d'alterner entre différentes plateformes après chaque clôture de tickets. L'équipe développement semble particulièrement intéressée par cette fonctionnalité"
    }

]

```

***
***
### Milestones
#### Milestones - List Milestones
![get](https://i.imgur.com/19sGqFi.png)

_List all milestones from a repository :_

`/:repo/milestones`

#### Parameters 

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| state | string | Indicates the state of the issues to return. Can be either `open`, `closed`, or `all`. Default: `open` || sort | string  | What to sort results by. Can be either `created`, `updated`, `comments`. Default: `created`  |

#### Response 

```json
[

    {
        "url": "https://api.github.com/repos/Kozea/gibolt/milestones/5",
        "html_url": "https://github.com/Kozea/gibolt/milestone/5",
        "labels_url": "https://api.github.com/repos/Kozea/gibolt/milestones/5/labels",
        "id": 2238860,
        "number": 5,
        "title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
        "description": "",
        "creator": {
            "login": "liZe",
            "id": 952243,
            "avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3",
            "gravatar_id": "",
            "url": "https://api.github.com/users/liZe",
            "html_url": "https://github.com/liZe",
            "followers_url": "https://api.github.com/users/liZe/followers",
            "following_url": "https://api.github.com/users/liZe/following{/other_user}",
            "gists_url": "https://api.github.com/users/liZe/gists{/gist_id}",
            "starred_url": "https://api.github.com/users/liZe/starred{/owner}{/repo}",
            "subscriptions_url": "https://api.github.com/users/liZe/subscriptions",
            "organizations_url": "https://api.github.com/users/liZe/orgs",
            "repos_url": "https://api.github.com/users/liZe/repos",
            "events_url": "https://api.github.com/users/liZe/events{/privacy}",
            "received_events_url": "https://api.github.com/users/liZe/received_events",
            "type": "User",
            "site_admin": false
        },
        "open_issues": 8,
        "closed_issues": 2,
        "state": "open",
        "created_at": "2017-01-09T21:47:57Z",
        "updated_at": "2017-03-27T15:46:56Z",
        "due_on": "2017-04-30T07:00:00Z",
        "closed_at": null
    }

]
```

***
***
### Repositories
#### Repositories - List Repositories 
![get](https://i.imgur.com/19sGqFi.png)
![put](https://i.imgur.com/LrJWD3J.png)

_List all repositories from Kozea :_

`/repos`

#### Parameters 

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| circles | string  | A list of comma separated circle names. Example: 1er cercle, DevOp's |
| roles | string  | A list of comma separated role names. Example: 1er lien, Facilitateur |

***
***
### Users
#### Users - List users
![get](https://i.imgur.com/19sGqFi.png)
![put](https://i.imgur.com/LrJWD3J.png)

_List all users from Kozea :_

`/users'

#### Parameters 


| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| circles | string  | A list of comma separated circle names. Example: 1er cercle, DevOp's |
| roles | string  | A list of comma separated role names. Example: 1er lien, Facilitateur |

#### Response 


```json
[
  {
    "username": "liZe",
    "id": 952243,
    "circles": [
      {
        "id": 2,
        "name": "DevOp's"
      },
    ],
    "roles": [
      {
        "name": "1er lien",
        "repos": null,
        "milestones" : null
      },
    ],
  },
]
```