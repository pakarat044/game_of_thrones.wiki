# Game of thrones' API documentation
Documentation for [Game of thrones](http://127.0.0.1:8000/docs)’s APIs.

## 1. Overview
Game of thrones’ API is a JSON-based API. All requests are made to endpoints beginning:
`http://127.0.0.1:8000/`

## 2. Resources
Our API is using RESTful and we arranged around resources. All requests must be made using `http`.

### 2.1. Episodes
#### Listing all the episodes
This endpoint lets you get all episodes of game of thrones.
```
GET http://127.0.0.1:8000/episodes/
```
Example request:
```
GET /episodes/ HTTP/1.1
Host:  127.0.0.1:8000
Content-Type: application/json
Accept: application/json
```
The response is the episode information.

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
    "us_viewers": 2220000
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



