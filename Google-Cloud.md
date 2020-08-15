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

Create the instance using:
```
gcloud sql instances create myinstance1 --tier=db-f1-micro --region=us-central1 --database-version=POSTGRES_12
gcloud sql users set-password postgres --instance=<instance_name> --password=<instance_password>
```
This takes a while actually. You can see the instances you've got active by doing:
```
gcloud sql instances list
```

Kill the instance after you're done using the command
```
gcloud sql instances delete <instance_name>
```
copied from https://cloud.google.com/sql/docs/postgres/start-stop-restart-instance#gcloud_1