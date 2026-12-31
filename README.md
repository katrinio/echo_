<div align="center">

<img src="src/static/icons/pwa-icon-192x192.png" width="96" alt="echo_ app icon" />

# echo_

A quiet journal for the moments that stay with you.

Not every day needs to become an entry.  
Life doesn’t need a log of everything. Just milestones.

[Get started](#getting-started) · [Documentation](docs/architecture.md) · [Contributing](CONTRIBUTING.md)

[![Python](https://img.shields.io/badge/Python-3.14%2B-40583f)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/License-MIT-40583f)](LICENSE)
![Keyboard first](https://img.shields.io/badge/keyboard-first-40583f)

<img src="docs/screenshots/readme-timeline.webp" width="720" alt="Jamie's timeline of ten milestones from the start of summer to Moth growing up in November" />

</div>

---

## Why

The best part isn't writing things down.  
It's looking back and seeing how everything fits together.

echo_ is a personal milestone journal. Record a moment when it matters,
give it a date and a few tags, and come back to it whenever you want.

No daily entry quota. No streaks to maintain.

## Features

### Timeline

A chronological record of moments worth keeping. Add and edit milestones,
with a title, date, description, and tags.

### Milestones

Some memories need a paragraph. Others need a single line.

<img src="docs/screenshots/readme-milestone.webp" width="720" alt="Found Moth, Jamie’s 17 July entry about finding a muddy puppy near the beach, tagged Cornwall and Moth" />

### Tags and search

Give related moments the same tag, browse them together, or find an entry
by searching its title or description.

<img src="docs/screenshots/readme-tag.webp" width="720" alt="Five milestones tagged MOTH, from finding the puppy in July to seeing him grow up in November" />

### Terminal

Most things start from the terminal.

It is not a shell.  
Just enough CLI to get around.

Press `/` to focus the terminal input, then try:

| Command | Action |
| --- | --- |
| `new` | Create a milestone |
| `tags` | List your tags |
| `tag SUMMER` | Browse milestones with a specific tag |
| `search beach` | Find a moment by title or description |
| `random` | Rediscover a random milestone |
| `tree` | Open the chronological tree |
| `help` | Show available commands |

<img src="docs/screenshots/readme-terminal.webp" width="720" alt="Jamie’s tree command groups the 2026 milestones by month, including the falling out and reunion with Alfie" />

See [keyboard controls](docs/controls.md) for more.

### On smaller screens

The journal is also accessible in a mobile browser.

<img src="docs/screenshots/readme-mobile.webp" width="390" alt="Mobile view of Jamie’s journal tree with July, August, September and November entries above the terminal prompt" />

## Getting started

echo_ is designed as a personal, self-hosted journal.

Requirements: Python 3.14 or newer, Poetry and npm for the development setup.

```bash
git clone https://github.com/katrinio/echo_.git
cd echo_
poetry install
npm install
cp .env.example .env
```

Configure your own password, session secret and database settings in `.env`.
Apply the database migrations and start the application:

```bash
poetry run alembic -c src/orm/alembic.ini upgrade head
poetry run echo-run
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000).

For configuration, testing and additional setup details, see the
[development guide](docs/development.md).

## Built with

`Python` · `FastAPI` · `Jinja2` · `SQLAlchemy` · `Pydantic` · `SQLite` · `Alembic` · `Vanilla JS`

## Principles

- Server-rendered HTML.
- Keyboard-first navigation.
- No frontend framework.
- Minimal JavaScript.
- A personal journal, not another social feed.

## Documentation

| Document | Description |
| --- | --- |
| [Development](docs/development.md) | Local setup and quality checks |
| [Architecture](docs/architecture.md) | Application structure, routes and configuration |
| [Controls](docs/controls.md) | Keyboard shortcuts and terminal navigation |
| [Releases](docs/releases.md) | Versioning and release conventions |
| [Contributing](CONTRIBUTING.md) | Development workflow and conventions |

## Development

echo_ is an independent, open-source project by
[Katrin](https://github.com/katrinio).

Issues, feedback, and contributions are welcome.

## License

[MIT License](LICENSE) · Copyright © 2026 Katrin Torsunova.
