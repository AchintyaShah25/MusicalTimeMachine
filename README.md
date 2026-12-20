# MusicalTimeMachine

## TL;DR
Enter a date and the script scrapes that day's Billboard Hot 100, then creates a private Spotify playlist of those songs.

## What
`main.py` asks for a date (`YYYY-MM-DD`), scrapes song titles and artists from `billboard.com/charts/hot-100/<date>/` and searches Spotify for each title, filtered to that year. It then creates a private playlist named `<date> Billboard Hot 100 playlist` and adds every track it found. Songs it can't find are printed to the console.

## Why
A learning project built while following Angela Yu's *100 Days of Code: The Complete Python Pro Bootcamp*, to practise combining web scraping with an OAuth-authenticated API (Spotify).

## How

### Data
- Billboard Hot 100 chart page for the chosen date, scraped live.
- Spotify Web API search results.

### Approach
1. Scrape titles from `h3.a-no-trucate` and artists from `span.a-no-trucate` with BeautifulSoup.
2. Authenticate with `spotipy.oauth2.SpotifyOAuth` (scope `playlist-modify-private`) and take the token with `get_cached_token()`.
3. For each title, search `track:<title> year:<year>` and keep the first result's URI.
4. Create the private playlist with `user_playlist_create` and add the tracks with `user_playlist_add_tracks`.

### Tech stack
Python, requests, BeautifulSoup4, spotipy.

## Results
No saved playlists or output in the repo.

## How to run
There is no requirements file in the repo. These dependencies come from the imports:

```bash
pip install requests beautifulsoup4 spotipy
```

1. Create an app in the Spotify Developer Dashboard and add `http://example.com` as a redirect URI (the value hard-coded in `main.py`).
2. Fill in `S_CLIENT_ID`, `S_CLIENT_SECRET` and `S_USER_ID` in `main.py`. Better: read them from environment variables, and don't commit real values.
3. Run:
   ```bash
   python main.py
   # What date Hot100 Would you like? YYYY-MM-DD
   ```

The script only *reads* a cached token (`.cache`). On a fresh setup, `get_cached_token()` returns `None` and the script crashes, so you need to run the Spotify OAuth flow once first, for example with `get_access_token()`. The scraping also depends on Billboard's CSS class names (`a-no-trucate`).

## Links
- Repo: https://github.com/AchintyaShah25/MusicalTimeMachine
- Spotipy docs: https://spotipy.readthedocs.io
