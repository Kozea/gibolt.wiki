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
* ### Assignees
* ### Comments
* ### Labels
* ### Milestones
* ### Organization
* ### Repositories
* ### Collaborators
* ### Search

![get](https://i.imgur.com/19sGqFi.png)
![put](https://i.imgur.com/LrJWD3J.png)
![post](https://i.imgur.com/NtGNajW.png)
![delete](https://i.imgur.com/K6P14hF.png)


***
***
### Tickets
#### Tickets - List Tickets 
![get](https://i.imgur.com/19sGqFi.png)

_List all tickets for Kozea assigned to the authenticated user:_

`/tickets`

#### Parameters 


| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| filter | string  | Indicates which sorts of issues to return. Can be one of: <ul><li>`assigned`: Issues assigned to you</li><li>`created`: Issues created by you</li><li>`all`: All issues the authenticated user can see, regardless of participation or creation</li></ul>Default: `assigned`| See the list | from the first column |
| state | string | Indicates the state of the issues to return. Can be either `open`, `closed`, or `all`. Default: `open` |
| labels | string  | A list of comma separated label names. Example: Urgent, Dévops |
| sort | string  | What to sort results by. Can be either `created`, `updated`, `comments`. Default: `created`  |

#### Response 

```json
[
  {
    "url": "https://api.github.com/repos/Kozea/gibolt/issues/44",
    "repository_url": "https://api.github.com/repos/Kozea/gibolt",
    "labels_url": "https://api.github.com/repos/Kozea/gibolt/issues/44/labels{/name}",
    "comments_url": "https://api.github.com/repos/Kozea/gibolt/issues/44/comments",
    "html_url": "https://github.com/Kozea/gibolt/issues/44",
    "id": 211734332,
    "number": 44,
    "title": "L'API est codée",
    "body": "",
    "user": {
      "login": "liZe",
      "id": 952243,
      "avatar_url": "https://avatars3.githubusercontent.com/u/952243?v=3",
      "url": "https://api.github.com/users/liZe",
      "html_url": "https://github.com/liZe",
      "type": "User"
    },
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
    "state": "open",
    "locked": false,
    "assignee": {
      "login": "Romlie",
      "id": 25310926,
      "avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
      "url": "https://api.github.com/users/Romlie",
      "html_url": "https://github.com/Romlie",
      "type": "User"

    },
    "assignees": [
      {
        "login": "Romlie",
        "id": 25310926,
        "avatar_url": "https://avatars2.githubusercontent.com/u/25310926?v=3",
        "url": "https://api.github.com/users/Romlie",
        "html_url": "https://github.com/Romlie",
        "type": "User"
      },
      {
        "login": "Maellepnt",
        "id": 27198899,
        "avatar_url": "https://avatars1.githubusercontent.com/u/27198899?v=3",
        "url": "https://api.github.com/users/Maellepnt",
        "html_url": "https://github.com/Maellepnt",
        "type": "User"
      }
    ],
    "milestone": {
      "url": "https://api.github.com/repos/Kozea/gibolt/milestones/5",
      "html_url": "https://github.com/Kozea/gibolt/milestone/5",
      "labels_url": "https://api.github.com/repos/Kozea/gibolt/milestones/5/labels",
      "id": 2238860,
      "number": 5,
      "title": "Une version permettant de gérer certains concepts de l'holacratie est en production",
      "description": "",
      "open_issues": 8,
      "closed_issues": 2,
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
      "url": "https://api.github.com/repos/Kozea/gibolt",
      "collaborators_url": "https://api.github.com/repos/Kozea/gibolt/collaborators{/collaborator}",
      "teams_url": "https://api.github.com/repos/Kozea/gibolt/teams",
      "hooks_url": "https://api.github.com/repos/Kozea/gibolt/hooks",
      "issue_events_url": "https://api.github.com/repos/Kozea/gibolt/issues/events{/number}",
      "events_url": "https://api.github.com/repos/Kozea/gibolt/events",
      "assignees_url": "https://api.github.com/repos/Kozea/gibolt/assignees{/user}",
      "branches_url": "https://api.github.com/repos/Kozea/gibolt/branches{/branch}",
      "tags_url": "https://api.github.com/repos/Kozea/gibolt/tags",
      "blobs_url": "https://api.github.com/repos/Kozea/gibolt/git/blobs{/sha}",
      "git_tags_url": "https://api.github.com/repos/Kozea/gibolt/git/tags{/sha}",
      "git_refs_url": "https://api.github.com/repos/Kozea/gibolt/git/refs{/sha}",
      "trees_url": "https://api.github.com/repos/Kozea/gibolt/git/trees{/sha}",
      "statuses_url": "https://api.github.com/repos/Kozea/gibolt/statuses/{sha}",
      "languages_url": "https://api.github.com/repos/Kozea/gibolt/languages",
      "stargazers_url": "https://api.github.com/repos/Kozea/gibolt/stargazers",
      "contributors_url": "https://api.github.com/repos/Kozea/gibolt/contributors",
      "subscribers_url": "https://api.github.com/repos/Kozea/gibolt/subscribers",
      "subscription_url": "https://api.github.com/repos/Kozea/gibolt/subscription",
      "commits_url": "https://api.github.com/repos/Kozea/gibolt/commits{/sha}",
      "git_commits_url": "https://api.github.com/repos/Kozea/gibolt/git/commits{/sha}",
      "comments_url": "https://api.github.com/repos/Kozea/gibolt/comments{/number}",
      "issue_comment_url": "https://api.github.com/repos/Kozea/gibolt/issues/comments{/number}",
      "issues_url": "https://api.github.com/repos/Kozea/gibolt/issues{/number}",
      "pulls_url": "https://api.github.com/repos/Kozea/gibolt/pulls{/number}",
      "milestones_url": "https://api.github.com/repos/Kozea/gibolt/milestones{/number}",
      "labels_url": "https://api.github.com/repos/Kozea/gibolt/labels{/name}",
      "created_at": "2015-04-03T12:38:03Z",
      "updated_at": "2016-11-22T09:56:25Z",
      "pushed_at": "2017-03-24T17:28:41Z",
      "homepage": null,
      "size": 489,
      "language": "JavaScript",
      "has_issues": true,
      "open_issues_count": 9,
      "open_issues": 9,
    },
  },
]


```
***
#### Tickets - List Tickets for a Repository 
![get](https://i.imgur.com/19sGqFi.png)

_List all tickets for a repository from Kozea:_

`/repo/:repo/tickets`

#### Parameters 


| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| milestone | integer or string  | If an `integer` is passed, it should refer to a milestone by its `number` field. If the string `*` is passed, issues with any milestone are accepted. If the string `none` is passed, issues without milestones are returned |
| state | string | Indicates the state of the issues to return. Can be either `open`, `closed`, or `all`. Default: `open` |
| assignee | string | Can be the name of a user. Pass in `none` for issues with no assigned user, and `*` for issues assigned to any user |
| creator | string | The user that created the issue |
| mentioned | string | A user that's mentioned in the issue |
| labels | string  | A list of comma separated label names. Example: Urgent, Dévops |
| sort | string  | What to sort results by. Can be either `created`, `updated`, `comments`. Default: `created`  |
| since | string  | Only issues updated at or after this time are returned. This is a timestamp in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ` |

#### Response

```json
[
  {
    "url": "https://api.github.com/repos/Kozea/gibolt/issues/46",
    "repository_url": "https://api.github.com/repos/Kozea/gibolt",
    "labels_url": "https://api.github.com/repos/Kozea/gibolt/issues/46/labels{/name}",
    "comments_url": "https://api.github.com/repos/Kozea/gibolt/issues/46/comments",
    "html_url": "https://github.com/Kozea/gibolt/issues/46",
    "id": 217262486,
    "number": 46,
    "title": "Les wireframes de la gestion des tickets sont dessinés",
    "body": "",
    "user": {
      "login": "hugobernard",
      "id": 20473458,
      "avatar_url": "https://avatars1.githubusercontent.com/u/20473458?v=3",
      "url": "https://api.github.com/users/hugobernard",
      "html_url": "https://github.com/hugobernard",
      "type": "User"
    },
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
      },
      {
        "id": 514462136,
        "url": "https://api.github.com/repos/Kozea/gibolt/labels/En%20cours",
        "name": "En cours",
        "color": "2980b9",
        "default": false
      },
      {
        "id": 514462149,
        "url": "https://api.github.com/repos/Kozea/gibolt/labels/Vu",
        "name": "Vu",
        "color": "b7b7b7",
        "default": false
      }
    ],
    "state": "open",
    "locked": false,
    "assignee": {
      "login": "hugobernard",
      "id": 20473458,
      "avatar_url": "https://avatars1.githubusercontent.com/u/20473458?v=3",
      "url": "https://api.github.com/users/hugobernard",
      "html_url": "https://github.com/hugobernard",
      "type": "User"
    },
    "assignees": [
      {
        "login": "hugobernard",
        "id": 20473458,
        "avatar_url": "https://avatars1.githubusercontent.com/u/20473458?v=3",
        "url": "https://api.github.com/users/hugobernard",
        "html_url": "https://github.com/hugobernard",
        "type": "User"
      }
    ],
    "milestone": {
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
        "url": "https://api.github.com/users/liZe",
        "html_url": "https://github.com/liZe",
        "type": "User"
      },
      "open_issues": 8,
      "closed_issues": 2,
      "state": "open",
      "created_at": "2017-01-09T21:47:57Z",
      "updated_at": "2017-03-27T15:46:56Z",
      "due_on": "2017-04-30T07:00:00Z",
      "closed_at": null
    },
    "comments": 0,
    "created_at": "2017-03-27T14:22:51Z",
    "updated_at": "2017-03-28T12:54:31Z",
    "closed_at": null,
    "body": ""
  },
]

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