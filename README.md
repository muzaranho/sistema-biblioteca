# Sistema de Biblioteca

Sistema web para controlar o acervo e os empréstimos de uma biblioteca: o que está disponível, quem está com cada livro e o que está atrasado.

![Tela de livros disponíveis](biblioteca/img/preview.png)

## Funcionalidades

- Painel com total de livros, empréstimos em aberto, leitores ativos e atrasos
- Cadastro, edição e exclusão de livros
- Empréstimo com nome do leitor e data de devolução, e registro da devolução
- Busca por título, autor ou gênero
- Situação de cada empréstimo: no prazo ou atrasado

## Tecnologias

- **Front-end:** HTML, Tailwind CSS e JavaScript
- **Back-end:** PHP com PDO e consultas parametrizadas
- **Banco de dados:** MySQL

## Como rodar

Você precisa de um ambiente com PHP e MySQL, como o Laragon ou o XAMPP.

1. Clone o repositório dentro da pasta pública do servidor (`www` ou `htdocs`):
   ```bash
   git clone https://github.com/muzaranho/sistema-biblioteca.git
   ```
2. Crie um banco chamado `biblioteca` e importe `biblioteca/bd/biblioteca.sql`.
3. Se o seu usuário ou senha do MySQL forem diferentes do padrão local, ajuste o início de `biblioteca/api.php`.
4. Abra `http://localhost/sistema-biblioteca/biblioteca/`.

## Estrutura

```
biblioteca/
  index.html     telas do sistema
  script.js      interação e chamadas à API
  api.php        regras e acesso ao banco
  bd/            script do banco de dados
```

Projeto de estudo, sem controle de login. Não use em produção sem adicionar autenticação.

## Autor

**Gabriel Muzaranho**, desenvolvedor full stack. [Portfólio](https://muzaranho.github.io/) | [LinkedIn](https://www.linkedin.com/in/muzaranho/)
