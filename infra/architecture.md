# AWS ECS Fargate Infrastructure Architecture

This document describes the infrastructure architecture defined in `main.tf`.

## Architecture Diagram

```mermaid
graph TB
    subgraph VPC["VPC (10.0.0.0/16)"]
        IGW["Internet Gateway"]
        
        subgraph RT["Route Table<br/>0.0.0.0/0 → IGW"]
        end
        
        subgraph AZ_A["Availability Zone A"]
            SN_A["Public Subnet A<br/>10.0.1.0/24"]
            Task1["ECS Task<br/>Container"]
        end
        
        subgraph AZ_B["Availability Zone B"]
            SN_B["Public Subnet B<br/>10.0.2.0/24"]
            Task2["ECS Task<br/>Container"]
        end
        
        SG["Security Group<br/>Port: container_port<br/>All outbound"]
    end
    
    subgraph ECS["ECS"]
        Cluster["ECS Cluster"]
        Service["ECS Service<br/>desired_count: 1<br/>launch_type: FARGATE"]
        TaskDef["Task Definition<br/>CPU: 256<br/>Memory: 512MB<br/>network_mode: awsvpc"]
    end
    
    subgraph IAM["IAM"]
        Role["ECS Task Execution Role<br/>AmazonECSTaskExecutionRolePolicy"]
    end
    
    subgraph Logs["CloudWatch"]
        LogGroup["Log Group<br/>/ecs/app_name<br/>retention: 7 days"]
    end
    
    Internet["Internet"]
    DockerHub["DockerHub<br/>dockerhub_image"]
    
    %% Networking connections
    Internet -->|HTTPS 443| IGW
    IGW -->|Route| RT
    RT -->|Route| SN_A
    RT -->|Route| SN_B
    
    %% Subnet to Task connections
    SN_A --> Task1
    SN_B --> Task2
    
    %% Security Group
    Task1 --> SG
    Task2 --> SG
    
    %% ECS connections
    Cluster --> Service
    Service --> TaskDef
    TaskDef --> Task1
    TaskDef --> Task2
    
    %% IAM
    TaskDef --> Role
    
    %% Logging
    Task1 --> LogGroup
    Task2 --> LogGroup
    
    %% External
    Task1 -->|Pull image| DockerHub
    Task2 -->|Pull image| DockerHub
    
    %% Styling
    classDef network fill:#FF9900
    classDef compute fill:#FF6600
    classDef iam fill:#6C4CCC
    classDef logs fill:#177FBF
    
    class VPC,IGW,RT,SN_A,SN_B,SG network
    class Cluster,Service,TaskDef,Task1,Task2,ECS compute
    class Role,IAM iam
    class LogGroup,Logs logs
```

## Components Overview

### Networking (Orange)
- **VPC**: 10.0.0.0/16 CIDR block with DNS hostnames enabled
- **Internet Gateway**: Routes traffic between VPC and the internet
- **Public Subnets**: 
  - Subnet A: 10.0.1.0/24 (AZ A)
  - Subnet B: 10.0.2.0/24 (AZ B)
- **Route Table**: Routes 0.0.0.0/0 traffic to Internet Gateway

### Compute (Red/Orange)
- **ECS Cluster**: Container orchestration environment
- **ECS Service**: Maintains desired task count (1) with Fargate launch type
- **Task Definition**: Specifies container configuration
  - CPU: 256 (0.25 vCPU)
  - Memory: 512 MB
  - Network mode: awsvpc (required for Fargate)

### Security (Yellow)
- **Security Group**: 
  - Inbound: Allows traffic on container port from anywhere (0.0.0.0/0)
  - Outbound: Allows all traffic (needed for DockerHub image pulls)

### IAM (Purple)
- **ECS Task Execution Role**: Allows ECS to assume role and run tasks
  - Attached policy: AmazonECSTaskExecutionRolePolicy

### Logging (Blue)
- **CloudWatch Log Group**: `/ecs/{app_name}`
  - Retention: 7 days
  - Driver: awslogs

## High Availability
- Tasks deployed across 2 availability zones for redundancy
- Public IP assignment enabled for DockerHub connectivity
- Multi-AZ subnet configuration ensures service continuity

## CD Pipeline Integration
The task definition lifecycle is configured to ignore changes via Terraform, allowing CD pipelines to handle container image updates directly.
