# Module 15 - Configuration Management with Ansible

This repository contains a demo project created as part of my **DevOps studies** in the [TechWorld with Nana – DevOps Bootcamp](https://www.techworld-with-nana.com/devops-bootcamp).

**Demo Project:** Configure Dynamic Inventory

**Technologies used:** Ansible, Terraform, AWS

**Project Description:**

- Create EC2 Instance with Terraform
- Write Ansible AWS EC2 Plugin to dynamically sets inventory of EC2 servers that Ansible should manage, instead of hard-coding server addresses in Ansible inventory file

---

## Prerequisites

This project continues from the previous module — the playbook and infrastructure built there are the starting point:

[ansible-module-15.4](https://github.com/explicit-logic/ansible-module-15.4)

---

## Overview

![](./images/overview.png)


## Create EC2 Instances with Terraform

### Configure variables

Create the Terraform variables file:

```sh
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` and set your values. Restrict SSH access to your own machine by setting `my_ip` — to find your public IP:

```sh
curl https://checkip.amazonaws.com
```

Append `/32` to it (e.g. `203.0.113.7/32`) so the value is a valid CIDR block, since [main.tf](main.tf#L54-L59) feeds `my_ip` straight into the security group's SSH `ingress` rule.

Create the variables file that holds your Docker Hub credentials (consumed by the `docker_login` task in the playbook):

```sh
cp project-vars.example project-vars
```

### Provision the infrastructure

```sh
terraform init
terraform apply
```

![](./images/instances.png)

## Configure dynamic inventory with the `aws_ec2` plugin

Instead of hard-coding server addresses in a static inventory file, an inventory plugin queries AWS at runtime and builds the inventory from the EC2 instances that actually exist. Plugins are the recommended approach over the older inventory scripts.

> Reference: [Working with dynamic inventory](https://docs.ansible.com/ansible/latest/inventory_guide/intro_dynamic_inventory.html)

![](./images/plugins-vs-scripts.png)

Enable the plugin in `ansible.cfg`:

```conf
enable_plugins = aws_ec2
```

Create `inventory_aws_ec2.yaml`. The file name must end in `aws_ec2.yaml` (or `aws_ec2.yml`) for the plugin to pick it up. See the [`amazon.aws.aws_ec2` inventory plugin reference](https://docs.ansible.com/ansible/latest/collections/amazon/aws/aws_ec2_inventory.html) for every available option (`regions`, `filters`, `hostnames`, `keyed_groups`).

Test the inventory:

```sh
ansible-inventory -i inventory_aws_ec2.yaml --list
ansible-inventory -i inventory_aws_ec2.yaml --graph
```

![](./images/inventory-list.png)

![](./images/inventory-graph.png)

Destroy the infrastructure:

```sh
terraform destroy
```

Add `enable_dns_hostnames = true` to the `"aws_vpc" "myapp-vpc"` resource so instances receive a public DNS name, then re-apply:

```sh
terraform apply
```

Check the public DNS for the instances on the AWS dashboard:

![Public DNS](./images/public-dns.png)

Check the inventory again — hosts are now resolved by their public DNS name:

```sh
ansible-inventory -i inventory_aws_ec2.yaml --graph
```

![](./images/public-dns-inventory.png)


### Run the playbook against the dynamic inventory

Set `hosts` in `deploy-docker-app-user.yaml` to the group the plugin generates:

```yaml
hosts: aws_ec2
```

Add the connection defaults to `ansible.cfg`:

```conf
remote_user = ec2-user
private_key_file = ~/.ssh/id_rsa
```

Run the playbook:

```sh
ansible-playbook -i inventory_aws_ec2.yaml deploy-docker-app-user.yaml
```

![](./images/ansible-playbook.png)


Add one more server to `main.tf`

```tf
resource "aws_instance" "myapp-server-four" {
  ami                         = data.aws_ami.amazon-linux-image.id
  instance_type               = "t2.small"
  key_name                    = "myapp-key"
  associate_public_ip_address = true
  subnet_id                   = aws_subnet.myapp-subnet-1.id
  vpc_security_group_ids      = [aws_security_group.myapp-sg.id]
  availability_zone			      = var.avail_zone

  tags = {
    Name = "${var.env_prefix}-server-four"
  }
}
```

Apply it:

```sh
terraform apply
```

Run the playbook again — the new server is picked up automatically, with no inventory edits:

```sh
ansible-playbook -i inventory_aws_ec2.yaml deploy-docker-app-user.yaml
```

![](./images/ansible-playbook-four.png)


Set the inventory as the default in `ansible.cfg` so you no longer need to pass `-i`:

```conf
inventory = inventory_aws_ec2.yaml
```

Check it:

```sh
ansible-playbook deploy-docker-app-user.yaml
```
![](./images/default-inventory.png)

### Target only specific servers

Destroy the infrastructure again:

```sh
terraform destroy
```

Change `tags.Name` in `main.tf` to label 2 instances `dev-server` and 2 `prod-server`, then apply:

```sh
terraform apply
```

![](./images/dev-prod-instances.png)


Set `filters` in `inventory_aws_ec2.yaml` to keep only the running `dev` instances:

```yaml
filters:
  tag:Name: dev*
  instance-state-name: running
```

Check the dev servers graph:

```sh
ansible-inventory -i inventory_aws_ec2.yaml --graph
```

![](./images/dev-graph.png)

### Create dynamic groups

Use `keyed_groups` to build groups automatically from instance metadata. Group the hosts by their tags:

```yaml
keyed_groups:
  - key: tags
    prefix: tag
```
![](./images/key-groups.png)

Replace `hosts` in `deploy-docker-app-user.yaml` with the generated group:

```yaml
hosts: tag_Name_dev_server
```

Execute the playbook:
```sh
ansible-playbook deploy-docker-app-user.yaml
```

![](./images/group-by-dev.png)

Add a second key to also group by instance type:

```yaml
keyed_groups:
  - key: tags
    prefix: tag

  - key: instance_type
    prefix: instance_type
```

Check the graph:

```sh
ansible-inventory -i inventory_aws_ec2.yaml --graph
```
![](./images/group-by-instance-type.png)
