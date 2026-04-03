# DevOps Interview Guide: AWS, Azure, GCP
## 100 Questions & Deep Answers Each Platform

---

# TABLE OF CONTENTS
1. AWS (100 Q&A) - Pages 1-50
2. Azure (100 Q&A) - Pages 51-100
3. GCP (100 Q&A) - Pages 101-150

---

# 🔵 AWS INTERVIEW QUESTIONS & ANSWERS (100)

## SECTION 1: EC2 & COMPUTE (Questions 1-15)

### Q1: What is EC2 and what are its main components?
**Answer:**
EC2 (Elastic Compute Cloud) is AWS's foundational IaaS offering providing resizable compute capacity in the cloud.

**Main Components:**
- **AMI (Amazon Machine Image)**: Template containing OS, pre-installed software, configuration
- **Instance Type**: Defines compute, memory, storage, networking capabilities (t3, m5, c5, r5, p3, etc.)
- **Security Group**: Virtual firewall controlling inbound/outbound traffic
- **Key Pair**: For SSH/RDP access (public-private key cryptography)
- **VPC (Virtual Private Cloud)**: Network isolation and subnet management
- **EBS Volume**: Block storage for persistent data
- **Elastic IP**: Static public IP address

**Configuration Example:**
```bash
# Launch EC2 instance via CLI
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t3.medium \
  --key-name my-keypair \
  --security-groups my-security-group \
  --subnet-id subnet-12345678 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-server}]'
```

**Best Practices:**
- Use auto-scaling groups with multiple AZs for HA
- Tag all instances for cost allocation and resource management
- Use IMDSv2 (Instance Metadata Service v2) for enhanced security
- Never use default security groups
- Implement least privilege for security group rules
- Use VPC endpoint for private AWS service access
- Monitor with CloudWatch and set up alarms

---

### Q2: Explain EC2 instance types and their use cases
**Answer:**
EC2 instance types are optimized for different workloads. AWS organizes them into families:

**General Purpose (t3, t3a, m5, m6, m7):**
- Balanced compute, memory, networking
- Use Case: Web apps, small databases, development/test
- Example: t3.medium for low-traffic website, m5.large for balanced workload

**Compute Optimized (c5, c6, c7):**
- High CPU performance, low memory ratio
- Use Case: Batch processing, media encoding, high-performance web apps, HPC
- Example: c5.2xlarge for ML training, video transcoding

**Memory Optimized (r5, r6, x1, z1):**
- High memory capacity
- Use Case: In-memory databases, caching (Redis/Memcached), SAP HANA
- Example: r5.4xlarge for Oracle database, x1.32xlarge for Spark clusters

**Storage Optimized (i3, i4, d2, h1):**
- High IOPS, throughput
- Use Case: NoSQL databases (DynamoDB, Cassandra), data warehousing
- Example: i3en.3xlarge for high-frequency trading databases

**Accelerated Computing (p3, g4, f1):**
- GPU/FPGA capabilities
- Use Case: ML inference, graphics rendering, video encoding
- Example: p3.8xlarge for deep learning training, g4dn.xlarge for inference

**Configuration Example - Terraform:**
```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.medium"  # General purpose
  
  monitoring              = true
  associate_public_ip_address = true
  iam_instance_profile    = aws_iam_instance_profile.ec2_profile.name
  
  tags = {
    Name = "web-server"
    Environment = "production"
  }
}

resource "aws_instance" "ml_training" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "p3.8xlarge"  # GPU-optimized for ML
  
  root_block_device {
    volume_type           = "gp3"
    volume_size           = 100
    delete_on_termination = true
  }
}
```

**Best Practices:**
- Use t3 for variable workloads (burstable performance with CPU credits)
- Right-size instances based on CloudWatch metrics
- Use Savings Plans or Reserved Instances for predictable workloads (40% discount)
- Monitor vCPU and memory utilization; scale horizontally vs vertically
- Use Graviton processors (t4g, m7g) for better price-performance

---

### Q3: What is Auto Scaling and how do you configure it?
**Answer:**
Auto Scaling automatically adjusts EC2 instance count based on demand, ensuring HA and cost optimization.

**Key Components:**
- **Auto Scaling Group (ASG)**: Container for instances with scaling policies
- **Launch Template/Configuration**: AMI, instance type, security groups, user data
- **Scaling Policy**: Rules for scaling up/down (target tracking, step scaling, simple scaling)
- **Health Check**: Replaces unhealthy instances automatically

**Configuration Example - Terraform:**
```hcl
resource "aws_launch_template" "app" {
  name_prefix   = "app-"
  image_id      = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.medium"
  
  monitoring {
    enabled = true
  }
  
  tag_specifications {
    resource_type = "instance"
    tags = {
      Name = "asg-instance"
      Environment = "prod"
    }
  }
  
  user_data = base64encode(<<EOF
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
EOF
  )
}

resource "aws_autoscaling_group" "app" {
  name                = "app-asg"
  vpc_zone_identifier = ["subnet-12345", "subnet-67890"]
  min_size            = 2
  max_size            = 10
  desired_capacity    = 3
  health_check_type   = "ELB"
  health_check_grace_period = 300
  
  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }
  
  tag {
    key                 = "Name"
    value               = "asg-instance"
    propagate_at_launch = true
  }
}

# Target Tracking Scaling Policy
resource "aws_autoscaling_policy" "scale_up" {
  name                   = "scale-up"
  policy_type            = "TargetTrackingScaling"
  autoscaling_group_name = aws_autoscaling_group.app.name
  
  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 70.0
  }
}

# Step Scaling Policy (alternative)
resource "aws_autoscaling_policy" "step_up" {
  name                   = "step-up"
  adjustment_type        = "ChangeInCapacity"
  policy_type            = "StepScaling"
  autoscaling_group_name = aws_autoscaling_group.app.name
  
  adjustment_steps {
    metric_interval_lower_bound = 0
    metric_interval_upper_bound = 10
    scaling_adjustment          = 1
  }
  
  adjustment_steps {
    metric_interval_lower_bound = 10
    scaling_adjustment          = 2
  }
}
```

**Scaling Policies Explained:**

| Policy | Use Case | Example |
|--------|----------|---------|
| **Target Tracking** | Most common; maintains target metric | Keep CPU at 70% |
| **Step Scaling** | Different actions based on metric magnitude | +1 if CPU 70-80%, +2 if CPU >80% |
| **Simple Scaling** | Basic rules | +1 when alarm triggers |
| **Scheduled Scaling** | Predictable patterns | Scale to 5 at 9am, 2 at 6pm |

**CLI Configuration:**
```bash
# Create ASG with target tracking policy
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name app-asg \
  --policy-name cpu-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration file://target-tracking.json

# target-tracking.json
{
  "TargetValue": 70.0,
  "PredefinedMetricSpecification": {
    "PredefinedMetricType": "ASGAverageCPUUtilization"
  },
  "ScaleOutCooldown": 300,
  "ScaleInCooldown": 300
}
```

**Best Practices:**
- Set min_size ≥ 2 for HA across AZs
- Use target tracking (simplest, most reliable)
- Set appropriate cooldown periods (default 300s) to avoid flapping
- Use lifecycle hooks for graceful connection draining
- Monitor scaling activities in CloudWatch
- Test scaling policies under load before production
- Use predictive scaling (ML-based) for variable workloads

---

### Q4: What is an AMI and how do you create one?
**Answer:**
AMI (Amazon Machine Image) is a pre-configured template containing:
- OS (Amazon Linux, Ubuntu, Windows, etc.)
- Pre-installed software and configurations
- Root volume snapshot
- Block device mappings
- Launch permissions

**Types of AMIs:**
- **AWS-provided**: Free, regularly updated (Amazon Linux 2, Ubuntu)
- **Community AMI**: Created by users (verify before using)
- **Custom AMI**: Created from running instances (optimized for your use case)
- **Marketplace AMI**: Commercial offerings with additional software

**Creating a Custom AMI:**

**Method 1: From Running Instance**
```bash
# Launch base instance
aws ec2 run-instances --image-id ami-0c55b159cbfafe1f0 --instance-type t3.medium

# SSH into instance and install software
ssh -i keypair.pem ec2-user@<ip>
sudo yum update -y
sudo yum install -y httpd mysql nodejs
# Configure application...

# Create AMI from instance
aws ec2 create-image \
  --instance-id i-1234567890abcdef0 \
  --name my-app-ami-v1 \
  --description "App server with Apache, MySQL, Node.js"

# Verify creation (wait for available state)
aws ec2 describe-images --image-ids ami-12345678
```

**Method 2: Using Packer (IaC Approach - BEST PRACTICE)**
```hcl
# packer.pkr.hcl
source "amazon-ebs" "app" {
  ami_name      = "my-app-ami-${local.timestamp}"
  instance_type = "t3.medium"
  source_ami    = "ami-0c55b159cbfafe1f0"
  
  tags = {
    Name        = "my-app-ami"
    Environment = "production"
    Version     = "1.0"
  }
}

build {
  sources = ["source.amazon-ebs.app"]
  
  provisioner "shell" {
    inline = [
      "sudo yum update -y",
      "sudo yum install -y httpd mysql nodejs",
      "sudo systemctl enable httpd"
    ]
  }
  
  provisioner "file" {
    source      = "app/"
    destination = "/tmp/app"
  }
  
  provisioner "shell" {
    inline = [
      "sudo cp -r /tmp/app/* /var/www/html/",
      "sudo chown -R apache:apache /var/www/html/"
    ]
  }
}

# Build: packer build packer.pkr.hcl
```

