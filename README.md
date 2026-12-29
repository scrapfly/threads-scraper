<p align="center">
  <a href="https://scrapfly.io/scrapers/threads"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Threads Scraper for Python. Public profiles and posts." width="100%">
  </picture></a>
</p>

# Threads Scraper for Python

Use a profile URL with `scrape_profile`. For a particular conversation, pass the post URL to `scrape_thread`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-threads) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/threads-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [threads.py](threads.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_profile` | `url` | None |
| `scrape_thread` | `url` | None |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_profile '{"url": "URL"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_profile`

```json
{
  "type": "object",
  "properties": {
    "user": {
      "type": "object",
      "properties": {
        "is_private": {"type": "boolean"},
        "is_verified": {"type": "boolean"},
        "profile_pic": {"type": "string"},
        "username": {"type": "string"},
        "full_name": {"type": "string"},
        "bio": {"type": "string"},
        "bio_links": {"type": "array", "items": {"type": "string"}},
        "followers": {"type": "integer"}
      }
    },
    "threads": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": {"type": "string"},
          "pk": {"type": "string"},
          "published_on": {"type": "integer"},
          "code": {"type": "string"},
          "username": {"type": "string"},
          "user_pic": {"type": "string"},
          "user_verified": {"type": "boolean"},
          "user_pk": {"type": "string"},
          "user_id": {"type": ["string", "null"]},
          "has_audio": {"type": ["boolean", "null"]},
          "reply_count": {"type": ["integer", "null"]},
          "like_count": {"type": ["integer", "null"]},
          "image_count": {"type": ["integer", "null"]}
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_thread</code> · thread, replies</summary>

```json
{
  "type": "object",
  "properties": {
    "thread": {
      "type": "object",
      "properties": {
        "id": {"type": "string"},
        "pk": {"type": "string"},
        "published_on": {"type": "integer"},
        "code": {"type": "string"},
        "username": {"type": "string"},
        "user_pic": {"type": "string"},
        "user_verified": {"type": "boolean"},
        "user_pk": {"type": "string"},
        "user_id": {"type": ["string", "null"]},
        "has_audio": {"type": ["boolean", "null"]},
        "reply_count": {"type": ["integer", "null"]},
        "like_count": {"type": ["integer", "null"]},
        "image_count": {"type": ["integer", "null"]}
      }
    },
    "replies": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": {"type": "string"},
          "pk": {"type": "string"},
          "published_on": {"type": "integer"},
          "code": {"type": "string"},
          "username": {"type": "string"},
          "user_pic": {"type": "string"},
          "user_verified": {"type": "boolean"},
          "user_pk": {"type": "string"},
          "user_id": {"type": ["string", "null"]},
          "has_audio": {"type": ["boolean", "null"]},
          "reply_count": {"type": ["integer", "null"]},
          "like_count": {"type": ["integer", "null"]},
          "image_count": {"type": ["integer", "null"]}
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/threads-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
