# sentra-ai-cybersecurity-platform-
AI-assisted SOC triage and incident response proof-of-concept with live demo and platform screenshots.
# Sentra AI Security Operations Platform

**AI-Assisted SOC Triage and Incident Response Proof of Concept**

Sentra AI Security Operations Platform is a web-based cybersecurity operations proof of concept designed to demonstrate how AI-assisted workflows can support Security Operations Center teams with faster alert triage, clearer incident investigation, contextual risk scoring, MITRE ATT&CK mapping, and structured response coordination.

The platform simulates a live SOC environment where alerts, incidents, users, devices, source IPs, risk scores, MITRE techniques, and response actions are presented in a centralized interface. The goal is to show how cybersecurity teams can move from raw alerts to prioritized investigations and response decisions in a clearer and more explainable way.

## Live Demo

Live application:
https://ai-cybersecurity-platform-gfccraufj4ivxbqt8q6udj.streamlit.app/

Demo access information is available on the application login page.

## Project Purpose

The purpose of this project is to demonstrate how AI-assisted cybersecurity operations can help reduce alert overload, improve incident prioritization, and support faster decision-making in public school and organizational security environments.

Traditional security tools can generate large numbers of alerts, but analysts still need to determine which events matter most, why they are risky, and what action should be taken next. Sentra AI addresses this problem by combining alert visibility, contextual risk scoring, AI-style analyst summaries, MITRE ATT&CK context, and response workflows into one front-end platform.

## Key Capabilities

* Live SOC dashboard
* Real-time simulated event stream
* Alert queue and incident triage
* Incident detail views
* Contextual risk scoring
* AI Analyst summaries
* MITRE ATT&CK mapping
* Threat intelligence views
* Response Center workflows
* Admin and governance workspace
* Browser-based live demo access

## What the Platform Demonstrates

Sentra AI demonstrates how a cybersecurity operations platform can:

1. Centralize SOC-style alerts and incidents.
2. Prioritize alerts using contextual risk factors.
3. Explain why an alert matters.
4. Map suspicious activity to MITRE ATT&CK tactics and techniques.
5. Recommend response actions for analyst review.
6. Support leadership-level visibility into cybersecurity posture.
7. Provide a safe demo environment without using real organizational data.

## Risk Scoring Concept

The platform uses contextual risk scoring based on several factors, including:

* Alert severity
* Failed login attempts
* Location risk
* Device risk
* MITRE ATT&CK tactic
* User role
* Response status

This approach demonstrates how risk-based prioritization can help analysts focus on higher-risk incidents instead of treating all alerts equally.

## AI-Assisted SOC Workflow

The AI Analyst workflow is designed as a decision-support layer. It helps summarize alerts, explain likely causes, estimate confidence, identify false positive considerations, and recommend next steps.

The platform does not replace human analysts. Instead, it demonstrates how AI can support human decision-making by making cybersecurity alerts easier to understand and act upon.

## Data and Security Scope

This project uses simulated cybersecurity data only. It does not process real student, staff, school, employee, or organizational information.

All users, alerts, incidents, IP addresses, devices, and SOC events shown in the platform are simulated for safe demonstration and review.

## Source Code Notice

The source code for this project is stored in a private repository.

This public repository is used only to introduce the project, explain its purpose, provide screenshots, and link to the live demo. It does not contain application source code.

The public demo link allows users to interact with the front-end application, but it does not expose the underlying codebase.



## Screenshots

The screenshots below show the main platform modules available in the live demo. The system uses simulated cybersecurity data and does not display real organizational information.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/20dd3f82-15a2-489e-8a6c-c1574cab1bd0" width="420" alt="Login and Demo Access">
      <br>
      <b>Login and Demo Access</b>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/34e49ba2-d7fa-487e-9ce3-7c771c7897b8" width="420" alt="Security Operations Overview">
      <br>
      <b>Security Operations Overview</b>
    </td>
  </tr>

  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/8e87d5c5-1d8e-4a2b-ae0a-07397b73c2b7" width="420" alt="Platform Navigation">
      <br>
      <b>Platform Navigation</b>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/c6a91ae8-b6f6-4b0a-a80f-119e57a04f85" width="420" alt="SOC Dashboard and Analytics">
      <br>
      <b>SOC Dashboard and Analytics</b>
    </td>
  </tr>

  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/ef579c58-93ea-4ad9-bd82-e3b24e267b75" width="420" alt="Alert Queue and Incident Triage">
      <br>
      <b>Alert Queue and Incident Triage</b>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/0b48058d-3f26-40f6-8962-168a1cc84ff5" width="420" alt="AI Analyst Workspace">
      <br>
      <b>AI Analyst Workspace</b>
    </td>
  </tr>

  <tr>
    <td colspan="2" align="center">
      <img src="https://github.com/user-attachments/assets/de969bde-6c78-41f4-b311-8a7cd1c01dcf" width="650" alt="Response Center and Admin Workspace">
      <br>
      <b>Response Center and Admin Workspace</b>
    </td>
  </tr>
</table>

## Future Improvements

Sentra AI is currently presented as a proof-of-concept platform. Future development could expand the system into a more advanced cybersecurity operations solution through the following enhancements:

* Microsoft Sentinel integration for SIEM alert ingestion
* Microsoft Defender integration for endpoint and identity security signals
* Microsoft Entra ID sign-in risk and identity protection integration
* Threat intelligence enrichment for suspicious IPs, domains, hashes, and URLs
* Database-backed incident history and persistent case management
* Exportable incident reports for leadership review and documentation
* Approval-based response playbooks for containment and escalation
* Role-based access control for analyst, administrator, executive, and viewer roles
* Audit logging, compliance reporting, and governance controls
* Expanded MITRE ATT&CK mapping and detection rule coverage

## Project Status

Sentra AI is deployed as a live web-based proof of concept. The application can be reviewed through the live demo link, while the source code remains stored in a private repository.

The platform uses simulated cybersecurity data only and does not process real student, staff, school, employee, or organizational information.

### Author

**Gulhan Kutlu**

Cybersecurity master’s graduate focused on AI-assisted security operations, SOC workflow design, incident response, and cybersecurity risk analysis.

This project was developed to demonstrate how AI-assisted workflows can improve alert triage, risk prioritization, incident investigation, and response coordination in cybersecurity operations.
