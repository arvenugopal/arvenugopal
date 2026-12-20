<div align="center">

# Hi, I'm Venugopal A.R.

### Chief Cloud Architect, AI Automation · CCIE Emeritus #12979

<a href="https://github.com/arvenugopal">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&center=true&vCenter=true&width=640&lines=I+design+cloud%2C+network+and+AI+platforms;22+years+in+networking%2C+cloud+and+security;AI+agents+with+human+approval+built+in;GPU+platforms+with+a+cost+finance+can+check" alt="Typing intro" />
</a>

<p>
  <a href="mailto:athiur.venugopal@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Based_in-Chennai,_India-0A66C2?style=for-the-badge" alt="Location" />
  <img src="https://img.shields.io/badge/Open_to-Singapore_%7C_Malaysia-2EA44F?style=for-the-badge" alt="Open to" />
</p>

<p>
  <img src="https://img.shields.io/badge/CCIE-Emeritus_R%26S_%7C_Security-1BA0D7?style=flat-square&logo=cisco&logoColor=white" alt="CCIE Emeritus" />
  <img src="https://img.shields.io/badge/Red_Hat-RHCE_%7C_OpenShift_%7C_Ansible-EE0000?style=flat-square&logo=redhat&logoColor=white" alt="Red Hat" />
  <img src="https://img.shields.io/badge/Aviatrix-Multicloud_Engineer-E35205?style=flat-square" alt="Aviatrix" />
  <img src="https://img.shields.io/badge/IIT_Guwahati-DevOps_%26_Cloud-4B4B4B?style=flat-square" alt="IIT Guwahati" />
</p>

</div>

---

## At a glance

| 22+ years | 75% | 30% | 60% |
| :---: | :---: | :---: | :---: |
| in networking, cloud and security since 2003 | of enterprise workloads moved to Azure with Terraform | lower infrastructure cost on that move | fewer vulnerabilities after a security programme I supported |

Worked in **Singapore, Malaysia, India and Qatar** for Cognizant, Nokia, HP, HCL, IBM and a Cisco Systems contract.

## About me

I lead cloud architecture across Azure and GCP at Cognizant, and I build AI agents and agentic workflows for enterprise clients. Before that I spent three years as Cloud Domain Architect for telco cloud at Nokia Singapore.

My base is networking and security. So I design AI systems the way I design networks:

- **Clear boundaries:** every agent has its own identity, scope and kill switch
- **Human approval:** nothing changes in production without a named approver
- **Full audit trail:** every decision can be replayed
- **Honest cost:** a cost per GPU hour or per task that finance can check

## How I build AI systems

```mermaid
flowchart LR
    A[Business need] --> B[Architecture and cost model]
    B --> C[Guardrails and policy]
    C --> D[Agent or model]
    D --> E{Human approval}
    E -->|Approved| F[Change applied]
    E -->|Rejected| B
    F --> G[Audit log and evals]
    G --> B
```

## Featured projects

Reference builds and case studies with tests and CI. They use synthetic or public data and are not client systems.

<table>
<tr>
<td width="50%" valign="top">

### 🖥️ [AI GPU Data Center Design](https://github.com/arvenugopal/ai-gpu-datacenter-hld)
Business case, HLD, infra and app LLDs, and automation for a sovereign GPU data center, with cost per GPU hour against cloud.

`NVIDIA DGX` `NIM / vLLM` `Kubernetes` `Terraform` `Ansible`

</td>
<td width="50%" valign="top">

### 🔐 [Secure RAG Platform](https://github.com/arvenugopal/secure-rag-platform)
Multi-tenant, permission-aware RAG with a governed model gateway.

