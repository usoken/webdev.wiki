This UPhotoGallery provide service for user to upload their own photos and create albums. User also can look up what photos or albums that other users created by their own or shared from flickr. A user is also able to add those photos or albums the favorite list. An anonymous user will be able to see some selected photos but they wont be allowed to view some details.

Problem statment:
User wants to share their photos on web, and looks up other photos.

Proposed solution
This app will provide a database for user to store their photos online, and allow user to create albims to clean up their photos. 

3 potential domain object
Photos, albums

3 potential human users for your domain
admin,Sharer, anonymous user

3 goals that user could accomplish
Admin user: CRUD users
Anonymous user: see some selected photos
Sharer:CRUD photos/albums

2 relations with other users
Admin user: CRUD
Sharer: view photos that shared by other users, following a user

2 relations with other domain objects
Sharer:CRUD photos/albums