# [soundsfound] Features:

### Songs (Required)
* logged-in users can upload songs (CREATE)
* anyone who visits can listen to songs (READ)
* logged-in users can edit their uploaded songs (UPDATE)
* logged-in users can delete their uploaded songs (DELETE)

### Playlists
* logged-in users can create playlists to group songs together (CREATE)
* anyone who visits can peruse the playlists created by users (READ)
* logged-in users can edit their created playlists (UPDATE)
* logged-in users can delete their created playlists (DELETE)
( * NOTE - no cascade delete; playlists are optional and should NOT delete all uploaded songs in the playlist upon the playlist's deletion * )

## not trying to drown/defer so let's consider these below optional for now:

### Likes
* logged-in users can like songs (CREATE)
* anyone who visits can view likes on songs (READ)
* logged-in users can remove their likes on songs (DELETE)

### Comments
* logged-in users can comment on songs (CREATE)
* anyone who visits can view comments on songs (READ)
* logged-in users can edit their comments (UPDATE)
* logged-in users can delete their comments (DELETE)

## (Bonus):

### User Profiles
* upon signup & redirect, or login, a user profile page is created for each user (CREATE) (demo user has one, too)
* anyone who visits can view user profile page (READ)
* logged-in users can edit their user profile page (UPDATE)
* logged-in users can delete their account (DELETE)

### AWS Upload
if (AWS Upload === 'giving the users ability to upload their own audio files') return true;