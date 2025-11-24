Create an instance 
Install Terraform 

create main.tf -->


create provider.tf -->
provider "aws" {
region = "us-west-2"
Keys AK and Sk
} 

create resource.tf -->
resource "aws_instance" "myinstance" {
tags = {
Name = var.insname
Environment = "Test"
}
ami = var.amid
instance_type = var.itype
key_name = "pvkey"
root_block_device {
volume_size = var.volume
}
}

variable "insname" {
type = string 
default = "pv-server"
}

variable "amid"{
type = string
default = "ami-02b297871a94f4b42"
}

variable "itype"{
type = string
default = "t2.micro"
}

variable "volume"{
type = number
default = 10
}


Now we need to apply role IAM and save it should be for the main instance means terraform instance.

Init --> terraform init
validate -->  terraform validate
intend --> terraform fmt 
plan --> terraform plan
apply --> terraform apply 
To auto apply --> terraform apply --auto-approve


Try with boolean  if or else


----------------------------------
Creating Security Group with terraform:

In terraform inboud rules named as ingress
create -->vim security.tf
File -->
resource "aws_security_group" "mysg" {
name = "terraform-sg"
description = "it is created by terraform"

ingress {
from_port = 22
to_port = 22
protocol = "tcp"
cidr_blocks = ["0.0.0.0/0"]
}

ingress {
from_port = 80
to_port = 80
protocol = "top"
cidr_blocks = ["0.0.0.0/0"]
}

ingress {
from_port = 8080
to_port = 8080
protocol = "tcp"
cidr_blocks = ["0.0.0.0/0"]
}

egress {
rom_port = 0
to_port = 0
protocol = "-1"
cidr_blocks = ["0.0.0.0/0"]
}
}
Now format --> terraform fmt
validate --> terraform validate
apply --> terraform plan
We have created a security group but we need to attach it to the server.

Open resource.tf and 
write after key_name -->
vpc_security_group_ids = [aws_security_group.mysg.id]
Format --> ![alt text](image.png)
plan --> terraform plan
Check msg which security group is getting applied 
Apply --> terraform apply --auto-approve
Check for instance and see SG which is attached


If we want to create 2 instances then --> 
after the root_block device section --> add this
count = 2
Then apply --> terraform apply 
Now destory --> terraform destroy --auto-approve


-------------------------------------------------

Now ADV Concepts :
We need to have 2 instances with diff names and configurations 

create --> resource.tf 

resource "aws_instance" "myserver" {
tags = {
Name = var.iname[count.index]
Environment = "Prod"
}

ami = "ami-0dc3a08bd93f84a35"
instance_type = var.itype[count.index]
key_name = "helm"
count = 2
}

variable "iname" {
type = list(string)
default = ["devops","aws"]
}

variable "itype" {
type = list(string)
default = ["t2.micro","t2.medium"]
}

plan --> terraform plan
Check how it getting created and details 
apply --> terraform apply --auto-approve
To get list which we created --> terraform state list
To delete specific server --> terraform destory --auto-approve -target=Name



-------------------------------------------------
From the above 2 instances 1 instance is not working properly as expected 
Now we need to recreate the specific resource 
We use taint

taint --> terraform taint Name 
apply --> terraform apply --auto-approve 

We can also use Replace instead of taint 
list --> terraform state list
replace --> terraform apply --auto-approve -replace="Name"

------------------------------------------------------
If we manually stop an instance the terraform dont know it is stopped or not it will show the 2 servers even thought 1 server stopped if we give --> terraform state list
So we give refresh to get the updated one --> terraform refresh
List --> terraform state list 

------------------------------------------------------




















