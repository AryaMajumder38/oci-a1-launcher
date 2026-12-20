# oci-a1-launcher

Retries creating an Oracle Cloud Always Free Ampere A1 VM (2 OCPU / 12 GB, Mumbai) until host capacity frees up.
Runs on GitHub Actions so no local machine needs to stay on. All credentials live in encrypted repo secrets.
The workflow disables itself once the VM exists. Account-side quotas prevent anything beyond the free tier.
