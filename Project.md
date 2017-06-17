Problem statment:
User wants to know the weather of certain places.They also want to set one place as their resident weather.

Proposed solution
I will use Yahoo weather api to weather data.

3 potential domain object
Weather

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
