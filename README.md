# DB-SongRanking-K-pop

This repository holds the K-pop dataset for [SongRanking](https://github.com/tranbao0/SongRanking).

## Contents

The repository stores five tables as SQL files.

- `channels.sql`: K-pop channels for artists, labels, distributors, and broadcasters on YouTube.
- `videos.sql`: Official music videos, audio art tracks, dance practices, performance videos, and live stages.
- `songs.sql`: Song groupings that combine uploads of the same song into one entry.
- `view_snapshots/`: Monthly files that record daily view snapshots from YouTube for each video.
- `rejected_videos/`: Monthly files that list skipped uploads.

## Clone the dataset

To download the SQL files directly, clone this repository:

```bash
git clone https://github.com/tranbao0/DB-SongRanking-K-pop.git
```

## Rebuild the SQLite database

[SongRanking](https://github.com/tranbao0/SongRanking) builds a local SQLite database from these files.
You need Python 3.10 or newer and Git.

1. Clone the SongRanking repository:

   ```bash
   git clone https://github.com/tranbao0/SongRanking.git
   ```

2. Open the `SongRanking` folder:

   ```bash
   cd SongRanking
   ```

3. Install the Python packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Copy the example environment file:

   ```bash
   cp .env.example .env
   ```

5. Set `REGISTRY_DATA_REPO_URL` in `.env` to this repository:

   ```text
   REGISTRY_DATA_REPO_URL=https://github.com/tranbao0/DB-SongRanking-K-pop.git
   ```

6. Build the local SQLite database:

   ```bash
   python run.py pull
   ```

`python run.py pull` clones this repository into `data/.registry-data` and creates `data/.registry_working.db`.
Run `python run.py pull` again to update your local database.

## License and attribution

This dataset uses the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](LICENSE) license.

You can use this dataset for free in personal projects, research, and non-commercial lists.
When you share or adapt this dataset, give credit to **K-pop Songs Rankings**.
Include a link to the [CC BY-NC-SA 4.0 license](https://creativecommons.org/licenses/by-nc-sa/4.0/).
Publish any adapted version under the same license.
