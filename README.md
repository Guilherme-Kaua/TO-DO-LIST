# TO-DO-LIST

Aplicação desktop em Java para gerenciar tarefas e eventos, com telas em Swing.

## Screenshots

![Tela principal do TO-DO-LIST com tarefas e eventos em Java/Swing](docs/screenshots/to-do-list-main.jpg)

*Tela principal de tarefas e eventos em Java/Swing.*

<img src="docs/screenshots/to-do-list-relatorio-pdf.jpg" alt="Relatório em PDF gerado pelo TO-DO-LIST" width="800">

*Relatório exportado em PDF com iText.*

## O que o projeto faz

- Cadastro e login de usuário
- Criação, edição e exclusão de tarefas
- Cadastro de eventos
- Geração de relatórios em PDF
- Envio de mensagens por e-mail
- Salvamento dos dados em arquivos XML

## Tecnologias

- Java
- Swing para as telas
- Maven para dependências e build
- XStream para salvar e ler os dados em XML
- iText para gerar os relatórios em PDF
- Jakarta Mail para o envio de e-mail

## Estrutura

```
Projeto/src/
  Principais/   Usuario, Tarefa e Evento
  CRUD/         manipuladores de tarefas e eventos
  Importantes/  persistência em XML, relatórios e e-mail
  Telas/        janelas Swing (login, menu, tarefas, eventos, relatórios)
```

## Como rodar

Requer JDK e Maven instalados.

1. Abra o projeto no IntelliJ IDEA ou em outra IDE Java.
2. Aguarde o Maven baixar as dependências do `pom.xml`.
3. Execute a classe `Menu`, dentro de `Projeto/src/Telas`.
