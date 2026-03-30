# Tagging Strategy

## Overview

In order to improve cost visibility and accountability, a standardized tagging strategy is required.  
Tags allow costs to be tracked by environment, team, and project, making it easier to understand where resources are being used and who is responsible for them.

---

## Required Tags

The following tags are mandatory for all resources:

1. **Environment**  
   Defines where the resource is used:
   - production  
   - staging  
   - development  

2. **Owner**  
   Identifies the responsible team or individual:
   - Example: platform-team  
   - Example: cielo  

3. **Project**  
   Links the resource to a specific initiative:
   - Example: bootcamp  
   - Example: web-app  

4. **CostCenter**  
   Associates the resource with a financial or organizational unit:
   - Example: training  
   - Example: eng-001  

---

## Tag Naming Conventions

To ensure consistency across all resources:

- **Tag Keys**
  - Use **PascalCase**
  - Examples: `Environment`, `Owner`, `Project`, `CostCenter`

- **Tag Values**
  - Use **lowercase with hyphens**
  - Examples: `web-application`, `platform-team`, `development`

---

## Tagging Principles

- Every resource must have all required tags at creation time  
- Tags should be consistent across all AWS services  
- Tags must reflect real ownership and usage context  
- Avoid abbreviations unless standardized  

---

## Enforcement Strategy

To ensure compliance:

- Use **AWS Config rule: required-tags** to detect missing tags  
- Apply tags automatically via Infrastructure as Code (IaC) templates  
- Periodically review tag compliance reports  

---

## Expected Outcome

With this tagging strategy in place:

- Costs can be broken down by environment, team, and project  
- Finance teams gain visibility into spending  
- Engineers can quickly identify resource ownership  
- Cost optimization becomes easier and more actionable