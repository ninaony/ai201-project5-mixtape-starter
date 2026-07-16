## AI Usage

I used AI to understand the code and how it works. It helped break down what exaclty seed.py and models.py were doing as I'm unfamiliar with SQL. I also used it to help me when I wasn't able to reduce one of the bugs. See [Issue #3](#issue-3--the-same-song-keeps-showing-up-twice-in-search)

## Code repo map

Routes- These modules contain endpoints that get called when a user action in the UI triggers it. The UI is nonexistent for this project i.e. there’s no physical site to press buttons, so you are a call in curl command.

Feed.py has two GET endpoints. They both make calls to functions in the feed_service module

1. listening_now():
   1. Calls get_freeds_listening_now()
   2. Returns the friends of the current user currently listening on the platform.
2. activity():
   1. Calls get_activity_feed()
   2. Returns the user feed of the current user.

Playlists.py has two POST and two GET endpoints. They make calls playlist_service module and add_song() makes a call to the notification_service module

1. create():
   1. Gets playlist identification information from the request.
   2. Calls create_playlist() for playlist generation
   3. Returns the newly created playlist with provided information.
2. get_detail():
   1. Calls get_playlist()
   2. Returns playlist details of provided playlist id
3. get_songs()
   1. Calls get_playlist_songs()
   2. Returns songs from the provide playlist id
4. Add_song()
   1. Gets song id and the user who added the song from the request
   2. Calls add_to_playlist() with provided information
   3. Returns a helper message confirming action was successful

Songs.py has two POST and two GET endpoints. They make calls to functions in the search_service, notification_service, and streak_service modules.

1. search():
   1. Gets query information from request
   2. Calls search_songs() with query results (search_service module)
   3. Returns search results
2. get_song_detail()
   1. Calls get_song() with provided song_id (search_service module)
   2. Returns song details
3. rate():
   1. Gets user id and score from request
   2. Calls rate_song (notification_service module)
   3. Returns the rating
4. listen()
   1. Gets user id from request.
   2. Calls record_listening_event() (streak_service module)
      - Calls update_listening_event()
   3. Returns event

Users.py has three GET and one POST endpoints. They call functions from the app, streak_service and notification_service modules.

1. get_user():
   1. Gets user object from database from provided user_id
2. streak()
   1. Calls get_streak with provided user_id
   2. Returns streak of the user
3. notifications()
   1. Gets page attribute to understand whether user wants unread or all notifications
   2. Calls get_notifications() (notification_service)
   3. Returns notifications and the count
4. read_notification()
   1. Calls mark_as_read() with the provided notification_id
   2. Return a helper message confirming message is read

## Bug fixes

### Issue #2 - Friends Listening Now shows people from yesterday

I reproduced this issue by hitting the listen endpoint as Darius (the friend) on one day and then checking Novia's feed the next day.

I found the root cause pretty easily because the threshold was the first constant I saw. I thought it was weird that it was hard coded to 2024 instead of just checking to see if it was the same day. Seed.py stated that the threshold should be 30 minutes or less though.

I fixed it by changing 24 hours to 30 min, and it worked. The friend disappeared from the feed. I did not check additional functionality because that function didn't seem to affect any other ones directly.

### Issue #3 — The same song keeps showing up twice in search

I wasn't able to reproduce this issue as I tried multiple times searching with the query "Anthem" and "Crown" and other words in the provided song to see if the results would match what they were saying.

The only file I looked at after the end point was search() because that was the only function that wrote to that endpoint direclty or indirectly. I had to consult Anthropic for this one because I'm confused and at first glance, the database query looked correct.

I did not end up fixing it because again, it was working correclty, but what AI suggested was that the conditional code path was based on the number of tags a song had. Since the left joins each tag with a row of the same song that its attached to, a song gets a number of rows relative to teh number of tags. Claude suspected that some deduplicate cleanup wa shappening in the backend.

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

I wasn't able to reproduce this issue because my local environment stopped working, and so I kept getting not found errors even though I was using ids I found in the table, so I just traced htis manually and confirmed with AI.

The bug is that there is no listening event created in the rate function while there i sone created for the add song function.
