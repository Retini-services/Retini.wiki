To pass the home screen and enter the site, enter a link to a [JSON](https://en.wikipedia.org/wiki/JSON) file containing `"YoooJsonWorks": true,` If your [JSON](https://en.wikipedia.org/wiki/JSON) file Contains `"YoooJsonWorks": true,` then it checks for the correct file structure. The correct file structure is shown below.
```json
"games": [
  {
    "title": "Game Name Here",
    "rating": "Its out of 5",
    "releaseDate": "MM/DD/YYYY",
    "url": "https://example.com/game-link",
    "tags": [
      "Tag1",
      "Tag2",
      "Tag3"
    ],
    "image": "https://example.com/image-url.jpg"
  }
]
```

If Retini recognizes this structure, the games on the file will be added to the list of games in the app. The site will open your file embedded into the site so it will stay out of your search history. If you need examples or files you can use visit the  [Premade JSON files](https://github.com/Retini-services/Retini/wiki/Premade-JSON-files) page.