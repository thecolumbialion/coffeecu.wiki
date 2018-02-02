## How to add a database dump when testing locally
`mongorestore -h 127.0.0.1 --port 3001 -d meteor /PATH/TO/DB/DUMP/db_dump/coffeecu`

The dump contains two directories, db_dump and images. Be sure to point the mongorestore command at `/db_dump/coffeecu` as described above.

- coffeecu: currrent working database for website
- coffeecuold: 2016 version of the database
- coffeecucopy: copy of coffeecu database used for testing.

## How to create a database dump

TODO how???

