We have provided a DockerFile that is currently available on DockerHub. Use `docker pull paddlesoft/fb-scraper`
to get it. This is the same Dockerfile as the one located in our main directory. In order to run the Dockerfile you must first create a variables.list file with the necessary environment variables. 
Example variables.list 
```sh
FB_ID=12345555
FB_KEY=yourkey
IDS=cnn,paddlesoft,msnbc
# Include only if you want to scrape comments
COMMENTS=1
# In the future this will be required for specifying type of scrape. 
# Not currently required.
TYPE_OF_SCRAPE=full_no_kafka
# Set to 1 if you want to use AWS. Something else if you don't.
USE_AWS=1
# Following are required if you are using S3
AWS_ID=your_id
AWS_SECRET=your_secret
AWS_REGION=the_region
BUCKET_NAME=your_bucket_name

```
Then run `docker run --env-file variables.list paddlesoft/fb-scraping` This command may throw an error if not typed manually. It is very formatting picky!

[Visit DockerHub](https://hub.docker.com/r/paddlesoft/fb-scraper)