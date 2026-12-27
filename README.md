<p align="center">
  <a href="https://bbg.pe"><img src="./banner/banner.jpg" alt="Luis Calvo, Ingeniero DevOps &amp; Ciberseguridad"></a>
</p>

<p align="center">
  <a href="https://bbg.pe"><img alt="Portafolio" src="https://img.shields.io/badge/Portafolio-bbg.pe-06b6d4?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/luis-antonio-calvo-quispe-57a33b229/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Luis%20Calvo-0A66C2?style=for-the-badge"></a>
  <a href="https://bbg.pe/assets/pdf/CV-LuisAntonioCalvoQuispe.pdf"><img alt="CV" src="https://img.shields.io/badge/CV-PDF-334155?style=for-the-badge&logo=readthedocs&logoColor=white"></a>
</p>

## Sobre mí

Ingeniero Industrial especializado en **DevOps y seguridad de plataformas**, con más de 4 años de experiencia.

- Diseño, estandarizo y opero **pipelines CI/CD** (Azure DevOps, Jenkins, GitLab CI, OCI DevOps) con quality gates de SonarQube.
- Opero **clústeres Kubernetes** (OKE, EKS, kubeadm HA on-premise, OpenShift) sobre **Azure, AWS y Oracle OCI**, con GitOps (ArgoCD) e infraestructura como código (Ansible, Helm, Kustomize).
- Seguridad de la plataforma: **secretos fuera del código** (Key Vault, OCI Vault, Secrets Manager, HashiCorp Vault, External Secrets Operator), RBAC e IAM, escaneo de imágenes con Trivy y pre-receive hooks contra la fuga de secretos.
- Actualmente: **DevOps (Azure) / Java Developer en Stefanini**. Antes, DevOps Engineer en BBVA (Jenkins, Amazon EKS, AWS Lambda).
- Mi trayectoria previa como DBA Oracle y desarrollador Java/Python es la base de mi perfil actual.

## Stack

<p>
<img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
<img alt="Helm" src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white">
<img alt="ArgoCD" src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white">
<img alt="Ansible" src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white">
<img alt="Azure" src="https://img.shields.io/badge/Azure-0078D4?style=flat-square">
<img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square">
<img alt="OCI" src="https://img.shields.io/badge/Oracle%20OCI-F80000?style=flat-square">
<img alt="Azure DevOps" src="https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat-square">
<img alt="Jenkins" src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white">
<img alt="GitLab CI" src="https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white">
<img alt="Vault" src="https://img.shields.io/badge/HashiCorp%20Vault-000000?style=flat-square&logo=vault&logoColor=white">
<img alt="SonarQube" src="https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqubecloud&logoColor=white">
<img alt="Trivy" src="https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white">
<img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=white">
<img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white">
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
</p>

## Proyecto destacado: plataforma Kubernetes HA self-hosted

Homelab de DevOps y seguridad que opero en producción (este mismo portafolio corre ahí).

<p align="center">
  <img src="./project/kubernetes-platform/platform-overview.jpg" alt="Diagrama de la plataforma: usuarios → Cloudflare → túnel inverso en un VPS → Gateway API → SSO (oauth2-proxy + OIDC) → apps; CI/CD con GitLab y Harbor despliega en un clúster kubeadm HA con nodos x86 y ARM">
</p>

- Clúster **multi-master en alta disponibilidad** con kubeadm y Containerd sobre hardware heterogéneo (x86 + ARM64 Raspberry Pi), aprovisionado con **Ansible**.
- Red con **Cilium (eBPF)** y **Gateway API**, MetalLB y HAProxy + Keepalived para el API server.
- Almacenamiento distribuido con **Rook-Ceph** y NFS CSI.
- **CI/CD con GitLab self-hosted**: runners segregados por entorno y arquitectura, **Harbor** como registry privado y builds multi-arquitectura.
- Seguridad: pre-receive hooks que bloquean secretos, TLS wildcard con cert-manager (DNS-01), SSO con OAuth2 Proxy + OIDC, secretos en **HashiCorp Vault** y exposición por túnel inverso **sin abrir puertos**.

