# TO-DO-LIST

[![Build](https://github.com/Guilherme-Kaua/TO-DO-LIST/actions/workflows/build.yml/badge.svg)](https://github.com/Guilherme-Kaua/TO-DO-LIST/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Aplicação desktop em Java para gerenciar tarefas e eventos, com telas em Swing.

## Screenshots

![Tela principal do TO-DO-LIST com tarefas e eventos em Java/Swing](docs/screenshots/to-do-list-main.jpg)

*Tela principal de tarefas e eventos em Java/Swing.*

<img src="docs/screenshots/to-do-list-relatorio-pdf.jpg" alt="Relatório em PDF gerado pelo TO-DO-LIST" width="800">

*Relatório exportado em PDF com iText.*

## O que o projeto faz

- Criação, edição, busca e exclusão de tarefas e subtarefas
- Cadastro e gerenciamento de eventos
- Geração de relatórios em PDF e planilhas
- Envio de relatórios/mensagens por e-mail
- Persistência de dados com JPA/Hibernate (H2), XML e JSON

## Equipe e minha contribuição

Projeto acadêmico desenvolvido em equipe de 3 integrantes no IFPB (`@Guilherme-Kaua`, `@GMSantos20` e `@JulioKennedyy`).

**Minhas principais entregas no repositório:**
- Configuração do Maven (`pom.xml`), `persistence.xml` e `JPAUtil` com **JPA/Hibernate + H2 Database**
- Modelagem da entidade `SubTarefa`, ajustes de mapeamento (`@JoinColumn`) e lógica de negócio em `TarefaService`
- Implementação completa dos métodos **CRUD** de `Tarefa` e `Evento` com JPA
- Desenvolvimento e manutenção de `ManipuladorDeTarefas`, `ManipuladorDeEventos`, camada de `Persistencia` e ajustes em telas/relatórios
- Estruturação do repositório, CI com GitHub Actions (build Maven) e documentação

## Tecnologias

- Java e Swing para a interface desktop
- Maven para dependências e build (CI via GitHub Actions)
- JPA / Hibernate e H2 Database para persistência relacional
- XStream (XML) e Gson (JSON) para serialização local
- iText para geração de relatórios em PDF
- Jakarta Mail para envio de e-mails

## Estrutura

```
Projeto/src/
  Principais/    modelos de domínio (Tarefa, SubTarefa, Evento, DadosComuns)
  CRUD/          manipuladores de tarefas e eventos
  Services/      camada de serviço (TarefaService)
  DAO_JPA/       DAOs, factory e proxies com JPA/Hibernate
  Persistencia/  persistência em XML (XStream) e JSON (Gson)
  Documentos/    geração de PDF, planilhas e envio de e-mail
  Telas/         janelas Swing (menu, tarefas, eventos, relatórios, PDF e e-mail)
  Utils/         configuração utilitária do JPA (JPAUtil)
```

## Como rodar

Requer JDK e Maven instalados.

1. Abra o projeto no IntelliJ IDEA ou em outra IDE Java.
2. Aguarde o Maven baixar as dependências do `pom.xml`.
3. Execute a classe `Menu`, dentro de `Projeto/src/Telas`.
