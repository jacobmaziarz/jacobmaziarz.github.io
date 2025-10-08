---
layout: post
title: "Bootstrap #1 — Terraform Remote State with S3 + DynamoDB"
date: 2025-10-08
categories: devops terraform bootstrap
---

I’ve been rebuilding small DevOps utilities lately — here’s a quick one.

**Goal:** Create a Terraform remote state backend with S3 and DynamoDB locking.  

**Steps:**  
1. S3 bucket for state  
2. DynamoDB table for locking  
3. Add backend block in Terraform  

**Lessons:** Bucket name collisions are common — add a random suffix.  
**Repo:** [GitHub link here]