### DevOps Engineer

Open to remote work.

I run Kubernetes with GitOps and automate servers with Terraform and Ansible. My infrastructure is described in code, tested in CI and easy to roll back.

| Project | What it shows |
|---|---|
| [devops-platform](https://github.com/jongold9/devops-platform) | One service from code to a monitored deployment: Terraform (AWS), Ansible, k3s, Helm, Prometheus, Grafana, GitHub Actions. The cluster admits only signed images, and CI attacks it to prove that |
| [ticket-platform](https://github.com/jongold9/ticket-platform) | A ticket shop for a million waiting buyers: Go, PostgreSQL, Kubernetes, scaling by load and a traffic forecast, bot protection. 99.9% of 200,000 seats sold in under 5 minutes, measured on one laptop with simulated buyers |
| [gitops-argocd](https://github.com/jongold9/gitops-argocd) | Argo CD running dev and prod from git: promotion by pull request, self-healing, rollback with `git revert` |
| [ansible-server-baseline](https://github.com/jongold9/ansible-server-baseline) | A fresh Ubuntu 24.04 server becomes a hardened, monitored web host: SSH, nftables with automatic rollback, fail2ban, node_exporter |
| [linux-ops-scripts](https://github.com/jongold9/linux-ops-scripts) | Bash and Python for live Ubuntu servers: Cloudflare ranges in nginx and ufw, a 22.04 to 24.04 upgrade without losing SSH, WordPress integrity checks |
| [cloudflare-toolkit](https://github.com/jongold9/cloudflare-toolkit) | Cache purge, DNS and WAF changes for many Cloudflare domains at once: dry run by default, checked against the official API schema |
| [docker-nginx-min](https://github.com/jongold9/docker-nginx-min) | A 224 KB nginx image: static build on `scratch`, non-root, signed, scanned weekly, tested on amd64 and arm64 |

Every project runs locally with one or two commands and is tested end to end in CI.
