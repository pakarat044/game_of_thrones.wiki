# Game of thrones' API documentation
Documentation for [Game of thrones](http://127.0.0.1:8000/docs)’s APIs.

## 1. Overview
Game of thrones’ API is a JSON-based API. All requests are made to endpoints beginning:`http://127.0.0.1:8000/`

## 2. Common Components that apply to many endpoints.

| Components        |                          Description                         |
|------------|------------------------------------------------------------|
| accepted content-types     |  application/json                   |
| request headers    | each endpoint has different request headers  |
| request parameters | each endpoint has different request parameters |
| response status codes |                 |

Example request:
```
GET /episodes/ HTTP/1.1
Host:  127.0.0.1:8000
Content-Type: application/json
Accept: application/json
```

## 3. Document endpoints and the HTTP methods
Our API is using RESTful. All requests must be made using `http`.

### 3.1. Episodes
#### Listing all the episodes
This endpoint lets you get all episodes of game of thrones.
```
GET http://127.0.0.1:8000/episodes/
```
The response is the episode information with the information of the imdb rating of that episode.

Example response:
```
[
  {
    "id": 1,
    "title": "Winter Is Coming",
    "written_by": "David Benioff & D. B. Weiss",
    "rating_id": 1,
    "episode_num": 1,
    "season": 1,
    "directed_by": "Tim Van Patten",
    "us_viewers": 2220000,
    "imdb_rating": {
      "id": 1,
      "rating": 9,
      "description": "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army.",
      "title": "Winter Is Coming",
      "total_votes": 46180
    }
  },
  ...
]
```
Where an Episode object is:
| Field        | Type |                          Description                         |
|------------|--------|------------------------------------------------------------|
| id       | integer|  The id of the episode e.g., 1                         |
| title       | string | The title of the episode e.g., "Winter Is Coming"                     |
| written_by    | string | The author of the episode e.g., "David Benioff & D. B. Weiss"       |
| rating_id | integer | The ID of rating e.g., 1 |
| episode_num | integer | The number of the episode e.g., 1                    |
| season    | integer | The season of the episode e.g., 1                      |
| directed_by   | string | The director of the episode e.g., "Tim Van Patten"         |
| us_viewers     | integer  | The number of viewers of the episode e.g., 2220000      |
| id     | integer  |       |
| rating     | integer  |   |
| description     | string  |  |
| title     | string  |    |
| total_votes     | integer  | |

Possible errors:

| Error code           | Description                                     |
| ---------------------|-------------------------------------------------|
| 404 Not found  | Send a request but no object was found. |

#### Get episode from episode's id
This endpoint lets you get a specific episode using the episode's id as a parameter.

A request to fetch a specific episode using episode's id looks like this:
```
GET http://127.0.0.1:8000/episodes/id/{id}
```

With the following parameter:

| Parameter       | Description                                     |
| ------------|-------------------------------------------------|
| id | The id of the specific episode as an integer e.g., 1|

The response is the episode information with the information of the imdb rating of that episode with the specific id.

Example response:
```
{
  "id": 1,
  "title": "Winter Is Coming",
  "written_by": "David Benioff & D. B. Weiss",
  "rating_id": 1,
  "episode_num": 1,
  "season": 1,
  "directed_by": "Tim Van Patten",
  "us_viewers": 2220000,
  "imdb_rating": {
    "id": 1,
    "rating": 9,
    "description": "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army.",
    "title": "Winter Is Coming",
    "total_votes": 46180
  }
}
```

Where an Episode object is:
| Field        | Type |                          Description                         |
|------------|--------|------------------------------------------------------------|
| id       | integer|  The id of the episode e.g., 1                         |
| title       | string | The title of the episode e.g., "Winter Is Coming"                     |
| written_by    | string | The author of the episode e.g., "David Benioff & D. B. Weiss"       |
| rating_id | integer | The ID of rating e.g., 1 |
| episode_num | integer | The number of the episode e.g., 1                    |
| season    | integer | The season of the episode e.g., 1                      |
| directed_by   | string | The director of the episode e.g., "Tim Van Patten"         |
| us_viewers     | integer  | The number of viewers of the episode e.g., 2220000      |
| id     | integer  |       |
| rating     | integer  |   |
| description     | string  |  |
| title     | string  |    |
| total_votes     | integer  | |

Possible errors:

| Error code           | Description                                     |
| ---------------------|-------------------------------------------------|
| 404 Not found  | Send a request but no object was found. |

