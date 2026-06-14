- aws_vpc
    - imagine vpc as secure isolated data center is cloud
    - it is the topmost layer for networking
- aws_internet_gateway ?
    - Internet gatway allows resources in VPC to connect to internet
    - Only 1 IGW per VPC
    - Once you create IGW ,you need to attach it to a VPC
    - Even if there is a VPC still you may not be able to connect internet. Because we may need a route table
- route table?    
    - Route table determines how traffic to a destination CIDR should be routed
    - Route tables are created within VPC
    - Then they are associated to subnets
    - we specify the all traffic to  0.0.0.0/0 (Destination) i.e outside ,Target as the IGW created
    - That is how we are able to access public subnets via IGW
    - Route table + IGW makes public subnet accessable to Internet
- nat gateway
    - Network address translation gateway
    - Primary purpose is for a private subnet to reach out to internet ;but from internet nobody can reach to this private subnet
    - NAT gateway is created in public subnet (with elastic IP)
    - once you create NAT gateway ,you need to change the route table associated with private subnet to allow traffic destination(0.0.0.0/0) with target as NGW
- NACL (network access control list) v/s Security Group
    - NACL is virtual firewall outside your subnet
    - NACL is stateless i.e if there is an inbound traffic ,it doesn't mean outbound is allowed by default. You need to explicitly define it
    - Security group is a virtual firewall around EC2 instances
    - Security group is stateful i.e if there is an inboudn traffic allowed, it rememebers that and allows outbound traffic as well
- aws_subnet (2 subnets)
    - subnet has always 1:1 mapping to availability zones
- aws_ecs_cluster
    - An aws_ecs_cluster is just a logical grouping / control plane — it doesn't live inside a VPC by itself.The ECS cluster is like a company name on a building directory.The actual offices (tasks/services) inside that building are what need a floor, a room, a network — i.e., a VPC.
    - Resource Heirarchy
        - aws_ecs_cluster (no vpc just a name and label)
        - aws_ecs_service (which lives in a VPC)
        - aws_ecs_task_definition (Defines container specs)
- aws_iam_role
    - The IAM Role is an employee badge — it defines who this identity is.The Policy is the access list on a door — it defines what that badge is allowed to open
    - This creates a role (the badge).But the key part is the assume_role_policy — let's decode it
        - Action: sts:AssumeRole --> This role can be worn / picked up by someone
        - Effect: Allow --> We're permitting this, not denying
        - Principal: ecs-tasks.amazonaws.com --> Only ECS tasks are allowed to pick up this badge
        - This is called a Trust Policy — it answers: "Who is allowed to wear this badge?

- aws_iam_role_policy_attachment
    - This attaches a pre-built AWS policy to the role you just created
        - role --> Which badge (role) to attach the permissions to
        - policy_arn --> The specific access list to attach — this one is managed by AWS
    - AmazonECSTaskExecutionRolePolicy (its a pre-built policy which allows below actions)
        - Pull container images from ECR (your private Docker registry)
        - Write logs to CloudWatch
        - Fetch secrets from Secrets Manager / SSM Parameter Store
- Different types of ECS Roles
    - Task Execution Role --> ECS infrastructure needs — pull image, push logs
    - Task Role --> Your app's needs — e.g., read from S3, write to DynamoDB
- How we wire the role into task defintion
    - Inside aws_ecs_task_definition we mentione execution_role_arn = aws_iam_role.     ecs_task_execution_role.arn
- AWS Secrets Manager
    - For the ECS to pull the image we have to give docker hub userid/access token
    - This should be defined in AWS secerts manager
    - Secrets Manager can cause billing to trigger (delete the secrets manager after use)
- aws_iam_role_policy_attachment v/s aws_iam_role_policy     
    - aws_iam_role_policy_attachment = role + managed policy link
    - aws_iam_role_policy = role + inline policy document

     



      