**Method 3: Terraform with Launch Template**
```hcl
resource "aws_ami_from_container_image" "app" {
  repository_name = aws_ecr_repository.app.repository_url
  container_image = "${aws_ecr_repository.app.repository_url}:latest"
  architecture    = "x86_64"
  
  tags = {
    Name = "app-container-ami"
  }
}
```

**Best Practices:**
- Use Packer for reproducible, version-controlled AMIs
- Keep AMIs small (only necessary software reduces boot time)
- Use encrypted EBS snapshots
- Document AMI contents with tags and descriptions
- Implement AMI versioning (v1.0, v1.1, v2.0)
- Use Systems Manager Patch Manager to keep AMIs patched
- Store AMI IDs in Parameter Store for reference
- Test AMI before using in production
- Set appropriate launch permissions (private for security)
- Regularly clean up old AMIs to reduce costs

---

### Q5: Explain EBS volumes, snapshots, and encryption
**Answer:**
EBS (Elastic Block Store) provides persistent block storage for EC2 instances.

**Volume Types:**

| Type | IOPS | Throughput | Use Case | Cost |
|------|------|-----------|----------|------|
| **gp3** | Up to 16,000 | Up to 1,000 MB/s | General purpose, databases, boot | Lowest |
| **gp2** | Up to 16,000 | Up to 250 MB/s | Legacy, older apps | Medium |
| **io1** | Up to 64,000 | Up to 1,000 MB/s | High-performance databases (Oracle) | Higher |
| **io2** | Up to 64,000 | Up to 1,000 MB/s | Mission-critical databases | Highest |
| **st1** | Up to 500 | Up to 500 MB/s | Big data, Hadoop, log processing | Low |
| **sc1** | Up to 250 | Up to 250 MB/s | Cold storage, infrequent access | Lowest |

**EBS Configuration with Terraform:**
```hcl
# Create encrypted EBS volume
resource "aws_ebs_volume" "data" {
  availability_zone = "us-east-1a"
  size              = 100
  type              = "gp3"
  iops              = 3000
  throughput        = 125
  encrypted         = true
  kms_key_id        = aws_kms_key.ebs.arn
  
  tags = {
    Name = "data-volume"
  }
}

# Attach volume to instance
resource "aws_volume_attachment" "data_attach" {
  device_name = "/dev/sdf"
  volume_id   = aws_ebs_volume.data.id
  instance_id = aws_instance.app.id
}

# Create snapshot for backup
resource "aws_ebs_snapshot" "backup" {
  volume_id   = aws_ebs_volume.data.id
  description = "Backup of data volume"
  
  tags = {
    Name = "data-volume-backup"
  }
}

# Encrypted snapshot with copy
resource "aws_ebs_snapshot_copy" "encrypted_backup" {
  source_snapshot_id       = aws_ebs_snapshot.backup.id
  source_region            = "us-east-1"
  destination_region       = "us-west-2"  # Cross-region DR
  encrypted                = true
  kms_key_id               = aws_kms_key.dr.arn
  
  tags = {
    Name = "encrypted-backup-dr"
  }
}
```

**EBS Encryption - CLI:**
```bash
# Create encrypted volume
aws ec2 create-volume \
  --size 100 \
  --volume-type gp3 \
  --iops 3000 \
  --throughput 125 \
  --availability-zone us-east-1a \
  --encrypted \
  --kms-key-id arn:aws:kms:us-east-1:ACCOUNT:key/KEY-ID

# Attach volume
aws ec2 attach-volume \
  --volume-id vol-12345678 \
  --instance-id i-1234567890abcdef0 \
  --device /dev/sdf

# Create snapshot
aws ec2 create-snapshot \
  --volume-id vol-12345678 \
  --description "Production backup"

# Copy snapshot to another region
aws ec2 copy-snapshot \
  --source-region us-east-1 \
  --source-snapshot-id snap-12345678 \
  --destination-region us-west-2 \
  --encrypted \
  --kms-key-id arn:aws:kms:us-west-2:ACCOUNT:key/KEY-ID
```

**Snapshot Lifecycle Management:**
```hcl
# AWS Data Lifecycle Manager for automated snapshots
resource "aws_dlm_lifecycle_policy" "backup" {
  description        = "EBS volume backup policy"
  execution_role_arn = aws_iam_role.dlm.arn
  state               = "ENABLED"
  
  policy_details {
    policy_type = "EBS_SNAPSHOT_MANAGEMENT"
    
    resource_types = ["VOLUME"]
    
    schedule {
      name = "Daily snapshots"
      
      create_rule {
        interval      = 24
        interval_unit = "HOURS"
        times         = ["03:00"]  # 3 AM UTC
      }
      
      retain_rule {
        count = 30  # Keep 30 daily snapshots
      }
      
      tags_to_add = {
        SnapshotType = "automated"
      }
      
      copy_tags = true
    }
  }
  
  depends_on = [aws_iam_role_policy.dlm]
}
```

**Best Practices:**
- Use gp3 as default (better price-performance than gp2)
- Enable encryption for all volumes (minimal performance impact)
- Use KMS customer-managed keys for sensitive data
- Implement snapshot lifecycle policies for automated backups
- Monitor EBS metrics: VolumeReadOps, VolumeWriteOps, VolumeThroughputPercentage
- Use io1/io2 only for high-IOPS requirements (databases)
- Right-size IOPS provisioning based on workload analysis
- Cross-region copy critical snapshots for disaster recovery
- Tag snapshots with lifecycle information for retention
- Delete old snapshots regularly to reduce costs

---

### Q6: What is a Security Group and how does it work?
**Answer:**
Security Groups are virtual firewalls controlling inbound and outbound traffic at the instance level.

**Key Characteristics:**
- Stateful (responses automatically allowed)
- Default: All outbound allowed, all inbound denied
- Applied at instance level (multiple SGs possible)
- Rules based on protocol, port, source/destination
- Can reference other security groups

**Security Group Configuration - Terraform:**
```hcl
# Web tier security group
resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Security group for web servers"
  vpc_id      = aws_vpc.main.id
  
  # Allow HTTP from anywhere
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  # Allow HTTPS from anywhere
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  # Allow SSH from admin CIDR only
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["203.0.113.0/24"]  # Your corporate IP
  }
  
  # Allow all outbound
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name = "web-sg"
  }
}

# App tier security group
resource "aws_security_group" "app" {
  name        = "app-sg"
  description = "Security group for app servers"
  vpc_id      = aws_vpc.main.id
  
  # Allow traffic from web servers only
  ingress {
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.web.id]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Database security group
resource "aws_security_group" "db" {
  name        = "db-sg"
  description = "Security group for databases"
  vpc_id      = aws_vpc.main.id
  
  # Allow MySQL from app tier only
  ingress {
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

**CLI Configuration:**
```bash
# Create security group
aws ec2 create-security-group \
  --group-name web-sg \
  --description "Web server security group" \
  --vpc-id vpc-12345678

# Add ingress rule (HTTP)
aws ec2 authorize-security-group-ingress \
  --group-id sg-12345678 \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0

# Add ingress rule (reference another SG)
aws ec2 authorize-security-group-ingress \
  --group-id sg-app \
  --protocol tcp \
  --port 8080 \
  --source-group sg-web

# Describe security group rules
aws ec2 describe-security-groups \
  --group-ids sg-12345678 \
  --query 'SecurityGroups[0].IpPermissions[*].[IpProtocol,FromPort,ToPort,IpRanges[0].CidrIp]' \
  --output table
```

**Best Practices:**
- Use least privilege: specify exact ports/protocols
- Never use 0.0.0.0/0 for SSH (22), RDP (3389), or databases
- Reference security groups instead of CIDR blocks within VPC
- Use descriptive names and tags
- Implement tiered SG architecture (web → app → db)
- Regularly audit SG rules (VPC Flow Logs + CloudTrail)
- Use NAT for outbound internet access (avoid exposing instances)
- Use NACLs for subnet-level filtering (defense in depth)
- Document SG rules with comments in code
- Use Systems Manager Session Manager instead of SSH (no port 22 needed)

---

### Q7: What is VPC and how do you design a multi-tier architecture?
**Answer:**
VPC (Virtual Private Cloud) provides isolated network environment with subnets, routing, and security controls.

**VPC Components:**
- **Subnets**: Network segments within VPC (public/private)
- **Internet Gateway**: Enables internet connectivity
- **NAT Gateway**: Allows private instances outbound access
- **Route Tables**: Control traffic routing
- **CIDR Blocks**: Network address allocation
- **Network ACLs**: Subnet-level stateless firewall

**Multi-Tier VPC Architecture:**
```hcl
# VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  
  tags = {
    Name = "production-vpc"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  
  tags = {
    Name = "main-igw"
  }
}

# Public Subnets (Web Tier) - AZ-1
resource "aws_subnet" "public_1" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "us-east-1a"
  map_public_ip_on_launch = true
  
  tags = {
    Name = "public-subnet-1a"
    Tier = "Public"
  }
}

# Public Subnets (Web Tier) - AZ-2
resource "aws_subnet" "public_2" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.2.0/24"
  availability_zone       = "us-east-1b"
  map_public_ip_on_launch = true
  
  tags = {
    Name = "public-subnet-1b"
    Tier = "Public"
  }
}

