### Module User

|URL|method|description|more|
|---|---|---|---|
|/image/{imageName}|get| | |
|/image/{imageName}/{width}/{height}|get| | |
|/simpleDonateTrees|post| | |
|/donateTrees|post| | |

**donateTrees**
```json
The RequestBody should contain an object in the form of the example below:
{
  "targetPrice": 10000,
  "actualPrice": 9984,
  "projects": {
    "Project 6 von admin": {
      "plantItems": {
        "Buche": {
          "amount": 1,
          "treePrice": 223
        },
        "Birke": {
          "amount": 1,
          "treePrice": 511
        },
        "Kiefer": {
          "amount": 12,
          "treePrice": 570
        }
      }
    },
    "Project 7 von Johannes": {
      "plantItems": {
        "Buche": {
          "amount": 1,
          "treePrice": 360
        },
        "Birke": {
          "amount": 1,
          "treePrice": 179
        },
        "Kiefer": {
          "amount": 1,
          "treePrice": 429
        }
      }
    }
  }
}
```

**simpleDonateTree**
```json
the RequestBody should contain an object in the form of the example below: {
  "targetAmountOfTrees": 10,
  "actualAmountOfTrees": 10,
  "actualPrice": 4797,
  "plantItems": [
    {
      "treeType": "Kiefer",
      "amount": 7,
      "treePrice": 570,
      "projectName": "Project 6 von admin"
    },
    {
      "treeType": "Buche",
      "amount": 1,
      "treePrice": 221,
      "projectName": "Project 5 von admin"
    }
  ]
}
```

### Article Manager

|URL|description|more|
|---|---|---|
| | | |
