# 👋 Olá, sou o Gustavo de Deus

🖥️ Em transição de **Suporte Técnico** para **Infraestrutura & DevOps**<br>
🛠️ Técnico de Suporte e Manutenção na TSI (desde 2024)<br>
🎓 Técnico em Informática para Internet – CEFET-MG<br>
🎓 Estudante de Sistemas de Informação – Anhanguera<br>
📍 Divinópolis, MG – Brasil · aberto a vagas remotas ou em Belo Horizonte

---

# 🔗 Contato

[![Portfólio](https://img.shields.io/badge/Portfólio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://portifolio-devops-sand.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gustavo-de-deus-86773023b)
[![Email](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gustavorezende307@gmail.com)

---

# 👨‍💻 Sobre mim

Trabalho no dia a dia com suporte técnico: manutenção de máquinas, **redes, firewall** e resolução de problemas em ambiente real. Foi automatizando essas tarefas que me aproximei de infraestrutura e DevOps.

Uso **Linux** como sistema principal, **conteinerizo** meus projetos com Docker e Docker Compose, administro uma **VPS** própria e publico aplicações em produção. Meu foco agora é aprofundar em **cloud (AWS)**, automação e boas práticas de deploy.

Busco uma vaga de **DevOps Jr, Cloud Jr ou estágio em infraestrutura**.

---

# 🧰 Stack

### Infra & Sistemas
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Arch Linux](https://img.shields.io/badge/Arch_based_(CachyOS)-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Redes](https://img.shields.io/badge/Redes_&_Firewall-4A4A4A?style=for-the-badge&logo=cisco&logoColor=white)

### Containers & Deploy
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white)
![VPS](https://img.shields.io/badge/VPS_Hostinger-673DE6?style=for-the-badge&logo=hostinger&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

### Automação & Scripts
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

### Bancos de dados que opero
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)

### 📚 Estudando agora
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI/CD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux_Admin-FCC624?style=for-the-badge&logo=linux&logoColor=black)

---

# 📌 Projetos em Destaque

## ⭐ Vertize — ERP para lojas de moda *(em produção)*
Sistema de gestão multiusuário e multiloja, criado para uma loja real e **publicado em produção numa VPS Linux própria, com HTTPS**. Eu cuido do ciclo inteiro: código, banco, publicação e operação.

**O lado de infra:**
- Produção sobe com **um comando via Docker Compose**; **Caddy** na frente entrega o frontend, faz proxy de `/api` e **emite e renova o certificado HTTPS sozinho**
- Só as portas **80 e 443** ficam abertas: API e PostgreSQL não ficam expostos à internet
- Scripts de **backup, restauração e atualização**; migrations aplicadas automaticamente ao subir (Flyway)
- Segredos em arquivo `.env` fora do repositório
- Isolamento entre empresas no próprio banco com **Row Level Security** do PostgreSQL
- **Testes de integração com Testcontainers**, que sobem um PostgreSQL real em contêiner

**Tecnologias:** Docker Compose, Caddy, VPS Linux, PostgreSQL 17 · Java 25 / Spring Boot 4, Vue 3.

🔗 [Apresentação do projeto](https://github.com/Gudereck/Vertize-ERP)

## 💼 Vertize Cobrança — vendas e cobrança porta a porta *(no ar)*
Sistema para lojas que vendem a prazo de porta em porta: estoque, vendas parceladas, rota de cobrança e painel de administração com mensalidades por loja. **No ar em [app.vertize.tech](https://app.vertize.tech)**, rodando na minha VPS.

**O lado de infra:**
- **3 contêineres com Docker Compose**: PostgreSQL (volume persistente, sem porta exposta), API .NET (aplica as migrations ao iniciar) e **Caddy** como proxy reverso com HTTPS automático por domínio
- Script `instalar.sh` que gera o `.env` com senhas aleatórias, constrói as imagens, sobe tudo e espera o **health check** (`/api/saude`) responder
- `atualizar.sh` (faz backup, baixa a versão nova e reconstrói) e `backup.sh` com **retenção de 14 dias**, agendado no **cron**
- Firewall com **ufw**, **deploy key** só de leitura para a VPS clonar o repositório, **rate limit** no login
- Testes de integração da API e das migrations num PostgreSQL de verdade

**Tecnologias:** Docker Compose, Caddy, Ubuntu/Debian, ufw, cron, PostgreSQL · .NET 10 / EF Core.

🔗 [Acessar Repositório](https://github.com/Gudereck/AppdeRifeiro)

## 🧰 Caixa de Ferramentas de Suporte (PowerShell)
Script que uso no trabalho para **diagnosticar, limpar, reparar e preparar máquinas Windows**. Checagem de saúde (SMART/desgaste do SSD, RAM, telas azuis, firewall e antivírus), **teste de rede passo a passo** que aponta onde a conexão quebra, reparo com DISM/SFC, fila de impressão, instalação e atualização de programas via **winget**, e backup/restauração de perfil.

Tem modo `-Simular` (mostra o que faria sem mexer em nada), execução não interativa por parâmetros, logs e relatórios, **agendamento via Task Scheduler** e versão `.exe` portátil para pendrive.

**Tecnologias:** PowerShell, winget, DISM/SFC, Task Scheduler, PS2EXE.

🔗 [Acessar Repositório](https://github.com/Gudereck/Verifica-o-Pc)

## 🏋️ Sistema de Gestão de Academia — ambiente com Docker Compose
Aplicação full-stack orquestrada com **Docker Compose** (API, frontend e PostgreSQL com **réplica de leitura**). Login com 4 perfis e controle de acesso.

**Tecnologias:** Docker Compose, PostgreSQL (primário + réplica), Spring Boot, React.

🔗 [Acessar Repositório](https://github.com/Gudereck/Projetoacdemia)

## 🛠️ AtivoFlow — gestão de ativos de TI e chamados
API para controle de **ativos de TI e chamados de suporte**, nascida da rotina do suporte técnico. Ambiente totalmente **conteinerizado** com Docker e Docker Compose.

**Tecnologias:** Docker, Docker Compose, PostgreSQL, Java/Spring Boot.

🔗 [Acessar Repositório](https://github.com/Gudereck/AtivoFlow)

---

# 🌍 Aplicações publicadas

| Projeto | O que fiz | Onde roda |
|---|---|---|
| [Conceituar Contabilidade](https://conceituar.vercel.app) · [código](https://github.com/Gudereck/Conceituar) | Site de cliente, do desenvolvimento ao deploy e domínio | Vercel |
| [Bixo Lab](https://bixolab.vercel.app) · [código](https://github.com/Gudereck/Bixolab) | Catálogo com pedido via WhatsApp | Vercel |
| [Gilvan Nogueira – Advocacia](https://gilvan-nogueira.vercel.app) · [código](https://github.com/Gudereck/Gilvan-nogueira) | Site institucional | Vercel |

---

# 🎯 Objetivo

Conquistar minha primeira vaga em **DevOps, Cloud ou Infraestrutura**, levando a experiência prática de suporte para automação, containers e cloud.

> ⚙️ *Se dá pra fazer duas vezes, dá pra automatizar.*
