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

and here's the typescript type checking I do for it:

```ts

export interface GamesStructure {
    title: string;
    rating: string;
    releaseDate: string;
    url: string;
    tags: string[];
    image: string;
}

export interface JsonStructure {
    YoooJsonWorks: boolean;
    games: GamesStructure[];
}

```
If Retini recognizes this structure the url will be added to your home screen and can be loaded with one click. The site will open your file embeded in the site so it ill stay out of your search history.