[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=26&duration=2500&pause=1000&color=58A6FF&vCenter=true&repeat=false&width=440&height=45&lines=Hi%2C+I'm+Stephen+Oni+%F0%9F%91%8B)](https://github.com/stephen-oni)

I'm a **Cloud and Network Infrastructure Engineer** in Nigeria. I study Electrical and Electronics Engineering at the **University of Ilorin**.

My main Kubernetes project, `stenox-webhook-inspector`, runs FastAPI and React on Amazon EKS. Terraform Cloud installs the cluster, External Secrets `0.9.18`, Ingress-NGINX `4.10.1`, and Argo CD. GitHub Actions signs in with OIDC and commits SHA-tagged images into `k8s/dev/kustomization.yaml`. Argo CD watches that file with `prune` and `selfHeal` on.

In `neurogrid-devsecops-platform`, port 22 stays closed and Ansible runs over SSM. Commit `430f548` swapped `mysql.connector` for `pymysql` and `PooledDB` inside `backend/app.py`. It also added a `split('://')[1]` guard for stray protocol prefixes on `raw_db_host`. Earlier, commit `90c1d6b` cleared a `containerd` conflict after I dropped a duplicate Docker apt package. `ProxyFix(x_for=2)` keeps real client IPs intact behind CloudFront and the ALB. Outside AWS, I lab AR2220 routers and S5700 switches in Huawei eNSP.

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
![Kustomize](https://img.shields.io/badge/Kustomize-326CE5?style=flat-square)
![External Secrets](https://img.shields.io/badge/External_Secrets-1F425F?style=flat-square)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)

**Code and Monitoring**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

**Data and ML**<br>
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
      <sub>Neural compatibility app on AWS. S3 and CloudFront OAC sit in front of an ALB, private ASG, and Multi-AZ RDS MySQL 8.0 on port 3306. Commit <code>430f548</code> swapped <code>mysql.connector</code> for <code>pymysql</code> and <code>PooledDB</code> inside <code>backend/app.py</code>. It also added a <code>split('://')[1]</code> guard on <code>raw_db_host</code>. <code>ProxyFix(x_for=2)</code> keeps real client IPs intact for the 1-account-per-IP cap. Accounts lock after 3 failed logins. Commit <code>4f210db</code> moved deploys to Ansible over an SSM SSH proxy. Port 22 stays closed. A duplicate Docker apt package clashed with <code>containerd</code> until <code>90c1d6b</code> dropped it. Prometheus and Grafana run on a separate EC2 host. Ports 3000 and 9090 stay blocked publicly, so access goes over SSM port forwarding. Prometheus discovers ASG nodes via <code>ec2_sd_configs</code>.</sub><br><br>
      <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white" alt="AWS" />
      <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform" />
      <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white" alt="Ansible" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus" />
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/stephen-oni/stenox-webhook-inspector"><strong>stenox-webhook-inspector</strong></a><br>
      <sub>FastAPI <code>0.111.0</code> and React webhook inspector on Amazon EKS. Terraform <code>&gt;= 1.5.0</code> builds the VPC, RDS MySQL <code>8.0</code>, <code>external-secrets</code> <code>0.9.18</code>, <code>ingress-nginx</code> <code>4.10.1</code>, and Argo CD. No manual <code>kubectl apply</code> runs. GitHub Actions uses <code>configure-aws-credentials@v4</code> with OIDC and <code>setup-kustomize@v3</code>. CI tags images with the commit SHA and commits to <code>k8s/dev/kustomization.yaml</code> with <code>[skip ci]</code>. Both Argo CD apps track <code>HEAD</code> with <code>prune</code> and <code>selfHeal</code> on. Backend runs 1 replica at <code>50m</code> CPU and <code>70Mi</code> memory requests, capped at <code>150m</code> and <code>128Mi</code>. The frontend pod asks for <code>40m</code> CPU and <code>35Mi</code> memory, with limits at <code>120m</code> and <code>80Mi</code>. <code>PUT /api/profile/photo</code> streams avatars to private S3 through <code>stenox-backend-sa</code> and IRSA. External Secrets refreshes <code>stenox/backend/credentials</code> every <code>1h</code>. Teardown drops <code>helm_release.ingress_nginx</code> first and empties S3 before <code>terraform destroy</code>.</sub><br><br>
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
      <sub>Huawei eNSP lab with S5700 switches and AR2220 routers. It compares NAPT and Easy IP with Wireshark ICMP captures and VRP session logs. On <code>R1</code>, NAPT used pool <code>100.1.23.1</code> to <code>100.1.23.254</code>. It mapped <code>192.168.1.1</code> to <code>100.1.23.33</code> with ICMP ID <code>10241</code>. <code>SW2</code> needed a static return route for <code>100.1.23.0/24</code> via <code>100.0.23.2</code>. Easy IP on <code>R2</code> mapped <code>192.168.1.1</code> to <code>100.0.23.2</code> with ICMP ID <code>10245</code>. <code>SW4</code> needed no return route.</sub><br><br>
      <img src="https://img.shields.io/badge/Huawei_eNSP-CF0A2C?style=flat-square&logo=huawei&logoColor=white" alt="Huawei eNSP" />
      <img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" alt="Wireshark" />
      <img src="https://img.shields.io/badge/NAPT_%26_Easy_IP-1BA0D7?style=flat-square" alt="NAPT & Easy IP" />
      <img src="https://img.shields.io/badge/Huawei_VRP_CLI-24292F?style=flat-square" alt="Huawei VRP CLI" />
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/stephen-oni/aws-docker-compose-iac"><strong>aws-docker-compose-iac</strong></a><br>
      <sub>Dev setup for a three-tier app on one Ubuntu 24.04 <code>t3.micro</code> with an 8 GB GP3 volume. Custom VPC <code>192.168.0.0/16</code> opens ports 80 and 8080. Port 22 stays closed. HCP Terraform holds remote state. GitHub Actions pushes images to ECR and runs <code>aws ssm send-command</code>. Docker Compose reads env vars in memory, so no <code>.env</code> file hits disk. MySQL stays internal on <code>pulse_network</code> port 3306.</sub><br><br>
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