# Private Subnets (App Tier) - AZ-1
resource "aws_subnet" "private_app_1" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.10.0/24"
  availability_zone = "us-east-1a"
  
  tags = {
    Name = "private-app-1a"
    Tier = "Private"
  }
}

# Private Subnets (App Tier) - AZ-2
resource "aws_subnet" "private_app_2" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.11.0/24"
  availability_zone = "us-east-1b"
  
  tags = {
    Name = "private-app-1b"
    Tier = "Private"
  }
}

# Private Subnets (DB Tier) - AZ-1
resource "aws_subnet" "private_db_1" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.20.0/24"
  availability_zone = "us-east-1a"
  
  tags = {
    Name = "private-db-1a"
    Tier = "Database"
  }
}

# Private Subnets (DB Tier) - AZ-2
resource "aws_subnet" "private_db_2" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.21.0/24"
  availability_zone = "us-east-1b"
  
  tags = {
    Name = "private-db-1b"
    Tier = "Database"
  }
}

# Elastic IPs for NAT Gateways
resource "aws_eip" "nat_1" {
  domain = "vpc"
  depends_on = [aws_internet_gateway.main]
  
  tags = {
    Name = "nat-eip-1a"
  }
}

resource "aws_eip" "nat_2" {
  domain = "vpc"
  depends_on = [aws_internet_gateway.main]
  
  tags = {
    Name = "nat-eip-1b"
  }
}

# NAT Gateways (one per AZ for HA)
resource "aws_nat_gateway" "nat_1" {
  allocation_id = aws_eip.nat_1.id
  subnet_id     = aws_subnet.public_1.id
  
  depends_on = [aws_internet_gateway.main]
  
  tags = {
    Name = "nat-gateway-1a"
  }
}

resource "aws_nat_gateway" "nat_2" {
  allocation_id = aws_eip.nat_2.id
  subnet_id     = aws_subnet.public_2.id
  
  depends_on = [aws_internet_gateway.main]
  
  tags = {
    Name = "nat-gateway-1b"
  }
}

# Public Route Table (for web tier)
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  
  route {
    cidr_block      = "0.0.0.0/0"
    gateway_id      = aws_internet_gateway.main.id
  }
  
  tags = {
    Name = "public-rt"
  }
}

resource "aws_route_table_association" "public_1" {
  subnet_id      = aws_subnet.public_1.id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "public_2" {
  subnet_id      = aws_subnet.public_2.id
  route_table_id = aws_route_table.public.id
}

# Private Route Table for App Tier AZ-1
resource "aws_route_table" "private_app_1" {
  vpc_id = aws_vpc.main.id
  
  route {
    cidr_block      = "0.0.0.0/0"
    nat_gateway_id  = aws_nat_gateway.nat_1.id
  }
  
  tags = {
    Name = "private-app-rt-1a"
  }
}

resource "aws_route_table_association" "private_app_1" {
  subnet_id      = aws_subnet.private_app_1.id
  route_table_id = aws_route_table.private_app_1.id
}

# Private Route Table for App Tier AZ-2
resource "aws_route_table" "private_app_2" {
  vpc_id = aws_vpc.main.id
  
  route {
    cidr_block      = "0.0.0.0/0"
    nat_gateway_id  = aws_nat_gateway.nat_2.id
  }
  
  tags = {
    Name = "private-app-rt-1b"
  }
}

resource "aws_route_table_association" "private_app_2" {
  subnet_id      = aws_subnet.private_app_2.id
  route_table_id = aws_route_table.private_app_2.id
}

# Private Route Table for DB Tier (no internet route)
resource "aws_route_table" "private_db" {
  vpc_id = aws_vpc.main.id
  
  tags = {
    Name = "private-db-rt"
  }
}

resource "aws_route_table_association" "private_db_1" {
  subnet_id      = aws_subnet.private_db_1.id
  route_table_id = aws_route_table.private_db.id
}

resource "aws_route_table_association" "private_db_2" {
  subnet_id      = aws_subnet.private_db_2.id
  route_table_id = aws_route_table.private_db.id
}
```

**Architecture Diagram:**
```
┌─────────────────────────────────────────────────────────┐
│                  VPC (10.0.0.0/16)                      │
├──────────────────────┬──────────────────────────────────┤
│  Internet Gateway    │  NAT Gateways (AZ-1, AZ-2)      │
└──────────────────────┴──────────────────────────────────┘
        │                        │
        ▼                        ▼
┌──────────────────┐  ┌──────────────────────────┐
│ Public Subnets   │  │  Private Subnets (App)   │
│ 10.0.1-2.0/24    │  │  10.0.10-11.0/24         │
│ (Web Tier)       │  │  • EC2 instances         │
│ • ALB            │  │  • No direct internet    │
│ • NAT Gateway    │  └──────────────────────────┘
└──────────────────┘          │
                              ▼
                  ┌──────────────────────────┐
                  │  Private Subnets (DB)    │
                  │  10.0.20-21.0/24         │
                  │  • RDS/DynamoDB          │
                  │  • No internet access    │
                  └──────────────────────────┘
```

**Best Practices:**
- Use CIDR /16 for VPC (65,536 IPs), /24 for subnets
- Always deploy across multiple AZs for HA
- Public subnets: Web tier (ALB, NAT Gateway)
- Private subnets: App tier (instances, caching)
- Private subnets: DB tier (databases, no internet)
- One NAT Gateway per AZ (for fault isolation)
- Use VPC Flow Logs to monitor traffic
- Implement VPC endpoints for AWS services (no NAT Gateway needed)
- Use NACL for additional security (stateless vs stateful SG)
- Enable VPC DNS resolution (enable_dns_hostnames)
- Implement subnet tags for automation
- Use AWS Systems Manager Reachability Analyzer to verify connectivity

---

### Q8: What is an Application Load Balancer (ALB) and how do you configure it?
**Answer:**
ALB operates at Layer 7 (Application layer) routing traffic based on hostnames, paths, and HTTP headers.

**ALB vs NLB vs CLB:**
| Feature | ALB | NLB | CLB |
|---------|-----|-----|-----|
| Layer | L7 (App) | L4 (Transport) | L4 (Transport) |
| HTTPS/HTTP routing | ✓ | ✗ | ✓ |
| Path-based routing | ✓ | ✗ | ✗ |
| Host-based routing | ✓ | ✗ | ✗ |
| Performance | Good | Excellent | Legacy |
| Use Case | Web apps | High-perf, gaming | Legacy |

**ALB Configuration - Terraform:**
```hcl
# Target Group
resource "aws_lb_target_group" "app" {
  name        = "app-tg"
  port        = 80
  protocol    = "HTTP"
  vpc_id      = aws_vpc.main.id
  
  health_check {
    healthy_threshold   = 3
    unhealthy_threshold = 3
    timeout             = 5
    interval            = 30
    path                = "/"
    matcher             = "200"
  }
  
  deregistration_delay = 30
  
  tags = {
    Name = "app-tg"
  }
}

# ALB
resource "aws_lb" "main" {
  name               = "app-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = [aws_subnet.public_1.id, aws_subnet.public_2.id]
  
  enable_deletion_protection = false
  enable_http2              = true
  enable_cross_zone_load_balancing = true
  
  tags = {
    Name = "app-alb"
  }
}

# HTTP Listener (redirect to HTTPS)
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.main.arn
  port              = "80"
  protocol          = "HTTP"
  
  default_action {
    type = "redirect"
    
    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}

# HTTPS Listener
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = "443"
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS-1-2-2017-01"
  certificate_arn   = aws_acm_certificate.main.arn
  
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}

# Path-based routing rule
resource "aws_lb_listener_rule" "api" {
  listener_arn = aws_lb_listener.https.arn
  priority     = 100
  
  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.api.arn
  }
  
  condition {
    path_pattern {
      values = ["/api/*"]
    }
  }
}

# Host-based routing rule
resource "aws_lb_listener_rule" "admin" {
  listener_arn = aws_lb_listener.https.arn
  priority     = 200
  
  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.admin.arn
  }
  
  condition {
    host_header {
      values = ["admin.example.com"]
    }
  }
}

# Register targets (instances)
resource "aws_lb_target_group_attachment" "app" {
  count            = length(aws_instance.app)
  target_group_arn = aws_lb_target_group.app.arn
  target_id        = aws_instance.app[count.index].id
  port             = 80
}

# Register targets (from ASG)
resource "aws_autoscaling_attachment" "app" {
  autoscaling_group_name = aws_autoscaling_group.app.id
  lb_target_group_arn    = aws_lb_target_group.app.arn
}
```

**ALB Configuration - CLI:**
```bash
# Create target group
aws elbv2 create-target-group \
  --name app-tg \
  --protocol HTTP \
  --port 80 \
  --vpc-id vpc-12345678 \
  --health-check-protocol HTTP \
  --health-check-path "/" \
  --health-check-interval-seconds 30 \
  --health-check-timeout-seconds 5 \
  --healthy-threshold-count 3 \
  --unhealthy-threshold-count 3

# Create ALB
aws elbv2 create-load-balancer \
  --name app-alb \
  --subnets subnet-12345678 subnet-87654321 \
  --security-groups sg-12345678 \
  --scheme internet-facing \
  --type application

# Create listener (HTTPS)
aws elbv2 create-listener \
  --load-balancer-arn arn:aws:elasticloadbalancing:... \
  --protocol HTTPS \
  --port 443 \
  --ssl-policy ELBSecurityPolicy-TLS-1-2-2017-01 \
  --certificates CertificateArn=arn:aws:acm:... \
  --default-actions Type=forward,TargetGroupArn=arn:aws:elasticloadbalancing:...

