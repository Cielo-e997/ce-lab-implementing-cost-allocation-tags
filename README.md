# Implementing Cost Allocation Tags in AWS

## Overview

In this lab, I implemented a tagging strategy across AWS resources to improve cost visibility and accountability.

The main goal was to simulate a real-world scenario where an organization needs to understand exactly where cloud costs are coming from and who is responsible for them. Without proper tagging, this kind of visibility is almost impossible.

---

## What I Did

### 1. Designed a Tagging Strategy

I created a standardized tagging approach to ensure consistency across all resources.

The required tags are:

- **Environment** → development, staging, production  
- **Owner** → identifies who is responsible  
- **Project** → groups related resources  
- **CostCenter** → links usage to a financial category  

I also defined naming conventions to keep everything consistent and easy to read.

---

### 2. Tagged Existing Resources

Using AWS Tag Editor, I applied tags to more than 40 resources across different services, including:

- EC2 instances  
- S3 buckets  
- EBS volumes  
- Security groups  
- VPC-related resources  

All resources were tagged with the same structure to ensure consistency.

---

### 3. Activated Cost Allocation Tags

In the Billing console, I activated the following tags:

- Environment  
- Owner  
- Project  
- CostCenter  

This step is essential because without activation, tags cannot be used in Cost Explorer.

---

### 4. Prepared Cost Analysis by Tags

Although AWS requires up to 24 hours for tag data to appear in Cost Explorer, the setup was completed so that costs can be analyzed by:

- Environment (for example, development vs production)  
- Owner (cost per team or person)  

---

### 5. Set Up Tag Compliance Monitoring

AWS Config was enabled and a **required-tags** rule was created to enforce tagging compliance.

This rule checks whether resources include all required tags and flags any non-compliant resources.

---

## Key Takeaways

- Tagging is essential for cost visibility and accountability  
- Without a tagging strategy, cost tracking becomes unclear  
- AWS Cost Explorer relies on activated tags to break down costs  
- AWS Config helps enforce tagging standards automatically  
- Even in small environments, setting this up early is a big advantage  

---

## Project Structure

- `README.md`
- `tagging-strategy.md`
- `tag-compliance-report.md`
- `screenshots/costs-by-environment.png`
- `screenshots/costs-by-owner.png`
- `screenshots/config-compliance.png`

---

## Screenshots

- Cost by environment → `screenshots/costs-by-environment.png`  
- Cost by owner → `screenshots/costs-by-owner.png`  
- AWS Config compliance → `screenshots/config-compliance.png`  

---

## Final Thoughts

This lab shows how important tagging is in AWS, even in a simple setup.

It’s not just about organizing resources — it’s about enabling real cost tracking, ownership, and better decision-making.

In a real environment, this would be one of the first things to implement to keep cloud costs under control.