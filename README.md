# 🚗 SmartPark

> Sistema Inteligente para Gestão de Estacionamentos

O **SmartPark** é uma plataforma desenvolvida para otimizar o gerenciamento de estacionamentos por meio da automação de processos, monitoramento em tempo real e recursos de inteligência artificial. A solução proporciona mais agilidade, segurança e controle tanto para administradores quanto para usuários, reduzindo filas, organizando a ocupação das vagas e oferecendo uma experiência moderna de estacionamento.

O projeto foi desenvolvido como parte do Trabalho Interdisciplinar da **PUC Minas**, aplicando conceitos de Engenharia de Software, Banco de Dados, Desenvolvimento Web, Segurança da Informação e Inteligência Artificial.

---

# ✨ Principais Recursos

- 🔐 Autenticação com diferentes níveis de acesso
- 🚗 Cadastro e gerenciamento de usuários e veículos
- 🅿️ Monitoramento das vagas em tempo real
- 🚧 Controle de entrada e saída de veículos
- 👥 Gestão de visitantes
- 📊 Dashboard com indicadores de ocupação
- 🤖 Reconhecimento automático de placas utilizando Inteligência Artificial (OCR)
- 🔒 Armazenamento seguro de senhas utilizando Hash
- 🛡️ Proteção contra ataques de SQL Injection
- ☁️ Arquitetura preparada para implantação em nuvem

---

# 🎯 Objetivos

O SmartPark foi criado para oferecer uma solução moderna para o gerenciamento de estacionamentos, reduzindo processos manuais e aumentando a eficiência operacional através da integração entre banco de dados, aplicação web e serviços inteligentes.

Entre seus principais objetivos estão:

- Automatizar o controle de acesso de veículos;
- Melhorar a gestão das vagas disponíveis;
- Disponibilizar informações em tempo real;
- Facilitar a administração de visitantes;
- Utilizar Inteligência Artificial para leitura automática de placas;
- Garantir maior segurança no armazenamento das informações.

---

# 🏗 Arquitetura

O sistema foi desenvolvido utilizando arquitetura em camadas, separando responsabilidades entre modelos, acesso aos dados, regras de negócio e interface web.

```
SmartPark
│
├── Front-end (HTML • CSS • JavaScript)
│
├── Servidor Web (Spark Java)
│
├── Camada de Serviços (Regras de Negócio)
│
├── Camada DAO (Persistência)
│
└── PostgreSQL
```

---

# 💻 Tecnologias Utilizadas

- Java 17
- Maven
- PostgreSQL 17
- Spark Java
- JDBC
- HTML5
- CSS3
- JavaScript
- Azure OCR (Reconhecimento Inteligente de Placas)

---

# 📂 Estrutura do Projeto

```
Ti2-SmartPark/
├── src/
│   └── main/
│       ├── java/
│       │   ├── app/
│       │   ├── config/
│       │   ├── dao/
│       │   ├── model/
│       │   └── service/
│       └── resources/
│           ├── front-end/
│           └── script-sql/
├── pom.xml
└── README.md
```

---

# 🚀 Funcionalidades

### 🔐 Controle de Acesso

- Login seguro
- Perfis de usuários
- Controle de permissões

### 🚗 Gestão de Veículos

- Cadastro de veículos
- Associação ao usuário
- Histórico de movimentações

### 🅿️ Gestão das Vagas

- Visualização em tempo real
- Atualização automática da ocupação
- Organização por categorias

### 🚧 Controle de Entrada e Saída

- Registro automático
- Controle de permanência
- Histórico completo

### 👥 Visitantes

- Cadastro
- Controle de acesso
- Histórico de visitas

### 📊 Dashboard

- Taxa de ocupação
- Estatísticas em tempo real
- Indicadores gerenciais

### 🤖 Inteligência Artificial

Leitura automática de placas utilizando OCR integrado à plataforma Azure.

---

# 🔒 Segurança

O SmartPark foi desenvolvido seguindo boas práticas de desenvolvimento seguro.

- ✔ Senhas armazenadas utilizando Hash.
- ✔ Proteção contra SQL Injection através de Prepared Statements.
- ✔ Controle de autenticação e autorização.
- ✔ Validação de dados nas operações do sistema.

---

# ⚙️ Como Executar

## Pré-requisitos

- Java 17+
- Maven
- PostgreSQL 17

### 1. Criar o banco de dados

```bash
psql -U postgres -c "CREATE DATABASE smartpark;"
psql -U postgres -d smartpark -f src/main/resources/script-sql/criar-tabelas.sql
```

### 2. Configurar a conexão

Edite o arquivo:

```
src/main/java/config/ConexaoBD.java
```

e ajuste as credenciais do PostgreSQL, caso necessário.

### 3. Executar o projeto

```bash
mvn compile
mvn exec:java "-Dexec.mainClass=app.Aplicacao"
```

### 4. Acessar o sistema

Abra o navegador em:

```
http://localhost:3000
```

---

# 👤 Usuário Administrador

| Campo | Valor |
|--------|-------|
| E-mail | admin@smartpark.com |
| Senha | Admin@123 |

---

# 📚 Projeto Acadêmico

O SmartPark foi desenvolvido como projeto interdisciplinar da **PUC Minas**, integrando conhecimentos de:

- Engenharia de Software
- Banco de Dados
- Desenvolvimento Web
- Sistemas Inteligentes
- Segurança da Informação

O sistema demonstra a aplicação prática de conceitos modernos de arquitetura em camadas, persistência de dados, desenvolvimento web, autenticação segura e utilização de Inteligência Artificial para automação de processos.

---

# 👨‍💻 Autor

**João Vitor Lara**

Graduando em Ciência da Computação pela PUC Minas.

---

# 📄 Licença

Este projeto foi desenvolvido para fins acadêmicos e educacionais.
