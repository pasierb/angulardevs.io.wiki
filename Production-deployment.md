__!!! This page is a work in progress !!!__

## Assumptions

1. We are fine with vendor locking to AWS
1. Optimizing costs is a priority

## Components

1. Application server - Ruby on Rails server
1. Background tasks processor - aws-sdk-sqs
1. Background tasks persistance - AWS SQS
1. Database server - AWS RDS PostgreSQL
1. Static resources - AWS S3

Everything fronted by AWS CloudFront
