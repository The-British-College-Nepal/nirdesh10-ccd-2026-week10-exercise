# Week 10 Terraform AWS EC2 Provisioning Evidence

Fill out every field below after running `terraform apply`, verifying the Nginx webpage at `website_url`, and running `terraform destroy`.

- **Student Name:** Nirdesh Neupane
- **Student ID:** 77576131
- **AWS Region:** ap-southeast-2
- **Terraform Output `instance_id`:** i-0da7094e89788817f
- **Terraform Output `website_url`:** http://13.211.133.93
- **Cleanup Confirmed (`terraform destroy` Complete):** Yes (`Destroy complete! Resources: 2 destroyed.` — EC2 terminated and security group deleted)

## Reflection & Observations
1. `terraform plan` reported `Plan: 2 to add, 0 to change, 0 to destroy.` (`aws_security_group.web_sg` and `aws_instance.web_server`, using Canonical Ubuntu 22.04 AMI `ami-0f648da0ba12fabbf`). The initial apply created `sg-0da3682d4dd2a4896` and rejected `t2.micro` as ineligible for Free Tier on this account in `ap-southeast-2`. Re-running with `-var="instance_type=t3.micro"` (confirmed Free Tier–eligible) produced:
   ```text
   Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

   Outputs:

   instance_id = "i-0da7094e89788817f"
   public_ip = "13.211.133.93"
   website_url = "http://13.211.133.93"
   ```
   `curl http://13.211.133.93` returned `HTTP 200` with `<h1>Provisioned Automatically with Terraform on AWS EC2!</h1>`.
2. `terraform.tfstate` maps your declared HCL resources to real AWS resource IDs, metadata, and attributes so Terraform can compute incremental plans, detect drift, and destroy resources cleanly. It must **never** be committed to GitHub because it can contain sensitive values (secrets, passwords, tokens, private keys, account IDs, and internal IPs) and creates merge conflicts across collaborators—teams store state in encrypted, locked remote backends (such as S3 + DynamoDB) instead.
3. Passing `user_data = file("${path.module}/user_data.sh")` instructs cloud-init to execute the shell script automatically on first boot as root. That installed Nginx, wrote `/var/www/html/index.html`, enabled Nginx at boot, and restarted it—eliminating manual SSH logins, key-pair handling, and human configuration drift.
4. Provisioning via AWS Console clicks (Week 2) is manual, slow, error-prone, and hard to reproduce consistently across regions or teammates. Terraform HCL (Week 10) is declarative, version-controlled in Git, validated automatically in CI (`fmt`, `validate`, structural checks), repeatable across environments with variables, and cleanly reversible with a single `terraform destroy`.
5. Running `terraform destroy -auto-approve` completed with `Destroy complete! Resources: 2 destroyed.` (`i-0da7094e89788817f` and `sg-0da3682d4dd2a4896`). I then verified via AWS CLI that `aws ec2 describe-instances --instance-ids i-0da7094e89788817f` returned `"terminated"` and `aws ec2 describe-security-groups --group-ids sg-0da3682d4dd2a4896` returned `InvalidGroup.NotFound`.
