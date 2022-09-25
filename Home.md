# API para organização de livros em uma biblioteca

## Funcionalidades
 - Criação de usuários com permissões distintas
   - administrador
   - leitor
 - autenticação de usuários feito através de JWT (Json Web Token)
 - separação de livros por categoria

## Principais informações que serão armazenadas
 - Usuário
   - nome, e-mail, senha, se é ou não administrador
 - Categoria
   - nome
 - Livro
   - nome, autor, edição, categoria a que pertence

## Funcionamento
 - Administradores
   - Podem adicionar, editar e apagar categorias e livros

 - Leitores
   - Apenas resgatam livros e categorias
   - Podem buscar todos ou apenas um livro ou categoria em específico