# Register targets
aws elbv2 register-targets \
  --target-group-arn arn:aws:elasticloadbalancing:... \
  --targets Id=i-1234567890abcdef0 Id=i-0987654321fedcba0
```

**Best Practices:**
- Use HTTPS only (redirect HTTP to HTTPS)
- Enable HTTP/2 for better performance
- Use sticky sessions only if necessary (impacts scalability)
- Implement health checks on meaningful endpoints
- Use target group tags for organization
- Enable ALB access logs to S3 for audit/troubleshooting
- Use WAF for DDoS and SQL injection protection
- Monitor ALB metrics: TargetResponseTime, HTTP 5XX
- Implement connection draining (deregistration_delay)
- Use multiple target groups for content-based routing
- Enable cross-zone load balancing for even distribution
- Use TLS 1.2+ (disable old protocols)

---

### Q9: What is VPC Peering and when would you use it?
**Answer:**
VPC Peering creates direct network connections between VPCs, enabling private communication.

**VPC Peering Use Cases:**
- Multi-account architecture (dev, staging, prod)
- Cross-region data replication
- Microservices communication between VPCs
- Third-party integrations (partner networks)
- Centralized management/logging VPC

**Configuration - Terraform:**
```hcl
# Production VPC
resource "aws_vpc" "prod" {
  cidr_block = "10.0.0.0/16"
  
  tags = {
    Name = "prod-vpc"
  }
}

# Staging VPC
resource "aws_vpc" "staging" {
  cidr_block = "10.1.0.0/16"
  
  tags = {
    Name = "staging-vpc"
  }
}

# Peering connection request
resource "aws_vpc_peering_connection" "prod_staging" {
  vpc_id      = aws_vpc.prod.id
  peer_vpc_id = aws_vpc.staging.id
  auto_accept = true  # Same account
  
  tags = {
    Name = "prod-staging-peering"
  }
}

# Route in prod VPC
resource "aws_route" "prod_to_staging" {
  route_table_id            = aws_route_table.prod.id
  destination_cidr_block    = "10.1.0.0/16"
  vpc_peering_connection_id = aws_vpc_peering_connection.prod_staging.id
}

# Route in staging VPC
resource "aws_route" "staging_to_prod" {
  route_table_id            = aws_route_table.staging.id
  destination_cidr_block    = "10.0.0.0/16"
  vpc_peering_connection_id = aws_vpc_peering_connection.prod_staging.id
}

# Update security groups to allow peering traffic
resource "aws_security_group_rule" "prod_from_staging" {
  type              = "ingress"
  from_port         = 0
  to_port           = 65535
  protocol          = "tcp"
  cidr_blocks       = ["10.1.0.0/16"]
  security_group_id = aws_security_group.prod_app.id
}
```

**Cross-Account Peering - CLI:**
```bash
# In prod account: Create peering request
aws ec2 create-vpc-peering-connection \
  --vpc-id vpc-prod-12345 \
  --peer-vpc-id vpc-staging-67890 \
  --peer-owner-id 123456789012  # Staging account ID

# In staging account: Accept peering request
aws ec2 accept-vpc-peering-connection \
  --vpc-peering-connection-id pcx-12345678

# Add routes in both VPCs
aws ec2 create-route \
  --route-table-id rtb-prod-12345 \
  --destination-cidr-block 10.1.0.0/16 \
  --vpc-peering-connection-id pcx-12345678
```

**Best Practices:**
- Use non-overlapping CIDR blocks
- Implement least privilege SG rules
- Use VPC Flow Logs to monitor peering traffic
- Document peering relationships for audit
- Consider AWS Transit Gateway for hub-and-spoke (>2 VPCs)
- Avoid full-mesh peering (scales poorly, use Transit Gateway instead)
- Implement route53 private hosted zones for DNS resolution
- Monitor peering connection health via CloudWatch

---

### Q10: What is AWS Transit Gateway and how does it simplify multi-VPC architecture?
**Answer:**
Transit Gateway (TGW) is a managed hub connecting multiple VPCs and on-premises networks, simplifying network administration.

**Benefits of Transit Gateway:**
- Centralized connectivity (hub-and-spoke model)
- Transitive peering (A→TGW→B→TGW→C)
- VPN and Direct Connect integration
- Route53 private hosted zones for DNS
- Network segmentation (transit gateway route tables)

**Configuration - Terraform:**
```hcl
# Transit Gateway
resource "aws_ec2_transit_gateway" "main" {
  description                     = "Production transit gateway"
  default_route_table_association = "enable"
  default_route_table_propagation = "enable"
  dns_support                     = "enable"
  vpn_ecn_support                 = "enable"
  
  tags = {
    Name = "prod-tgw"
  }
}

# Attach VPC to Transit Gateway
resource "aws_ec2_transit_gateway_vpc_attachment" "prod" {
  subnet_ids             = [aws_subnet.prod_private_1.id, aws_subnet.prod_private_2.id]
  transit_gateway_id     = aws_ec2_transit_gateway.main.id
  vpc_id                 = aws_vpc.prod.id
  transit_gateway_default_route_table_association = true
  transit_gateway_default_route_table_propagation = true
  
  tags = {
    Name = "prod-attachment"
  }
}

resource "aws_ec2_transit_gateway_vpc_attachment" "staging" {
  subnet_ids         = [aws_subnet.staging_private_1.id, aws_subnet.staging_private_2.id]
  transit_gateway_id = aws_ec2_transit_gateway.main.id
  vpc_id             = aws_vpc.staging.id
  
  tags = {
    Name = "staging-attachment"
  }
}

# Transit Gateway route table
resource "aws_ec2_transit_gateway_route_table" "main" {
  transit_gateway_id = aws_ec2_transit_gateway.main.id
  
  tags = {
    Name = "main-tgw-rt"
  }
}

# Route in transit gateway for prod VPC
resource "aws_ec2_transit_gateway_route" "prod_to_staging" {
  destination_cidr_block          = "10.1.0.0/16"  # Staging CIDR
  transit_gateway_attachment_id   = aws_ec2_transit_gateway_vpc_attachment.staging.id
  transit_gateway_route_table_id  = aws_ec2_transit_gateway_route_table.main.id
}

# Route in VPC to reach other VPCs via TGW
resource "aws_route" "prod_via_tgw" {
  route_table_id         = aws_route_table.prod_private.id
  destination_cidr_block = "10.1.0.0/16"  # Staging
  transit_gateway_id     = aws_ec2_transit_gateway.main.id
}
```

**Architecture Diagram:**
```
        ┌─────────────────────┐
        │  Transit Gateway    │
        │      (Hub)          │
        └─────────────────────┘
         /          |          \
        /           |           \
    Prod VPC   Staging VPC   Dev VPC
   (10.0/16)   (10.1/16)   (10.2/16)

All VPCs can communicate through TGW
```

**Best Practices:**
- Use TGW for >2 VPCs (simpler than full-mesh peering)
- Separate transit gateway route tables for security zones
- Enable DNS support for Route53 private hosted zones
- Monitor TGW attachment metrics in CloudWatch
- Use resource sharing for multi-account setup
- Implement transit gateway route filtering for segmentation
- Document attachment dependencies

---

## SECTION 2: Storage (Questions 16-30)

### Q11: What is S3 and what are its storage classes?
**Answer:**
S3 (Simple Storage Service) is AWS's managed object storage with unlimited scalability, durability, and storage classes optimized for different access patterns.

**S3 Storage Classes:**

| Class | Access Pattern | Durability | Retrieval Time | Cost | Use Case |
|-------|---|---|---|---|---|
| **Standard** | Frequent | 99.999999999% | Immediate | Highest | Active data, websites |
| **Intelligent-Tiering** | Variable | 99.999999999% | Automatic | Medium | Unknown access patterns |
| **Standard-IA** | Infrequent | 99.999999999% | Immediate | Medium | Backups, logs (30+ days) |
| **Glacier Instant** | Rare | 99.999999999% | Milliseconds | Low | Archives (90+ days) |
| **Glacier Flexible** | Rare | 99.999999999% | 1-5 minutes | Lowest | Long-term archives |
| **Glacier Deep Archive** | Extremely rare | 99.999999999% | 12+ hours | Minimal | Compliance (7+ years) |
| **One Zone-IA** | Infrequent | 99.99% | Immediate | Low | Recoverable data |

**Detailed Explanation:**

**S3 Standard:**
- Designed for frequent access
- 99.99% availability, 99.999999999% durability
- Replicated across ≥3 AZs
- Use: Production data, websites, CDN

**Intelligent-Tiering:**
- Automatically moves objects between tiers
- No retrieval fees if moved to Infrequent tier
- Use: Data with unknown/changing access patterns

**S3 Standard-IA (Infrequent Access):**
- Lower cost than Standard
- Minimum 30-day storage duration
- Retrieval fees apply
- Use: Database backups, log files, old versions

**S3 Glacier Instant Retrieval:**
- Instant access (milliseconds)
- Minimum 90-day storage
- Use: Archives needing immediate access

**S3 Glacier Flexible Retrieval:**
- Retrieval time: 1-5 minutes (standard), 3-5 hours (bulk)
- Minimum 90-day storage
- Lower cost than Instant
- Use: Long-term archives

**S3 Glacier Deep Archive:**
- Retrieval time: 12 hours
- Minimum 180-day storage
- Lowest cost
- Use: 7-year compliance archives, rarely accessed

**S3 Configuration - Terraform:**
```hcl
# Create S3 bucket with default encryption
resource "aws_s3_bucket" "app_data" {
  bucket              = "my-app-data-${data.aws_caller_identity.current.account_id}"
  force_destroy       = false
  
  tags = {
    Name = "app-data"
    Environment = "production"
  }
}

