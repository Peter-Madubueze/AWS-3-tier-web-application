# AWS 3-Tier Web Application

This repository describes a planned highly available, scalable 3-tier web application on AWS. The intended design includes:

- A VPC spanning multiple Availability Zones
- EC2 instances in an Auto Scaling group
- An Application Load Balancer
- Route 53 DNS and CloudFront
- ElastiCache
- A Multi-AZ RDS database
- S3 for storage

## Current contents

This repository contains this README and an MIT license. The CloudFormation template for the architecture above is not included, so the application cannot be deployed from this repository yet.

## License

This project is licensed under the [MIT License](LICENSE).
