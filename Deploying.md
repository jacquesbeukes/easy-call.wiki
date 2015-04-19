# Deploying
EasyCall is written with [Heroku](heroku.com) in mind as the target platform.  There is nothing explicitly tying it to this target and you could set up your own hosting from scratch, but all the known running instances of the app lives on Heroku, so it is an easy place to start.

## Local checkout

The build script assumes you will have two heroku instances linked from your local checkout:  staging and production.  Maybe you will need more, or less.  See the Heroku docs on [multiple environments](https://devcenter.heroku.com/articles/multiple-environments).

## Heroku Plugins

* [Heroku Postgres](https://elements.heroku.com/addons/heroku-postgresql)

## Heroku Config Variables

* ```BUILDPACK_URL``` => ```https://github.com/heroku/heroku-buildpack-python```  (essential because Heroku will build the app as Node.js otherwise)
* ```DATABASE_URL```, ```HEROKU_POSTGRESQL...``` => you get these automatically from the Heroku Postgres plugin
* ```AWS_ACCESS_KEY_ID``` => access key for an IAM user with access to your bucket
* ```AWS_SECRET_ACCESS_KEY``` => secret access key for the user above
* ```S3_BUCKET``` => the S3 bucket you want to export your CSV files to

The command for setting config variables when you have multiple apps looks like this:

```
$ heroku config:set --app random-envname-1234 AWS_ACCESS_KEY_ID=KJHHFGHGHFHBVDF S3_BUCKET=my-awesome-bucket
```