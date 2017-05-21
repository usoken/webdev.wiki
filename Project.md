Problem statment:
League of Legends players want to search their matching history and their friends’ matching history. They also want to look up some champion’ skills, skins and so on.

Proposed solution
I will use Riot Games API to gain user data and champions’ data.

3 potential domain object
Champions’ data, user data, data of friends of user

3 potential human users for your domain
admin, player, anonymous user

3 goals that user could accomplish
Admin user: CRUD
Anonymous user: search for champions, view champion details, view recent LOL news
Player:  look up for champions / matching history / portfolio

2 relations with other users
Admin user: CRUD
Player: view other users’ portfolio / matching history
Anonymous user: see comments about the champions that other users leave, see user portfolio image

2 relations with other domain objects
Admin user: CRUD
Player: users’ portfolio / matching history
Anonymous user: see/like comments about the champions that other users leave
