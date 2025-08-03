## 📋 Gerenciador de Tarefas com Notificações
Projeto Java criado como parte do desafio da <a href="https://web.digitalinnovation.one/">Digital Innovation One (DIO)</a> para aplicar os principais Padrões de Projeto (Design Patterns) na prática.

Este projeto é um sistema simples de console que permite cadastrar tarefas com prazo e notifica o usuário caso a tarefa esteja próxima do vencimento.
## 🧠 Padrões de Projeto Aplicados
✅ Singleton: usado no TarefaService para garantir uma única instância do gerenciador de tarefas.<br>
✅ Observer: múltiplos canais de notificação (e-mail, SMS, app) observam as tarefas e disparam mensagens automaticamente.<br>
✅ Factory Method: utilizado para instanciar dinamicamente diferentes tipos de notificadores com base na escolha do usuário.<br>

## 📦 Tecnologias

○ Java 17+<br>
○ Paradigma orientado a objetos<br>
○ Execução via terminal (console)<br>
○ Sem dependências externas (puro Java)<br>

## 🚀 Como Executar
1.Compile os arquivos Java:
```bash 
javac src/**/*.java -d out
```
2.Execute a aplicação:
```bash 
java -cp out App
```
## 🎯 Funcionalidades
- Cadastro de tarefas com título, descrição e prazo (em dias)<br>
- Escolha do canal de notificação: email, sms ou app<br>
- Verificação automática do prazo com alerta se estiver próximo do venciment<br>
## 📁 Estrutura do Projeto
gerenciador-de-tarefas.zip/
src/

 ├─ App.java
 
 ├─ padroes/
 
 │   ├─ singleton/
 
 │   │   └─ TarefaService.java
 
 │   ├─ observer/
 
 │   │   ├─ Notificador.java
 
 │   │   ├─ EmailNotificador.java
 
 │   │   ├─ SMSNotificador.java
 
 │   │   └─ AppNotificador.java
 
 │   └─ factory/
 
 │       └─ NotificadorFactory.java
 
 └─ model/
     └─ Tarefa.java
  ## ✅ Desafio DIO
Este repositório faz parte do projeto proposto no bootcamp da DIO.

💛 Feito com dedicação por DAMARES