# Enable versioning
resource "aws_s3_bucket_versioning" "app_data" {
  bucket = aws_s3_bucket.app_data.id
  
  versioning_configuration {
    status = "Enabled"
  }
}

# Server-side encryption
resource "aws_s3_bucket_server_side_encryption_configuration" "app_data" {
  bucket = aws_s3_bucket.app_data.id
  
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.s3.arn
    }
    bucket_key_enabled = true
  }
}

# Block public access
resource "aws_s3_bucket_public_access_block" "app_data" {
  bucket = aws_s3_bucket.app_data.id
  
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# Lifecycle policy for cost optimization
resource "aws_s3_bucket_lifecycle_configuration" "app_data" {
  bucket = aws_s3_bucket.app_data.id
  
  rule {
    id     = "log-retention"
    status = "Enabled"
    
    filter {
      prefix = "logs/"
    }
    
    # Transition to Standard-IA after 30 days
    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }
    
    # Transition to Glacier after 90 days
    transition {
      days          = 90
      storage_class = "GLACIER"
    }
    
    # Delete after 365 days
    expiration {
      days = 365
    }
  }
  
  rule {
    id     = "old-versions"
    status = "Enabled"
    
    noncurrent_version_transition {
      noncurrent_days = 30
      storage_class   = "STANDARD_IA"
    }
    
    noncurrent_version_transition {
      noncurrent_days = 90
      storage_class   = "GLACIER"
    }
    
    noncurrent_version_expiration {
      noncurrent_days = 365
    }
  }
}

# Enable MFA Delete (requires root)
resource "aws_s3_bucket_versioning" "app_data_mfa" {
  bucket = aws_s3_bucket.app_data.id
  
  versioning_configuration {
    status     = "Enabled"
    mfa_delete = "Enabled"  # Requires root MFA for permanent deletion
  }
}

# S3 bucket policy (least privilege example)
resource "aws_s3_bucket_policy" "app_data" {
  bucket = aws_s3_bucket.app_data.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "DenyUnencryptedObjectUploads"
        Effect = "Deny"
        Principal = "*"
        Action = "s3:PutObject"
        Resource = "${aws_s3_bucket.app_data.arn}/*"
        Condition = {
          StringNotEquals = {
            "s3:x-amz-server-side-encryption" = "aws:kms"
          }
        }
      },
      {
        Sid    = "DenyInsecureTransport"
        Effect = "Deny"
        Principal = "*"
        Action = "s3:*"
        Resource = [
          aws_s3_bucket.app_data.arn,
          "${aws_s3_bucket.app_data.arn}/*"
        ]
        Condition = {
          Bool = {
            "aws:SecureTransport" = "false"
          }
        }
      }
    ]
  })
}

# Enable S3 Access Logging
resource "aws_s3_bucket" "log_bucket" {
  bucket = "my-app-logs-${data.aws_caller_identity.current.account_id}"
  
  tags = {
    Name = "app-logs"
  }
}

resource "aws_s3_bucket_logging" "app_data" {
  bucket = aws_s3_bucket.app_data.id
  
  target_bucket = aws_s3_bucket.log_bucket.id
  target_prefix = "logs/"
}

# CORS configuration
resource "aws_s3_bucket_cors_configuration" "app_data" {
  bucket = aws_s3_bucket.app_data.id
  
  cors_rule {
    allowed_headers = ["Authorization", "Content-Length"]
    allowed_methods = ["GET", "PUT", "POST"]
    allowed_origins = ["https://app.example.com"]
    expose_headers  = ["ETag"]
    max_age_seconds = 3000
  }
}
```

**S3 Configuration - CLI:**
```bash
# Create bucket with encryption
aws s3api create-bucket \
  --bucket my-app-data \
  --region us-east-1 \
  --create-bucket-configuration LocationConstraint=us-west-2

# Enable versioning
aws s3api put-bucket-versioning \
  --bucket my-app-data \
  --versioning-configuration Status=Enabled

# Enable default encryption
aws s3api put-bucket-encryption \
  --bucket my-app-data \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "aws:kms",
        "KMSMasterKeyID": "arn:aws:kms:..."
      },
      "BucketKeyEnabled": true
    }]
  }'

# Block public access
aws s3api put-public-access-block \
  --bucket my-app-data \
  --public-access-block-configuration \
  "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# Apply lifecycle policy
aws s3api put-bucket-lifecycle-configuration \
  --bucket my-app-data \
  --lifecycle-configuration file://lifecycle.json

# Upload with server-side encryption
aws s3 cp localfile.txt s3://my-app-data/ \
  --sse aws:kms \
  --sse-kms-key-id arn:aws:kms:...
```

**Best Practices:**
- Enable versioning for data protection
- Enable MFA Delete for critical data
- Use KMS encryption for sensitive data
- Implement lifecycle policies for cost optimization
- Block all public access (unless explicitly needed)
- Enable S3 Access Logging and CloudTrail
- Use S3 bucket policies with least privilege
- Enable Intelligent-Tiering for unknown access patterns
- Use S3 Object Lock for compliance (WORM)
- Implement bucket replication for disaster recovery
- Use VPC S3 endpoints to avoid IGW
- Monitor S3 metrics with CloudWatch
- Use S3 Analytics to optimize storage class transitions

---

### Q12: What is RDS and what are its components?
**Answer:**
RDS (Relational Database Service) is AWS's managed relational database offering with multi-AZ, automated backups, and scaling.

**Supported Database Engines:**
- MySQL 8.0+
- PostgreSQL 13+
- MariaDB 10.6+
- Oracle Database Enterprise
- SQL Server Standard/Enterprise
- Aurora (AWS-native, MySQL/PostgreSQL compatible)

**RDS Key Features:**
- Automated backups (up to 35 days)
- Automated patching and maintenance
- Multi-AZ synchronous replication
- Read replicas for scaling read capacity
- Automatic failover
- Enhanced monitoring with Performance Insights
- CloudWatch metrics and logs

**RDS Configuration - Terraform:**
```hcl
# DB subnet group (required for RDS)
resource "aws_db_subnet_group" "main" {
  name       = "main-db-subnet"
  subnet_ids = [aws_subnet.private_db_1.id, aws_subnet.private_db_2.id]
  
  tags = {
    Name = "main-db-subnet-group"
  }
}

# RDS Security Group
resource "aws_security_group" "rds" {
  name        = "rds-sg"
  description = "Security group for RDS"
  vpc_id      = aws_vpc.main.id
  
  ingress {
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id]  # Only from app tier
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name = "rds-sg"
  }
}

# RDS Instance (MySQL)
resource "aws_db_instance" "main" {
  identifier     = "production-db"
  engine         = "mysql"
  engine_version = "8.0.35"
  instance_class = "db.r6i.xlarge"  # Memory-optimized
  
  allocated_storage     = 100  # GB
  storage_type          = "gp3"
  storage_encrypted     = true
  kms_key_id            = aws_kms_key.rds.arn
  
  db_name  = "proddb"
  username = "admin"
  password = random_password.db_password.result
  
  # High Availability
  multi_az               = true
  publicly_accessible    = false
  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.rds.id]
  
  # Backups
  backup_retention_period = 30
  backup_window           = "03:00-04:00"  # UTC
  copy_tags_to_snapshot   = true
  skip_final_snapshot     = false
  final_snapshot_identifier = "production-db-final-snapshot-${formatdate("YYYY-MM-DD-hhmm", timestamp())}"
  
  # Maintenance
  maintenance_window      = "mon:04:00-mon:05:00"  # UTC
  auto_minor_version_upgrade = true
  
  # Monitoring
  monitoring_interval             = 60
  monitoring_role_arn             = aws_iam_role.rds_monitoring.arn
  enabled_cloudwatch_logs_exports = ["error", "general", "slowquery"]
  
  # Performance
  performance_insights_enabled    = true
  performance_insights_retention_period = 7
  
  # Deletion protection
  deletion_protection = true
  
  depends_on = [aws_db_subnet_group.main]
  
  tags = {
    Name = "production-db"
    Environment = "production"
  }
}

# Generate secure password
resource "random_password" "db_password" {
  length  = 16
  special = true
}

# Store password in Secrets Manager
resource "aws_secretsmanager_secret" "db_password" {
  name = "rds/production-db/password"
  
  tags = {
    Name = "rds-password"
  }
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id = aws_secretsmanager_secret.db_password.id
  secret_string = jsonencode({
    username = aws_db_instance.main.username
    password = random_password.db_password.result
    engine   = aws_db_instance.main.engine
    host     = aws_db_instance.main.endpoint
    port     = aws_db_instance.main.port
    dbname   = aws_db_instance.main.db_name
  })
}

# Read replica for scaling reads
resource "aws_db_instance" "read_replica" {
  identifier         = "production-db-read-replica"
  replicate_source_db = aws_db_instance.main.identifier
  instance_class     = "db.r6i.xlarge"
  
  publicly_accessible = false
  auto_minor_version_upgrade = true
  
  tags = {
    Name = "production-db-read-replica"
  }
}

