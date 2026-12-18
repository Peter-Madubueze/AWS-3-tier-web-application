# AWS 3-Tier Web Application

Architecture documentation for a highly available, scalable 3-tier web application on AWS. The design separates the edge, application, and data tiers and spreads them across multiple Availability Zones.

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

## Related implementation

Infrastructure as Code for a 3-tier AWS stack is available in [aws-terraform-project](https://github.com/Peter-Madubueze/aws-terraform-project).

## License

This project is licensed under the [MIT License](LICENSE).
