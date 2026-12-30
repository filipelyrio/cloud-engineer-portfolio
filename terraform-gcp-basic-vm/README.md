# Compute Engine on a custom VPC

[main.tf](main.tf) connects a VM to a custom subnet, assigns an external IP address and installs Nginx at startup. The firewall targets instances tagged `web`.

**Review before deployment.** The example permits TCP ports 22 and 80 from 0.0.0.0/0. Restrict administrative access to a trusted source or use Identity-Aware Proxy before applying. Avoid sending sensitive traffic over HTTP.

With Terraform installed, application default credentials configured and the Compute Engine API enabled in a sandbox project, run the following from this directory.

```sh
terraform init
terraform validate
terraform plan -var="project_id=YOUR_PROJECT_ID"
```

Check the network, region, zone and firewall in the plan. Running a VM, allocating an external IP and transferring data can incur charges. After an optional deployment, run `terraform destroy -var="project_id=YOUR_PROJECT_ID"` using the same state and verify cleanup in the console.
