# Tutorial - work in progress

This tutorial will explain step-by-step, how to set-up the tileserver and all dependencies. Some day...

## Prerequisites

To set up the whole environment you will need:

- Account with [Amazon Web Services (AWS) - Cloud Computing Services](https://aws.amazon.com). Make sure you set up [Multi-Factor Authentication](https://aws.amazon.com/iam/details/mfa/) to ensure account security!
- [Node.js® JavaScript runtime](https://nodejs.org/en/) installed on your local machine.
- [AWS Command Line Interface](https://aws.amazon.com/cli/) installed on your local machine.
- [Terraform](https://learn.hashicorp.com/terraform/getting-started/install.html) installed on your local machine.
- A database with imported and preprocessed openstreetmap-data that is accessible from your AWS account. It could be a RDS-Instance in AWS or something totally different with another provider.

This tutorial assumes that you have all this set up and ready.

## Initial Setup

You will need the following information to deploy the terraform config:

item | description
---|---
`postgres_host` | 
`postgres_password` |
`vpc_id` |
`route_id` |
`certificate_arn` |

### AWS Credentials for terraform

- go to IAM and create a new user
- create an access key for that user
- run `aws configure` and enter the access keys incl. secret key as prompted.

### Hosted Zone

To make the tileserver and website available you need to set up a hosted zone with AWS Route 53. 

### Certificate



### optional: AWS Credentials for travis-ci

If you want to use [travis-ci](https://travis-ci.org) to deploy the code to lambda, you need to set up a user in IAM as described in [Lambda Deployment](https://docs.travis-ci.com/user/deployment/lambda)

