<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img src="./assets/hero-dark.svg" width="100%" alt="Faizan Parvez. Cloud, DevOps and Reliability Systems, Greater Noida. The diagram shows a Holdpoint run where 3 of 20 canary responses failed and the router sent traffic back to stable." />
</picture>
</p>

<p>
  <a href="https://faizanxbuilds.github.io/"><img src="https://img.shields.io/badge/Portfolio-161b22?style=flat&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://x.com/faizanxbuilds"><img src="https://img.shields.io/badge/@faizanxbuilds-161b22?style=flat&logo=x&logoColor=white" alt="X, @faizanxbuilds" /></a>
  <a href="https://www.linkedin.com/in/faizan-parvez07/"><img src="https://img.shields.io/badge/LinkedIn-161b22?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://faizanxbuilds.github.io/assets/Resume.pdf"><img src="https://img.shields.io/badge/Résumé-161b22?style=flat&logo=readdotcv&logoColor=white" alt="Résumé" /></a>
  <a href="https://ieeexplore.ieee.org/document/11389684"><img src="https://img.shields.io/badge/IEEE_Xplore-161b22?style=flat&logo=ieee&logoColor=white" alt="IEEE Xplore" /></a>
</p>

I build release-safety and reliability tools. Right now that's Holdpoint, a Go CLI that tests Argo Rollouts canary policies before they reach a cluster. Open to Cloud, DevOps and Systems Engineering roles. [Message me on LinkedIn](https://www.linkedin.com/in/faizan-parvez07/).

### Currently working on

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/holdpoint-roadmap-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/holdpoint-roadmap-light.svg" />
  <img src="./assets/holdpoint-roadmap-dark.svg" width="100%" alt="Holdpoint upgrade in three stages. The Node.js SRE lab is shipped, two open Argo Rollouts pull requests are in review, and the Go CLI v0.1.0 matches a live Argo Rollouts v1.11.0 controller in kind across 13 conformance scenarios." />
</picture>
</p>

I started Holdpoint as a local SRE canary lab. After opening two upstream PRs on Argo Rollouts, I released Holdpoint `v0.1.0` in Go to test `AnalysisTemplate` policies offline in CI. Thirteen conformance scenarios match a live Argo Rollouts `v1.11.0` controller running in `kind`.

<p>
  <a href="https://faizan00parvez.github.io/holdpoint/"><img src="https://img.shields.io/badge/Holdpoint-replay-0f766e?style=flat&labelColor=161b22" alt="Holdpoint replay" /></a>
  <a href="https://github.com/Faizan00parvez/holdpoint"><img src="https://img.shields.io/badge/Holdpoint-v0.1.0_CLI-238636?style=flat&logo=go&logoColor=white&labelColor=161b22" alt="Holdpoint v0.1.0 Go CLI" /></a>
  <a href="https://github.com/Faizan00parvez/holdpoint/actions/workflows/conformance.yml"><img src="https://github.com/Faizan00parvez/holdpoint/actions/workflows/conformance.yml/badge.svg" alt="kind conformance workflow status" /></a>
  <a href="https://github.com/argoproj/argo-rollouts/pull/5337"><img src="https://img.shields.io/badge/PR_%235337_(open)-Prometheus_vector_tests-1f6feb?style=flat&logo=argo&logoColor=white&labelColor=161b22" alt="Argo Rollouts PR 5337 open, Prometheus vector tests" /></a>
  <a href="https://github.com/argoproj/argo-rollouts/pull/5338"><img src="https://img.shields.io/badge/PR_%235338_(open)-analysis_error_docs-1f6feb?style=flat&logo=argo&logoColor=white&labelColor=161b22" alt="Argo Rollouts PR 5338 open, analysis error docs" /></a>
</p>

### Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <code>SRE LAB + GO CLI</code>
      <h4>Holdpoint</h4>
      <p>Tests native Argo Rollouts <code>AnalysisTemplate</code> YAML offline against Prometheus fixtures in CI, verified against a live Argo Rollouts <code>v1.11.0</code> controller in <code>kind</code>. Built on top of my local HTTP canary lab.</p>
      <p><a href="https://github.com/Faizan00parvez/holdpoint">Code</a> · <a href="https://faizan00parvez.github.io/holdpoint/">Replay</a></p>
    </td>
    <td width="50%" valign="top">
      <code>INCIDENT LAB</code>
      <h4>Slip 025</h4>
      <p>Trace a 639 ms checkout to the shipping service and see why p95 stayed at 31.4 ms even as four orders missed the 200 ms target.</p>
      <p><a href="https://checkout-incident-lab.vercel.app/">Investigate</a> · <a href="https://github.com/Faizan00parvez/checkout-incident-lab">Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <code>WEBRTC · HTTP/2</code>
      <h4>BeamTray</h4>
      <p>Send encrypted files between iPhone, Windows and browsers without storing them on a server. It uses WebRTC, with a RAM-only HTTP/2 relay.</p>
      <p><a href="https://beamtray.site/">Live</a> · <a href="https://github.com/Faizan00parvez/beamtray">Code</a></p>
    </td>
    <td width="50%" valign="top">
      <code>CLOUDFLARE WORKERS · D1</code>
      <h4>DropHost</h4>
      <p>Publish a static site without an account and collect form submissions in a built-in inbox. Runs on Cloudflare Workers, Pages and D1.</p>
      <p><a href="https://drophost.site/">Live</a> · <a href="https://github.com/Faizan00parvez/drophost">Code</a></p>
    </td>
  </tr>
</table>

### Cloud, DevOps and reliability labs

| Lab | What it does | Links |
| :--- | :--- | :--- |
| Backread | Checks that a release can be rolled back safely before it ships. | [Code](https://github.com/Faizan00parvez/backread) |
| PulseDeck | Public uptime monitor that keeps its data in Git. GitHub Actions runs the probes and opens an issue when something goes down. | [Live status](https://faizanxbuilds-status.vercel.app/) · [Code](https://github.com/Faizan00parvez/pulsedeck) |
| DeployWatch | GitOps delivery to Kubernetes with GitHub Actions, Helm and Argo CD. | [Code](https://github.com/faizanxbuilds/DeployWatch) |
| CloudForge | Terraform modules for AWS: VPC, EC2, S3, IAM and CloudWatch. | [Code](https://github.com/Faizan00parvez/cloudforge-aws-infra) |
| DevOps Portfolio Lab | One lab covering Docker, Kubernetes (kind + Helm), Ansible, Terraform (LocalStack), CI/CD and security scanning. | [Code](https://github.com/Faizan00parvez/devops-portfolio-lab) |

### Research, client work and credentials

I published a cloud task scheduling study that compares three cluster distribution algorithms. [Read it on IEEE Xplore](https://ieeexplore.ieee.org/document/11389684).

I designed and deployed four production websites for GREET Group of Institutions: [Teacher Training](https://greetteachertrainingcollege.in/), [Degree](https://github.com/Faizan00parvez/greet-degree-college), [Nursing](https://github.com/Faizan00parvez/greet-nursing-college) and [Physical Education](https://github.com/Faizan00parvez/greet-college-of-physical-education).

AWS credentials, all on Credly:

- [AWS Certified Cloud Practitioner](https://www.credly.com/badges/dcd999c2-ef93-4405-88f2-8c0108ddb70d/public_url)
- [AWS Academy Cloud Architecting](https://www.credly.com/badges/630ed6cf-18c4-40dc-96a4-c0848406f34e/public_url)
- [AWS Academy Microservices and CI/CD](https://www.credly.com/badges/a558f4fc-4857-49ab-a140-5329b259ea10/public_url)

### Stack

Infra and cloud

<p>
  <img src="https://img.shields.io/badge/AWS-161b22?style=flat&logo=amazonwebservices&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Terraform-161b22?style=flat&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/Docker-161b22?style=flat&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Kubernetes-161b22?style=flat&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Cloudflare_Workers-161b22?style=flat&logo=cloudflareworkers&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/Linux-161b22?style=flat&logo=linux&logoColor=white" alt="Linux" />
</p>

Delivery and observability

<p>
  <img src="https://img.shields.io/badge/GitHub_Actions-161b22?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Argo_CD_%26_Rollouts-161b22?style=flat&logo=argo&logoColor=white" alt="Argo CD & Rollouts" />
  <img src="https://img.shields.io/badge/Prometheus-161b22?style=flat&logo=prometheus&logoColor=white" alt="Prometheus" />
</p>

Languages and web

<p>
  <img src="https://img.shields.io/badge/Go-161b22?style=flat&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/TypeScript-161b22?style=flat&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Next.js-161b22?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js" />
</p>
