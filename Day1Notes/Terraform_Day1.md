Terraform: IAAC
Infrastructure --> Servers, ASG, LB, DataBase, S3
1. Manual --> 
2. CLI - Command Line Interface
3. Automation: CODE

Manual we dont use because we can manually create for 1 or 2 but if we create for org then we cant so we dont use. 

We use Automation  --> By executing code
![alt text](image.png)

Hashicorp --> Terraform --> HCL:json
Its open source and can know everything even how to create an instance.

Things we automate with terraform:
EC2
S3
VPC
IAM
RDS
ASG & LB
SNS
CODE PIPELINES

create & connect -->launch EC2 Instance
Terraform: 3 parts
1. Provider : cloud provider (aws, azure or gcp) & region (mumbai, hyd, nv)
2. Variables : used to store the values
3. Resource : instance, s3, asg, lb, rds etc ...

Install Terraform:
Install from off doc --> 
sudo yum install -y yum-utils shadow-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/AmazonLinux/hashicorp.repo
sudo yum install terraform
create a file --> vim main.tf
![alt text](image-1.png)
Now we created the file but where to create resources we need to define means AWS Account
![alt text](image-2.png)
goto IAM --> Create user --> Amazon EC2 Full accesss --> create 
Goto Terraform User --> security cred --> create access keys --> CLI --> nxt 
Save access keys and download
Now the AK & SK need to add in main.tf file 

Now init --> terraform init
To check errors --> terraform plan
Apply --> terraform apply
Now we can see EC2 instance gets created

To get indentation --> terraform fmt

If you modify any changes in main file then apply --> terraform apply 
See modifications --> terraform plan 

![alt text](image-3.png)

To terminate --> terraform destroy










CMDS in Terraform:
terraform init
terraform plan
terraform apply
terraform destroy




















