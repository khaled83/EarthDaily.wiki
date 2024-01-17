# Wiki - EarthDaily Automated Test Suite

## Architecture

Below is one possible variation of the system architecture:
![Excalidraw EarthDaily Architecture](https://github.com/khaled83/EarthDaily/assets/663821/69ff2356-8877-4158-ba4e-b78209be1b2d)

### System Flow
1. Clients or system components upload metadata and image files to inputs S3 bucket for processing
2. S3 triggers job processor Lambda to run 
3. Job processor Lambda reads the metadata file(s) and creates a new job to track processing
4. Ingestor system component is a heavier duty cron service which executes on regular interval and reads all available jobs for processing
5. The ingestor reads the metadata and image files related to the job from the S3 bucket
6. The ingestor processes the files
6. When Ingestor completes the process, it stores the output catalog in its data store with a status
7. The Ingestor also stores the output product in its data store with a status

Now the catalog and product data are available when requested via the API (a query service should sit behind the API)