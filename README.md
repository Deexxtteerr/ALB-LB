# AWS Application Load Balancer with High Availability - Practical Guide

## Overview
This project demonstrates how to set up an AWS Application Load Balancer (ALB) with round-robin distribution between two nginx web servers, showcasing high availability and load distribution concepts.

## Architecture
- **2 EC2 Instances**: server1 and server2 running nginx
- **1 Application Load Balancer**: Distributing traffic between servers
- **1 Target Group**: Managing health checks and routing
- **Round-Robin Distribution**: Traffic alternates between servers
- **High Availability**: Automatic failover when one server is down

## Prerequisites
- AWS Account with EC2 access
- Key pair for SSH access (k8.pem in this case)
- Basic understanding of AWS EC2, Security Groups, and Load Balancers

## Step-by-Step Implementation

### Step 1: Launch Initial EC2 Instance and Install Nginx

1. **Launch EC2 Instance**
   - AMI: Ubuntu Server 24.04.3 LTS
   - Instance Type: t2.micro
   - Key Pair: k8.pem
   - Security Group: Allow SSH (22) and HTTP (80)
   - Storage: 50GB (expanded from 30GB)

2. **Connect to Instance**
   ```bash
   ssh -i "k8.pem" ubuntu@your-instance-public-ip
   ```

3. **Install and Configure Nginx**
   ```bash
   # Update system
   sudo apt update -y
   
   # Install nginx
   sudo apt install nginx -y
   
   # Start and enable nginx
   sudo systemctl start nginx
   sudo systemctl enable nginx
   
   # Remove default nginx page and create custom page
   sudo rm -f /var/www/html/index.nginx-debian.html
   sudo bash -c 'echo "<h1>Server 1 - $(hostname)</h1><p>This is Server 1</p>" > /var/www/html/index.html'
   
   # Set proper permissions
   sudo chown www-data:www-data /var/www/html/index.html
   sudo chmod 644 /var/www/html/index.html
   
   # Restart nginx
   sudo systemctl restart nginx
   ```

4. **Test Initial Setup**
   - Access `http://your-instance-public-ip`
   - Should display "Server 1" with hostname

### Step 2: Create AMI from Working Instance

1. **Create Image**
   - Go to EC2 Console → Instances
   - Select your instance → Actions → Image and templates → Create image
   - Image name: `nginx-server-ami`
   - Description: `Nginx server with custom page`
   - Wait for AMI status to become "Available"

### Step 3: Launch Two Instances from AMI

#### Launch Server1
1. **Launch Instance**
   - EC2 Console → Launch instances
   - Choose "My AMIs" → Select `nginx-server-ami`
   - Instance type: t2.micro
   - Same security group (HTTP + SSH)
   - Tag: Name = `server1`

2. **Customize Server1**
   ```bash
   ssh -i "k8.pem" ubuntu@server1-public-ip
   sudo bash -c 'echo "<h1>Server 1 - $(hostname)</h1><p>This is Server 1 - Load Balancer Test</p>" > /var/www/html/index.html'
   ```

#### Launch Server2
1. **Launch Instance**
   - Same process as server1
   - Tag: Name = `server2`

2. **Customize Server2**
   ```bash
   ssh -i "k8.pem" ubuntu@server2-public-ip
   sudo bash -c 'echo "<h1>Server 2 - $(hostname)</h1><p>This is Server 2 - Load Balancer Test</p>" > /var/www/html/index.html'
   ```

3. **Verify Both Servers**
   - Server1: `http://44.201.84.17` → Shows "Server 1"
   - Server2: `http://13.222.242.70` → Shows "Server 2"

### Step 4: Create Application Load Balancer

#### 4.1: Create Target Group
1. **Navigate to Target Groups**
   - EC2 Console → Target Groups → Create target group

2. **Configure Target Group**
   - Target type: `Instances`
   - Target group name: `nginx-servers-tg`
   - Protocol: `HTTP`
   - Port: `80`
   - VPC: Default VPC
   - Health check path: `/`

3. **Register Targets**
   - Select both server1 and server2
   - Port: `80`
   - Click "Include as pending below"
   - Create target group

#### 4.2: Create Load Balancer
1. **Create ALB**
   - EC2 Console → Load Balancers → Create load balancer
   - Choose: Application Load Balancer

2. **Configure Load Balancer**
   - Name: `nginx-alb`
   - Scheme: Internet-facing
   - IP address type: IPv4
   - VPC: Default VPC
   - Mappings: Select at least 2 availability zones

