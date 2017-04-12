## Fortsetzung Frontpage

Auszüge aus den Ergebnissen:

### Aufruf eines Jodels mit seinen Antworten

Request:

```http
GET /api/v3/posts/<JODEL_ID>/details?details=true&reversed=false HTTP/1.1
User-Agent: Jodel/4.37.5 Dalvik/2.1.0 (Linux; U; Android 7.1; P6000 Build/NDE63P)
Authorization: Bearer xxxxxx-xxxxxxxx-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
X-Client-Type: android_4.37.5
X-Api-Version: 0.2
X-Timestamp: 2017-03-20T18:45:07Z
X-Authorization: HMAC xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Host: api.go-tellm.com
Connection: Keep-Alive
Accept-Encoding: gzip
```

Wichtig ist der Header "Authorization"  Token -- Ohne ihn liefert der Server einen 4xx Fehler.



Response:

```json
{
  "details": {
    "message": "Lorem Ipsum",
    "created_at": "2017-03-20T17:41:54.439Z",
    "updated_at": "2017-03-20T18:29:59.491Z",
    "pin_count": 107,
    "color": "9EC41C",
    "notifications_enabled": false,
    "got_thanks": false,
    "child_count": 54,
    "post_id": "<JODEL_ID>",
    "discovered_by": 0,
    "vote_count": 10,
    "share_count": 0,
    "post_own": "friend",
    "distance": 14,
    "location": {
      "name": "Köln",
      "loc_coordinates": {
        "lat": 0,
        "lng": 0
      },
      "loc_accuracy": 0,
      "country": "",
      "city": ""
    },
    "user_handle": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  },
  "replies": [
    {
      "message": "Lorem Ipsum",
      "created_at": "2017-03-20T17:42:28.589Z",
      "updated_at": "2017-03-20T17:42:28.589Z",
      "pin_count": 0,
      "color": "9EC41C",
      "got_thanks": false,
      "thanks_count": 0,
      "child_count": 0,
      "post_id": "xxxxxxxxxxxxxxxxxxxxxxxx",
      "discovered_by": 0,
      "vote_count": 10,
      "post_own": "friend",
      "distance": 14,
      "location": {
        "name": "Köln",
        "loc_coordinates": {
          "lat": 0,
          "lng": 0
        },
        "loc_accuracy": 0,
        "country": "",
        "city": ""
      },
      "user_handle": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
    },
    {"weitere": "Antworten"},
    {
      "message": "Lorem ipsum dolor",
      "created_at": "2017-03-20T18:18:39.350Z",
      "updated_at": "2017-03-20T18:18:39.350Z",
      "pin_count": 0,
      "color": "9EC41C",
      "got_thanks": false,
      "thanks_count": 0,
      "child_count": 0,
      "post_id": "xxxxxxxxxxxxxxxxxxxxxxxx",
      "discovered_by": 0,
      "vote_count": 4,
      "post_own": "friend",
      "distance": 23,
      "location": {
        "name": "Köln",
        "loc_coordinates": {
          "lat": 0,
          "lng": 0
        },
        "loc_accuracy": 0,
        "country": "",
        "city": ""
      },
      "user_handle": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
    }
  ],
  "next": "1234567891000",
  "remaining": 6,
  "shareable": true,
  "readonly": false
}
```





Sobald der sich der Benutzer dem unteren Bildschirmrand nähert, wird der obrige Request an den Server gesendet. Die Response enthält die Antworten, die auf die Antwort mit der ID `1234567891000` . (siehe obrigen Request: `"next": "1234567891000"`)

Request:

```http
GET /api/v3/posts/<JODEL_ID>/details?details=true&reply=1234567891000&reversed=false HTTP/1.1
(...)
```

Response:

 Wie oben, aber ohne die `"details"`. Gibt es keine weiteren Antworten: `"next" : null`.



### Aufruf des Jodel-Streams

Request:

```http
GET /api/v3/posts/location/combo?lat=50.81&lng=6.89&stickies=false&home=true HTTP/1.1
(...)
```

Response:

(...)



### Hashtags

Request:

```http
GET /api/v3/posts/hashtag/combo?hashtag=feedback&home=true HTTP/1.1
```

Response:

(...) 

