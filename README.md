# 🖥️ SuporteTI – Sistema de Chamados de Suporte Técnico

## 📌 Visão Geral

O **SuporteTI** é um sistema web desenvolvido em PHP com o objetivo de simular um ambiente corporativo real de **gerenciamento de chamados de suporte técnico**. O projeto foi criado para fins de **aprendizado e portfólio profissional**, aplicando boas práticas de desenvolvimento, segurança e organização de código.

O sistema permite que usuários autenticados abram, acompanhem e finalizem chamados, além de disponibilizar um **dashboard dinâmico com métricas em tempo real**.

---

## 🎯 Objetivos do Projeto

* Simular um sistema interno corporativo de suporte técnico
* Aplicar conceitos de backend com PHP e MySQL
* Implementar autenticação segura com criptografia de senha
* Utilizar prepared statements para evitar SQL Injection
* Criar um dashboard informativo e profissional

---

## ⚙️ Funcionalidades

### 🔐 Autenticação

* Login de usuários via banco de dados
* Senhas criptografadas com `password_hash`
* Validação segura com `password_verify`
* Controle de sessão

### 👥 Controle de Perfis

* **Admin**: pode visualizar métricas e finalizar chamados
* **Suporte**: pode abrir e acompanhar chamados

### 📊 Dashboard Dinâmico

* Total de chamados
* Chamados em aberto
* Chamados resolvidos
* Informações institucionais do sistema

### 📝 Gerenciamento de Chamados

* Abertura de chamados com título, categoria e descrição
* Listagem organizada de chamados
* Atualização de status (controle por perfil)

---

## 🔒 Segurança

* Prepared Statements (MySQLi)
* Proteção contra SQL Injection
* Controle de acesso por sessão
* Restrições por nível de usuário

---

## 🛠️ Tecnologias Utilizadas

* **PHP (puro)**
* **MySQL**
* **HTML5**
* **CSS3**
* **MySQLi (Prepared Statements)**

---

## 🗂️ Estrutura do Projeto

```
suporte-ti/
│
├── index.php              # Login
├── dashboard.php          # Dashboard com métricas
├── novo_chamado.php       # Abertura de chamados
├── listar_chamados.php    # Listagem de chamados
├── atualizar_status.php   # Atualização de status
├── conexao.php            # Conexão com o banco
├── logout.php             # Encerramento de sessão
├── style.css              # Estilos do sistema
└── banco.sql              # Script do banco de dados
```

---

## 🗄️ Banco de Dados

O sistema utiliza um banco MySQL com as seguintes tabelas principais:

* `usuarios` (controle de acesso e perfis)
* `chamados` (registro e acompanhamento dos atendimentos)

---

## 🚀 Como Executar o Projeto

1. Instale um servidor local (XAMPP ou WAMP)
2. Clone este repositório para a pasta `htdocs`
3. Crie o banco de dados utilizando o arquivo `banco.sql`
4. Configure o acesso ao banco em `conexao.php`
5. Acesse pelo navegador: `http://localhost/suporte-ti`

---

## 📈 Aprendizados Aplicados

* CRUD com PHP e MySQL
* Autenticação e controle de sessão
* Segurança em aplicações web
* Organização de código para sistemas reais
* Construção de dashboards funcionais

---

## 👨‍💻 Autor

**Bernardo dos Santos Martins**
Estudante de Engenharia da Computação | Tecnologia da Informação
Projeto desenvolvido para fins educacionais e portfólio profissional.

---

## 📄 Observações

Este projeto representa um **sistema fictício**, criado exclusivamente para aprendizado e demonstração de competências técnicas em desenvolvimento web.

