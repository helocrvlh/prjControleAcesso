# prjControleAcesso

API desenvolvida com **Java**, **Spring Boot** e **Spring Security** para demonstrar controle de acesso a recursos de funcionários e setores, com permissões diferentes conforme o perfil do usuário.

## Funcionalidades

- Autenticação HTTP Basic.
- Consulta de funcionários e setores para perfis autorizados.
- Restrição de operações de cadastro e exclusão ao perfil administrador.
- Configuração de usuários e permissões em memória para fins de demonstração.

## Regras de acesso

- **ADMIN:** pode consultar, cadastrar e excluir registros.
- **CONSULTA:** pode consultar registros.
- Demais requisições exigem autenticação.

## Tecnologias

- Java
- Spring Boot
- Spring Security
- Spring Data JPA
- Maven

## Como executar

1. Abra a pasta `PrjTesteSecurity` em uma IDE compatível com projetos Maven.
2. Confira as configurações do banco em `src/main/resources/application.properties`.
3. Execute a classe principal `PrjTesteSecurityApplication`.

> **Observação:** as contas configuradas no código são apenas exemplos para estudo. A configuração deve ser substituída por autenticação e armazenamento de credenciais adequados antes de qualquer uso em produção.

---
Projeto desenvolvido para praticar autenticação, autorização e definição de regras de segurança em APIs.