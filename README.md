# Azure App Service Web App Deployment

## Live Application URL
https://webapp-lab-ade-bngsgwdwcvg3dyf9.swedencentral-01.azurewebsites.net

---

## Project Overview
This project demonstrates deploying a Node.js web application to Azure App Service using Platform as a Service (PaaS). It covers provisioning, deployment, configuration, monitoring, and scaling on Microsoft Azure.

---

## Architecture Decisions

### Runtime Stack — Node.js 20 LTS on Linux
Node.js was selected because it is lightweight, widely supported on Azure App Service, and ideal for simple HTTP servers. The LTS (Long Term Support) version ensures stability. Linux was chosen as the operating system because it has broader runtime support on Azure and is the recommended OS for Node.js workloads.

### Region — Sweden Central
Sweden Central was selected as it was the nearest available region for the Azure for Students subscription. Choosing a nearby region reduces network latency and ensures better performance for the end user.

### Pricing Tier — Free F1
The Free F1 tier was selected because it costs nothing and provides sufficient resources (1 GB storage, 60 CPU minutes/day) for development, testing, and this lab submission. In a production environment, a Standard S1 or Premium tier would be more appropriate to unlock features like custom domains, deployment slots, and autoscaling.

---

## Step-by-Step Deployment Guide

### Step 1 — Create an App Service Plan
The App Service Plan defines the compute resources (CPU, memory, region) that back the web application.

1. In the Azure Portal, search for **App Service plans** and click **+ Create**
2. Set the Resource Group to `rg-appservice-lab-sweden-central`
3. Name it `asp-webapp-lab-sweden-central`
4. Select **Linux** as the OS and **Sweden Central** as the region
5. Choose the **Free F1** pricing tier
6. Click **Review + create** then **Create**

![App Service Plan](screenshots/app-service-plan.png)

---

### Step 2 — Create the Web App
1. Search for **App Services** and click **+ Create → Web App**
2. Select the resource group created above
3. Name the app `webapp-lab-ade`
4. Set Publish to **Code**, Runtime to **Node 20 LTS**, OS to **Linux**
5. Select the App Service Plan created in Step 1
6. Click **Review + create** then **Create**

![App Service Overview](screenshots/app-service-overview.png)

---

### Step 3 — Deploy the Application
The application was deployed using the **Azure CLI ZIP Deploy** method. This method packages the application files into a ZIP archive and pushes them directly to Azure, making it faster and more reliable than manual portal uploads.

**Application files:**

`app.js` — A minimal Node.js HTTP server:
```javascript
const http = require('http');
const port = process.env.PORT || 3000;

http.createServer((req, res) => {
  res.end('Hello from Azure App Service!');
}).listen(port);
```

`package.json` — Defines the start script:
```json
{
  "name": "webapp-lab-ade",
  "version": "1.0.0",
  "scripts": {
    "start": "node app.js"
  }
}
```

**Deployment command used:**
```bash
az webapp deploy \
  --src-path ~/webapp-lab-ade/app.zip \
  --name webapp-lab-ade \
  --resource-group rg-appservice-lab-sweden-central \
  --type zip
```

![Deployment Success](screenshots/deployment-success.png)

---

### Step 4 — Configure Environment Variables
Environment variables allow the application to be configured without changing source code. This follows the Twelve-Factor App methodology, which separates configuration from code for secure and portable deployments.

Three variables were added under **Settings → Environment Variables**:

| Variable | Value | Purpose |
|---|---|---|
| `NODE_ENV` | `production` | Tells the app it is running in production mode |
| `APP_VERSION` | `1.0.0` | Tracks the currently deployed version |
| `WELCOME_MESSAGE` | `Hello from Azure!` | A sample configurable string |

In Node.js, these are accessed via `process.env.NODE_ENV`, `process.env.APP_VERSION`, etc.

![Configuration Blade](screenshots/configuration-blade.png)

---

### Step 5 — Verify the Live Application
The application was accessed via its public HTTPS URL. Azure App Service provides HTTPS by default with no additional configuration required.

![Live App Browser](screenshots/live-app-browser.png)

---

### Step 6 — Monitoring and Scaling

#### Monitoring
Azure App Service integrates natively with Azure Monitor. The Metrics blade provides real-time visibility into:
- **CPU Time** — total compute time consumed by the app
- **Memory Working Set** — current memory usage
- **Requests** — number of incoming HTTP requests
- **Http 5xx** — server-side error rate

The CPU Time metric showed activity spikes during deployment and testing, confirming the app was receiving and processing requests.

#### Scaling
Azure App Service supports two scaling strategies:

**Scale Up (Vertical)** — Moves to a higher pricing tier with more CPU and memory. Used when the app is slow due to resource limits. For example, upgrading from Free F1 to Basic B1 adds dedicated compute and removes the daily CPU quota.

**Scale Out (Horizontal)** — Adds more instances of the app running in parallel. Used when traffic increases and a single instance cannot handle concurrent users. On Standard tier and above, autoscale rules can be configured to add instances automatically when CPU exceeds a set threshold.

The current Free F1 tier does not support Scale Out, but the interface is visible in the portal for planning purposes.

![Metrics and Scale](screenshots/metrics-and-scale.png)

---

## Troubleshooting

| Problem | Solution |
|---|---|
| App shows default Azure splash page | Wait 2-3 minutes and refresh. Check Deployment Center logs. |
| App name already taken | Add initials or a number suffix e.g. `webapp-lab-ade-2026` |
| Environment variables not reflected | Click Save on Environment Variables page and confirm restart |
| HTTP 503 error | Free F1 daily CPU quota exceeded. Wait until midnight UTC to reset |

---

## Resources
- [Azure App Service Documentation](https://learn.microsoft.com/en-us/azure/app-service/)
- [Azure CLI Reference](https://learn.microsoft.com/en-us/cli/azure/webapp)
