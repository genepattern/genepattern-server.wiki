## Introduction

Recently we have had problems with the beta server with the addition of the new Salmon modules that either take many GB of inputs (e.g. job 64270 which took 16 fq.gz files at 1.5 to 2GP each plus an index of 19GB,  around 48GB total of inputs) or outputs (e.g. the generation of that 19GB index).

This is a problem for the GP head node because with the existing implementation input files get transferred
    client -> headnode -> S3 -> compute node
and then outputs
    compute node -> S3 -> headnode (and then maybe -> client)

This makes the head node shuffle the data twice inbound plus another 1-2 times outbound which causes its CPU to spike and performance to suffer.

To address this, we have added the ability to allow the GP client upload and download files directly from AWS S3 using presigned URLs.  In this way the GP head node can be removed from the data flow path (helping performance) and up/down loads can use the AWS S3 machines which have much more bandwidth (also helping performance) with the added benefit of reducing the size of the local disk required for the head node (saving $$).

The remainder of this doc explains the limitations and configuration requirements to enable this feature on a GenePattern server.

## Limitations
* the GenePattern server needs to be using S3 to share data to compute nodes
* file uploads go direct to S3 only through the files pane and drop target on the GP home page
> > Inputs uploaded to file parameters on the run page still use the old mechanism (for now)

## Configuration

### Enable CORS on S3 bucket
You must enable CORS on the S3 bucket used for this purpose (https://docs.aws.amazon.com/AmazonS3/latest/user-guide/add-cors-configuration.html).
This is because the request will be originating as a beta.genepattern.org URL (or some other GP server URL and not as an S3 URL).

### Install python boto3 package on GP head node
The scripts that make calls to generate presigned URLs for S3 resources are partly implemented in bash scripts (where simple) and partially in python scripts (for the multipart uploads where JSON manipulation is required since this is easier in python).

On a related note the */resources/wrapper_scripts/aws_batch/init-aws-cli-env.sh. needs to be setup properly to ensure that the AWS CLI is available, the correct credentials are default (unless on an AWS node with a IAM role delegated to it) and that the python with boto3 is the first python on the path (e.g. by sourcing a conda env if needed).

### Copy the gp-awsbatch-0.4.5-snapshot.16.jar (or later) jar
The implementation is first available in the gp-jobrunner-awsbatch codebase with the snapshot.16 release.  Later versions are assumed to also have the updates necessary.

Ensure that gp-awsbatch-0.4.5-snapshot.16.jar is in <GenePattern Home>/Tomcat/webapps/gp/WEB-INF/lib and that older versions of the jar file are removed or have their extensions changed from ".jar" to prevent classpath oddities.

Also copy the wrapper scripts for the same version to <GenePattern Home>/resources/wrapper_scripts/aws_batch.  The scripts can be copied from beta or git at https://github.com/genepattern/genepattern-server/tree/develop/gp-jobrunner-awsbatch/src/main/scripts.

### Set properties in custom_config.yaml

*     direct_external_upload_trigger_size:  1
*     "aws-s3-root": "s3://moduleiotest/gp-dev-ami"
*     aws-batch-script-dir: "/opt/gpbeta/gp_home/resources/wrapper_scripts/aws_batch/"
*     upload.aws.s3.presigning.script: "presignUpload.sh"
*     download.aws.s3.presigning.script: "presignDownload.sh"
*     download.aws.s3.downloader.class: "org.genepattern.server.executor.awsbatch.AWSS3ExternalFileDownloader" 
   
The details of these properties are discussed below.

## Configuration Properties

### direct_external_upload_trigger_size:  1

Units:  bytes

Files dropped on the drop target, smaller than this size use the old multi-part upload system (based on ResumableJS).  To Only use the old system set this to -1.  To upload all files using S3, make this 1 or greater.

For the first implementation you must enter an int (i.e. it will not work saying "10 MB" you must have "10485760" as the value

### "aws-s3-root": "s3://moduleiotest/gp-dev-ami"

The url to the bucket and a directory within it that will be used for the root location within S3.  This value was already defined for the AWSBatch Job Runner but for the direct up/down loads, it must be moved to the general part of the config file and not buried in the job runner config (where only the jobrunner can access it)

###  aws-batch-script-dir: "/opt/gpbeta/gp_home/resources/wrapper_scripts/aws_batch/"
The path (on the headnode) to the directory holding the scripts.  This value was already defined for the AWSBatch Job Runner but for the direct up/down loads, it must be moved to the general part of the config file and not buried in the job runner config (where only the jobrunner can access it)