## Certificaciones

| Certificación | Código | |
|---|---|---|
| AWS Certified Solutions Architect – Associate | SAA-C03 | [Verificar](https://cp.certmetrics.com/amazon/en/public/verify/credential/479f868ae9cc475fa80751488f0b5da2) |
| AWS Certified CloudOps Engineer – Associate | SOA-C03 | [Verificar](https://cp.certmetrics.com/amazon/en/public/verify/credential/8258546eca3a4f00a8bb0def012876c8) |
| AWS Certified Developer – Associate | DVA-C02 | [Verificar](https://cp.certmetrics.com/amazon/en/public/verify/credential/a0c563b3ff7d40bf9dc575dc6f25e54e) |
| AWS Certified Data Engineer – Associate | DEA-C01 | [Verificar](https://cp.certmetrics.com/amazon/en/public/verify/credential/5b9c94193644460ca63a7f74efd7313f) |
| AWS Certified Machine Learning Engineer – Associate | MLA-C01 | [Verificar](https://cp.certmetrics.com/amazon/en/public/verify/credential/f39037cc038a4e0d96fe316ecb092a0b) |
| AWS Certified AI Practitioner | AIF-C01 | [Verificar](https://cp.certmetrics.com/amazon/en/public/verify/credential/66d2a7f527e845068bac7dcb22301fe0) |
| AWS Certified Cloud Practitioner | CLF-C02 | [Verificar](https://cp.certmetrics.com/amazon/en/public/verify/credential/f092200f492f4d91a09ee4c905e4c8ec) |

## Proyectos full-stack (desplegados en mi clúster)

<table>
<tr>
<td width="50%" valign="top">
<h3 align="center">Smart Shell · Facturación online</h3>
<p align="center"><a href="https://smart-shell.bbg.pe"><img src="./project/smart-shell/2.jpg" width="400" alt="Smart Shell"></a></p>
<p align="center"><a href="https://smart-shell.bbg.pe"><b>Ver demo en vivo →</b></a></p>
<p align="center">
<a href="https://github.com/luis122448/smart-shell-angular">Angular</a> ·
<a href="https://github.com/luis122448/smart-shell-springboot">Spring Boot</a> ·
<a href="https://github.com/luis122448/smart-shell-postgres">PostgreSQL</a> ·
<a href="https://github.com/luis122448/smart-shell-mongo">MongoDB</a> ·
<a href="https://github.com/luis122448/smart-shell-redis">Redis</a> ·
<a href="https://github.com/luis122448/smart-shell-bash">Despliegue</a>
</p>

- Emisión, búsqueda e impresión de comprobantes electrónicos.
- Importación y exportación masiva de artículos y listas de precios.
- Autenticación y autorización con roles y permisos.
</td>
<td width="50%" valign="top">
<h3 align="center">Pro Learn Tracker · Academia online con streaming de video</h3>
<p align="center"><a href="https://platform-training.bbg.pe"><img src="./project/pro-learn-tracker/7.jpg" width="400" alt="Reproductor de video propio de Pro Learn Tracker"></a></p>
<p align="center"><a href="https://platform-training.bbg.pe"><b>Ver demo en vivo →</b></a></p>
<p align="center">
<a href="https://github.com/luis122448/platform-training-angular">Angular</a> ·
<a href="https://github.com/luis122448/platform-training-react">Reproductor (React)</a> ·
<a href="https://github.com/luis122448/platform-training-springboot">API (Spring Boot)</a> ·
<a href="https://github.com/luis122448/platform-training-server">Medios (FastAPI)</a> ·
<a href="https://github.com/luis122448/platform-training-bash">Despliegue</a>
</p>

- Módulos, cursos y clases en video con progreso real visto, comentarios y exámenes cronometrados.
- Reproductor propio (React + hls.js) como Web Component: HLS adaptativo, calidad, atajos y reanudación.
- Servicio de medios en FastAPI: transcodificación a HLS 480p/720p con ffmpeg en un worker con cola.
- Entrega con nginx secure_link (URLs firmadas que caducan); API Spring Boot con JWT + 2FA.
</td>
</tr>
</table>
