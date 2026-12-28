# Secure AWS VPC with Public and Private Subnets

## Objective
Build a VPC across two Availability Zones, run a sample web page on a private EC2 instance, reach the instances for administration through a bastion host, and publish the page through an Application Load Balancer.

## Use case (example scenario)
A company wants its application servers to have no public IP addresses. Users reach the application only through a load balancer, and administrators connect through a single jump server. This is a learning lab, not a client or production project.

## Architecture
```mermaid
flowchart TB
    U([Users]) -->|HTTP 8000| ALB
    A([Admin]) -->|SSH 22| B
    subgraph VPC[VPC 10.0.0.0/16, two Availability Zones]
        subgraph Public[Public subnets]
            ALB[Application Load Balancer]
            B[Bastion host]
            NAT[NAT gateways, one per AZ]
        end
        subgraph Private[Private subnets, Auto Scaling group]
            E1[EC2 in us-east-1a]
            E2[EC2 in us-east-1b<br/>sample web server]
        end
    end
    ALB --> E1
    ALB --> E2
    B -->|SSH| E1
    B -->|SSH| E2
    Private -->|outbound only| NAT
```

## Final result
![Sample page served through the load balancer](screenshots/81-app-working.png)

## AWS services used
Amazon VPC, Amazon EC2, EC2 Auto Scaling, Elastic Load Balancing, NAT Gateway, Internet Gateway

## Prerequisites
- An AWS account with permission to manage VPC, EC2 and load balancers
- An SSH client
- A budget: NAT gateways, instances and the load balancer are billed while they exist

## Step-by-step guide

<details>
<summary><b>Stage 1. Build the VPC</b></summary>

**AWS console home before starting**

![AWS console home before starting](screenshots/01-console-home.png)

**Open VPC from search**

![Open VPC from search](screenshots/02-search-vpc.png)

**VPC dashboard, Create VPC**

![VPC dashboard, Create VPC](screenshots/03-vpc-dashboard.png)

**VPC and more, CIDR 10.0.0.0/16**

![VPC and more, CIDR 10.0.0.0/16](screenshots/04-vpc-settings.png)

**2 AZs, 2 public and 2 private subnets, NAT per AZ**

![2 AZs, 2 public and 2 private subnets, NAT per AZ](screenshots/05-vpc-subnets-nat.png)

**No endpoints, DNS on, create**

![No endpoints, DNS on, create](screenshots/06-vpc-create.png)

**All VPC resources created**

![All VPC resources created](screenshots/07-vpc-workflow-success.png)

**VPC details and resource map**

![VPC details and resource map](screenshots/08-vpc-details.png)

**New VPC listed**

![New VPC listed](screenshots/09-vpc-list.png)

</details>

<details>
<summary><b>Stage 2. Launch template and Auto Scaling group</b></summary>

**Open EC2 from search**

![Open EC2 from search](screenshots/10-search-ec2.png)

**Start creating an Auto Scaling group**

![Start creating an Auto Scaling group](screenshots/11-asg-start.png)

**Launch template name and description**

![Launch template name and description](screenshots/12-template-name.png)

**Ubuntu Server 22.04 LTS**

![Ubuntu Server 22.04 LTS](screenshots/13-template-ami.png)

**t2.micro, create a key pair**

![t2.micro, create a key pair](screenshots/14-template-instance-type.png)

**RSA key pair in PEM format**

![RSA key pair in PEM format](screenshots/15-create-key-pair.png)

**Key pair selected**

![Key pair selected](screenshots/16-select-key-pair.png)

**New security group in the new VPC**

![New security group in the new VPC](screenshots/17-template-security-group.png)

**SSH 22 and TCP 8000 open**

![SSH 22 and TCP 8000 open](screenshots/18-template-inbound-rules.png)

**Create the launch template**

![Create the launch template](screenshots/19-template-create.png)

**Launch template created**

![Launch template created](screenshots/20-template-success.png)

**Launch template listed**

![Launch template listed](screenshots/21-template-list.png)

**Open Auto Scaling**

![Open Auto Scaling](screenshots/22-search-auto-scaling.png)

**Name the group**

![Name the group](screenshots/23-asg-name.png)

**Select the launch template**

![Select the launch template](screenshots/24-asg-template.png)

**Instance type from the template**

![Instance type from the template](screenshots/25-asg-launch-options.png)

**Two private subnets**

