# scrapyard
scrapyard.knijn.space

## Contributing

Contributions are welcome!

### Prerequisites

- [uv](https://docs.astral.sh/uv/)
- Python 3.15 or newer (see `.python-version`)

### Local Setup

1. Fork the repository and clone your fork:
   ```sh
   git clone https://github.com/<your-username>/scrapyard.git
   cd scrapyard
   ```
2. Install dependencies (including `zensical` for documentation):
   ```sh
   uv sync
   ```

### Editing & Previewing Documentation

Documentation pages live in `docs/` and are configured in `zensical.toml`.

- Start a local preview server:
  ```sh
  uv run zensical serve
  ```
- Build the static site:
  ```sh
  uv run zensical build --clean
  ```

### Submitting Changes

1. Create a new branch for your changes:
   ```sh
   git checkout -b my-change
   ```
2. Make your edits and verify the site builds cleanly (`uv run zensical build --clean`).
3. Commit and push your branch, then open a pull request against `main`.

