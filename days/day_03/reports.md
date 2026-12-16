# Day 3 field report: ClaimDesk's server, built from code

## 1. Summary for Ramesh

Yes, I rebuilt ClaimDesk using Terraform configuration files from a fresh repository copy. Terraform created the EC2 server, security group and S3 bucket successfully. I verified that the application started and returned an empty claims list (`[]`). The security group allows HTTP access only from my laptop's current public IP address, not from everyone on the internet. Terraform also detected an intentionally opened security rule and helped restore the original restricted configuration.

## 2. What I did

### Job A: a home for claim documents

- **My "Plan: ..." line:** `Plan: 1 to add, 0 to change, 0 to destroy.`
- **Why it matters to Meridian:** The S3 bucket provides a separate place to store claim documents. Keeping it private helps prevent unauthorised public access.

### Job B: somebody left the door open

- **What `terraform plan` showed me (one or two lines):** When I manually opened port 80 to everyone, Terraform detected the difference between the actual AWS security group and my configuration. It showed `Plan: 0 to add, 1 to change, 0 to destroy.` After applying the correction, Terraform showed that there were no changes.
- **What I would ask before closing the door at a real client:** I would first ask which users or systems genuinely need access and confirm the approved IP addresses with the client's IT and security teams.

### Job C: the handover test

- **How long the rebuild took:** I did not record the exact start and finish times, so I cannot give an accurate duration.
- **What came back, and what did not:** I cloned a fresh repository copy and rebuilt the infrastructure using Terraform. Three resources were created successfully. ClaimDesk started, and `/claims` returned `[]`, confirming that the fresh database had no claims. The previous database records were not restored because this was a fresh database.

### Job D: the replacement challenge

I added `app_env = "demo"` and ran `terraform plan`. Terraform predicted one resource to add and one to destroy because the EC2 instance needed replacement. I did not apply this plan. I removed the test setting and ran the plan again. Terraform reported: `No changes. Your infrastructure matches the configuration.`

## 3. One risk I see

The PostgreSQL database is running inside a Docker container without a persistent storage volume in the startup script. If the database container is removed or the server is lost, claim data could be lost. This would be serious for an insurance company. Before using this setup in production, I would check the database backup process, persistent storage configuration and recovery procedure.

## 4. How I used AI

- **The most useful question I asked, and what I learned:** I asked how Terraform detects infrastructure changes. I learned that Terraform compares the actual AWS resources with the configuration files and identifies differences.
- **One thing the AI told me that I checked in my own terminal, and what I found:** AI suggested checking the EC2 startup output. I checked the AWS console output and found that Docker, PostgreSQL and ClaimDesk startup steps completed. The output showed `ClaimDesk is ready`.

## 5. One problem I hit

When I switched my laptop from Wi-Fi to my phone hotspot, I could not access ClaimDesk. The reason was that the security group still allowed my old public IP address. I checked the security group, updated the allowed IP in `terraform.tfvars`, and ran `terraform apply`. After that, I verified the new security group rule and accessed ClaimDesk again.

