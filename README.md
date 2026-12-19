# AWS 3-Tier Web Application

Architecture documentation and a CloudFormation template for a highly available, scalable 3-tier web application on AWS. The design separates the edge, application, and data tiers and spreads them across multiple Availability Zones.

## Architecture

- **Amazon Route 53 and Amazon CloudFront**: DNS routing and content delivery at the edge
- **Amazon S3**: Durable storage for static content
- **VPC spanning multiple Availability Zones**: Isolated networking without a single-zone point of failure
- **Application Load Balancer**: Distributes incoming traffic across Availability Zones
- **EC2 instances in an Auto Scaling group**: Scales application capacity and replaces unhealthy instances
- **Amazon ElastiCache**: Caches repeated reads to reduce database load
- **Multi-AZ Amazon RDS database**: Automated failover and data durability

## Design goals

- **High availability**: Multiple Availability Zones remove single points of failure.
- **Elastic capacity**: The load balancer and Auto Scaling group absorb traffic changes and replace unhealthy instances.
- **Defense in depth**: Presentation, application, and data tiers are separated.
- **Data durability**: Multi-AZ RDS provides automated failover.

## Infrastructure as Code

The CloudFormation template in [`cloudformation/template.yaml`](cloudformation/template.yaml) defines this architecture as code:

- A VPC across two Availability Zones, with public web-tier subnets, private application-tier and database-tier subnets, an internet gateway, and a NAT gateway for outbound traffic from the private subnets
- An internet-facing Application Load Balancer with an HTTP listener and a target group for the application tier
- An Auto Scaling group of Amazon Linux 2023 EC2 instances in the private application subnets, with a launch template, IMDSv2 enforced, and CPU target-tracking scaling
- An Amazon ElastiCache for Redis replication group with two nodes, automatic failover, Multi-AZ, and encryption at rest
- A Multi-AZ Amazon RDS for MySQL instance with encrypted storage; AWS generates and manages the master password in AWS Secrets Manager
- A private, encrypted, versioned Amazon S3 bucket for static content
- An Amazon CloudFront distribution that serves `/static/*` from the S3 bucket through Origin Access Control and forwards all other requests to the load balancer
- An optional Amazon Route 53 alias record that points a domain name to the CloudFront distribution, created only when the `HostedZoneId` and `DomainName` parameters are provided
- Security groups that allow traffic only between adjacent tiers: clients to the load balancer, the load balancer to the application tier, and the application tier to the cache and database

Parameters cover the project and environment names, VPC CIDR, allowed HTTP client CIDR, instance type, Auto Scaling group sizes, database settings, cache node type, and the optional Route 53 settings.

To create the stack with the AWS CLI:

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name aws-3tier-dev \
  --capabilities CAPABILITY_IAM
```

## Related implementation

Infrastructure as Code for a 3-tier AWS stack is also available in [aws-terraform-project](https://github.com/Peter-Madubueze/aws-terraform-project).

## License

This project is licensed under the [MIT License](LICENSE).
