### GenePattern on AWS infrastructure
GenePattern on AWS is designed to make cloud computing effortless for bioinformatics developers. Analysis jobs run in Docker containers on Amazon's compute and data storage resources. The entire GenePattern ecosystem is fully supported on the AWS cloud infrastructure.

[[/images/arch_01.png|architecture]]

### AWS Batch
AWS Batch is Amazon's system for running hundreds of thousands of compute jobs on EC2 or Spot Instances without third-party or open source batch processing solutions. It is integrated with AWS data stores such as S3 and DynamoDB. Each job is run in a Docker image on AWS compute infrastructure.

### Docker
"A container image is a lightweight, stand-alone, executable package of a piece of software that includes everything needed to run it: code, runtime, system tools, system libraries, settings. ... containerized software will always run the same, regardless of the environment."

### GenePattern Server integration

### Configuration parameters

### HOWTO: configure a module for AWS Batch integration
  1. declare runtime environment (e.g. python/3.6)
  1. create or select a container (e.g. genepattern/docker-python36)
  1. create or select an aws batch job definition (e.g. Python36_Generic)
  1. create or select an 'executor.properties' entry in the config file
  1. associate a module (by name or full lsid) with an executor.props entry in the config file

### Links
* AWS Batch console, https://console.aws.amazon.com/batch/
* AWS Batch job definitions, https://console.aws.amazon.com/batch/home#/job-definitions
* DockerHub URL, https://hub.docker.com/r/genepattern/

### Configuration
Edit the config_custom.yaml to associate a module (by name or lsid or lsid:version) to a particular docker image. Example module: txt2odf

|        |        |
| ------: | ------ |
| name | txt2odf |
| commandLine | <python_3.6> ... |
| runtime environment | python/3.6 |
| docker image | genepattern/docker-python36 |
| job definition | Python36_Generic |

Create or select an 'executor.properties' entry in the config file
```
executor.properties: {
    ...
    "python/3.6": { 
        job.virtualQueue: "python/3.6",
        aws-batch-job-definition-name: "Python36_Generic",
        "python_3.6": "python",
    },
    ...
}
```

Associate a module (by name or full lsid) with an executor.props entry in the config file
```
module.properties:
    ...
    "txt2odf":
        executor.props: "python/3.6"
    ...
```

Alternatively, you can directly associate a module with a job definition, e.g.
```
module.properties:
    ...
    "txt2odf":
        aws-batch-job-definition-name: "Python36_Generic"
    ...
```
### Known Issues:
* version management has not yet been implemented fully for the Docker containers
* would like to make it easier to specify a particular version or range of versions by module name in the config_custom.yaml file
* don't make things too complicated wrt the executor.props
* we are not presently backing up the json representations of the aws batch job definitions
* next step: we need to use versioned environments; so that we can pin a specific known good to a specific 'production' release of a module