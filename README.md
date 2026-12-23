# 🩺 Sistema de Gestão de Exames Médicos — Front-end

Aplicação web para **cadastro e gerenciamento de exames médicos, pacientes e médicos**, desenvolvida de ponta a ponta como **projeto final da Qualificação Profissional em Programador Java (360 h)**, pela Escola Técnica Estadual de Cuiabá (SECITECI-MT, programa Fic_Dev).

Este repositório contém o **front-end em Vue 3 + Quasar Framework**, que consome uma **API REST em Java com Spring Boot e PostgreSQL**.

> 🎨 Protótipos de tela no Figma: [abrir o projeto](https://www.figma.com/design/cnoZYQ6fn9MqbQyjg99mST/GEST%C3%83O-DE-EXAMES---ATUALIZADO--PROTOTIPOS-DE-TELA--Copy-?node-id=0-1)
>
> ✅ Projeto aprovado na avaliação final por atender a todos os requisitos propostos.

![Vue 3](https://img.shields.io/badge/Vue_3-42b883?logo=vue.js&logoColor=white)
![Quasar](https://img.shields.io/badge/Quasar_2-1976D2?logo=quasar&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?logo=axios&logoColor=white)
![ApexCharts](https://img.shields.io/badge/ApexCharts-FF4560)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?logo=figma&logoColor=white)

---

## 📸 Telas

<!-- Coloque os prints na pasta docs/ e ajuste os nomes abaixo -->
| Login | Dashboard |
|---|---|
| ![Login](docs/login.png) | ![Dashboard](docs/dashboard.png) |

| Lista de exames | Cadastro de exame |
|---|---|
| ![Exames](docs/exames.png) | ![Cadastro de exame](docs/exame-form.png) |

---

## ✨ Funcionalidades

- **Pacientes:** cadastro, edição, listagem e exclusão (nome, Cartão SUS, data de nascimento, telefone e endereço)
- **Médicos:** cadastro, edição, listagem e exclusão
- **Exames:** registro de exames vinculando paciente e médico responsável, com data e observações
- **Usuários:** gestão de usuários do sistema
- **Dashboard:** gráfico com a quantidade de exames ao longo do tempo (ApexCharts)
- **Telas de acesso:** login, cadastro, confirmação de e-mail e recuperação de senha
- Notificações de sucesso e erro e navegação por rotas com Vue Router

---

## 🧭 Como o projeto foi construído

O sistema foi desenvolvido seguindo todas as etapas de um projeto de software real:

1. **Levantamento de requisitos** e **documento de visão**
2. **Modelagem do sistema** e **modelagem do banco de dados** (PostgreSQL)
3. **Prototipação das telas e dos fluxos no Figma** — [ver protótipos](https://www.figma.com/design/cnoZYQ6fn9MqbQyjg99mST/GEST%C3%83O-DE-EXAMES---ATUALIZADO--PROTOTIPOS-DE-TELA--Copy-?node-id=0-1)
4. **Back-end:** API REST em **Java com Spring Boot** — [felipe-rodrigo/fic_dev_finalProject_NEW](https://github.com/felipe-rodrigo/fic_dev_finalProject_NEW)
5. **Front-end:** este repositório, em **Vue 3 + Quasar**, consumindo a API via Axios

---

## 🏗️ Arquitetura

```
[ Vue 3 + Quasar ]  --HTTP/JSON (Axios)-->  [ API REST Java/Spring Boot ]  -->  [ PostgreSQL ]
     front-end                                    back-end (porta 8080)
```

**Organização do código (`src/`):**

| Pasta | Responsabilidade |
|---|---|
| `pages/` | Telas por módulo: `exame`, `paciente`, `medico`, `usuario`, `login` |
| `services/` | Comunicação com a API REST, um serviço por recurso |
| `composables/` | Lógica reutilizável (`UseApi`, `UseNotify`, `UseAuthUser`) |
| `layouts/` | Layout principal e layout de login |
| `router/` | Definição das rotas da aplicação |
| `boot/` | Configuração do Axios e do ApexCharts |
| `dashboard/` | Componente de gráfico do painel |

---

## 🚀 Como executar

**Pré-requisitos:** Node.js 18+ e a API Java rodando em `http://localhost:8080`.

```bash
# instalar as dependências
npm install

# instalar a CLI do Quasar (se ainda não tiver)
npm install -g @quasar/cli

# rodar em modo de desenvolvimento
quasar dev
```

A URL da API fica em `quasar.config.js` (`API_URL`).

---

## 👨‍💻 Autor

**Felipe Rodrigo** — Desenvolvedor Full Stack | Java · Spring Boot · Vue.js · React · Node.js · Python

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/felipe-rodrigo-dev-ai/)

---

<details>
<summary>🇺🇸 English summary</summary>

Web application for managing **medical exams, patients and doctors**, built end to end as the final project of a 360-hour Professional Java Programmer Qualification (SECITECI-MT, Brazil). This repository holds the **Vue 3 + Quasar** front end, which consumes a **Java/Spring Boot REST API with PostgreSQL**. The project covered requirements gathering, vision document, system and database modeling, Figma prototyping and full-stack development, and was approved for meeting all proposed requirements.

</details>
