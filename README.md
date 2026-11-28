# Eigatsu Movies

Repository containing the movie catalogue used by **Eigatsu**, a personal movie recommendation application.

The catalogue is maintained manually and stored in JSON format. Eigatsu retrieves this file remotely to display its curated movie selection.

## Repository structure

```text
eigatsu-movies/
├── movies.json
└── README.md
```

## Data format

Movies are stored in `movies.json` using a structured JSON format.

Example:

```json
{
  "movies": [
    {
      "id": "tt27503384",
      "title": "Perfect Days",
      "year": 2023,
      "runtime": 124,
      "poster": "https://example.com/poster.jpg",
      "plot": {
        "es": "Sinopsis en español.",
        "en": "Synopsis in English.",
        "ja": "日本語のあらすじ。"
      },
      "featured": true,
      "categories": ["drama", "japan"]
    }
  ]
}
```

### Fields

| Field | Description |
|---|---|
| `id` | Unique movie identifier (IMDb ID) |
| `title` | Original movie title |
| `year` | Release year |
| `runtime` | Duration in minutes |
| `poster` | External poster image URL |
| `plot` | Movie synopsis in supported languages |
| `featured` | Whether the movie is featured |
| `categories` | Movie categories or tags |

## Accessing the catalogue

The JSON file is publicly accessible through GitHub.

Raw URL:

```text
https://raw.githubusercontent.com/USERNAME/eigatsu-movies/main/movies.json
```

Eigatsu retrieves the catalogue using JavaScript's Fetch API:

```javascript
const response = await fetch(
  'https://raw.githubusercontent.com/USERNAME/eigatsu-movies/main/movies.json'
)

const data = await response.json()
const movies = data.movies
```

Replace `USERNAME` with the GitHub account that owns this repository.

## Languages

Movie descriptions support:

- `es` — Spanish
- `en` — English
- `ja` — Japanese

## Maintenance

The catalogue is manually curated. New movies and updates are added directly to `movies.json`.

Every change should preserve valid JSON syntax and the established data structure.

## About Eigatsu

Eigatsu is a personal project focused on sharing a carefully selected collection of movies and recommendations.

This repository contains catalogue data only. It does not contain the application source code.

---

*Part of the Eigatsu project.*