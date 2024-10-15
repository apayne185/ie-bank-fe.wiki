# Software Requirements
### Functional requirements
1. Home Page: Should contain links to other pages in the website. 
2. Create Account: Users can create a personal account when clicking the 'Create Account' button. Users should enter personal details of 'Name', 'Currency', and now 'Country'.
3. Retrieve Account through ID: Using a specific ID number, users can retrieve a specific accounts information. 
4. Retrieve Accounts: Frontend can retrieve a list of all accounts and their details (account number, status, name, country, etc.). 
5. Account Balance Inquiry: Users can check current balance of an account. 
6. Check Account Status: Users can view whether an account is active or inactive. 
7. Check Currency: Users can check which currency an account supports.
8. Change Account Name: Users can update the name of an existing account. 
9. Delete Account: Users can delete an existing account through providing its ID. 
10. Outputs for Frontend: New accounts immediately appear on the webpage and any changes to the account should be reflected on the webpage in real time. 
11. Outputs for Backend: When the GET method is sent to the API, it should respond with a JSON file listing all accounts and details. 
12: Outputs for Database: Should store all accounts and their details and should allow retrieval of this information.  
13. Unit Testing (Backend): Functions should be tested independently with pytest. 
14. Functional Testing (Backend): API routes should be tested for functionality with pytest. 
15. Automated Build (Frontend): Frontend should be tested to ensure it builds properly before deployment to the environment. 
16. Automated Building and Testing (Backend): Backend should be tested to ensure it builds and tests properly before deployment to the environment. 
17. Automated Azure Resource Provision: The Azure resources should be provided automatically when project is deployed using the infrastructure as code files (IaC) inside the ie-bank-infra repository. 
18. Automatic Deployment to Development Environment: When code is pushed to a branch, the development environment should be deployed automatically. 
19. Automatic Deployment to the UAT Environment: When a pull request is made to the main branch, the UAT environment should be deployed automatically. 
20. Branch protection: The main branch should have a branch protection rule requiring a pull request to merge into the main branch. 

### Non-functional requirements
#### Security
* HTTPS & SSL Enforcement: Configure the Azure App Service to enforce HTTPS and disable insecure HTTP connections, along with using SSL certificates for secure communication between the frontend and backend. 
* Firewall & IP Restrictions: Implement firewall rules for Azure Database for PostgreSQL to restrict access to specific IP addresses, enhancing network security. 
* User Authorization: Integrate Azure Active Directory with Azure Database for PostgreSQL for managing user authentication and access control so only authorized users have access to sensitive database resources. 
* Built-in Security Features: Enable Web Application Firewall (WAF) in Azure App Services to protect against common vulnerabilities such as SQL injection or cross-site scripting (XSS). Azure AD authentication needs to be integrated for secure access.
* Secure Storage: Azure Environment Variables is used to securely store credentials such as database connection strings and API keys within the Azure App Service.

#### Availability and reliability
* Monitoring & Alerts: Use Azure Application Insights for continuous monitoring of the frontend and backend (Azure App Services) and Azure Database for PostgreSQL. Need to set up Azure Monitor alerts to notify the developers of issues with GitHub Actions, Azure App Services, or the database.
* Auto-scaling & Traffic Handling: Configure Azure App Services with auto-scaling rules to handle traffic spikes and ensure fast response times.
* Database Replication: Read replicas for Azure Database for PostgreSQL to improve performance and minimize failures.
* Blue-Green Deployments: Azure App Service deployment slots are used for blue-green deployment strategies to minimize downtime during updates.
* Load Testing: Have regular load testing with Azure Load Testing to ensure the system handles high traffic or stress, in both the app services and the database.
* Optimization: Review Azure Advisor recommendations for optimal performance and reliability for Azure App Services and PostgreSQL.

#### Recoverability
* Infrastructure as Code files (IaC): Azure Resource Manager (ARM) templates or Terraform files to automatically provision Azure App Services and the database for consistency and easy recovery.
* Service Plan Failover: Provide that the backend can be rebuilt within a new Azure App Service Plan if the current one fails, along with allowing for redeployment of the frontend to a new instance in case of failure. 
* Environment Recovery: Provide that the UAT environment can be reconstructed independently from the development environment in case of downtime.
* Point-in-Time Restore: Enable point-in-time restore for Azure Database for PostgreSQL, which allows for easy data recovery in cases of accidental deletion or corruption.
* Quick Rollbacks: Use deployment slots for quick rollbacks in case a new release causes issues in the production environment.
* Automated Deployment & Recovery: Ensure that all Azure resources (App Services, PostgreSQL) are deployable using GitHub Actions, using Azure CLI for automation in order to reduce manual recovery time.

#### Business Continuity
* Redundant Systems: Implement load balancers and failover servers to for continuous service, even in the case of system component failure.
* Data Redundancy: Account data should be stored in several geographically distant datacenters to ensure redundancy and reliable backups in the case of regional failures.
* Service Level Agreements (SLA): Define with clear uptime guarantees and recovery time objectives to manage all user user expectations and reinforce trust.
* Disaster Recovery Drills: Conduct drills to ensure the recovery plan is effective and so everyone understands their roles during a disaster.
* User Communication Plan: Establish a clear communication plan for users during a disaster, informing them about service status, recovery timelines, and alternative ways to access critical services.

#### Cost management
Azure Resources for Production and UAT Environments:
1. Azure PostgreSQL Flexible Server:
   * Plan: Burstable, Standard_B1ms (1 vCore, 2 GiB memory, 640 max IOPS)
   * Estimated Cost: €25-30 per month per environment
   * Optimization: Consider Azure Reserved Instances (1-year or 3-year commitments) to potentially reduce costs.
2. Azure App Service Plan for Linux:
   * Plan: Basic Service Plan, B1 (1 vCore, 1.75 GiB memory)
   * Estimated Cost: €13-15 per month per environment
   * Optimization: Leverage Azure Dev/Test pricing for non-production environments to reduce costs.
3. Azure Application Insights:
   * Cost: Free for the first 5 GB of data ingested per month.
   * Estimated Usage Cost: €0 (assuming usage stays within the free tier).

##### Cost Optimization Strategies: 
1. Auto-scaling for Azure App Service: Implement auto-scaling in order to avoid over-provisioning resources during low demand periods to reduce costs.
2. Cost Management Tools: Use Azure Cost Management features to handle alerts and budgets that monitor/control unexpected spending spikes.
3. Optimizing Data Retention: Regularly review and optimize data retention periods for logs and metrics in Azure Monitor and Application Insights to minimize storage costs.
4. API Optimization: Implement API request batching or adjust polling intervals to reduce the number of API calls, helping to stay within the free tier of Application Insights.
Region-Based Pricing:

Consider pricing differences between Azure regions and select a region with lower pricing, if it fits within the project’s latency and compliance requirements.


#### System maintenance and support

# Software modelling
### Use Case and Sequential model
### Entity relationship diagram
### Data flow diagram
### Design
### Infrastructure Architecture design
### GUI mockups
### Environments design
### Release strategy
# Software Quality Assurance (SQA)
### Test plan