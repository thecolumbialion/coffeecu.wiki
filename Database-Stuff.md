## How to poke around Mongo on the server
1. `ssh root@coffeecu.com` (check mup.js for the password) (TODO: disallow root access)
2. `mongo` (TODO: have db access not be unrestricted, lol)

Useful commands: 
- `show dbs` to show all databases on the server and `use <db>` to use a database. `use coffeecu` will select the production database.
- `show collections` to show existing collections. (Collections in Mongo are like tables in SQL)
- `db.<collection name>.find()` to print the first few objects in the collection, and `it` to keep printing more. For instance, `db.uni.find()`
- 

Guide to collections:
- users
- cronHistory
- meteor_accounts_loginServiceConfiguration
- meteor_oauth_pendingCredentials
- uni
- people-master
- people-rejected
- people-pending
- meetings

## How to add a database dump when testing locally
`mongorestore -h 127.0.0.1 --port 3001 -d meteor /PATH/TO/DB/DUMP/db_dump/coffeecu`

The dump contains two directories, db_dump and images. Be sure to point the mongorestore command at `/db_dump/coffeecu` as described above.

- coffeecu: currrent working database for website
- coffeecuold: 2016 version of the database
- coffeecucopy: copy of coffeecu database used for testing.

## How to create a database dump

TODO how???

