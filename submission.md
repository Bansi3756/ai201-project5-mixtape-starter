# Mixtape Bug Hunt Submission

## AI Usage

I used AI to help understand the service files and trace where each bug was coming from. I asked it to explain what the main functions did and then checked the code myself to make sure the explanation matched what was actually happening. I also used it to help write clearer root cause notes after I reproduced and fixed the bugs.

## Codebase Map

### Main Files

* `app.py`: Sets up the Flask app and database.
* `models.py`: Defines the database models like users, songs, playlists, ratings, listening events, and notifications.
* `routes/`: Handles the API endpoints and passes work to the service files.
* `services/`: Contains most of the app logic.
* `seed_data.py`: Creates test data for the app.
* `submission.md`: My write-up for the bugs I fixed.

### Service Files

* `search_service.py`: Handles song search.
* `playlist_service.py`: Handles playlist creation and playlist song lookup.
* `notification_service.py`: Handles ratings and notifications.
* `feed_service.py`: Handles friend activity and “listening now.”
* `streak_service.py`: Handles listening streaks.

### Pattern I Noticed

The app keeps the routes and logic separate. The route files mostly receive requests and return JSON. The service files do the real work, so that is where I focused while debugging.

### Example Data Flow

For song search, the user sends a request like:

```bash
GET /songs/search?q=Anthem
```

The route reads the query and calls `search_songs()` in `search_service.py`. That function searches the database for songs where the title or artist matches the query, then returns the results as JSON.

For rating a song, the route calls `rate_song()` in `notification_service.py`. That function checks the score, finds the song and user, saves the rating, and after my fix, creates a notification for the original song sharer.

---

## Issue #3 — Duplicate song search results

### How I reproduced it

I ran:

```bash
curl "http://127.0.0.1:5000/songs/search?q=Anthem" | python3 -m json.tool
```

The issue was that `Crown Heights Anthem` could show up more than once because it had multiple tags.

### How I found the root cause

I checked the search route and followed it to `search_songs()` in `services/search_service.py`. The query was joining songs with the `song_tags` table. That made me look for a duplicate row problem.

### The root cause

The search query joined songs to their tags. If a song had three tags, the join could return that same song three times. The function returned the results without removing duplicates.

### My fix and side-effect check

I added `.distinct()` to the search query so each song only comes back once.

After the fix, I ran the same search again:

```bash
curl "http://127.0.0.1:5000/songs/search?q=Anthem" | python3 -m json.tool
```

The response returned `"count": 1`, and `Crown Heights Anthem` only showed once.

---

