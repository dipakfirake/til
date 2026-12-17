# CI/CD Concepts

> _2026-12-18_ | Category: **devops**

Continuous Integration and Deployment.

**CI (Continuous Integration)**:
Developers merge code to `main` frequently.
Automated servers (GitHub Actions, Jenkins) build the code, run linters, and run unit tests.
*Goal: Catch integration bugs early.*

**CD (Continuous Delivery)**:
Code is built into an artifact (e.g., Docker image) and is *ready* to be deployed to production at any time.

**CD (Continuous Deployment)**:
Code is automatically deployed to production without manual intervention.

**Blue/Green Deployment**:
Two identical environments. V1 is running on Blue. Deploy V2 to Green. Test Green. Switch router traffic to Green. If issue, switch back to Blue instantly.
