## Branch Creation

Locally, create new branch off of `staging`:

```sh
git checkout staging
git checkout -b stage/my-feature
```

Merge your feature branch into the new `stage/my-feature` branch:

```sh
git merge my-feature
```

## Initial Deploy 

In Heroku admin, go to the Deploy tab and follow instructions for adding the app as a remote:

```sh
heroku git:remote -a cryptic-river-54210 --remote my-feature
```

In Heroku admin, go to Settings and make sure the buildpack order is Node, then Python.

Locally, edit your `.yarnrc` file and delete the line that says: `--install.pure-lockfile true` if it's present. You'll
need to re-add it later before you deploy.

Locally, run `yarn`.

Locally, add the new `yarn.lock` file and commit.

Push your branch to Github: `git push -u origin stage/my-feature`

Push to Heroku to deploy: `git push my-feature stage/my-feature:master`

## After First Deploy

After first deploy, you need to setup the initial data in the DB:

Locally, run `heroku run bash -r my-feature` to get an interactive shell that lets you interact with your deployed app.

Then, run `./initial-data.sh`. This will create the database, setup the tables, and seed the necessary content.

When deploy succeeds and is complete, switch back to your feature branch `git checkout my-feature`.

## Subsequent deploys

Make changes to feature branch as usual, commit, etc.

Checkout your staging branch `git checkout stage/my-feature`.

Merge your feature branch in `git merge my-feature`

Push to Github and heroku:

```sh
git push origin stage/my-feature
git push my-feature stage/my-feature
```