# Enhanced Monitoring IAM Role
resource "aws_iam_role" "rds_monitoring" {
  name = "rds-monitoring-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "monitoring.rds.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "rds_monitoring" {
  role       = aws_iam_role.rds_monitoring.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonRDSEnhancedMonitoringRole"
}
```

**RDS Configuration - CLI:**
```bash
# Create RDS instance
aws rds create-db-instance \
  --db-instance-identifier production-db \
  --db-instance-class db.r6i.xlarge \
  --engine mysql \
  --engine-version 8.0.35 \
  --master-username admin \
  --master-user-password MySecurePassword123! \
  --allocated-storage 100 \
  --storage-type gp3 \
  --storage-encrypted \
  --kms-key-id arn:aws:kms:... \
  --multi-az \
  --db-subnet-group-name main-db-subnet \
  --vpc-security-group-ids sg-12345678 \
  --backup-retention-period 30 \
  --backup-window "03:00-04:00" \
  --maintenance-window "mon:04:00-mon:05:00" \
  --enable-cloudwatch-logs-exports error,general,slowquery \
  --enable-iam-database-authentication \
  --deletion-protection

# Create read replica
aws rds create-db-instance-read-replica \
  --db-instance-identifier production-db-read-replica \
  --source-db-instance-identifier production-db

# Modify instance (scale up)
aws rds modify-db-instance \
  --db-instance-identifier production-db \
  --db-instance-class db.r6i.2xlarge \
  --apply-immediately

# Create snapshot
aws rds create-db-snapshot \
  --db-instance-identifier production-db \
  --db-snapshot-identifier production-db-snapshot-2024-01-01
```

**RDS vs Aurora:**

| Feature | RDS | Aurora |
|---------|-----|--------|
| Engine | MySQL, PostgreSQL, Oracle, SQL Server | MySQL/PostgreSQL compatible |
| Performance | Standard | 5x faster writes, 3x faster reads |
| Storage | EBS | Distributed SSD |
| Scaling | Manual | Auto-scaling replicas |
| Cost | Lower | Higher for high-performance |
| Use Case | Standard apps | High-performance apps |

**Best Practices:**
- Always use Multi-AZ for production
- Use read replicas for read-heavy workloads
- Enable automated backups (minimum 7 days)
- Store passwords in Secrets Manager, not in code
- Use VPC and restrict security group access
- Enable Enhanced Monitoring for performance insights
- Use Parameter Store for non-sensitive configuration
- Implement connection pooling (RDS Proxy)
- Monitor slow query logs
- Test failover regularly
- Use db.t3/t4 for dev/test (burstable, lower cost)
- Enable automatic minor version patching
- Implement proper backup retention policy
- Use RDS proxy for connection management at scale

---

### Q13: What is DynamoDB and how does it differ from RDS?
**Answer:**
DynamoDB is a fully managed NoSQL database optimized for high-scale, low-latency applications.

**RDS vs DynamoDB:**

| Aspect | RDS | DynamoDB |
|--------|-----|----------|
| Type | Relational (SQL) | NoSQL (Key-Value, Document) |
| Scaling | Vertical (instance size) | Horizontal (partitions) |
| Consistency | ACID | Eventual (configurable) |
| Queries | Complex (JOINs) | Simple (get, scan) |
| Indexing | Primary + secondary | Global Secondary Indexes |
| Latency | Milliseconds | Single-digit milliseconds |
| Cost | Lower per GB | Higher per request |
| Use Case | Relational data | Real-time, high-scale |

**DynamoDB Data Model:**
- **Table**: Collection of items
- **Item**: Record with attributes (like JSON)
- **Partition Key**: Primary identifier (must be unique)
- **Sort Key**: Optional secondary sort (allows range queries)
- **Attributes**: Data fields (schemaless)

**Example Data Structure:**
```json
{
  "UserId": "user123",           // Partition key
  "Timestamp": 1704067200,       // Sort key
  "Email": "user@example.com",
  "Profile": {
    "Name": "John Doe",
    "Age": 30
  },
  "Tags": ["premium", "active"]
}
```

**DynamoDB Configuration - Terraform:**
```hcl
# DynamoDB Table (On-Demand billing)
resource "aws_dynamodb_table" "users" {
  name           = "Users"
  billing_mode   = "PAY_PER_REQUEST"  # On-Demand (automatic scaling)
  hash_key       = "UserId"           # Partition key
  range_key      = "Timestamp"        # Sort key
  
  attribute {
    name = "UserId"
    type = "S"  # String
  }
  
  attribute {
    name = "Timestamp"
    type = "N"  # Number
  }
  
  attribute {
    name = "Email"
    type = "S"
  }
  
  # Global Secondary Index (GSI)
  global_secondary_index {
    name            = "EmailIndex"
    hash_key        = "Email"
    projection_type = "ALL"
    
    # On-Demand billing for GSI
    billing_mode = "PAY_PER_REQUEST"
  }
  
  # Time to Live (auto-delete old records)
  ttl {
    attribute_name = "ExpiresAt"
    enabled        = true
  }
  
  # Encryption
  server_side_encryption {
    enabled     = true
    kms_key_arn = aws_kms_key.dynamodb.arn
  }
  
  # Point-in-time recovery
  point_in_time_recovery {
    enabled = true
  }
  
  # Tagging
  tags = {
    Name        = "Users"
    Environment = "production"
  }
}

# DynamoDB Table (Provisioned billing - cost optimization for predictable)
resource "aws_dynamodb_table" "events" {
  name           = "Events"
  billing_mode   = "PROVISIONED"
  hash_key       = "EventId"
  range_key      = "OccurredAt"
  read_capacity  = 100
  write_capacity = 50
  
  attribute {
    name = "EventId"
    type = "S"
  }
  
  attribute {
    name = "OccurredAt"
    type = "N"
  }
  
  # Auto-scaling for predictable
  autoscaling_read_capacity {
    min_capacity       = 100
    max_capacity       = 1000
    target_utilization = 70
  }
  
  autoscaling_write_capacity {
    min_capacity       = 50
    max_capacity       = 500
    target_utilization = 70
  }
  
  tags = {
    Name = "Events"
  }
}

# Global Secondary Index with different partition key
resource "aws_dynamodb_table" "products" {
  name           = "Products"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "ProductId"
  range_key      = "Version"
  
  attribute {
    name = "ProductId"
    type = "S"
  }
  
  attribute {
    name = "Version"
    type = "N"
  }
  
  attribute {
    name = "CategoryId"
    type = "S"
  }
  
  attribute {
    name = "CreatedAt"
    type = "N"
  }
  
  # GSI for queries by category
  global_secondary_index {
    name            = "CategoryIndex"
    hash_key        = "CategoryId"
    range_key       = "CreatedAt"
    projection_type = "INCLUDE"
    non_key_attributes = ["ProductName", "Price"]
  }
  
  tags = {
    Name = "Products"
  }
}

# DynamoDB Stream (for changes)
resource "aws_dynamodb_table_stream_specification" "users" {
  table_name = aws_dynamodb_table.users.name
  stream_specification {
    stream_view_type  = "NEW_AND_OLD_IMAGES"  # Capture before/after
    stream_enabled    = true
  }
}
```

**DynamoDB Operations - CLI:**
```bash
# Put item
aws dynamodb put-item \
  --table-name Users \
  --item '{
    "UserId": {"S": "user123"},
    "Timestamp": {"N": "1704067200"},
    "Email": {"S": "user@example.com"},
    "Profile": {"M": {
      "Name": {"S": "John Doe"},
      "Age": {"N": "30"}
    }}
  }'

# Get item
aws dynamodb get-item \
  --table-name Users \
  --key '{
    "UserId": {"S": "user123"},
    "Timestamp": {"N": "1704067200"}
  }'

# Query by partition key + sort key range
aws dynamodb query \
  --table-name Users \
  --key-condition-expression "UserId = :uid AND #ts BETWEEN :start AND :end" \
  --expression-attribute-names '{"#ts": "Timestamp"}' \
  --expression-attribute-values '{
    ":uid": {"S": "user123"},
    ":start": {"N": "1704000000"},
    ":end": {"N": "1704100000"}
  }'

# Query using GSI
aws dynamodb query \
  --table-name Products \
  --index-name CategoryIndex \
  --key-condition-expression "CategoryId = :cat" \
  --expression-attribute-values '{
    ":cat": {"S": "electronics"}
  }'

# Scan (reads all items - expensive!)
aws dynamodb scan \
  --table-name Users \
  --filter-expression "attribute_exists(Premium)"

# Update item
aws dynamodb update-item \
  --table-name Users \
  --key '{
    "UserId": {"S": "user123"},
    "Timestamp": {"N": "1704067200"}
  }' \
  --update-expression "SET #age = :newage" \
  --expression-attribute-names '{"#age": "Age"}' \
  --expression-attribute-values '{":newage": {"N": "31"}}'

# Batch write (up to 25 items)
aws dynamodb batch-write-item \
  --request-items file://batch.json
