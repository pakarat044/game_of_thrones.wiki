# Game of thrones' API documentation
Documentation for [Game of thrones](http://127.0.0.1:8000/docs)’s APIs.

## 1. Overview
Application about Game of Thrones where users can search the database about Game of Thrones.

Game of thrones’ API is a JSON-based API. All requests are made to endpoints beginning: `http://127.0.0.1:8000/`

## 2. Common Components that apply to many endpoints.

| Field        |       Component            |
|------------|---------------------------|
| accepted content-types   |  application/json    |
| response status codes |    200             |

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
The response is the list of episodes.

Example response:
```
[
  {
    "id": 1,
    "season": 1,
    "episode_num": 1,
    "title": "Winter Is Coming",
    "directed_by": "Tim Van Patten",
    "written_by": "David Benioff & D. B. Weiss",
    "us_viewers": 2220000,
    "rating_id": 1,
    "imdb_rating": {
      "rating": 9,
      "total_votes": 46180,
      "description": "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."
    }
  },
  ...
]
```
Where an Episode object is:
| Field        | Type |                          Description                         |
|------------|--------|------------------------------------------------------------|
| id       | integer|  The id of the episode e.g., 1   |
| season | integer | The season of the episode e.g., 1|
| episode_num | integer | The number of the episode e.g., 1  |
| title       | string | The title of the episode e.g., "Winter Is Coming" |
| directed_by   | string | The director of the episode e.g., "Tim Van Patten"         |
| written_by    | string | The writer of the episode e.g., "David Benioff & D. B. Weiss"       |
| us_viewers     | integer  | The number of viewers of the episode e.g., 2220000      |
| rating_id | integer | The ID of rating e.g., 1 |
| rating     | integer  | The rating point from IMDb rating e.g., 9  |
| total_votes     | integer  |The number of voters from IMDb rating e.g., 46180 |
| description     | string  | The episode description from the IMDb rating e.g., "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."|

#### Get the episode from the episode's id
This endpoint lets you get a specific episode using the episode's id as a parameter.

A request to fetch a specific episode using the episode's id looks like this:
```
GET http://127.0.0.1:8000/episodes/id/{id}
```

With the following parameter:

| Parameter       | Description                                     |
| ------------|-------------------------------------------------|
| id | The id of the specific episode as an integer e.g., 1|

The response is the episode information with the information of the IMDb rating of that episode with the specific id. 

Example response:
```
{
  "id": 1,
  "season": 1,
  "episode_num": 1,
  "title": "Winter Is Coming",
  "directed_by": "Tim Van Patten",
  "written_by": "David Benioff & D. B. Weiss",
  "us_viewers": 2220000,
  "rating_id": 1,
  "imdb_rating": {
    "rating": 9,
    "total_votes": 46180,
    "description": "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."
  }
}
```

Where an Episode object is:
| Field        | Type |                          Description                         |
|------------|--------|------------------------------------------------------------|
| id       | integer|  The id of the episode e.g., 1 |
| season| integer | The season of the episode e.g., 1  |
| episode_num | integer | The number of the episode e.g., 1  |
| title       | string | The title of the episode e.g., "Winter Is Coming"  |
| directed_by   | string | The director of the episode e.g., "Tim Van Patten"     |
| written_by    | string | The writer of the episode e.g., "David Benioff & D. B. Weiss"       |
| us_viewers     | integer  | The number of viewers of the episode e.g., 2220000      |
| rating_id | integer | The ID of rating e.g., 1 |
| rating     | integer  | The rating point from IMDb rating e.g., 9  |
| total_votes     | integer  |The number of voters from IMDb rating e.g., 46180 |
| description     | string  | The episode description from the IMDb rating e.g., "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."|

Possible errors:

| Error code           | Description                                     |
| ---------------------|-------------------------------------------------|
| 404 Not found  | Send a request but no object was found. |
| 422 Unprocessable Entity| 	Validation Error |

#### Listing all the episodes from the season
This endpoint lets you get all episodes of the season using the season as a parameter.

A request to fetch all the episodes using the season looks like this:
```
GET http://127.0.0.1:8000/episodes/season/{season_num}
```

With the following parameter:

| Parameter       | Description    |
| ------------|------------------|
| season_num | The season of episodes as an integer e.g., 1|

The response is the list of episodes of the specific season.

Example response:
```
[
  {
    "id": 1,
    "season": 1,
    "episode_num": 1,
    "title": "Winter Is Coming",
    "directed_by": "Tim Van Patten",
    "written_by": "David Benioff & D. B. Weiss",
    "us_viewers": 2220000,
    "rating_id": 1,
    "imdb_rating": {
      "rating": 9,
      "total_votes": 46180,
      "description": "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."
    }
  },
  ...
 ]
```

Where an Episode object is:
| Field        | Type |          Description       |
|------------|--------|------|
| id       | integer|  The id of the episode e.g., 1 |
| season| integer | The season of the episode e.g., 1  |
| episode_num | integer | The number of the episode e.g., 1  |
| title       | string | The title of the episode e.g., "Winter Is Coming"  |
| directed_by   | string | The director of the episode e.g., "Tim Van Patten"     |
| written_by    | string | The writer of the episode e.g., "David Benioff & D. B. Weiss"       |
| us_viewers     | integer  | The number of viewers of the episode e.g., 2220000      |
| rating_id | integer | The ID of rating e.g., 1 |
| rating     | integer  | The rating point from IMDb rating e.g., 9  |
| total_votes     | integer  |The number of voters from IMDb rating e.g., 46180 |
| description     | string  | The episode description from the IMDb rating e.g., "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."|

Possible errors:

| Error code           | Description     |
| ---------------------|-------------------------|
| 404 Not found  | Send a request but no object was found. |
| 422 Unprocessable Entity| 	Validation Error |

#### Get the episode from the season and the episode number
This endpoint lets you get a specific episode using the the season and the episode number as a parameter.

A request to fetch a specific episode using the season and the episode number looks like this:
```
GET http://127.0.0.1:8000/episodes/season/{season_num}/episode_num/{episode_num}
```

With the following parameter:

| Parameter       | Description    |
| ------------|------------------|
| season_num | The season of episodes as an integer e.g., 1|
| episode_num | The number of episodes as an integer e.g., 1|

The response is the episode information with the information of the imdb rating of that episode with the specific season and the specific episode number.

Example response:
```
{
  "id": 1,
  "season": 1,
  "episode_num": 1,
  "title": "Winter Is Coming",
  "directed_by": "Tim Van Patten",
  "written_by": "David Benioff & D. B. Weiss",
  "us_viewers": 2220000,
  "rating_id": 1,
  "imdb_rating": {
    "rating": 9,
    "total_votes": 46180,
    "description": "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."
  }
}
```

Where an Episode object is:
| Field        | Type |                          Description                         |
|------------|--------|------------------------------------------------------------|
| id       | integer|  The id of the episode e.g., 1 |
| season| integer | The season of the episode e.g., 1  |
| episode_num | integer | The number of the episode e.g., 1  |
| title       | string | The title of the episode e.g., "Winter Is Coming"  |
| directed_by   | string | The director of the episode e.g., "Tim Van Patten"     |
| written_by    | string | The writer of the episode e.g., "David Benioff & D. B. Weiss"       |
| us_viewers     | integer  | The number of viewers of the episode e.g., 2220000      |
| rating_id | integer | The ID of rating e.g., 1 |
| rating     | integer  | The rating point from IMDb rating e.g., 9  |
| total_votes     | integer  |The number of voters from IMDb rating e.g., 46180 |
| description     | string  | The episode description from the IMDb rating e.g., "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."|

Possible errors:

| Error code           | Description                                     |
| ---------------------|-------------------------------------------------|
| 404 Not found  | Send a request but no object was found. |
| 422 Unprocessable Entity| 	Validation Error |

#### Get the episode from the title
This endpoint lets you get a specific episode using the the title as a parameter.

A request to fetch a specific episode using the title looks like this:
```
GET http://127.0.0.1:8000/title/{title}
```

With the following parameter:

| Parameter       | Description    |
| ------------|------------------|
| title | The title of episodes as an string e.g., "Winter Is Coming"|

The response is the episode information with the information of the imdb rating of that episode with the specific title.

Example response:
```
{
  "id": 1,
  "season": 1,
  "episode_num": 1,
  "title": "Winter Is Coming",
  "directed_by": "Tim Van Patten",
  "written_by": "David Benioff & D. B. Weiss",
  "us_viewers": 2220000,
  "rating_id": 1,
  "imdb_rating": {
    "rating": 9,
    "total_votes": 46180,
    "description": "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."
  }
}
```

Where an Episode object is:
| Field        | Type |                          Description                         |
|------------|--------|------------------------------------------------------------|
| id       | integer|  The id of the episode e.g., 1 |
| season| integer | The season of the episode e.g., 1  |
| episode_num | integer | The number of the episode e.g., 1  |
| title       | string | The title of the episode e.g., "Winter Is Coming"  |
| directed_by   | string | The director of the episode e.g., "Tim Van Patten"     |
| written_by    | string | The writer of the episode e.g., "David Benioff & D. B. Weiss"       |
| us_viewers     | integer  | The number of viewers of the episode e.g., 2220000      |
| rating_id | integer | The ID of rating e.g., 1 |
| rating     | integer  | The rating point from IMDb rating e.g., 9  |
| total_votes     | integer  |The number of voters from IMDb rating e.g., 46180 |
| description     | string  | The episode description from the IMDb rating e.g., "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."|

Possible errors:

| Error code           | Description                                     |
| ---------------------|-------------------------------------------------|
| 404 Not found  | Send a request but no object was found. |
| 422 Unprocessable Entity| 	Validation Error |

#### Listing all the episodes from the director
This endpoint lets you get all episodes of the director using the director as a parameter.

A request to fetch all the episodes using the director looks like this:
```
GET http://127.0.0.1:8000/director/{director}
```

With the following parameter:

| Parameter       | Description    |
| ------------|------------------|
| director | The director of episodes as an string e.g., "Tim Van Patten"|

The response is the list of episodes of the specific director.

Example response:
```
[
  {
    "id": 1,
    "season": 1,
    "episode_num": 1,
    "title": "Winter Is Coming",
    "directed_by": "Tim Van Patten",
    "written_by": "David Benioff & D. B. Weiss",
    "us_viewers": 2220000,
    "rating_id": 1,
    "imdb_rating": {
      "rating": 9,
      "total_votes": 46180,
      "description": "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."
    }
  },
  ...
]
```

Where an Episode object is:
| Field        | Type |                          Description                         |
|------------|--------|------------------------------------------------------------|
| id       | integer|  The id of the episode e.g., 1 |
| season| integer | The season of the episode e.g., 1  |
| episode_num | integer | The number of the episode e.g., 1  |
| title       | string | The title of the episode e.g., "Winter Is Coming"  |
| directed_by   | string | The director of the episode e.g., "Tim Van Patten"     |
| written_by    | string | The writer of the episode e.g., "David Benioff & D. B. Weiss"       |
| us_viewers     | integer  | The number of viewers of the episode e.g., 2220000      |
| rating_id | integer | The ID of rating e.g., 1 |
| rating     | integer  | The rating point from IMDb rating e.g., 9  |
| total_votes     | integer  |The number of voters from IMDb rating e.g., 46180 |
| description     | string  | The episode description from the IMDb rating e.g., "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."|

Possible errors:

| Error code           | Description                                     |
| ---------------------|-------------------------------------------------|
| 404 Not found  | Send a request but no object was found. |
| 422 Unprocessable Entity| 	Validation Error |

#### Listing all the episodes from the writer
This endpoint lets you get all episodes of the writer using the writer as a parameter.

A request to fetch all the episodes using the writer looks like this:
```
GET http://127.0.0.1:8000/writer/{writer}
```

With the following parameter:

| Parameter       | Description    |
| ------------|------------------|
| writer | The writer of episodes as an string e.g., "David Benioff & D. B. Weiss"|

The response is the list of episodes of the specific writer.

Example response:
```
[
  {
    "id": 1,
    "season": 1,
    "episode_num": 1,
    "title": "Winter Is Coming",
    "directed_by": "Tim Van Patten",
    "written_by": "David Benioff & D. B. Weiss",
    "us_viewers": 2220000,
    "rating_id": 1,
    "imdb_rating": {
      "rating": 9,
      "total_votes": 46180,
      "description": "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."
    }
  },
  ...
]
```

Where an Episode object is:
| Field        | Type |                          Description                         |
|------------|--------|------------------------------------------------------------|
| id       | integer|  The id of the episode e.g., 1 |
| season| integer | The season of the episode e.g., 1  |
| episode_num | integer | The number of the episode e.g., 1  |
| title       | string | The title of the episode e.g., "Winter Is Coming"  |
| directed_by   | string | The director of the episode e.g., "Tim Van Patten"     |
| written_by    | string | The writer of the episode e.g., "David Benioff & D. B. Weiss"       |
| us_viewers     | integer  | The number of viewers of the episode e.g., 2220000      |
| rating_id | integer | The ID of rating e.g., 1 |
| rating     | integer  | The rating point from IMDb rating e.g., 9  |
| total_votes     | integer  |The number of voters from IMDb rating e.g., 46180 |
| description     | string  | The episode description from the IMDb rating e.g., "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."|

Possible errors:

| Error code           | Description                                     |
| ---------------------|-------------------------------------------------|
| 404 Not found  | Send a request but no object was found. |
| 422 Unprocessable Entity| 	Validation Error |

#### Listing all the episodes of Game of thrones and sorted by rating
This endpoint lets you get all episodes of Game of thrones and sorted by rating.

```
GET http://127.0.0.1:8000/sorted_by_rating/
```

The response is the list of episodes sorted by rating.

Example response:
```
[
  {
    "id": 73,
    "season": 8,
    "episode_num": 6,
    "title": "The Iron Throne",
    "directed_by": "David Benioff & D. B. Weiss",
    "written_by": "David Benioff & D. B. Weiss",
    "us_viewers": 13610000,
    "rating_id": 73,
    "imdb_rating": {
      "rating": 4.1,
      "total_votes": 242548,
      "description": "In the aftermath of the devastating attack on King's Landing, Daenerys must face the survivors."
    }
  },
  ...
]
```

Where an Episode object is:
| Field        | Type |                          Description                         |
|------------|--------|------------------------------------------------------------|
| id       | integer|  The id of the episode e.g., 1 |
| season| integer | The season of the episode e.g., 1  |
| episode_num | integer | The number of the episode e.g., 1  |
| title       | string | The title of the episode e.g., "Winter Is Coming"  |
| directed_by   | string | The director of the episode e.g., "Tim Van Patten"     |
| written_by    | string | The writer of the episode e.g., "David Benioff & D. B. Weiss"       |
| us_viewers     | integer  | The number of viewers of the episode e.g., 2220000      |
| rating_id | integer | The ID of rating e.g., 1 |
| rating     | integer  | The rating point from IMDb rating e.g., 9  |
| total_votes     | integer  |The number of voters from IMDb rating e.g., 46180 |
| description     | string  | The episode description from the IMDb rating e.g., "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army."|

### 3.2. Rating
#### Listing all the IMDb rating
This endpoint lets you get all rating of game of thrones.
```
GET http://127.0.0.1:8000/rating/
```

With the following query parameter(Optional):

| Query Parameter       | Description    |
| ------------|------------------|
| more_than | The number as an integer e.g., 1|

The response is the list of rating that equal or higher than your provide(more_than).

Example response:
```
[
  {
    "rating": 9,
    "total_votes": 46180,
    "description": "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army.",
    "id": 1,
    "title": "Winter Is Coming"
  },
 ...
]
```

Where an Rating object is:
| Field        | Type |   Description                    |
|------------|--------|--------------------------------|
| rating       | integer| The rating point from IMDb rating e.g., 9 |
| total_votes| integer | The number of voters from IMDb rating e.g., 46180  |
| description | string | The episode description from the IMDb rating e.g., "Eddard Stark is torn between his family and an old friend when asked to serve at the side of King Robert Baratheon; Viserys plans to wed his sister to a nomadic warlord in exchange for an army." |
| id       | integer | The id of the rating e.g., 1 |
| title   | string |The title of the episode from the IMDb e.g., "Winter Is Coming"  |

Possible errors:

| Error code           | Description                                     |
| ---------------------|-------------------------------------------------|
| 422 Unprocessable Entity| 	Validation Error |