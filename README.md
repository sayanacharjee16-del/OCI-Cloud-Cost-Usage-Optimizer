# OCI-Cloud-Cost-Usage-Optimizer
A Python-based FinOps tool designed to identify "Zombie" resources and governance gaps in Oracle Cloud Infrastructure.

📊 Project Overview
This project is a Cloud FinOps tool designed to help enterprises manage and optimize their Oracle Cloud Infrastructure (OCI) spending. By analyzing proprietary OCI Cost and Usage reports, the system identifies "Zombie" (idle) resources and governance gaps, providing actionable insights that can lead to significant monthly savings.

🚀 Key Features & Insights
Zombie Resource Detection: Automates the identification of high-cost instances with less than 1% CPU utilization over a 30-day period.
Tagging Compliance Audit: Scans metadata to identify resources missing "Department" or "Owner" tags, improving financial accountability.
Departmental Waste Analysis: Visualizes "Waste by Compartment" to help managers identify which teams are over-provisioning resources.
Efficiency vs. Cost Mapping: A multi-dimensional scatter plot that isolates high-cost, low-efficiency targets for immediate downsizing.

💰 Business Impact
Based on the synthetic simulation of 1,000 OCI resources:
Total Potential Savings: Identified $10,568.80 in wasted spend from idle resources.
Governance Gaps: Highlighted 29 untagged resources requiring immediate administrative intervention.

🛠️ Tech Stack
Language: Python 3
Libraries: Pandas (Data Manipulation), Matplotlib & Seaborn (Data Visualization)
Tools: Jupyter Notebook, OCI Usage Report Schema
