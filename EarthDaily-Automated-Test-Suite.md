# Wiki - EarthDaily Automated Test Suite

A walkthrough the automated test suite for EarthDaily catalog and product processing.

# Architecture

Below is one possible variation of the system architecture:
![Excalidraw EarthDaily Architecture Backaround](https://github.com/khaled83/EarthDaily/assets/663821/69f22161-3f78-492b-a1e4-b8980739a6e0)

## System Flow
1. Clients or system components upload metadata and image files to inputs S3 bucket for processing
2. S3 triggers job processor Lambda to run 
3. Job processor Lambda reads the metadata file(s) and creates a new job to track processing
4. Ingestor system component is a heavier duty cron service which executes on regular interval and reads all available jobs for processing
5. The ingestor reads the metadata and image files related to the job from the S3 bucket
6. The ingestor processes the files
6. When Ingestor completes the process, it stores the output catalog in its data store with a status
7. The Ingestor also stores the output product in its data store with a status

Now the catalog and product data are available when requested via the API (a query service should sit behind the API)

## Test Flow
1. Cron Lambda file uploader executes every hour, or when a code commit is made in a production system
2. The file uploader reads the sample metadata and image files for testing from the sample S3 bucket
3. The file uploader uploads the sample files into the inputs S3 bucket
4. The Lambda file uploader publishes results logs and metrics to CloudWatch, which triggers alarm and email in case of subsequent failures
5. The functional E2E test Lambda executes every 15 minutes and does nothing if no input files are found in the S3 bucket
6. When the E2E test Lambda finds input files, it sends an API call to get catalogs and products, and executes a sequence of assertions, expecting certain data produced by our system based on the nature of the metadata and images in the input files
7. The Lambda publishes its logs and metrics to CloudWatch, which fires an alarm if any assertions fail for 3 data points in a row