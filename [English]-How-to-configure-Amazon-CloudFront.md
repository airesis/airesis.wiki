### 1 - Cloudfront for assets

1. Go to page: [https://aws.amazon.com/it/cloudfront/](https://aws.amazon.com/it/cloudfront/) and register a new account by entering all the data or log in if you already have one.

2. Once you have successfully registered an account go to the Console: [https://console.aws.amazon.com/console/home](https://console.aws.amazon.com/console/home)

3. Click **Cloudfront** and next **Create Distribution**, finally click **Get Started** for Web.

4. In the **Origin Domain Name** enter the URL of your website, next click on **Create Distribution** at the bottom of the page.

5. Wait the **Deployed** Status, then copy the **Domain Name** (example: abcdef.cloudfront.net) in the field `ASSETS_HOST: "domainname.cloudfront.net"` of config/applicazion.yml.

### 2 - Cloudfront for resources

1. Go to the Amazon Console: [https://console.aws.amazon.com/console/home](https://console.aws.amazon.com/console/home) again.

2. Click **Cloudfront** and next **Create Distribution**, finally click **Get Started** for Web.

3. Click in the **Origin Domain Name** field and set your Amazon S3 Bucket used for your Airesis, next click on **Create Distribution** at the bottom of the page.

4. Wait the **Deployed** Status, then copy the **Domain Name** (example: abcdef.cloudfront.net) in the field `AWS_ALIAS: "static.yourwebsite.com"` of config/applicazion.yml.