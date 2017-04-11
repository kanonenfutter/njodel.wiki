### GET /
Response: HTML - Mainpage

### GET /recent
Response: JSON - Recent, most replied and popular jodels. In some cases the response contains the newsfeed.

### GET /recent/:after
Response: JSON - Jodels older than the Jodel with the ID :after.
This method is called when the end of the page is reached (Infinite Scroll)

### GET /replied
### GET /voted
### GET /newsfeed
Response: HTML - 

### GET /details/:id
Response: HTML - Details of a Jodel. (Structure)

### GET /details/:id/imagesonly
Response: HTML - Details of a Jodel. Images only.(Structure)

### GET /posts/:id
Response: JSON - Details of a Jodel. (Content)

### GET /posts/:id/:next
Response: JSON - Replies after/older than Jodel #:next

### GET /hashtags
Response: HTML - Hashtag search bar

### GET /hashtags/:hashtag
Response: JSON - Jodels containing the hashtag #:hashtag

