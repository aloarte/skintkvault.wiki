### [GET] Get user stats 
Perform a **Get** against **/stats/{userId}** where **userId** is a valid-authenticated firebase ID to retrieve the statistics of the logs updated by the given user. 

+ Url

        /stats/{userId}

+ Response 200 (application/json)

  + Body

         {
            "statusCode": 0,
            "content": {
                "stats": {
                    "relevantLogs": 1,
                    "alcohol": {
                        "isPossible": true,
                        "beerType": "wheat"
                    },
                    "stress": {
                        "isPossible": false,
                        "level": 4
                    },
                    "travel": {
                        "isPossible": false,
                        "city": "Madrid"
                    },
                    "weather": {
                        "temperature": {
                            "isPossible": true,
                            "level": 4
                        },
                        "humidity": {
                            "isPossible": true,
                            "level": 1
                        }
                    }
                }
            }
        }
