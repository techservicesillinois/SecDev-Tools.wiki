
# SecDev Development Environment

## Local Development

### Just Python2 - LEGACY

- Useful for building test suites around Python2 code before porting it to Python3.

To get a Python2 prompt: (For Stelvio (Legacy) compatability):
```
docker run -it --rm python:2 /bin/bash 

# -i interactive
# --rm remove the container when finished
```

### Amazon AWS Lambda for local development

- Only supports Python 3.7 and higher. Prefer latest version of Python anywhere possible.
- [Docker Container for Lambda](https://hub.docker.com/r/lambci/lambda/)
- [Tech Services Internal Example](https://github.com/techservicesillinois/terraform-aws-cloudfront-lambda-basic-auth)

TODO: Team's preferred Docker command to create a Lambda environment for SecDevOps API Tools in a container:
```

```

## AWS Cloud Test / QA / Scan Me

TODO: Capture preferred team DEV Deploy commands here - or link to the deploy pipeline documentation.

## Production (Legacy)

Server is:
Stelvio

Some notes about Stelvio:
- Stelvio is on an older version of Linux and is targeted for retirement.
- Stelvio is currently highly restricted based on IP address. IP restriction is no longer a good security solution.
- If any aspect of Stelvio is **only** IP restricted, we will need to figure out and add a better security layer to protect that aspect.

## Production - AWS Lambda

TODO: Capture preferred team PROD Deploy commands here - or link to the deploy pipeline release and rollback documentation.