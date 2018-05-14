
##### Design document postgresql database ingestion in data lake


##### Purpose

Currently access to transaction data is only available via postgresql follower database. Because this database lives in heroku space, we don't have much control to make it more scalable, performant. Idea of this process is pull this data into analytics space which we will have full control on.

#### This process has two parts
##### 1) Export incremental data onto S3:
Important functions
* Export data from heroku following database onto s3 at regular interval.
* Run interval should be configurable
* Data should be appropriately partitioned on s3
* Meta entry should be posted into RDS Metadata db so downstream process can ingest into data lake

##### 2) Data Lake ingestion:
Important functions
* Process all available entries in RDS metadata db.
* Run interval should be configurable
* If we use AWS glue process, schema versioning will be maintained by glue. If we use spark, we will need to 

### High level diagram is shown below
![PG DB Ingestion Process](https://www.lucidchart.com/publicSegments/view/aceaee42-850e-4b5c-81af-1b1b03119b7b/image.png)

