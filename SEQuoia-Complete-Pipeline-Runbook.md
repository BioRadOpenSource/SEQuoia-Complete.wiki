# Overview 

The SEQuoia Complete Pipeline provides secondary analysis for the SEQuoia Complete Kit. It is a Nextflow pipeline and can be backed in multiple different ways. This document discusses how to create releases and deploy to the hosted solution. 

## Deploy to Hosted 

For the hosted solution, the deployment has a few steps. 

## Deploy 2d-hosted Container to ECS 
1. Clone the SEQuoia-Complete repo.
1. Clone the thunderhead_utils repo.
1. Navigate into the SEQuoia-Complete directory
1. Build the docker container 
1. Tag and push the container to AWS 

```bash
git clone https://github.com/digitalbiology/thunderhead_utils 
git clone https://github.com/digitalbiology/SEQuoia-Complete
cd SEQuoia-Complete
docker build -t bioraddbg/2d-hosted .
bash ../thunderhead_utils/tag.sh bioraddbg/2d-hosted latest
```

Note that for this you will need to have your `~/.aws` credentials set up in the same way as the credentials used by `circleci` for `https://github.com/digitalbiology/dbg-cloud-pipeline-infrastructure`. This can be obtained from Jeff or the `.aws` dir in a `circleci` build. 

To get from the circleci build, go to a completed or failed build and click the ‘rerun with ssh’ button. The build will eventually stop and give you a command to ssh into the build host. Ssh in and go to the .aws dir and copy the credentials out of there. This is admittedly a bit of a hack and there should be a better way to get the credentials. 

## Deploy Reference Genomes 

1. Clone genome-annotations: https://github.com/digitalbiology/genome-annotations 
1. Build and push to AWS. Note that you will have to swap the awspath for each environment you need to deploy in. 
1. Log into the prod environment and make the tar files public.
 
```bash
    git clone https://github.com/digitalbiology/genome-annotations
    cd genome-annotations
    # update 0814191548 as necessary depending on environment
    perl build.pl --starPath=(readlink -f ~/miniconda3/bin/STAR) --genome=ALL --awsExec=(readlink -f ~/miniconda3/bin/aws) --awspath=s3://dbg-atac-seq-data-dev/ref_data/2dcomplete/0814191548
```

## Deploy Toolkit 

The toolkit container is built on top of the `2d-complete-all` container. CI should take care of this for you. 

1. Navigate to the SEQuoia-Complete directory 
1. Create a tag This will trigger a build here: https://hub.docker.com/repository/docker/bioraddbg/2d-complete-all
1. Clone this repo: https://github.com/digitalbiology/SEQuoiaAnalysisToolkit 
1. Navigate into it and update the Dockerfile to point to the newly tagged version of 2d-complete all that was made.
1. Create a tag but DO NOT PUSH till the 2d-complete-all container has finished building 

```bash
    git tag -a v0.1.11-rc -m ‘Small spelling fixes’ 
    git push --tags 
    git clone https://github.com/digitalbiology/SEQuoiaAnalysisToolkit
    cd SEQuoiaAnalysisToolkit
    # update Dockerfile to point to newly tagged version of 2d-complete
```
```bash
    git tag -a v0.1.11-rc -m ‘Version bump’
    # WAIT FOR 2d-complete-all container to finish building
    git push --tags 
```
The new version should be visible here: https://hub.docker.com/repository/docker/bioraddbg/sequoia_analysis_toolkit 