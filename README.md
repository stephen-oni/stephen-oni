[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=26&duration=2500&pause=1000&color=58A6FF&vCenter=true&repeat=false&width=440&height=45&lines=Hi%2C+I'm+Stephen+Oni+%F0%9F%91%8B)](https://github.com/stephen-oni)

I'm a **Cloud and Network Infrastructure Engineer** in Nigeria. My degree is Electrical and Electronics Engineering at the **University of Ilorin**.

Most of my current Kubernetes work lives in `stenox-webhook-inspector`. It runs FastAPI and React on Amazon EKS. Terraform Cloud builds the VPC, EKS cluster, RDS instance, and Helm releases. I don't run manual `kubectl apply` commands. Installed charts pin External Secrets `0.9.18` and Ingress-NGINX `4.10.1`. Argo CD reconciles the cluster. GitHub Actions signs in with OIDC and commits SHA-tagged images to `k8s/dev/kustomization.yaml`. From there, Argo CD watches `k8s/dev` with `prune` and `selfHeal` turned on.

Half the job is fixing what broke after push. In `neurogrid-devsecops-platform`, port 22 stays shut and Ansible runs over SSM. Commit `430f548` swapped `mysql.connector` for `pymysql` and `PooledDB` inside `backend/app.py`. A `split('://')[1]` guard strips stray URL prefixes from `raw_db_host`. Earlier, a duplicate Docker apt package clashed with `containerd`. Commit `90c1d6b` ripped it out. `ProxyFix(x_for=2)` keeps client IPs intact behind CloudFront and the ALB. Outside AWS, I lab AR2220 routers and S5700 switches in Huawei eNSP.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/stephen-omololu)
[![Email](https://img.shields.io/badge/stephen.oni.67%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:stephen.oni.67@gmail.com)


---

### Tools I Use

**Networking**<br>
![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Huawei eNSP](https://img.shields.io/badge/Huawei_eNSP-CF0A2C?style=flat-square&logo=huawei&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Cloud and IaC**<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?style=flat-square&logo=oracle&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![CloudFormation](https://img.shields.io/badge/CloudFormation-FF9900?style=flat-square&logo=amazonaws&logoColor=black)

**Containers and Automation**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)

**Code and Monitoring**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

---

### Learning Next

![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Isolation Forest](https://img.shields.io/badge/Isolation_Forest-008080?style=flat-square)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)

---

### Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/stephen-oni/neurogrid-devsecops-platform"><strong>neurogrid-devsecops-platform</strong></a><br>
      <sub>Neural compatibility app on AWS with static assets on private S3. CloudFront sits in front with OAC and routes API calls to an ALB and private ASG. Multi-AZ RDS MySQL handles storage behind them. It runs version 8.0 on port 3306. Commit <code>430f548</code> ripped out <code>mysql.connector</code> and moved pooling to <code>pymysql</code> with <code>PooledDB</code>. That change hit <code>backend/app.py</code> and <code>backend/requirements.txt</code>. Git logged 127 insertions and 137 deletions. A <code>split('://')[1]</code> check catches stray prefixes on <code>raw_db_host</code>. <code>ProxyFix(x_for=2)</code> preserves client IPs behind CloudFront and the ALB, so the IP limit works. Accounts lock after 3 bad logins, and signups cap at 1 account per IP. Commit <code>4f210db</code> moved rollouts to Ansible over an SSM SSH proxy. I didn't open port 22. Later, a duplicate Docker apt package clashed with <code>containerd</code>, and <code>90c1d6b</code> cleared it. A separate EC2 box hosts Prometheus and Grafana. Ports 3000 and 9090 stay shut to the internet. I tunnel in through SSM port forwarding while <code>ec2_sd_configs</code> picks up ASG nodes.</sub><br><br>
      <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white" alt="AWS" />
      <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform" />
      <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white" alt="Ansible" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus" />
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/stephen-oni/stenox-webhook-inspector"><strong>stenox-webhook-inspector</strong></a><br>
      <sub>FastAPI and React webhook inspector on Amazon EKS. The backend pins FastAPI <code>0.111.0</code> and Uvicorn <code>0.30.1</code>. Terraform Cloud bootstraps the cluster. It doesn't rely on manual <code>kubectl apply</code> steps. Terraform requires version <code>1.5.0</code> or newer. The stack provisions the VPC, RDS MySQL, Argo CD, and two pinned Helm charts. RDS runs engine <code>8.0</code>, and the charts pin <code>external-secrets</code> <code>0.9.18</code> and <code>ingress-nginx</code> <code>4.10.1</code>. GitHub Actions signs in over OIDC with <code>configure-aws-credentials@v4</code>, then runs <code>setup-kustomize@v3</code>. Each build tags images with the commit SHA and writes <code>k8s/dev/kustomization.yaml</code> with <code>[skip ci]</code>. Both Argo CD apps follow <code>HEAD</code> with <code>prune</code> and <code>selfHeal</code> enabled. In dev, both workloads still run 1 replica. Backend requests sit at <code>50m</code> CPU and <code>70Mi</code> memory. Limits cap out at <code>150m</code> and <code>128Mi</code>. Frontend asks for <code>40m</code> CPU and <code>35Mi</code> memory. Its limits are <code>120m</code> and <code>80Mi</code>. <code>PUT /api/profile/photo</code> streams uploads straight to private S3 via <code>stenox-backend-sa</code> and IRSA. External Secrets pulls <code>stenox/backend/credentials</code> on a <code>1h</code> refresh. Teardown order matters for the NLB and bucket. I drop <code>helm_release.ingress_nginx</code> first and empty S3. Only then does <code>terraform destroy</code> run.</sub><br><br>
      <img src="https://img.shields.io/badge/Amazon_EKS-FF9900?style=flat-square&logo=amazonaws&logoColor=black" alt="Amazon EKS" />
      <img src="https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="Argo CD" />
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform" />
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white" alt="GitHub Actions" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/stephen-oni/huawei-ensp-nat-lab"><strong>huawei-ensp-nat-lab</strong></a><br>
      <sub>NAT lab in Huawei eNSP on S5700 switches and AR2220 routers. I ran live ICMP captures in Wireshark alongside VRP session checks. NAPT on <code>R1</code> draws from a dedicated pool, so the far switch needs a return route. That pool spans <code>100.1.23.1</code> to <code>100.1.23.254</code>. Session output mapped <code>192.168.1.1</code> to <code>100.1.23.33</code> with ICMP ID <code>10241</code>. <code>SW2</code> routed <code>100.1.23.0/24</code> back via <code>100.0.23.2</code>. Easy IP on <code>R2</code> skips the pool entirely. It translated <code>192.168.1.1</code> straight to <code>100.0.23.2</code> with ICMP ID <code>10245</code>. <code>SW4</code> didn't need a static return route.</sub><br><br>
      <img src="https://img.shields.io/badge/Huawei_eNSP-CF0A2C?style=flat-square&logo=huawei&logoColor=white" alt="Huawei eNSP" />
      <img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" alt="Wireshark" />
      <img src="https://img.shields.io/badge/NAPT_%26_Easy_IP-1BA0D7?style=flat-square" alt="NAPT & Easy IP" />
      <img src="https://img.shields.io/badge/Huawei_VRP_CLI-24292F?style=flat-square" alt="Huawei VRP CLI" />
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/stephen-oni/aws-docker-compose-iac"><strong>aws-docker-compose-iac</strong></a><br>
      <sub>Small dev sandbox, nothing fancy. It runs a three-tier Docker Compose stack on one Ubuntu 24.04 <code>t3.micro</code>. Root storage is an 8 GB GP3 volume. HCP Terraform keeps state while VPC <code>192.168.0.0/16</code> opens ports 80 and 8080. SSH port 22 isn't exposed. GitHub Actions pushes images to ECR and deploys with <code>aws ssm send-command</code>. Env vars stay in memory, so no <code>.env</code> file lands on disk. MySQL hides inside <code>pulse_network</code> on port 3306.</sub><br><br>
      <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white" alt="AWS" />
      <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/Amazon_ECR-FF9900?style=flat-square&logo=amazonaws&logoColor=black" alt="Amazon ECR" />
    </td>
  </tr>
</table>

---

### Activity

<p>
  <img height="165" src="https://github-stats-extended.vercel.app/api?username=stephen-oni&show_icons=true&include_all_commits=true&theme=github_dark&bg_color=0d1117&border_color=30363d" alt="GitHub Stats" />
  <img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=stephen-oni&layout=donut&theme=github_dark&bg_color=0d1117&border_color=30363d" alt="Languages Pie Chart" />
</p>
