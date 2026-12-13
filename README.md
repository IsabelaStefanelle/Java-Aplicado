# Sistema Java Swing + MySQL (MVC)

Aplicação desktop em Java Swing com padrão MVC e banco MySQL.
O sistema inicia em uma **tela de login**, onde é possível cadastrar um acesso
(**Novo Usuário**) e entrar. Após o login, abre a tela de cadastro de nomes.

## Autora
Isabela Stefanelle PS - 2º Desenvolvimento de Sistemas (Noturno) - RM 20250343

## Como executar
1. Rode o script `sql/db_sistema.sql` no MySQL (cria o banco `db_sistema` e as tabelas `usuarios` e `autenticacao`).
2. Baixe o driver `mysql-connector-j-8.3.0.jar` e coloque em `lib/`.
3. No VS Code: **JAVA PROJECTS > Referenced Libraries > +** e selecione o `.jar`.
4. Ajuste usuário/senha do MySQL em `src/br/com/sistema/model/ConexaoBanco.java`.
5. Execute `src/br/com/sistema/Main.java`.

## Estrutura
```
lib/        driver JDBC
sql/        script do banco
src/br/com/sistema/
  model/       ConexaoBanco, UsuarioModel, AutenticacaoModel
  view/        LoginView, CadastroView
  controller/  LoginController, CadastroController
  Main.java    inicia na tela de Login
```
