# Routes
### "/" GET: 
Main Player page. Shows a list of the tracks in library (w/ tabs "Songs", "Artists").
There is a floating Player as well - it shows a standard Layout (Album cover, song timeline, back-play/pause-forward and repeat buttons)
On the client side there are settings buttons as well - to control current server address and a link to the manual song sort page.
### "/song" POST:
User can send a song to the server. If the filename is "%song_name% - %artist_name%" then the further sorting will be easier.
### "/manage_tags" GET:
User sends an "song_name" as request argument and gets its JSON form (title, artist, album, cover, spotify_album, spotify_artist, spotify_title, spotify_album_art)
### "/manage_tags" POST:
User returns filled JSON form from GET request and server should overwrite song tags. After all the checks the song should be added to the storage folder and to the song database
### "/list" GET:
User becomes a JSON form with one of the several lists: 
"unmanaged" - songs, which are added, but not sorted
"playlist" - current playlist
"songs" - all the sorted songs
### "/list" POST:
User sends a playlist to the server
### "/song" GET:
Returns a song as file ("current", "next" and "previous" are parameters)
# Sockets
### "/status", "get_status":
Returns next data:
'status', 'current_time', 'remaining_time'
### "/status", "check_music_folder":
Server rechecks the music folder to find new songs.
### "/status", "play_pause":
Play/pause switch.
### "/status", "play_next" / "play_previous":
Play next/previous song