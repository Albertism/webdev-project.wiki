In http://localhost:3000/project/index.html#!/test, I created a page that allows users to search other users' profiles, using an overwatch API.

If you have a BattleTag with Overwatch stats, you can enter your own to see your stats. If not, you can check out the developers stats: Alblanca#1581 or Tsundere#12164. 

API: https://github.com/SunDwarf/OWAPI/blob/master/api.md

API's GET request only currently uses one method, but there exists many methods that can fetch everything about a given User.

This data can be used for us to cross-check Blizzard's authentication API, to validate certain Users' ranks and certify them as Coaches.

For our current design, we are currently only using Rank stats and competitive score records to validate (and display) a user's rank and display their most played hero as their profile icon. However, since this API also brings a lot of different stats about a User, we might possibly implement more rich features that utilizes them.


