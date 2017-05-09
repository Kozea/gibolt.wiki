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
* ### Labels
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
            "html_url": "https://github.com/JordanKozea"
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
| state | string | Indicates the state of the milestones to return. Can be either `open`, `closed`, or `all`. Default: `open` || sort | string  | What to sort results by. Can be either `created`, `updated`, `comments`. Default: `created`  |

#### Response 

```json
[

    {
        "html_url": "https://github.com/Kozea/gibolt/milestone/5",
        "labels_url": "https://giboltapi.kozea.fr/gibolt/milestones/5/labels",
        "id": 2238860,
        "number": 5,
        "title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
        "description": "",
        "creator": {
            "login": "liZe",
            "id": 952243,
            "avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3",
            "html_url": "https://github.com/liZe",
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
### Labels
#### Labels - List Labels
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
        "color": "f1c40f",
        "default": false
    },
    {
        "id": 514462139,
        "url": "https://api.github.com/repos/Kozea/gibolt/labels/D%C3%A9vops",
        "name": "Dévops",
        "color": "6e6186",
        "default": false
    },
    {
        "id": 514462149,
        "url": "https://api.github.com/repos/Kozea/gibolt/labels/Vu",
        "name": "Vu",
        "color": "b7b7b7",
        "default": false
    },
    {
        "id": 514462128,
        "url": "https://api.github.com/repos/Kozea/gibolt/labels/Plus%20tard",
        "name": "Plus tard",
        "color": "27ae60",
        "default": false
    },
    {
        "id": 514462112,
        "url": "https://api.github.com/repos/Kozea/gibolt/labels/Urgent",
        "name": "Urgent",
        "color": "e73c7d",
        "default": false
    },
    {
        "id": 514462136,
        "url": "https://api.github.com/repos/Kozea/gibolt/labels/En%20cours",
        "name": "En cours",
        "color": "2980b9",
        "default": false
    }

]
```
***
***
### Repositories
#### Repositories - List Repositories 
![get](https://i.imgur.com/19sGqFi.png)

_List all repositories from Kozea :_

`/repos`

#### Response 

```json
[
  {
    "id": 1851271,
    "name": "Multicorn",
    "private": false,
    "html_url": "https://github.com/Kozea/Multicorn",
    "description": "Data Access Library",
    "fork": false,
    "url": "https://api.github.com/repos/Kozea/Multicorn",
    "forks_url": "https://api.github.com/repos/Kozea/Multicorn/forks",
    "keys_url": "https://api.github.com/repos/Kozea/Multicorn/keys{/key_id}",
    "collaborators_url": "https://api.github.com/repos/Kozea/Multicorn/collaborators{/collaborator}",
    "teams_url": "https://api.github.com/repos/Kozea/Multicorn/teams",
    "hooks_url": "https://api.github.com/repos/Kozea/Multicorn/hooks",
    "issue_events_url": "https://api.github.com/repos/Kozea/Multicorn/issues/events{/number}",
    "events_url": "https://api.github.com/repos/Kozea/Multicorn/events",
    "assignees_url": "https://api.github.com/repos/Kozea/Multicorn/assignees{/user}",
    "branches_url": "https://api.github.com/repos/Kozea/Multicorn/branches{/branch}",
    "tags_url": "https://api.github.com/repos/Kozea/Multicorn/tags",
    "blobs_url": "https://api.github.com/repos/Kozea/Multicorn/git/blobs{/sha}",
    "git_tags_url": "https://api.github.com/repos/Kozea/Multicorn/git/tags{/sha}",
    "git_refs_url": "https://api.github.com/repos/Kozea/Multicorn/git/refs{/sha}",
    "trees_url": "https://api.github.com/repos/Kozea/Multicorn/git/trees{/sha}",
    "statuses_url": "https://api.github.com/repos/Kozea/Multicorn/statuses/{sha}",
    "languages_url": "https://api.github.com/repos/Kozea/Multicorn/languages",
    "stargazers_url": "https://api.github.com/repos/Kozea/Multicorn/stargazers",
    "contributors_url": "https://api.github.com/repos/Kozea/Multicorn/contributors",
    "subscribers_url": "https://api.github.com/repos/Kozea/Multicorn/subscribers",
    "subscription_url": "https://api.github.com/repos/Kozea/Multicorn/subscription",
    "commits_url": "https://api.github.com/repos/Kozea/Multicorn/commits{/sha}",
    "git_commits_url": "https://api.github.com/repos/Kozea/Multicorn/git/commits{/sha}",
    "comments_url": "https://api.github.com/repos/Kozea/Multicorn/comments{/number}",
    "issue_comment_url": "https://api.github.com/repos/Kozea/Multicorn/issues/comments{/number}",
    "contents_url": "https://api.github.com/repos/Kozea/Multicorn/contents/{+path}",
    "compare_url": "https://api.github.com/repos/Kozea/Multicorn/compare/{base}...{head}",
    "merges_url": "https://api.github.com/repos/Kozea/Multicorn/merges",
    "archive_url": "https://api.github.com/repos/Kozea/Multicorn/{archive_format}{/ref}",
    "downloads_url": "https://api.github.com/repos/Kozea/Multicorn/downloads",
    "issues_url": "https://api.github.com/repos/Kozea/Multicorn/issues{/number}",
    "pulls_url": "https://api.github.com/repos/Kozea/Multicorn/pulls{/number}",
    "milestones_url": "https://api.github.com/repos/Kozea/Multicorn/milestones{/number}",
    "notifications_url": "https://api.github.com/repos/Kozea/Multicorn/notifications{?since,all,participating}",
    "labels_url": "https://api.github.com/repos/Kozea/Multicorn/labels{/name}",
    "releases_url": "https://api.github.com/repos/Kozea/Multicorn/releases{/id}",
    "deployments_url": "https://api.github.com/repos/Kozea/Multicorn/deployments",
    "created_at": "2011-06-05T18:37:51Z",
    "updated_at": "2017-05-09T10:39:40Z",
    "pushed_at": "2017-01-20T14:13:16Z",
    "git_url": "git://github.com/Kozea/Multicorn.git",
    "ssh_url": "git@github.com:Kozea/Multicorn.git",
    "clone_url": "https://github.com/Kozea/Multicorn.git",
    "svn_url": "https://github.com/Kozea/Multicorn",
    "homepage": "http://multicorn.org/",
    "size": 7089,
    "stargazers_count": 369,
    "watchers_count": 369,
    "language": "Python",
    "has_issues": true,
    "has_projects": true,
    "has_downloads": true,
    "has_wiki": false,
    "has_pages": false,
    "forks_count": 87,
    "mirror_url": null,
    "open_issues_count": 70,
    "forks": 87,
    "open_issues": 70,
    "watchers": 369,
    "default_branch": "master",
    "permissions": {
      "admin": false,
      "push": false,
      "pull": true
    }
  },
```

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
    "login": "liZe",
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