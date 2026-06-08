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

Overview
![](./images/overview.png)


### Create EC2 Instance with Terraform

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

Provision the infrastructure:

```sh
terraform init
terraform apply
```

![](./images/instances.png)

### Write Ansible AWS EC2 Plugin to dynamically sets inventory of EC2 servers that Ansible should manage, instead of hard-coding server addresses in Ansible inventory file

Inventory plugins over scripts

![](./images/plugins-vs-scripts.png)

Add to `ansible.cfg`

```conf
enable_plugins = aws_ec2
```

Create `inventory_aws_ec2.yaml`

Run for test:

```sh
ansible-inventory -i inventory_aws_ec2.yaml --list
ansible-inventory -i inventory_aws_ec2.yaml --graph
```

![](./images/inventory-list.png)

![](./images/inventory-graph.png)

Destroy the infrastracture:
```sh
terraform destroy
```


Add `enable_dns_hostnames = true` to `"aws_vpc" "myapp-vpc"` resource

Run
```sh
terraform apply
```

Check public DNS for instances on AWS dashboard

![Public DNS](./images/public-dns.png)

Check ansible again:

```sh
ansible-inventory -i inventory_aws_ec2.yaml --graph
```

![](./images/public-dns-inventory.png)


### Configure Ansible to use dynamic inventory

Set `hosts` in `deploy-docker-app-user.yaml`

```yaml
hosts: aws_ec2
```

Add to `ansible.cfg`

```conf
remote_user = ec2-user
private_key_file = ~/.ssh/id_rsa
```

Run ansible playbook:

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

Run
```sh
terraform apply
```

Execute ansible playbook command again:

```sh
ansible-playbook -i inventory_aws_ec2.yaml deploy-docker-app-user.yaml
```

![](./images/ansible-playbook-four.png)


Set this in `ansible.cfg` as default, to not provide inventory in the playbook command

```conf
inventory = inventory_aws_ec2.yaml
```

Execute to check:
```sh
ansible-playbook deploy-docker-app-user.yaml
```
![](./images/default-inventory.png)

### Target only specific servers

Destroy the infrastracture again:

```sh
terraform destroy
```

Change `tags.Name` in `main.tf`, 2 dev-server, 2 prod-server


```sh
terraform apply
```

![](./images/dev-prod-instances.png)


Set filters in `inventory_aws_ec2.yaml`

```yaml
filters:
  tag:Name: dev*
  instance-state-name: running
```

Check dev severs graph:

```sh
ansible-inventory -i inventory_aws_ec2.yaml --graph
```

![](./images/dev-graph.png)

### Create dynamic groups


Set groups in `inventory_aws_ec2.yaml`
```yaml
keyed_groups:
  - key: tags
    prefix: tag
```
![](./images/key-groups.png)

Replace `hosts` in `deploy-docker-app-user.yaml` with:

```yaml
hosts: tag_Name_dev_server
```

Execute the playbook:
```sh
ansible-playbook deploy-docker-app-user.yaml
```

![](./images/group-by-dev.png)

Add grouping by instance type:

```yaml
keyed_groups:
  - key: tags
    prefix: tag
  
  - key: instance_type
    prefix: instance_type
```

Check graph:
```sh
ansible-inventory -i inventory_aws_ec2.yaml --graph
```
![](./images/group-by-instance-type.png)