`Python` `RAG` `Vector search` `Guardrails`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📡 [AIOps NOC Agent](https://github.com/arvenugopal/aiops-noc-agent)
Anomaly detection pipeline plus a NOC agent that acts only after human approval.

`Bedrock AgentCore` `SageMaker` `Step Functions`

</td>
<td width="50%" valign="top">

### 🏭 [AI Software Factory](https://github.com/arvenugopal/ai-software-factory)
Governed four-layer pipeline from spec to release, with gates at each layer.

`Python` `AI agents` `CI/CD`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏦 [Fincrime Compliance Agents](https://github.com/arvenugopal/fincrime-compliance-agents)
AML, KYC and SOC 2 agents shaped for Singapore and Malaysia banks.

`Python` `AI agents` `Synthetic data`

</td>
<td width="50%" valign="top">

### 🛡️ [AI Red Team Gate](https://github.com/arvenugopal/ai-redteam-gate)
Continuous red teaming and release gating for agentic AI and RAG.

`AWS` `Python` `Evals`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔧 [CI/CD Root Cause Platform](https://github.com/arvenugopal/enterprise-cicd-rca-platform)
Agentic analysis of CI/CD failures down to a root cause.

`Python` `AI agents` `CI/CD`

</td>
<td width="50%" valign="top">

### 📜 [Regulatory Change Monitor](https://github.com/arvenugopal/reg-change-monitor)
Tracks MAS and BNM regulatory changes and maps them to internal policies.

`LangGraph` `FastAPI` `pgvector` `Bedrock Guardrails`

</td>
</tr>
</table>

**More:** [security-questionnaire-agent](https://github.com/arvenugopal/security-questionnaire-agent) · [app-builder-agents](https://github.com/arvenugopal/app-builder-agents) · [piiscrub](https://github.com/arvenugopal/piiscrub) (PII redaction in Rust)

## Design documents

Full architect deliverables, written the way I write them for clients:

- [High-level design](https://github.com/arvenugopal/ai-gpu-datacenter-hld/blob/main/docs/HLD.md) for an AI GPU data center
- [Infrastructure LLD](https://github.com/arvenugopal/ai-gpu-datacenter-hld/blob/main/docs/LLD.md) and [application LLD](https://github.com/arvenugopal/ai-gpu-datacenter-hld/blob/main/docs/APP-LLD.md)
- [NVIDIA software stack design](https://github.com/arvenugopal/ai-gpu-datacenter-hld/blob/main/docs/STACK-LLD.md)
- [Business case and requirements](https://github.com/arvenugopal/ai-gpu-datacenter-hld/blob/main/docs/01-business-case-and-requirements.md)

## What I'm building now

- 🤖 Governance for AI agents: approvals, budgets, kill switch and audit
- 🧪 Red teaming and evaluation gates before an AI release
- 🏦 Compliance and regulatory agents for banks in Singapore and Malaysia

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,azure,gcp,kubernetes,docker,terraform,ansible,linux&theme=dark" alt="Cloud and infra" /><br/>
  <img src="https://skillicons.dev/icons?i=python,rust,fastapi,postgres,githubactions,grafana,prometheus&theme=dark" alt="Code and ops" />
</p>

| | |
| --- | --- |
| **Cloud** | AWS, Azure, Google Cloud, multi-cloud networking (Aviatrix) |
| **AI and agents** | Amazon Bedrock and AgentCore, LangGraph, CrewAI, RAG, MCP, guardrails, evals, LLMOps, MLOps |
| **GPU and AI infra** | NVIDIA DGX, NIM, vLLM, GPU cluster design and costing |
| **Platforms** | Kubernetes, OpenShift, OpenStack, Ceph / Rook, NFV and telco cloud |
| **Network and security** | BGP, OSPF, MPLS, SDN, Cisco Catalyst Center (DNAC) automation, CyberArk, Splunk |
| **Automation** | Terraform, Pulumi, Ansible, Python, Rust, Cloudify, CI/CD, OPA |

## Experience

**Chief Cloud Architect · Cognizant** · 2024 to present
- Lead cloud architecture for a global contact center platform across Azure and GCP
- Built AI agents and agentic workflows for a global retail client
- Drive Terraform automation, Cloudify orchestration and privileged access with CyberArk

**Cloud Infrastructure Architect · Nokia India** · 2023
- Cloud infrastructure and platform integration on Kubernetes-based Ceph / Rook storage

**Cloud Domain Architect · Nokia Singapore, CCH Labs** · 2020 to 2023
- Led cloud domain architecture and technical governance for telco cloud in the region

<details>
<summary><b>Earlier roles, 2003 to 2020</b></summary>

- **Trainer and Consultant, Cloud and Security** · banking client, Qatar · 2017 to 2020: GCP migration, secure cloud connectivity, network optimisation
- **Senior Manager** · Olam Information Services · 2017
- **Group Manager** · HCL Technologies · 2013 to 2017
- **Field Technical Consultant** · HP Singapore · 2011 to 2013
- **Director, Global Network Operations Center** · Sutherland Global · 2010 to 2011
- **Senior Network Architect** · Omnix Qatar · 2009 to 2010
- **Consultant** · IBM India · 2008 to 2009
- **Contractor, Cisco Systems** · Malaysia · 2007 to 2008
- **Technical Manager** · HCL Comnet · 2006 to 2007
- **Network Consultant** · Solsis, Malaysia · 2003 to 2005

</details>

## Education and certifications

- **Master of Computer Applications**, MATS University
- **Bachelor of Computer Applications**, Arni University
- **Post Graduate Program in DevOps and Cloud Computing**, IIT Guwahati
- **CCIE Emeritus**, Routing and Switching and Security (No. 12979)
- Red Hat: RHCE, RHCSA, OpenShift, Ansible, OpenStack / NFV
- Aviatrix Certified Multicloud Engineer · MEF SDN/NFV · CCNP · IPv6 Gold

## GitHub activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=arvenugopal&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=arvenugopal&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>

---

<div align="center">

**Open to senior cloud and AI architect roles in Singapore and Malaysia.**
Say hello at [athiur.venugopal@gmail.com](mailto:athiur.venugopal@gmail.com)

</div>