![Two private subnets](screenshots/26-asg-network.png)

**No load balancer attached at this stage**

![No load balancer attached at this stage](screenshots/27-asg-no-load-balancer.png)

**EC2 health checks**

![EC2 health checks](screenshots/28-asg-health-checks.png)

**Desired 2, minimum 1, maximum 4, no scaling policy**

![Desired 2, minimum 1, maximum 4, no scaling policy](screenshots/29-asg-capacity.png)

**No maintenance policy**

![No maintenance policy](screenshots/30-asg-maintenance.png)

**Default settings**

![Default settings](screenshots/31-asg-additional.png)

**No notifications**

![No notifications](screenshots/32-asg-notifications.png)

**No tags**

![No tags](screenshots/33-asg-tags.png)

**Review subnets**

![Review subnets](screenshots/34-asg-review-network.png)

**Create the group**

![Create the group](screenshots/35-asg-create.png)

**Group updating capacity**

![Group updating capacity](screenshots/36-asg-created.png)

**Two private instances starting**

![Two private instances starting](screenshots/37-private-instances-starting.png)

</details>

<details>
<summary><b>Stage 3. Bastion host</b></summary>

**Instances passed status checks**

![Instances passed status checks](screenshots/38-private-instances-ready.png)

**Name the bastion host**

![Name the bastion host](screenshots/39-bastion-name.png)

**Choose the Ubuntu AMI**

![Choose the Ubuntu AMI](screenshots/40-bastion-ami.png)

**t2.micro and the key pair**

![t2.micro and the key pair](screenshots/41-bastion-type-key.png)

**Public subnet with public IP**

![Public subnet with public IP](screenshots/42-bastion-network.png)

**SSH rule, launch**

![SSH rule, launch](screenshots/43-bastion-inbound-ssh.png)

**Select the bastion and Connect**

![Select the bastion and Connect](screenshots/44-bastion-connect.png)

**SSH connection details**

![SSH connection details](screenshots/45-bastion-ssh-command.png)

**Open Command Prompt on Windows**

![Open Command Prompt on Windows](screenshots/46-open-cmd.png)

**Copy the key to the bastion with scp**

![Copy the key to the bastion with scp](screenshots/47-copy-key-start.png)

**Key file transferred**

![Key file transferred](screenshots/48-copy-key-done.png)

**SSH into the bastion**

![SSH into the bastion](screenshots/49-login-bastion.png)

**Key file present on bastion**

![Key file present on bastion](screenshots/50-verify-key-file.png)

**Restrict key file permissions**

![Restrict key file permissions](screenshots/51-chmod-key.png)

**Select a private instance**

![Select a private instance](screenshots/52-select-private-instance.png)

**SSH details using the private IP**

![SSH details using the private IP](screenshots/53-private-ssh-command.png)

**SSH from bastion to private instance**

![SSH from bastion to private instance](screenshots/54-login-private.png)

</details>

<details>
<summary><b>Stage 4. Deploy the sample page</b></summary>

**Create the HTML file**

![Create the HTML file](screenshots/55-create-html.png)

**Add the page content**

![Add the page content](screenshots/56-edit-html.png)

**Save and quit vim**

![Save and quit vim](screenshots/57-save-html.png)

**Python web server on port 8000**

![Python web server on port 8000](screenshots/58-start-web-server.png)

</details>

<details>
<summary><b>Stage 5. Application Load Balancer</b></summary>

**Load Balancers page**

![Load Balancers page](screenshots/59-lb-start.png)

**Choose Application Load Balancer**

![Choose Application Load Balancer](screenshots/60-lb-type.png)

**Internet-facing, IPv4**

![Internet-facing, IPv4](screenshots/61-lb-basic.png)

**VPC and two public subnets**

![VPC and two public subnets](screenshots/62-lb-network.png)

**Security group, create a target group**

![Security group, create a target group](screenshots/63-lb-security-listener.png)

**Target type: instances**

![Target type: instances](screenshots/64-tg-type.png)

**HTTP on port 8000**

![HTTP on port 8000](screenshots/65-tg-protocol.png)

**HTTP health check**

![HTTP health check](screenshots/66-tg-health-check.png)

**Register both private instances**

![Register both private instances](screenshots/67-tg-register.png)

**Review and create**

![Review and create](screenshots/68-tg-create.png)

**Target group created**

![Target group created](screenshots/69-tg-created.png)

