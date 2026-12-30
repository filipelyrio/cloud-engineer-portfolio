# Google Cloud infrastructure with Terraform

**Study / Research Exploration**

[Compute Engine and custom networking](terraform-gcp-basic-vm/) traces a request from an external IP through a tagged firewall rule to an Nginx instance.

This exercise provides a starting point for considering how to serve a [retrieval API](https://github.com/filipelyrio/GenerativeAI). The current VM installs Nginx only. A model service would also need controlled ingress, authentication and a memory budget for the index.
