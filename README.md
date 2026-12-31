<div align="center">

# 📋 TO-DO-LIST

**Aplicação desktop em Java/Swing para gerenciamento de tarefas, subtarefas e eventos, com persistência híbrida (JPA/Hibernate + H2, XML e JSON), relatórios em PDF/planilhas e envio por e-mail.**

[![Java 24](https://img.shields.io/badge/Java-24-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](pom.xml)
[![Hibernate 6.4 + H2](https://img.shields.io/badge/Hibernate-6.4_%2B_H2-59666C?style=for-the-badge&logo=hibernate&logoColor=white)](Projeto/META-INF/persistence.xml)
[![Maven](https://img.shields.io/badge/Maven-Build_%26_CI-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)](Projeto/src/pom.xml)
[![Java Swing](https://img.shields.io/badge/UI-Java_Swing-007396?style=for-the-badge)](Projeto/src/Telas/Menu.java)
[![Licença MIT](https://img.shields.io/github/license/Guilherme-Kaua/TO-DO-LIST?style=for-the-badge&label=Licen%C3%A7a&color=6e7681)](LICENSE)

<br />

[![Build](https://github.com/Guilherme-Kaua/TO-DO-LIST/actions/workflows/build.yml/badge.svg)](https://github.com/Guilherme-Kaua/TO-DO-LIST/actions/workflows/build.yml)

<br />

[📊 Painel Ao Vivo](#-painel-ao-vivo-do-projeto) ·
[🔄 Arquitetura](#-arquitetura-em-camadas) ·
[📸 Interface & Relatórios](#-interface-e-relatórios) ·
[👥 Minha Contribuição](#-equipe-e-minha-contribuição) ·
[🧱 Stack & Estrutura](#-stack-módulos-e-estrutura) ·
[🚀 Como Executar](#-como-executar-e-compilar)

</div>

---

## 📊 Painel Ao Vivo do Projeto

> 🔄 **Autoatualização contínua (zero manutenção manual):** todos os indicadores abaixo consultam diretamente o **GitHub Actions** e os metadados públicos do **GitHub**, refletindo automaticamente cada commit, PR e verificação de build Maven.

| Dimensão | Indicadores em Tempo Real |
| :--- | :--- |
| **🚀 Pipeline & Atividade** | [![Build](https://github.com/Guilherme-Kaua/TO-DO-LIST/actions/workflows/build.yml/badge.svg)](https://github.com/Guilherme-Kaua/TO-DO-LIST/actions/workflows/build.yml) [![Último Commit](https://img.shields.io/github/last-commit/Guilherme-Kaua/TO-DO-LIST?label=%C3%BAltimo%20commit&color=1f6feb)](https://github.com/Guilherme-Kaua/TO-DO-LIST/commits/main) [![Atividade](https://img.shields.io/github/commit-activity/m/Guilherme-Kaua/TO-DO-LIST?label=commits&color=8957e5)](https://github.com/Guilherme-Kaua/TO-DO-LIST/graphs/commit-activity) |
| **📋 Repositório & Equipe** | [![Integrantes](https://img.shields.io/github/contributors/Guilherme-Kaua/TO-DO-LIST?label=integrantes&color=1f6feb)](https://github.com/Guilherme-Kaua/TO-DO-LIST/graphs/contributors) [![Issues Fechadas](https://img.shields.io/github/issues-closed/Guilherme-Kaua/TO-DO-LIST?label=fechadas&color=2ea043)](https://github.com/Guilherme-Kaua/TO-DO-LIST/issues?q=is%3Aissue+is%3Aclosed) [![Issues Abertas](https://img.shields.io/github/issues/Guilherme-Kaua/TO-DO-LIST?label=abertas&color=d29922)](https://github.com/Guilherme-Kaua/TO-DO-LIST/issues?q=is%3Aissue+is%3Aopen) [![PRs Abertos](https://img.shields.io/github/issues-pr/Guilherme-Kaua/TO-DO-LIST?label=PRs%20abertos&color=8957e5)](https://github.com/Guilherme-Kaua/TO-DO-LIST/pulls) |
| **🧱 Código & Distribuição** | [![Linguagem Principal](https://img.shields.io/github/languages/top/Guilherme-Kaua/TO-DO-LIST?color=ED8B00)](https://github.com/Guilherme-Kaua/TO-DO-LIST) [![Tamanho do Código](https://img.shields.io/github/languages/code-size/Guilherme-Kaua/TO-DO-LIST?label=c%C3%B3digo&color=2ea043)](https://github.com/Guilherme-Kaua/TO-DO-LIST) [![Licença](https://img.shields.io/github/license/Guilherme-Kaua/TO-DO-LIST?label=licen%C3%A7a&color=6e7681)](LICENSE) |

---

## 🔄 Arquitetura em Camadas

```mermaid
flowchart LR
    GUI["🖥️ Camada Visual (Telas)<br/>Menu, Tarefas, Eventos,<br/>Relatórios, PDF e E-mail (Swing)"] --> SVC["⚙️ Serviços & Manipuladores<br/>TarefaService, ManipuladorDeTarefas<br/>e ManipuladorDeEventos"]
    CLI["⌨️ Modo Console<br/>Main.java"] --> SVC
    SVC --> DAO["🗄️ Camada DAO_JPA<br/>DaoFactory, Proxies, DAOs e JPAUtil"]
    DAO <--> DB[("💾 H2 Database<br/>Hibernate 6.4 / JPA 3.1")]
    SVC --> SER["📄 Serialização Local<br/>XStream (XML) e Gson (JSON)"]
    SVC --> DOC["📤 Documentos & Mensageria<br/>iText (PDF), Planilhas<br/>e Jakarta Mail (SMTP)"]
```

---

## 📸 Interface e Relatórios

<p align="center">
  <img src="docs/screenshots/to-do-list-main.jpg" alt="Tela principal do TO-DO-LIST com tarefas e eventos em Java/Swing" width="880" />
</p>

<p align="center"><em>Tela principal de gerenciamento de tarefas e eventos em Java/Swing.</em></p>

<p align="center">
  <img src="docs/screenshots/to-do-list-relatorio-pdf.jpg" alt="Relatório em PDF gerado pelo TO-DO-LIST com iText" width="800" />
</p>

<p align="center"><em>Relatório exportado em PDF com iText.</em></p>

---

## 👥 Equipe e Minha Contribuição

Projeto acadêmico desenvolvido em equipe de 3 integrantes no **IFPB** (`@Guilherme-Kaua`, `@GMSantos20` e `@JulioKennedyy`).

| Frente | Principais Entregas de `@Guilherme-Kaua` |
| :--- | :--- |
| **Build & Persistência Relacional** | Configuração do Maven (`pom.xml`), `persistence.xml` e `JPAUtil` integrando **JPA / Hibernate 6.4 + H2 Database**. |
| **Modelagem & Regras de Negócio** | Modelagem da entidade `SubTarefa`, ajustes de mapeamento relacional (`@JoinColumn`) e lógica de negócio em `TarefaService`. |
| **CRUD & Camadas de Dados** | Implementação completa dos métodos **CRUD** de `Tarefa` e `Evento` com JPA, além de desenvolvimento e manutenção em `ManipuladorDeTarefas`, `ManipuladorDeEventos`, `Persistencia` e ajustes em telas e relatórios. |
| **Engenharia & CI** | Padronização do repositório, remoção de artefatos de IDE, pipeline de build Maven no **GitHub Actions** e documentação técnica. |

---

## 🧱 Stack, Módulos e Estrutura

### Funcionalidades Principais

| Módulo | O que oferece |
| :--- | :--- |
| **Tarefas & Subtarefas** | Criação, edição, busca, listagem e exclusão de tarefas com subtarefas vinculadas (`@JoinColumn`) |
| **Eventos** | Cadastro e gerenciamento de compromissos compartilhando atributos comuns (`DadosComuns`, `ItemAgenda`) |
| **Persistência Múltipla** | Armazenamento relacional em **H2** via **JPA/Hibernate** + serialização local em **XML** (`XStream`) e **JSON** (`Gson`) |
| **Relatórios & Planilhas** | Exportação de tarefas e eventos para **PDF** (`iText`) e planilhas (`GeradorDePlanilha`) |
| **Envio por E-mail** | Disparo de relatórios e mensagens diretamente pela interface com **Jakarta Mail** |

### Stack Técnica

| Camada | Tecnologias e Versões (`pom.xml`) |
| :--- | :--- |
| **Linguagem & UI** | Java 24 (`--enable-preview`), Java Swing |
| **Persistência Relacional** | Jakarta Persistence API `3.1.0`, Hibernate ORM `6.4.4.Final`, H2 Database `2.2.224` |
| **Serialização Local** | XStream `1.4.21` (XML), Gson `2.10.1` (JSON) |
| **Documentos & E-mail** | iText `5.5.13.3` (PDF), Jakarta Mail `2.0.1`, Jakarta Activation `2.0.1` |
| **Build & CI** | Apache Maven, GitHub Actions (`ubuntu-latest` + Temurin JDK 24) |

```text
TO-DO-LIST/
├── .github/workflows/
│   └── build.yml          # Pipeline CI com Maven e JDK 24
├── docs/screenshots/      # Capturas da interface Swing e do PDF exportado
├── Projeto/
│   ├── META-INF/
│   │   └── persistence.xml # Unidade JPA (Hibernate + H2)
│   └── src/
│       ├── Principais/    # Modelos de domínio (Tarefa, SubTarefa, Evento, DadosComuns)
│       ├── CRUD/          # Manipuladores de tarefas e eventos
│       ├── Services/      # Camada de serviço (TarefaService)
│       ├── DAO_JPA/       # DAOs, DaoFactory e Proxies JPA/Hibernate
│       ├── Persistencia/  # Persistência em XML (XStream) e JSON (Gson)
│       ├── Documentos/    # Geração de PDF, planilhas e envio de e-mail
│       ├── Telas/         # Janelas Swing (Menu, Tarefas, Eventos, Relatórios, PDF e E-mail)
│       ├── Utils/         # Utilitário EntityManager (JPAUtil)
│       ├── Main.java      # Modo interativo via console
│       └── pom.xml        # Dependências do módulo Java
└── pom.xml                # POM agregador raiz
```

---

## 🚀 Como Executar e Compilar

Requer **JDK 24** (ex.: Eclipse Temurin 24, com suporte a `--enable-preview`) e **Apache Maven**.

### 1. Compilar e validar pelo terminal (mesmo comando da CI)

```bash
mvn -B verify
```

### 2. Executar a aplicação desktop (IDE)

1. Abra o repositório no **IntelliJ IDEA** (ou outra IDE Java com suporte a Maven).
2. Aguarde o Maven baixar as dependências declaradas em [`pom.xml`](pom.xml) e [`Projeto/src/pom.xml`](Projeto/src/pom.xml).
3. Execute a classe [`Menu`](Projeto/src/Telas/Menu.java) (`Projeto/src/Telas/Menu.java`) para abrir a interface Swing — ou [`Main`](Projeto/src/Main.java) para o modo console.

---

## 📄 Licença

Distribuído sob a licença **MIT**. Consulte [LICENSE](LICENSE) para mais detalhes.
