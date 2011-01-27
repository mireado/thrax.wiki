1. Set up Thrax as described in the [[QuickStart]].  Let $THRAX be the root directory of your Thrax installation.

1. Set up your Amazon Web Services (AWS) account.  Create an [Amazon AWS account](http://aws.amazon.com/) and then [setup your security credentials](http://aws.amazon.com/security-credentials).  The values you need are:

   - Access Key ID (e.g., 022QF06E7MXBSAMPLE)
   - Secret Access Key (e.g., WcrlUX5JEDGM/SAMPLE/aVmYvHNif5zB+d9+ct)

If your secret key has slashes in it, you may want to regenerate it, as there are reported problems with such keys and the command-line access to S3 through Hadoop.

1. Edit the file `$THRAX/AwsCredentials.properties`, filling in your access key ID and secret access key.  It will look like this:

    accessKey=022QF06E7MXBSAMPLE
    secretyKey=WcrlUX5JEDGM/SAMPLE/aVmYvHNif5zB+d9+ct

The jar file includes this file, so rebuild it by typing:

    ant jar

This will place a new jar file with your credentials in `$THRAX/bin/thrax.jar`, so that it can be accessed when running on Amazon's Elastic Mapreduce.

1. Create a bucket on Amazon S3 (e.g., through the [AWS console](https://console.aws.amazon.com/s3/home).  Bucket names share a global namespace.  Here, we assume you've named your bucket `BUCKET`.

1. Upload your input alignment file to Amazon S3.  You can do this via the AWS management console above, using a program like [Transmit](http://www.panic.com/transmit/), or using Hadoop.  Assuming your file is named `input-file`, you could do it with Hadoop by typing:

    $HADOOP/bin/hadoop fs -put input-file s3n://ACCESSKEY:SECRETKEY@BUCKET/

This would place the file at the root of the bucket.

1. Edit and upload your thrax configuration file.  The `input-file` parameter needs to point to the S3 URI of your file, e.g.,

    input-file    s3n://BUCKET/input-file

Assuming it is named `thrax.conf`, you can upload it with:

    $HADOOP/bin/hadoop fs -put thrax.conf s3n://ACCESSKEY:SECRETKEY@BUCKET/

1. You can create a new Elastic Mapreduce job using the AWS console or from the command line.  To do it using the console, click on "Create a New Job Flow".  Choose a custom jar file.  For the jar location, use

    s3n://BUCKET/thrax.jar

For the jar arguments, use

    s3n://BUCKET/thrax.conf s3n://BUCKET/

The first argument points to the location of the configuration file, and the second argument specifies where the hadoop output should be placed.  Thrax will create a directory name within that bucket with a name something like `thrax_run_Thu_Jan_27_13_45_29_UTC_2011`.

1. Once the job is finished, find the name of the directory hadoop placed its output files in, and use hadoop to retrieve the grammar:

    $HADOOP/bin/hadoop fs -getmerge 's3n://ACCESSKEY:SECRETKEY@BUCKET/RUNDIR/final/*' grammar

This will place the grammar in a file named `grammar`.
