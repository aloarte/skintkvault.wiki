### Single report [/report]

#### Add a new report [PUT]
Perform a **Put** against **/report/{userId}** where **userId** is a valid-authenticated firebase ID to save a new report.

+ Url
        
        /report/{userId}
          

+ Request (application/json)

        {
            "date": "19-11-2023",
            "foodList": [
              "banana",
              "strawberry",
              "meat"
            ],
            "irritation": {
              "overallValue": 9,
              "zoneValues": [
                "chest",
                "hands"
              ]
            },
            "additionalData": {
              "stressLevel": 4,
              "weather": {
                "humidity": 1,
                "temperature": 4
              },
              "travel": {
                "traveled": false,
                "city": "Madrid"
              },
              "alcoholLevel": "Few",
              "beerTypes": [
                "ale",
                "stout"
              ]
            }
          }

+ Response 201 (application/json)
+ 
  + Body

          {
              "statusCode": 0,
              "statusMessage": "Report stored correctly"
          }
#### Edit a report [PUT]
Perform a **Put** against **/report/{userId}** where **userId** is a valid-authenticated firebase ID, having the same date as a previous saved log to edit its value.

+ Url

        /report/{userId}


+ Request (application/json)

        {
            "date": "19-11-2023",
            "foodList": [
              "banana",
              "fish",
              "meat"
            ],
            "irritation": {
              "overallValue": 9,
              "zoneValues": [
                "chest",
                "hands"
              ]
            },
            "additionalData": {
              "stressLevel": 7,
              "weather": {
                "humidity": 1,
                "temperature": 4
              },
              "travel": {
                "traveled": false,
                "city": "Madrid"
              },
              "alcoholLevel": "Few",
              "beerTypes": [
                "ale",
                "stout"
              ]
            }
          }

+ Response 200 (application/json)

  + Body

          {
              "statusCode": 0,
              "statusMessage": "Report edited correctly"
          }

#### Delete a new report [DELETE]
Perform a **Delete** against **/report/{userId}** where **userId** is a valid-authenticated firebase ID, passing the **logDate** to remove in a query parameter.

+ Url

        /report/{userId}?logDate={logDate}

+ Request
 
        logDate = 10-05-2025
+ Response 200 (application/json)

  + Body

          {
              "statusCode": 0,
              "statusMessage": "Report removed correctly"
          }