3. **Security Group Configuration**
   - Initially used default security group
   - **Issue encountered**: Default security group didn't allow HTTP traffic
   - **Solution**: Modified default security group to add HTTP rule:
     - Type: HTTP
     - Port: 80
     - Source: 0.0.0.0/0 (Anywhere)

4. **Configure Listener**
   - Protocol: HTTP
   - Port: 80
   - Forward to: `nginx-servers-tg`

5. **Create Load Balancer**

### Step 5: Testing and Verification

#### Load Balancer URL
- DNS Name: `nginx-alb-1626311716.us-east-1.elb.amazonaws.com`

#### Round-Robin Testing
1. **Browser Test**
   ```
   http://nginx-alb-1626311716.us-east-1.elb.amazonaws.com
   ```
   - Refresh multiple times
   - Should alternate between Server 1 and Server 2

2. **Command Line Test**
   ```bash
   # Test multiple requests
   curl http://nginx-alb-1626311716.us-east-1.elb.amazonaws.com
   curl http://nginx-alb-1626311716.us-east-1.elb.amazonaws.com
   curl http://nginx-alb-1626311716.us-east-1.elb.amazonaws.com
   
   # Continuous testing
   for i in {1..6}; do
     echo "Request $i:"
     curl http://nginx-alb-1626311716.us-east-1.elb.amazonaws.com
     echo "---"
     sleep 1
   done
   ```

#### High Availability Testing
1. **Stop server1** → Load balancer routes all traffic to server2
2. **Stop server2, start server1** → Load balancer routes all traffic to server1
3. **Start both servers** → Returns to round-robin distribution

## Troubleshooting Issues Encountered

### Issue 1: 403 Forbidden Error
- **Problem**: Empty /var/www/html directory after removing default nginx page
- **Solution**: Created index.html file with proper content and permissions

### Issue 2: SSH Connection Issues
- **Problem**: Tried to connect as 'root' user
- **Solution**: Used 'ubuntu' user for Ubuntu AMI instances

### Issue 3: Load Balancer Connection Interrupted
- **Problem**: Default security group didn't allow HTTP traffic
- **Solution**: Added HTTP (port 80) inbound rule to security group with source 0.0.0.0/0

### Issue 4: File Permissions
- **Problem**: Nginx couldn't serve files due to permission issues
- **Solution**: Set proper ownership and permissions:
  ```bash
  sudo chown www-data:www-data /var/www/html/index.html
  sudo chmod 644 /var/www/html/index.html
  ```

## Key Learning Points

1. **AMI Creation**: Custom AMIs preserve installed software and configurations
2. **Load Balancer Security**: ALB requires proper security group rules for HTTP traffic
3. **Health Checks**: Target groups monitor instance health automatically
4. **Round-Robin**: ALB distributes requests evenly across healthy targets
5. **High Availability**: Automatic failover when instances become unhealthy
6. **DNS Propagation**: Load balancer DNS may take time to become fully active

## Resources Used

- **EC2 Instances**: 2 × t2.micro (server1, server2)
- **Application Load Balancer**: 1 × nginx-alb
- **Target Group**: 1 × nginx-servers-tg
- **Security Groups**: Modified default security group
- **AMI**: 1 × custom nginx-server-ami

## Final Results

✅ **Successfully implemented**:
- Round-robin load balancing between two servers
- High availability with automatic failover
- Custom nginx pages showing different server identities
- Proper security group configuration
- Health monitoring through target groups

## Commands Reference

```bash
# SSH Connection
ssh -i "k8.pem" ubuntu@instance-public-ip

# Nginx Installation
sudo apt update -y && sudo apt install nginx -y

# Custom Page Creation
sudo bash -c 'echo "<h1>Server X - $(hostname)</h1><p>This is Server X</p>" > /var/www/html/index.html'

# Permission Setting
sudo chown www-data:www-data /var/www/html/index.html
sudo chmod 644 /var/www/html/index.html

# Service Management
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl restart nginx

# Testing Load Balancer
curl http://nginx-alb-1626311716.us-east-1.elb.amazonaws.com
```

## Conclusion

This practical successfully demonstrates AWS Application Load Balancer functionality with:
- Automated traffic distribution
- Health monitoring and failover
- Scalable architecture design
- Proper security configuration

The setup provides a foundation for understanding enterprise-level load balancing and high availability concepts in AWS cloud infrastructure.
