# Reverse-Order AWS Cleanup Checklist

Completed after capturing proof screenshots to eliminate idle NAT Gateway and Elastic IP charges:

1. Delete Auto Scaling Group (`ha-asg`) — terminates all EC2 instances
2. Delete Launch Template (`ha-lt`)
3. Delete Application Load Balancer (`ha-alb`)
4. Delete Target Group (`ha-tg`)
5. Delete NAT Gateway (`ha-nat`) — wait until state shows `Deleted`
6. Release unattached Elastic IP
7. Detach and delete Internet Gateway (`ha-igw`)
8. Delete VPC (`ha-vpc`) — removes subnets, route tables, and custom security groups
9. Verify zero remaining instances, load balancers, NAT gateways, and Elastic IPs in `ap-south-2`
