# First Challenge Project 3: Building an Amazon Virtual Private Cloud (VPC)

This repository documents my first foundational **AWS Networking** project, demonstrating how to design, build, verify, and tear down an isolated **Amazon Virtual Private Cloud (VPC)** from scratch using both the **AWS Management Console** and **AWS CloudShell (AWS CLI)**.

---

## Architecture Overview

![Architecture Diagram](images/architecture.png)

### Core Components Built

- **Custom Amazon VPC (`First-VPC-Project-Challenge`):** Isolated virtual network configured with IPv4 CIDR block `10.0.0.0/16` (65,536 IP addresses).
- **Public Subnet (`ProjectChallengePublic1`):** Subnet (`10.0.0.0/24`, 256 IP addresses) deployed in `eu-central-1a` with **auto-assign public IPv4 addressing** enabled.
- **Internet Gateway (`ProjectChallengeIG`):** Attached to the custom VPC to enable bidirectional connectivity between public subnet resources and the internet.

---

## Repository Contents

- **[`WALKTHROUGH.md`](WALKTHROUGH.md)** — Complete step-by-step visual guide covering both the **AWS Management Console** setup and **AWS CloudShell (CLI)** automation + dependency-ordered teardown.
- **`images/`** — Annotated screenshots from the AWS VPC Console and Resource Map.

---

## Key Takeaways

- **Isolation by Default:** Custom VPCs are completely isolated from the public internet until an Internet Gateway is attached and public IP assignment is enabled on the subnet.
- **CIDR Block Planning:** Subnet CIDR ranges (`10.0.0.0/24`) must sit cleanly inside the parent VPC CIDR block (`10.0.0.0/16`) without overlapping across Availability Zones.
- **Dependency-Safe Teardown:** Deleting VPC infrastructure via AWS CLI requires detaching and removing child resources (Internet Gateway → Subnet → VPC) in strict reverse order.
