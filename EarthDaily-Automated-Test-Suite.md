# Wiki - EarthDaily Automated Test Suite

A walkthrough the automated test suite for EarthDaily catalog and product processing.

# Architecture

Below is our system architecture:
![Excalidraw EarthDaily Architecture Backaround](https://github.com/khaled83/EarthDaily/assets/663821/69f22161-3f78-492b-a1e4-b8980739a6e0)

**Note**: I made assumptions about the internals of our ingestion system, those are the components in gray.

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
8. The Lambda cleans up the metadata JSON files from the inputs S3 bucket

# Assertions
## File Uploader Assertions
1. ☑️ The JSON structure of metadata is semantically correct and contains the expected type

## Functional E2E Assertions
1. ☑️ The generated output catalog size matches the size of input sample catalog
2. ☑️ The generated output catalog entries have the expected statuses (complete, ingesting, failed)
3. ☑️ The generated output products size matches the size of complete catalog entries
4. ☑️ Complete catalog entries generate processing or complete product entries
5. ☑️ Incomplete catalog entries do not generate product entries
6. ☑️ Generated product entries contain the expected image assets
7. ☑️ Generated product entries contain the expected metadata assets
8. ☑️ The time between the last modified timestamp of S3 bucket and the timestamp of the product generated is less than 3 minutes

# Deployed Automated System
The test suite was deployed on my personal AWS account with the following resources:
1. S3 (assets): fixed sample files reused for running the test flow
1. S3 (inputs): a bucket with the input files assumingely used by our system and also used by the functional E2E lambda for testing
1. Lambda (Cron File Uploader): executes every hour using an EventBridge scheduler
1. Lambda (Functional E2E Test): executes every 15 minutes using an EventBridge scheduler
1. CloudWatch - Metric Filters: filters logs with %Error% to detect assertion errors
1. CloudWatch - Alarm: alarms when the filter log metric is counted in 3 data points in a row
1. SNS: sends an email notification when the alarm state is entered

# Alternatives
1. CodeBuild pipeline integration
1. GitLab CD integration
1. Continuous testing framework that integrates with AWS such as the tools mentioned in AWS white paper [Continuous Quality and Testing to Accelerate Application Development](https://pages.awscloud.com/rs/112-TZM-766/images/aws-marketplace-continuous-quality-and-testing-whitepaper.pdf)