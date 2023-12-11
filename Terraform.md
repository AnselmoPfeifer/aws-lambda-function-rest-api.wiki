# How to run Terraform locally 

On this section I will describe how I used Terraform command line to create several AWS resources locally, 
and the same commands I will during the CICD process. 

With the following command I was able to create all necessary AWS resources, first I need to update the backend config file.
Also, I set the name of region, account_id, and label on [variables.tfvars](../terraform/variables.tfvars)

Here are the commands line used:
```bash
export AWS_PROFILE=default 
terraform -chdir=terraform/ fmt -check
terraform -chdir=terraform/ init -var-file=variables.tfvars -backend-config=backend.conf -reconfigure -upgrade
terraform -chdir=terraform/ plan -var-file=variables.tfvars
terraform -chdir=terraform/ apply -var-file=variables.tfvars -auto-approve
```
---

### Explanation about the previous commands:

1) `AWS_PROFILE` - Exports the AWS CLI profile named "default" as the profile for Terraform to use for AWS authentication. 
Allows setting up IAM access in the AWS CLI.

2) `terraform fmt -check` - Runs terraform fmt to format the Terraform configuration code in the terraform sub folder,
-check checks if there are any formatting changes needed without modifying files. Helps enforce consistent style.

3) `terraform init` - Initializes the Terraform working directory. Loads variables from the variables.tfvars file and backend config from backend.conf. 
Forces re-initialization of backend state storage and provider plugin updates with -reconfigure and -upgrade flags. Sets up the environment.

4) `terraform plan` Creates an execution plan to preview the infrastructure changes required to match the current configuration. Var file populates variables.
5) `terraform apply` Applies execution plan and provisions AWS resources by running needed create/update/delete actions. Auto approval skips interactive confirmation prompt.
