## 1. Set up your Amazon Web Services (AWS) account

Follow this [tutorial](http://aws.amazon.com/articles/Java/3586) through section titled _Getting our AWS Security Credentials_.

## 2. Get the AWS Java SDK

Download the SDK [here](http://aws.amazon.com/sdkforjava/), and add the `.jar` file to your classpath.

## 3. Set up credentials

Create `AwsCredentials.properties` file and add your AWS secret and access keys:

    `#Insert your AWS Credentials from http://aws.amazon.com/security-credentials`
    `secretKey=`
    `accessKey=`

and place the file anywhere in your classpath.
