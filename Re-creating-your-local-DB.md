If you run into database errors locally and have already run the latest migrations, you can just scrap your DB and start fresh.

```sh
dropdb cfgov
createdb -O cfpb cfgov
./initial-data.sh
```