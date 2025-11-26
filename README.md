# AutoParts Inc. Smart Manufacturing AI Agents

## Overview
This repository demonstrates the deployment of **AI Agents** in AutoParts Inc.'s smart manufacturing environment. The multi-agent system optimizes machine maintenance, quality control, and production scheduling to reduce downtime, minimize defects, and increase operational efficiency.

### Key AI Agents
1. **Predictive Maintenance Agent**  
   - Monitors CNC machines and presses using real-time sensor data.  
   - Predicts failures 24–72 hours in advance.  
   - Automatically creates maintenance work orders and schedules downtime.  

2. **Computer Vision Quality Control Agent**  
   - Inspects all manufactured components with high-resolution cameras.  
   - Classifies parts as Pass, Fail, or Rework.  
   - Provides analytics and feedback to maintenance agent for machine monitoring.  

3. **Production Orchestrator Agent**  
   - Coordinates production schedules in real time.  
   - Reschedules tasks during downtime or high defect rates.  
   - Optimizes resources, batching, and customization workflows.  

---

## Features
- Real-time predictive maintenance and anomaly detection  
- Automated defect detection with computer vision  
- Dynamic production scheduling integrated with ERP  
- Simulation workflow in **n8n** for agent interaction  

---

## n8n Simulation Workflow
The workflow models interactions between the **Predictive Maintenance Agent** and **Production Orchestrator Agent**:  

1. **Cron Trigger:** Generates hourly mock sensor readings.  
2. **Predictive Maintenance Node:** Evaluates readings; flags NORMAL, WARNING, CRITICAL.  
3. **Router:**  
   - NORMAL → Log to database  
   - WARNING → Email alert  
   - CRITICAL → Create maintenance ticket, send Teams/Slack alerts, trigger orchestrator  
4. **Production Orchestrator Node:** Reschedules production, updates managers, and optimizes machine allocation.  

**Simulation Link:** [n8n Workflow Demo](https://itsvickiey.app.n8n.cloud/workflow/njx509GtDXbp9rMw)

---

## Expected ROI
- Defect reduction: 15% → 5% (~$1.2M/year)  
- Downtime reduction: 30% (~$800K/year)  
- Labor optimization: 10% (~$200K/year)  
- **Total Annual Savings:** ~$2.2M  
- **Implementation Cost:** ~$1.5M  
- **Payback Period:** ~14 months  

---

## Risks & Mitigation
| Risk Type | Potential Risk | Mitigation |
|-----------|----------------|-----------|
| Technical | Poor sensor data | Start with modern machines, middleware for legacy, data audits |
| Technical | Model inaccuracies | Human-in-loop monitoring, retraining |
| Organizational | Worker resistance | Transparent communication, training |
| Organizational | Lack of AI expertise | Hybrid team: AI engineer + system integrator |
| Ethical | Bias or unfair evaluation | Anonymized data, fairness audits |
| Ethical | Privacy concerns | Secure data storage, limit monitoring |

---

## Installation & Setup
1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd auto-parts-ai-agents
   ```
2. **Install dependencies**
   ```bash
   npm install
   ```
3. **Run n8n**
   ```bash
   n8n start
   ```
4. **Import workflow** – Load the workflow JSON into your n8n dashboard.

---

## Future Enhancements
- Integrate **Computer Vision Agent** into n8n simulation  
- Real-time predictive analytics dashboards  
- Include inventory and supplier coordination agents  
- Explore reinforcement learning for dynamic optimization  

---

## License
This project is for **educational and demonstrative purposes**.
