# SLA Sentinel AI — Prototype MVP

A local, browser-based demonstration of the Ctrl Shift Defeat hackathon concept: Predict → Explain → Recommend → Act → Learn.

## Requirements
- Node.js 20 or newer (Node.js 22 LTS recommended)
- npm

## Run locally
1. Extract `sla-sentinel-ai.zip`.
2. Open Terminal and change into the extracted folder:
   ```bash
   cd sla-sentinel-ai
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```
5. Open the local URL printed by Vite (normally `http://localhost:5173`).

## Demo walkthrough
1. Risk Command Center: inspect the sample incident queue.
2. Select `INC0010234` and open Incident Analysis.
3. Click **Recalculate risk** to run the transparent rule-based heuristic.
4. Open Recovery Center and click **Approve & simulate recovery**.
5. Open Performance Analytics to see the local audit event and export the sample incident list as CSV.
6. Use **Reset demo** on the dashboard to restore the original sample data.

## Important prototype scope
- Uses illustrative sample data and a transparent rule-based risk heuristic.
- Does not contain a trained machine-learning model.
- Does not connect to a ServiceNow instance, send real notifications, or execute real reassignment workflows.
- Approval/reassignment is simulated locally and saved in browser localStorage.
- Weekly chart values are illustrative, not measured results.

These limits should be stated accurately in the hackathon video. The project is a functional concept prototype, not a production deployment.

## Project Screenshots

### 1. Risk Command Center
The main dashboard displaying incident overview, priorities and potential SLA breach risks.

![Risk Command Center](screenshots/dashboard.png)

### 2. Incident Analysis
Illustrative SLA risk assessment with contributing factors behind the risk score.

![Incident Analysis](screenshots/incident-analysis.png)

### 3. Recovery Center
Recommended recovery actions and the human approval workflow.

![Recovery Center](screenshots/recovery-center.png)

### 4. Performance Analytics
Incident trends, intervention history and audit tracking.

![Performance Analytics](screenshots/performance-analytics.png)
