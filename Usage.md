To pass the home screen and enter the site, enter a link to a JSON file containing `"YoooJsonWorks": true,` If your JSON file Contains `"YoooJsonWorks": true,` then it checks for the correct file structure. The correct file structure is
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

If Retini recognizes this structure, the games on the file will be added to the list of games in the app. The site will open your file embedded into the site so it i'll stay out of your search history.