```

**DynamoDB Capacity Planning:**

**On-Demand (PAY_PER_REQUEST):**
- Best for: Unpredictable workloads, spiky traffic
- Cost: Pay per request ($1.25 per million read units, $6.25 per million write units)
- Minimum cost: ~$0.25/month

**Provisioned:**
- Best for: Predictable, consistent workloads
- Read: 4KB units (strongly consistent) or 8KB (eventually consistent)
- Write: 1KB units
- Cost: ~$0.00013 per read unit/hour, ~$0.00065 per write unit/hour
- Break-even: ~100 requests/second

**Example Capacity Calculation:**
```
Provisioned Mode:
- 100 read/sec, 50 write/sec
- Read: 100 * 4 = 400 capacity units
- Write: 50 capacity units
- Cost: (400 RCU * 0.00013) + (50 WCU * 0.00065) = ~$0.09/hour = ~$65/month

On-Demand Mode:
- 100 read/sec, 50 write/sec for 8 hours/day
- Daily: (100 * 4 * 8 * 3600) + (50 * 8 * 3600) = 11.52M reads, 1.44M writes
- Cost: (11.52 * 1.25) + (1.44 * 6.25) = ~$23/day = ~$700/month
```

**DynamoDB Query Patterns:**

**Pattern 1: User Sessions**
```
Table: UserSessions
Partition Key: UserId
Sort Key: SessionId
GSI: SessionTokenIndex (SessionToken)

Query: Get all sessions for user → Query by UserId
Query: Find session by token → Query GSI by SessionToken
```

**Pattern 2: Time-Series Data**
```
Table: Events
Partition Key: EventType
Sort Key: Timestamp
GSI: UserIndex (UserId, Timestamp)

Query: All events of type X → Query by EventType
Query: Events for user Y → Query GSI by UserId
Query: Range by time → Use range query on Timestamp
```

**DynamoDB Best Practices:**
- Use PAY_PER_REQUEST for unpredictable workloads
- Use PROVISIONED with auto-scaling for predictable workloads
- Design keys carefully (hot partitions = throttling)
- Use GSI for alternative query patterns
- Enable Point-in-Time Recovery for backups
- Set TTL for auto-expiring data
- Monitor ConsumedReadCapacityUnits and ConsumedWriteCapacityUnits
- Use Batch operations for bulk writes
- Avoid Scan (expensive); use Query
- Use FilterExpression sparingly (evaluated after read)
- Consider caching with ElastiCache for read-heavy workloads
- Use DynamoDB Streams for event-driven architecture
- Implement exponential backoff for throttling
- Compress large items to reduce storage costs
- Use on-demand pricing for development/test

---

### Q14: What is ElastiCache and how do you use it?
**Answer:**
ElastiCache is a managed in-memory caching service supporting Redis and Memcached for session storage, caching, and real-time analytics.

**Redis vs Memcached:**

| Feature | Redis | Memcached |
|---------|-------|----------|
| Data Structures | Strings, Lists, Sets, Hashes, Streams | Strings only |
| Persistence | Yes (AOF, RDB) | No (in-memory only) |
| Replication | Yes (clustering, sentinel) | No |
| Use Case | Sessions, caching, pub/sub, queues | Simple key-value caching |
| Performance | Slightly slower | Slightly faster |
| Cost | Higher | Lower |

**ElastiCache Redis Configuration - Terraform:**
```hcl
# Redis Cluster (Multi-AZ, auto-failover)
resource "aws_elasticache_replication_group" "session_cache" {
  replication_group_description = "Session cache with clustering"
  engine                        = "redis"
  engine_version                = "7.0"
  node_type                     = "cache.r6g.xlarge"  # Memory-optimized
  num_cache_clusters            = 3  # 1 primary + 2 replicas
  automatic_failover_enabled    = true
  multi_az_enabled              = true
  
  # Automatic backup
  snapshot_retention_limit = 30
  snapshot_window          = "03:00-05:00"
  
  # Encryption
  at_rest_encryption_enabled = true
  kms_key_id                 = aws_kms_key.elasticache.arn
  transit_encryption_enabled = true
  auth_token                 = random_password.redis_token.result
  
  # Security
  security_group_ids = [aws_security_group.elasticache.id]
  subnet_group_name  = aws_elasticache_subnet_group.main.name
  
  # Logging
  log_delivery_configuration {
    destination      = aws_cloudwatch_log_group.redis_slow_log.name
    destination_type = "cloudwatch-logs"
    log_format       = "json"
    log_type         = "slow-log"
    enabled          = true
  }
  
  log_delivery_configuration {
    destination      = aws_cloudwatch_log_group.redis_engine_log.name
    destination_type = "cloudwatch-logs"
    log_format       = "json"
    log_type         = "engine-log"
    enabled          = true
  }
  
  # Notifications
  notification_topic_arn = aws_sns_topic.elasticache_alerts.arn
  
  tags = {
    Name = "session-cache"
  }
  
  depends_on = [aws_elasticache_subnet_group.main]
}

# ElastiCache Subnet Group
resource "aws_elasticache_subnet_group" "main" {
  name       = "main-elasticache-subnet-group"
  subnet_ids = [aws_subnet.private_cache_1.id, aws_subnet.private_cache_2.id]
  
  tags = {
    Name = "main-elasticache-subnet-group"
  }
}

# ElastiCache Security Group
resource "aws_security_group" "elasticache" {
  name        = "elasticache-sg"
  description = "Security group for ElastiCache"
  vpc_id      = aws_vpc.main.id
  
  ingress {
    from_port       = 6379
    to_port         = 6379
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Memcached Cluster (simpler, auto-scaling)
resource "aws_elasticache_cluster" "memcached_cache" {
  cluster_id           = "memcached-cache"
  engine               = "memcached"
  node_type            = "cache.t3.medium"
  num_cache_nodes      = 2
  parameter_group_name = "default.memcached1.6"
  
  security_group_ids  = [aws_security_group.elasticache.id]
  subnet_group_name   = aws_elasticache_subnet_group.main.name
  
  tags = {
    Name = "memcached-cache"
  }
}

# Generate secure auth token
resource "random_password" "redis_token" {
  length  = 32
  special = false  # Redis tokens don't support special chars
}
```

**ElastiCache Session Cache Pattern:**
```hcl
# Session storage in Redis
resource "aws_elasticache_replication_group" "sessions" {
  replication_group_description = "User session store"
  engine                        = "redis"
  engine_version                = "7.0"
  node_type                     = "cache.r6g.large"
  num_cache_clusters            = 3
  automatic_failover_enabled    = true
  multi_az_enabled              = true
  
  # Session-specific settings
  snapshot_retention_limit = 0  # No persistence needed for sessions
  
  parameter_group_name = "default.redis7"
  
  # Notify on eviction (when memory full)
  notification_topic_arn = aws_sns_topic.cache_alerts.arn
  
  tags = {
    Name = "user-sessions"
  }
}
```

**ElastiCache Usage in Application:**

```python
# Python example with redis-py
import redis
from datetime import timedelta

# Connect to Redis
r = redis.Redis(
    host='session-cache.abc123.ng.0001.use1.cache.amazonaws.com',
    port=6379,
    ssl=True,
    password='your-auth-token',
    decode_responses=True
)

# Session operations
def store_session(user_id, session_data, ttl=3600):
    """Store session with TTL"""
    r.setex(f"session:{user_id}", ttl, json.dumps(session_data))

def get_session(user_id):
    """Retrieve session"""
    session = r.get(f"session:{user_id}")
    return json.loads(session) if session else None

def delete_session(user_id):
    """Delete session"""
    r.delete(f"session:{user_id}")

# Caching pattern
def get_user_profile(user_id):
    """Get user profile with caching"""
    # Try cache first
    cached = r.get(f"user:{user_id}")
    if cached:
        return json.loads(cached)
    
    # Cache miss - get from DB
    user = db.query(User).filter(User.id == user_id).first()
    
    # Store in cache for 1 hour
    r.setex(f"user:{user_id}", 3600, json.dumps(user.to_dict()))
    
    return user.to_dict()

# Rate limiting
def check_rate_limit(user_id, limit=100, window=60):
    """Check if user exceeded rate limit"""
    key = f"rate:{user_id}"
    current = r.incr(key)
    
    if current == 1:
        r.expire(key, window)
    
    return current <= limit
```

**ElastiCache Patterns:**

**Pattern 1: Cache-Aside (Lazy Load)**
```
1. Check cache
2. If miss: Load from DB
3. Update cache
4. Return data
```

**Pattern 2: Write-Through**
```
1. Write to cache
2. Write to DB
3. Return success
(Ensures cache consistency)
```

**Pattern 3: Write-Behind (Write-Back)**
```
1. Write to cache (fast)
2. Asynchronously write to DB
(Risk: cache fail = data loss)
```

**ElastiCache Monitoring:**
```hcl
# CloudWatch alarms
resource "aws_cloudwatch_metric_alarm" "evictions" {
  alarm_name          = "high-evictions"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "1"
  metric_name         = "Evictions"
  namespace           = "AWS/ElastiCache"
  period              = "300"
  statistic           = "Sum"
  threshold           = "1000"
  
  dimensions = {
    ReplicationGroupId = aws_elasticache_replication_group.session_cache.id
  }
  
  alarm_actions = [aws_sns_topic.elasticache_alerts.arn]
}

resource "aws_cloudwatch_metric_alarm" "cpu" {
  alarm_name          = "high-cpu-utilization"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "EngineCPUUtilization"
  namespace           = "AWS/ElastiCache"
  period              = "300"
  statistic           = "Average"
  threshold           = "75"
  
  dimensions = {
    ReplicationGroupId = aws_elasticache_replication_group.session_cache.id
  }
}
```

**ElastiCache Best Practices:**
- Use Redis for complex data structures and persistence
- Use Memcached for simple key-value caching
- Always enable Multi-AZ for HA
- Use encryption at rest and in transit
- Implement TTL for all cached data
- Monitor evictions (need more memory if high)
- Use Parameter Store to manage connection strings
- Implement cache invalidation strategy
- Use connection pooling in applications
- Set up CloudWatch alarms for CPU and memory
- Enable automated snapshots for Redis
- Use read replicas for read-heavy workloads
- Implement exponential backoff for cache misses
- Size cache based on working set (80/20 rule)
- Test failover scenarios

---

### Q15: What is CloudFront and how do you configure it?
**Answer:**
CloudFront is AWS's content delivery network (CDN) caching content at edge locations for low-latency delivery globally.

**CloudFront Key Features:**
- 450+ edge locations + 13 regional edge caches
- DDoS protection (AWS Shield Standard)
- WAF integration
- HTTPS/TLS with SNI
- Origin types: S3, EC2, ALB, Custom HTTP

**CloudFront vs S3 Transfer Acceleration:**

| Feature | CloudFront | S3 Transfer Accel |
|---------|-----------|-------------------|
| Caching | Yes | No |
| Global | Yes | Yes |
| Use Case | Content delivery | Large file uploads |
| Cost | Lower for repeat visitors | Higher per upload |

**CloudFront Configuration - Terraform:**
```hcl
# Origin Access Control for S3 (replaces Legacy OAI)
resource "aws_cloudfront_origin_access_control" "s3_oac" {
  name                              = "s3-oac"
  description                       = "OAC for CloudFront to S3"
  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}

# S3 bucket for CloudFront origin
resource "aws_s3_bucket" "cdn_content" {
  bucket = "my-cdn-content-${data.aws_caller_identity.current.account_id}"
  
  tags = {
    Name = "cdn-content"
  }
}

# Block public access (CloudFront only)
resource "aws_s3_bucket_public_access_block" "cdn_content" {
  bucket = aws_s3_bucket.cdn_content.id
  
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# S3 bucket policy allowing CloudFront
resource "aws_s3_bucket_policy" "cdn_content" {
  bucket = aws_s3_bucket.cdn_content.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Sid    = "AllowCloudFrontOAC"
      Effect = "Allow"
      Principal = {
        Service = "cloudfront.amazonaws.com"
      }
      Action   = "s3:GetObject"
      Resource = "${aws_s3_bucket.cdn_content.arn}/*"
      Condition = {
        StringEquals = {
          "AWS:SourceArn" = "arn:aws:cloudfront::${data.aws_caller_identity.current.account_id}:distribution/${aws_cloudfront_distribution.cdn.id}"
        }
      }
    }]
  })
}

