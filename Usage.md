# Usage

Retini allows you to load your own game lists from a hosted JSON file.

## Getting Started

When you first open Retini, enter the URL of a JSON file.

For example:

https://example.com/games.json

Retini will fetch the file and check that it contains:

"YoooJsonWorks": true

This tells Retini that the file is a valid Retini game-list file.

If the file does not contain `"YoooJsonWorks": true`, Retini will reject it.

---

## JSON File Structure

A valid Retini JSON file looks like this:
```json
{
  "YoooJsonWorks": true,
  "games": [
    {
      "title": "Game Name Here",
      "rating": 4,
      "releaseDate": "01/15/2025",
      "url": "https://example.com/game-link",
      "tags": [
        "Action",
        "Adventure",
        "Multiplayer"
      ],
      "image": "https://example.com/image-url.jpg"
    }
  ]
}
```
### `YoooJsonWorks`

The file must contain:

"YoooJsonWorks": true

This identifies the file as a Retini JSON file.

The value must be the boolean `true`, not a string.

Correct:

"YoooJsonWorks": true

Incorrect:

"YoooJsonWorks": "true"

---

## Games

Games are stored inside the `games` array.

You can add as many games as you want.

Example:
```json
{
  "YoooJsonWorks": true,
  "games": [
    {
      "title": "Game One",
      "rating": 5,
      "releaseDate": "01/01/2024",
      "url": "https://example.com/game-one",
      "tags": [
        "Action"
      ],
      "image": "https://example.com/game-one.jpg"
    },
    {
      "title": "Game Two",
      "rating": 4,
      "releaseDate": "06/15/2024",
      "url": "https://example.com/game-two",
      "tags": [
        "Adventure",
        "Puzzle"
      ],
      "image": "https://example.com/game-two.jpg"
    }
  ]
}
```
Each object inside `games` represents one game.


## Game Properties

Each game contains information that Retini uses to display and open the game.

### `title`

The name of the game.

Example:

"title": "Game Name Here"

---

### `rating`

The game's rating out of 5.

Example:

"rating": 4

Ratings can range from 1 to 5.

Examples:

"rating": 5

"rating": 3

"rating": 1

---

### `releaseDate`

The game's release date.

Use the following format:

MM/DD/YYYY

Example:

"releaseDate": "01/15/2025"

---

### `url`

The URL of the game.

Example:

"url": "https://example.com/game-link"

Retini uses this URL when the user opens the game.

---

### `tags`

An array containing tags that describe the game.

Example:

"tags": [
  "Action",
  "Adventure",
  "Multiplayer"
]

You can add as many tags as needed.

---

### `image`

The URL of the game's image.

Example:

"image": "https://example.com/image-url.jpg"

The image must be publicly accessible so Retini can load it.

---

# Hosting Your JSON

Your JSON file must be hosted somewhere that Retini can access.

For example:

https://example.com/games.json

The URL should return the JSON file itself rather than a webpage containing the JSON.

For example, this is preferred:

https://example.com/games.json

Instead of:

https://example.com/games

unless `/games` directly returns the JSON.

---

# Loading a JSON File

When you enter a JSON URL, Retini will:

1. Fetch the JSON file.
2. Check for `"YoooJsonWorks": true`.
3. Validate the game data.
4. Read the games from the `games` array.
5. Add the games to Retini.
6. Allow you to browse and open the games.

If the JSON file is invalid or does not follow the expected structure, Retini will display an error.

---

# Embedded Games

Retini opens supported game URLs inside the application.

This allows you to use games without having to leave Retini.

However, some websites prevent their pages from being embedded by other websites.

If a game does not allow embedding, it may not work correctly inside Retini.

---

# Premade JSON Files

If you don't want to create a JSON file yourself, visit the [Premade JSON files](https://github.com/Retini-services/Retini/wiki/Premade-JSON-files) page.

The premade files can be used to test Retini or as examples for creating your own JSON files.

---

# Troubleshooting

## `YoooJsonWorks` Error

Make sure your file contains:

"YoooJsonWorks": true

Make sure `true` is not surrounded by quotes.

Correct:

"YoooJsonWorks": true

Incorrect:

"YoooJsonWorks": "true"

---

## Invalid JSON

Make sure your file is valid JSON.

For example, this is invalid because the closing brackets are missing:
```json
{
  "YoooJsonWorks": true,
  "games": [
    {
      "title": "Game"
    }
```
A valid version would be:
```json
{
  "YoooJsonWorks": true,
  "games": [
    {
      "title": "Game"
    }
  ]
}
```

## Images Aren't Loading

Make sure the image URL is publicly accessible.

For example:

"image": "https://example.com/game.jpg"

If the image requires authentication or blocks external requests, Retini may not be able to display it.

---

# Proxy — Coming Soon

> 🚧 **Proxy functionality is coming soon.**

Retini is planned to include a built-in proxy system.

The proxy will allow supported requests to be routed through Retini instead of connecting directly to the destination.

This is intended to improve compatibility with certain websites and services and provide additional functionality for games and other content.

The proxy will have its own documentation once it is released.

See the [Proxy](Proxy) page for more information.

---

# Quick Reference

A minimal Retini JSON file looks like this:
```json
{
  "YoooJsonWorks": true,
  "games": [
    {
      "title": "Game Name",
      "rating": 5,
      "releaseDate": "01/01/2025",
      "url": "https://example.com/game",
      "tags": [
        "Action"
      ],
      "image": "https://example.com/game.jpg"
    }
  ]
}
```
## Properties

| Property | Type | Description |
|---|---|---|
| `YoooJsonWorks` | `boolean` | Must be `true` |
| `games` | `array` | List of games |
| `title` | `string` | Game name |
| `rating` | `number` | Rating out of 5 |
| `releaseDate` | `string` | Release date in `MM/DD/YYYY` format |
| `url` | `string` | Game URL |
| `tags` | `array` | Game tags |
| `image` | `string` | Game image URL |

For more examples, visit the [Premade JSON files](https://github.com/Retini-services/Retini/wiki/Premade-JSON-files) page.