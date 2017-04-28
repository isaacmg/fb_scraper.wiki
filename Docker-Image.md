We have provided a DockerFile that is currently available on DockerHub. Use `docker pull paddlesoft/fb_scraper`
to get it. This is the same Dockerfile as the one located in our main directory. In order to run the Dockerfile you must first create a variables.list file with the necessary environment variables. 
Example variables.list 
```sh
FB_ID=12345555
FB_KEY=yourkey
IDS=cnn,paddlesoft,msnbc
# Include only if you want to scrape comments
COMMENTS=1
# Include below ONLY if you want to use Kafka. Note Kafka is currently not working due to issue #11.
USE_KAFKA=1
KAFKA_PORT=localhost:9092
# Set to 1 if you want to use AWS. Something else if you don't.
USE_AWS=1
# Following are required if you are using S3
AWS_ID=your_id
AWS_SECRET=your_secret
AWS_REGION=the_region
BUCKET_NAME=your_bucket_name

```
Then run `docker run --env-file variables.list paddlesoft/fb_scraper` This command may throw an error if not typed manually. It is very formatting picky!

[Visit DockerHub](https://hub.docker.com/r/paddlesoft/fb_scraper)