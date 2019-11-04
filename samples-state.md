```javascript 
{
  "entities": {
    "repositories": {
      1: {
        "id": 1,
        "name": "Agora",
        "owner_id": 12
      },
      2: {
        "id": 2,
        "name": "Democritus",
        "owner_id": 4 
      },
      3: {
        "id": 3,
        "name": "Syracus",
        "owner_id":25
      }
    },
    "users": {
      22: {
        "id": 12,
            "username": "Socrates",
            "avatar_image": "greek_party.png",
            "repositories": ["Trial", "Refusal to escape", "Agora"]
      },
      25: {
        "id": 25,
            "username": "Plato",
            "avatar_image": "dialogues.png",
            "repositories": ["Idealism", "Syracus"]
      }
    },
    "issues": {
      10: {
          "repo_id": 1,
          "author_id": 12,
          "repoName": "Agora",
          "open": true,
          "title": "The Open Society of Enemies",
          "body": "Karl Popper considered himself to be a disciple of Socreates however he's concept of Democracy is differente than Socrates"
      },
      11: {
          "repo_id": 1,
          "author_id": 25,
          "repoName": "Syracus",
          "open": true,
          "title": "Dion of Syracuse",
          "body": "Dion was the son of the Syracusan statesman Hipparinus, who had served with Dionysius I in the Syracusan army."
      }

  },
  "comments": {
      22: {
          1: {
          "id" :1,
          "issue_id": 22,
          "user_id": 12,
          "body": "Karl is correct, we need to change it "
          },
          2: {
          "id" :2,
          "issue_id": 22,
          "user_id": 22,
          "body": "We must keep the original dialogues truth!"
          }
      } 
  }  
  "ui": {
    "loading": false
  },
  "errors": {
    "login": ["Incorrect username/password combination"],
    "repoForm": ["Name can't be black"],
  },
  "session": { "currentUserId": 25 }
}
```