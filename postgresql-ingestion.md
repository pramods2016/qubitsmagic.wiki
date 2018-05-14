
## Design document for database ingestion into data lake from postgresql follower database


### This process has two parts
#### 1) Export incremental data from PG follower database and save it to S3 along with entries into metadata RDS database

#### 2) Ingest these files into data lake and register them with glue catalog and redshift to be served via redshift spectrum

### High level diagram is shown below
![PG DB Ingestion Process](https://www.lucidchart.com/publicSegments/view/aceaee42-850e-4b5c-81af-1b1b03119b7b/image.png)


### Components:
