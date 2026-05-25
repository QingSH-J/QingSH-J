<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:0f172a,45:2563eb,100:7c3aed&text=Qingshiyuu&fontAlign=50&fontAlignY=38&fontColor=ffffff&fontSize=58&desc=Full-stack%20builder%20%7C%20AI%20developer%20tools%20%7C%20Cloud-native%20systems&descAlign=50&descAlignY=58&descSize=17" alt="Qingshiyuu profile banner" />

<p>
  <a href="https://radar.qingshiyuu.com">
    <img src="https://img.shields.io/badge/Live-Repo%20Radar-58A6FF?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Repo Radar" />
  </a>
  <a href="https://github.com/QingSH-J/github-trending-monitor">
    <img src="https://img.shields.io/badge/Project-GitHub%20Trending%20Monitor-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Trending Monitor" />
  </a>
  <a href="https://github.com/QingSH-J?tab=repositories">
    <img src="https://img.shields.io/badge/Repos-QingSH--J-7C3AED?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" />
  </a>
</p>

<h3>Building useful systems from backend primitives, cloud infrastructure, and AI workflows.</h3>

</div>

---

## About Me

I'm **Qingshiyuu**, a full-stack developer interested in turning small technical ideas into real, deployed products.

Right now my work is centered around three directions:

- **AI developer tools**: repo analysis, RAG demos, GitHub MCP experiments, code intelligence
- **Production web systems**: Spring Boot, React, MySQL, Redis, OAuth, deployment, CORS, cache design
- **Cloud and infrastructure**: AWS, ECS, Terraform, serverless architecture, CI/CD

```txt
I like projects that go past "it works locally"
and survive the messy path to production.
```

## Featured Work

<table>
  <tr>
    <td width="50%">
      <h3>Repo Radar</h3>
      <p>
        A GitHub trending intelligence platform that renders README files,
        generates AI repo briefs, supports auth/favorites, and runs as a real
        full-stack deployment.
      </p>
      <p>
        <b>Stack:</b> Spring Boot, React, Vite, MySQL, Redis, Railway, Cloudflare Pages
      </p>
      <p>
        <a href="https://radar.qingshiyuu.com">Live site</a>
        ·
        <a href="https://github.com/QingSH-J/github-trending-monitor">Source</a>
      </p>
    </td>
    <td width="50%">
      <h3>Repo Agent</h3>
      <p>
        Python experiments around repository analysis and AI-assisted code understanding.
        This is part of my longer-term direction: tools that help developers understand
        unfamiliar codebases faster.
      </p>
      <p>
        <b>Stack:</b> Python, LLM workflows, repo intelligence
      </p>
      <p>
        <a href="https://github.com/QingSH-J/repo-agent">Source</a>
      </p>
    </td>
  </tr>
</table>

## Recent Build Map

Based on my latest public repositories, my work is moving through a few connected tracks:

| Track | Repositories | What it shows |
| --- | --- | --- |
| Product engineering | [`github-trending-monitor`](https://github.com/QingSH-J/github-trending-monitor), [`QingSH-J`](https://github.com/QingSH-J/QingSH-J) | Full-stack product work, profile polish, deployment |
| AI and agents | [`repo-agent`](https://github.com/QingSH-J/repo-agent), [`simple_rag_demo`](https://github.com/QingSH-J/simple_rag_demo), [`github_mcp`](https://github.com/QingSH-J/github_mcp), [`github-mcp`](https://github.com/QingSH-J/github-mcp) | RAG, MCP, GitHub automation, repo intelligence |
| Cloud infrastructure | [`aws-learn-website`](https://github.com/QingSH-J/aws-learn-website), [`aws-ecs-architecture`](https://github.com/QingSH-J/aws-ecs-architecture), [`aws_exec`](https://github.com/QingSH-J/aws_exec), [`aws-resume`](https://github.com/QingSH-J/aws-resume), [`serverless_article_with_aws`](https://github.com/QingSH-J/serverless_article_with_aws) | AWS, Terraform/HCL, ECS, serverless, cloud learning |
| Backend fundamentals | [`bloom_filter`](https://github.com/QingSH-J/bloom_filter), [`tcc`](https://github.com/QingSH-J/tcc), [`distributed_leak_bucket`](https://github.com/QingSH-J/distributed_leak_bucket) | Distributed systems concepts, rate limiting, transactions, Java backend ideas |
| Coursework and research | [`cs5483`](https://github.com/QingSH-J/cs5483), [`cs6290`](https://github.com/QingSH-J/cs6290), [`CS5481Project`](https://github.com/QingSH-J/CS5481Project) | Python, notebooks, computer science coursework |

## Tech Radar

<div align="center">

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.x-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python-AI%20%2F%20Agents-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=111827)
![TypeScript](https://img.shields.io/badge/TypeScript-Cloud%20UI-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Data-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-HCL-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Infrastructure-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Pages-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-Deploy-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)

</div>

## How I Think About Projects

```mermaid
flowchart LR
  idea["Idea"] --> prototype["Prototype"]
  prototype --> product["Usable product"]
  product --> backend["Backend contracts"]
  backend --> data["MySQL / Redis"]
  data --> deploy["Cloud deployment"]
  deploy --> lessons["Write the lessons down"]
```

I care about the parts people usually meet after the demo works:

- auth flows that actually redirect correctly
- cache design that protects API cost
- CORS and environment variables that behave differently in production
- database initialization and migration strategy
- frontend routing that survives refreshes and custom domains

## Current Focus

- Shipping **Repo Radar** as a polished developer tool
- Improving AI summaries with cache, quota, and rate limiting
- Learning cloud-native deployment through AWS, Railway, and Cloudflare
- Building small backend demos for distributed systems concepts

## Links

<div align="center">

[![Repo Radar](https://img.shields.io/badge/radar.qingshiyuu.com-Visit%20Repo%20Radar-58A6FF?style=for-the-badge&logo=cloudflare&logoColor=white)](https://radar.qingshiyuu.com)
[![GitHub](https://img.shields.io/badge/GitHub-QingSH--J-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/QingSH-J)

</div>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:7c3aed,50:2563eb,100:0f172a" alt="Footer wave" />

</div>
