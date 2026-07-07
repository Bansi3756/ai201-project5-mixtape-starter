# Mixtape Bug Hunt Submission

## AI Usage

I used AI to help understand the service files and trace where each bug was coming from. I asked it to explain what the main functions did, then checked the code myself to make sure the explanation matched what was actually happening. I also used it to help make my root cause notes clearer after I reproduced and fixed the bugs.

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

## Issue #5 — Last song in playlist missing

### How I reproduced it

I fetched a playlist’s songs with:

```bash
curl "http://127.0.0.1:5000/playlists/<playlist_id>/songs" | python3 -m json.tool
```

The playlist was missing the last song in the list.

### How I found the root cause

I followed the playlist songs endpoint to `get_playlist_songs()` in `services/playlist_service.py`. The query was getting the songs in order, so I checked the return line.

### The root cause

The function returned:

```python
songs[:-1]
```

That means “all songs except the last one.” So even though the database query got all the songs, the function removed the last song before returning the response.

### My fix and side-effect check

I changed:

```python
return [song.to_dict() for song in songs[:-1]]
```

to:

```python
return [song.to_dict() for song in songs]
```

After the fix, I fetched the playlist again and the last song showed up. The playlist order still worked because the query still sorts by position.

---

## Issue #4 — Rating notification missing

### How I reproduced it

I rated a song as a user who did not originally share it:

```bash
curl -X POST "http://127.0.0.1:5000/songs/<song_id>/rate" \
  -H "Content-Type: application/json" \
  -d '{"user_id":"<rater_user_id>","score":5}'
```

Then I checked the original sharer’s notifications:

```bash
curl "http://127.0.0.1:5000/users/<song_owner_user_id>/notifications" | python3 -m json.tool
```

The rating saved, but no notification was created.

### How I found the root cause

I compared the playlist notification code with the rating code in `notification_service.py`. `add_to_playlist()` created a notification, but `rate_song()` only saved the rating and returned it.

### The root cause

The rating feature was missing the notification step. The rating was saved correctly, but the app never created a `Notification` record for the person who shared the song.

### My fix and side-effect check

I added this after the rating was saved:

```python
if song.shared_by != user_id:
    create_notification(
        user_id=song.shared_by,
        notification_type="song_rated",
        body=f"{rater.username} rated your song '{song.title}' {score} stars.",
    )
```

After the fix, I rated another user’s song again and checked their notifications. A new `song_rated` notification appeared. I also checked that the rating still saved correctly.

---

## Issue #1 — Listening streak resets on Sunday

### How I reproduced it

I checked the streak logic in `services/streak_service.py` and reproduced the Sunday case by using a user whose `last_listened_at` was Saturday and then running the streak update for Sunday. The streak reset to 1 instead of increasing by 1.

### How I found the root cause

I followed the streak endpoint to `update_listening_streak()` in `streak_service.py`. The function calculates how many days passed since the last listen. The suspicious part was the condition that handled consecutive days.

### The root cause

The code only increased the streak when `days_since_last == 1` and `today.weekday() != 6`. In Python, Sunday is `6` for `weekday()`. That meant a Saturday-to-Sunday listen was treated like a missed day, even though it was actually consecutive.

### My fix and side-effect check

I removed the weekday check and made the streak increase whenever `days_since_last == 1`.

I changed:

```python
elif days_since_last == 1 and today.weekday() != 6:
    user.listening_streak += 1
```

to:

```python
elif days_since_last == 1:
    user.listening_streak += 1
```

After the fix, a Saturday-to-Sunday listen increased the streak instead of resetting it. Same-day listens still did not double-count, and skipped days still reset the streak.

---

## Issue #2 — Friends Listening Now shows people from yesterday

### How I reproduced it

I checked the Friends Listening Now logic using a friend whose last listen was from the previous night. When I fetched the listening-now endpoint the next morning, that friend still appeared because the listen was less than 24 hours old.

### How I found the root cause

I followed the listening-now endpoint to `get_friends_listening_now()` in `services/feed_service.py`. The function used a cutoff time to decide which listening events counted as recent.

### The root cause

The code used a 24-hour cutoff:

```python
cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD
```

Since `RECENT_THRESHOLD` was 24 hours, a song played yesterday at 11 PM could still appear today at 9 AM. That did not match the feature expectation, which was to show friends who listened today.

### My fix and side-effect check

I changed the cutoff to the start of the current calendar day instead of the last 24 hours:

```python
now = datetime.now(timezone.utc)
cutoff = datetime(now.year, now.month, now.day, tzinfo=timezone.utc)
```

After the fix, listens from yesterday no longer appeared in Friends Listening Now the next morning. Listens from today still appeared, and the function still only returned the most recent song per friend.

---

## Commit Check

I committed each fix separately:

```text
fix: deduplicate song search results
fix: include last song in playlist response
fix: notify song sharer when song is rated
fix: keep listening streak across Sunday
fix: limit listening now feed to today
```

I checked the commits with:

```bash
git log --oneline
```
