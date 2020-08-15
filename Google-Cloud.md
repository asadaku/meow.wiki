The cloud infrastructure used for this project is Google Cloud. Specifically, Google Cloud Storage and Google Cloud PostgreSQL

***

## Google Cloud SDK Installation
To install the google cloud sdk on Ubuntu, follow the instructions here:
https://cloud.google.com/sdk/docs/downloads-apt-get

***

## Google Cloud Storage Setup
To set up google cloud storage, you need to set up some buckets. My default, the buckets `Meow` will look for are `meow-unverified-bucket` and `meow-verified-bucket`.
https://cloud.google.com/storage/docs/quickstart-gsutil

***
## Google Cloud Database Setup
The basic guide for setting up a postgresql database are https://cloud.google.com/sql/docs/postgres/quickstarts

### Local postgresql db for local testing
In order to test without incurring charges, you can create a db, populate it, and then delete it after you are done. I opted for  using a cloud sql proxy to interact with the db instance. No idea of the difference but here goes:
https://cloud.google.com/sql/docs/postgres/quickstart-proxy-test

1. Create the instance using:
```
gcloud sql instances create myinstance1 --tier=db-f1-micro --region=us-central1 --database-version=POSTGRES_12
gcloud sql users set-password postgres --instance=<instance_name> --password=<instance_password>
```
This takes a while actually. You can see the instances you've got active by doing:
```
gcloud sql instances list
```

2. Connect your proxy to the instance. This is how Django will communicate with it:
```
cloud_sql_proxy -instances=meow-286507:us-central1:myinstance1=tcp:5432
2020/08/15 16:27:21 failed to setup file descriptor limits: failed to set rlimit {&{8500 4096}} for max file descriptors: invalid argument
2020/08/15 16:27:22 Listening on 127.0.0.1:5432 for meow-286507:us-central1:myinstance1
2020/08/15 16:27:22 Ready for new connections
```
No idea what that file descriptor junk is. I got the `meow-286507:us-central1:myinstance1` specific to my instance by doing `gcloud sql instances describe myinstance1`.

3. Now that the proxy is ready, we can connect to our cloud database through it! First install postgresql client `sudo apt-get install postgresql`. Then connect to the database:
```
psql "host=127.0.0.1 port=5432 sslmode=disable user=postgres"
```
Now create the database that Django will connect to:
```
asadali:googlesqlproxy$ psql "host=127.0.0.1 port=5432 sslmode=disable user=postgres"
Password: 
psql (10.12 (Ubuntu 10.12-0ubuntu0.18.04.1), server 12.1)
WARNING: psql major version 10, server major version 12.
         Some psql features might not work.
Type "help" for help.

postgres=> CREATE DATABASE meow;
CREATE DATABASE

```

Kill the instance after you're done using the command
```
gcloud sql instances delete <instance_name>
```