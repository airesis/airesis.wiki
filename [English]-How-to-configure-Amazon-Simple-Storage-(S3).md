1. Go to page: [http://aws.amazon.com/s3/](http://aws.amazon.com/s3/) and register a new account by entering all the data or log in if you already have one.

2. Once you have successfully registered an account go to the Console: [https://console.aws.amazon.com/console/home](https://console.aws.amazon.com/console/home)

3. Click **S3** and next click **Create Bucket**, enter a name and set the desired location, finally click **Create**.

4. Copy the name of the Bucket, newly created, in the field `AWS_BUCKET: "_namebucket_"` of application.xml file of Airesis.

5. From the Console go to the user menu on the top left and choose **Security Credentials**.

6. On the page that has just opened select "**Access Keys** (Access Key ID and Secret Access Key)" and then select **Create New Access Key**.

7. Enter respectively **Access Key ID** in the field `AWS_ACCESS_KEY_ID: "_idgenerated_"` and **Secret Access Key** in the field `AWS_SECRET_ACCESS_KEY: "_secretgenerated_"` of config/application.xml file of Airesis.