# CloudFront Distribution
resource "aws_cloudfront_distribution" "cdn" {
  enabled             = true
  is_ipv6_enabled     = true
  default_root_object = "index.html"
  
  # Price class (edge locations)
  price_class = "PriceClass_100"  # US + Europe + Japan only
  
  # Origin: S3
  origin {
    domain_name            = aws_s3_bucket.cdn_content.bucket_regional_domain_name
    origin_id              = "s3-origin"
    origin_access_control_id = aws_cloudfront_origin_access_control.s3_oac.id
  }
  
  # Origin: Custom (ALB)
  origin {
    domain_name = aws_lb.main.dns_name
    origin_id   = "alb-origin"
    
    custom_origin_config {
      http_port            = 80
      https_port           = 443
      origin_protocol_policy = "https-only"
      origin_ssl_protocols = ["TLSv1.2"]
    }
    
    origin_custom_header {
      name  = "X-Origin-Verify"
      value = random_password.cloudfront_header.result
    }
  }
  
  # Default behavior (S3)
  default_cache_behavior {
    allowed_methods = ["GET", "HEAD", "OPTIONS"]
    cached_methods  = ["GET", "HEAD"]
    
    target_origin_id = "s3-origin"
    
    compress = true
    
    forwarded_values {
      query_string = false
      
      cookies {
        forward = "none"
      }
    }
    
    viewer_protocol_policy = "redirect-to-https"
    min_ttl                = 0
    default_ttl            = 3600
    max_ttl                = 86400
  }
  
  # Cache behavior: Dynamic content (ALB)
  cache_behavior {
    path_pattern     = "/api/*"
    allowed_methods  = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
    cached_methods   = ["GET", "HEAD"]
    target_origin_id = "alb-origin"
    compress         = true
    
    # Don't cache dynamic content
    forwarded_values {
      query_string = true
      headers {
        items = ["Authorization", "Host"]
      }
      cookies {
        forward = "all"
      }
    }
    
    viewer_protocol_policy = "https-only"
    min_ttl                = 0
    default_ttl            = 0  # Don't cache
    max_ttl                = 0
  }
  
  # Restriction (geo-blocking)
  restrictions {
    geo_restriction {
      restriction_type = "whitelist"
      locations        = ["US", "CA", "GB", "DE", "FR"]
    }
  }
  
  # SSL certificate
  viewer_certificate {
    cloudfront_default_certificate = false
    acm_certificate_arn            = aws_acm_certificate.cloudfront.arn
    ssl_support_method             = "sni-only"
    minimum_protocol_version       = "TLSv1.2_2021"
  }
  
  # WAF association
  web_acl_id = aws_wafv2_web_acl.cloudfront_waf.arn
  
  tags = {
    Name = "main-cdn"
  }
}

# Generate secure header for origin verification
resource "random_password" "cloudfront_header" {
  length  = 32
  special = true
}

# CloudFront Origin Shield (additional caching layer)
resource "aws_cloudfront_distribution" "with_shield" {
  # ... (same as above)
  
  origin {
    domain_name = aws_s3_bucket.cdn_content.bucket_regional_domain_name
    origin_id   = "s3-origin"
    
    origin_shield {
      enabled              = true
      origin_shield_region = "us-east-1"
    }
  }
}
```

**CloudFront Configuration - CLI:**
```bash
# Create distribution
aws cloudfront create-distribution \
  --distribution-config file://distribution-config.json

# Invalidate cache
aws cloudfront create-invalidation \
  --distribution-id E123ABCD \
  --paths "/index.html" "/api/*"

# Monitor distribution
aws cloudfront get-distribution \
  --id E123ABCD

# List distributions
aws cloudfront list-distributions
```

**CloudFront Caching Strategy:**

**Static Content (S3):**
```
Cache-Control: max-age=31536000, immutable
(Never expires, browser caches forever)
```

**Dynamic Content (ALB):**
```
Cache-Control: no-cache
(Must revalidate with origin)
```

**HTML Pages:**
```
Cache-Control: max-age=3600
(Expire in 1 hour)
```

**CloudFront Performance Optimization:**
```hcl
# Compression
compress = true

# HTTP/2 push
push_resources = [
  { path = "/styles/main.css" },
  { path = "/scripts/app.js" }
]

# Query string caching
forwarded_values {
  query_string = true  # Vary cache by query string
}

# Cookie forwarding
forwarded_values {
  cookies {
    forward = "whitelist"
    whitelisted_names = ["SessionId"]  # Only forward specific cookies
  }
}
```

**CloudFront Monitoring:**
```hcl
resource "aws_cloudwatch_metric_alarm" "high_error_rate" {
  alarm_name          = "cloudfront-high-error-rate"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "1"
  metric_name         = "4XXErrorRate"
  namespace           = "AWS/CloudFront"
  period              = "60"
  statistic           = "Average"
  threshold           = "5"
  
  dimensions = {
    DistributionId = aws_cloudfront_distribution.cdn.id
  }
}

resource "aws_cloudwatch_metric_alarm" "cache_hit_rate" {
  alarm_name          = "cloudfront-low-cache-hit-rate"
  comparison_operator = "LessThanThreshold"
  evaluation_periods  = "1"
  metric_name         = "CacheHitRate"
  namespace           = "AWS/CloudFront"
  period              = "300"
  statistic           = "Average"
  threshold           = "80"
  
  dimensions = {
    DistributionId = aws_cloudfront_distribution.cdn.id
  }
}
```

**CloudFront Best Practices:**
- Always use HTTPS (redirect HTTP to HTTPS)
- Use Origin Shield for additional caching layer (high-traffic)
- Implement proper Cache-Control headers
- Use separate distributions for static vs dynamic content
- Enable compression for text content
- Use geo-restriction for content licensing
- Implement WAF for DDoS protection
- Set appropriate TTL based on content type
- Monitor cache hit ratio (target >80%)
- Use query string whitelist to avoid cache busting
- Implement access logs to S3 for analysis
- Use signed URLs for private content
- Regular cache invalidation strategy
- Test origin failover scenarios

---

**[Due to length constraints, I'll continue with the remaining sections in the next part. Please let me know if you want me to continue with:]**

**Remaining AWS Topics (15-20+ more sections):**
- RDS Backups & Disaster Recovery
- Lambda & Serverless
- SNS, SQS, Kinesis (Messaging)
- CloudWatch & Monitoring
- IAM & Security
- VPC Endpoints
- AWS Systems Manager
- Backup & Recovery

**Azure (100 Q&A)**
**GCP (100 Q&A)**

Would you like me to:
1. **Continue with the full 300+ Q&A document** (will be very long)?
2. **Focus on specific sections** (e.g., AWS Lambda, Messaging, Monitoring)?
3. **Create a separate document** for Azure and GCP with same depth?

Let me know your preference, and I'll generate the complete guide! 🚀
