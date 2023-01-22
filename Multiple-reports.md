# Multiple reports 
### Get all reports from user [GET]
Perform a **Get** against **/reports/{userId}** where **userId** is a valid-authenticated firebase ID to retrieve all the reports for the given user. 

_Optionally_ it accepts the parameters **limit** and **offset**, which allows to perform paginated calls.

+ Url

        /reports/{userId}?limit={limit}&offset={offset}
+ Request

        limit = 1
        offset = 0

+ Response 200 (application/json)

  + Body

          {
              
            "statusCode": 0,
            "content": {
              "type": "com.skintker.domain.model.responses.LogListResponse",
              "logList": [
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
                      "ears"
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
                      "wheat",
                      "stout"
                    ]
                  }
                }
              ],
              "count": 20
            }
          }

### Delete all report from user [DELETE]
Perform a **Delete** against **/reports/{userId}** where **userId** is a valid-authenticated firebase ID to delete all the reports from that user.

+ Url

        /reports/{userId}

+ Response 200 (application/json)

  + Body

          {
              "statusCode": 0,
              "statusMessage": "Reports removed correctly"
          }