**Back on the load balancer form**

![Back on the load balancer form](screenshots/70-lb-basic-confirm.png)

**Confirm public subnets**

![Confirm public subnets](screenshots/71-lb-network-confirm.png)

**Listener on HTTP 8000**

![Listener on HTTP 8000](screenshots/72-lb-listener-8000.png)

**Create the load balancer**

![Create the load balancer](screenshots/73-lb-create.png)

**Load balancer provisioning**

![Load balancer provisioning](screenshots/74-lb-provisioning.png)

**Web server receives a request**

![Web server receives a request](screenshots/75-server-running.png)

**Load balancer security group**

![Load balancer security group](screenshots/76-lb-security-tab.png)

**Inbound rules before change**

![Inbound rules before change](screenshots/77-sg-inbound-before.png)

**Add HTTP 80 rule**

![Add HTTP 80 rule](screenshots/78-sg-add-http.png)

**Rules saved**

![Rules saved](screenshots/79-sg-inbound-after.png)

**Load balancer active, copy DNS name**

![Load balancer active, copy DNS name](screenshots/80-lb-dns.png)

**Final result: page served through the load balancer**

![Final result: page served through the load balancer](screenshots/81-app-working.png)

</details>

<details>
<summary><b>Stage 6. Cleanup</b></summary>

**Delete the load balancer**

![Delete the load balancer](screenshots/82-delete-lb.png)

**Confirm deletion**

![Confirm deletion](screenshots/83-confirm-delete-lb.png)

**Delete the target group**

![Delete the target group](screenshots/84-delete-target-group.png)

**Confirm deletion**

![Confirm deletion](screenshots/85-confirm-delete-tg.png)

**Terminate instances**

![Terminate instances](screenshots/86-terminate-instances.png)

**Confirm termination**

![Confirm termination](screenshots/87-confirm-terminate.png)

**Select network interfaces**

![Select network interfaces](screenshots/88-detach-enis.png)

**Detach network interfaces**

![Detach network interfaces](screenshots/89-confirm-detach.png)

**Delete the launch template**

![Delete the launch template](screenshots/90-delete-template.png)

**Confirm deletion**

![Confirm deletion](screenshots/91-confirm-delete-template.png)

**Delete the first NAT gateway**

![Delete the first NAT gateway](screenshots/92-delete-nat-1.png)

**Confirm deletion**

![Confirm deletion](screenshots/93-confirm-delete-nat-1.png)

**Delete the second NAT gateway**

![Delete the second NAT gateway](screenshots/94-delete-nat-2.png)

**Confirm deletion**

![Confirm deletion](screenshots/95-confirm-delete-nat-2.png)

**Delete remaining network interface**

![Delete remaining network interface](screenshots/96-delete-eni.png)

**Confirm deletion**

![Confirm deletion](screenshots/97-confirm-delete-eni.png)

**Delete the VPC**

![Delete the VPC](screenshots/98-delete-vpc.png)

**Confirm deletion**

![Confirm deletion](screenshots/99-confirm-delete-vpc.png)

</details>

## Commands
```bash
scp -i <key.pem> <key.pem> ubuntu@<bastion-public-ip>:/home/ubuntu
ssh -i <key.pem> ubuntu@<bastion-public-ip>
chmod 400 <key.pem>
ssh -i <key.pem> ubuntu@<private-ip>
python3 -m http.server 8000
# open http://<load-balancer-dns>:8000/demo.html
```

## Security choices
- Application instances are in private subnets without public IPs
- One bastion host is the SSH entry point
- NAT gateways allow outbound traffic from private subnets without inbound access

**What I would change for production**
- Restrict SSH to my own IP, or replace the bastion with Session Manager
- Never copy a private key to a server
- Give the load balancer and instances separate security groups, and allow port 8000 only from the load balancer
- Serve HTTPS
- Run the application on every instance from launch template user data, and attach the Auto Scaling group to the target group

## Cleanup
1. Delete the load balancer, then the target group.
2. Delete the Auto Scaling group first among compute resources, otherwise it replaces terminated instances.
3. Terminate the bastion host, then delete the launch template.
4. Delete the NAT gateways, then release their Elastic IP addresses.
5. Delete the VPC and the key pair.

## Key learnings
- A subnet is public or private because of its route table.
- Instances registered by hand are not replaced in the target group by Auto Scaling.
- A target only serves traffic if the application is running on it.
