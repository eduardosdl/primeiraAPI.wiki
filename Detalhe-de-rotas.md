# Documentação da API

### Rotas Para Usuário
- ### Rota para criação de usuário
   ```
      Método POST - [url]/user/new
   ```
   - #### Privacidade da rota
   ```
      - Rota pública, acessivel sem o token
   ```
   - #### Informações que devem ser enviadas
   ```
      {
         "name": "[nome do usuário]",
         "email": "[email do usuário]",
         "password": "[senha de acesso]",
         "confirmPassword": "[confirmação de senha]"
      }
   ```
   - #### Informações que constaram na resposta
   ```
      {
         "msg": "Usuário criado e logado com sucesso",
         "data": {
            "id": "[id do usuário]",
            "name": [nome do usuário]",
            "email": "[email do usuário]"
         },
         "token": "[json web token]"
      }
   ```
- ### Rota para login de usuário
   ```
      Método GET - [url]/user/new
   ```
   - #### Privacidade da rota
   ```
      - Rota pública, acessivel sem o token
   ```
   - #### Informações que devem ser enviadas
   ```
      Deve conter o login e a senha do usuário,
      codificados com Base64 e enviados através do header da requesição
   ```
   - #### Informações que constaram na resposta
   ```
      {
         "msg": "Usuário criado e logado com sucesso",
         "data": {
            "id": "[id do usuário]",
            "name": [nome do usuário]",
            "email": "[email do usuário]"
         },
         "token": "[json web token]"
      }
   ```

- ### Rota para edição de usuário
   ```
      Método PATCH - [url]/user/edit/:id
   ```
   - #### Privacidade da rota
   ```
      - Acessivel apenas para usuários conectados
      - Validação feita através do token
   ```
   - #### Informações que devem ser enviadas
   ```
      {
         "name": "[novo nome]",
         "email": "[novo email]",
         "password": "[senha do usuário]"
      }
   ```
   - #### Informações que constaram na resposta
   ```
      {
         "msg": "Usuário alterado com sucesso",
         "oldData": {
            "name": "[nome antigo]",
            "email": "[email antigo]"
         },
         "newData": {
            "name": "[novo nome]",
            "email": "[novo email]"
         }
      }
   ```
- ### Rota para edição de senha do usuário
   ```
      Método PATCH - [url]/user/edit/pass
   ```
   - #### Privacidade da rota
   ```
      - Acessivel apenas para usuários conectados
      - Validação feita através do token
   ```
   - #### Informações que devem ser enviadas
   ```
      {
         "email":"[email do usuário]",
         "password": "[senha atual]",
         "newPassword": "[nova senha]"
      }
   ```
   - #### Informações que constaram na resposta
   ```
      {
         "msg": "senha alterada co sucesso",
      }
   ```
- ### Rota para fazer/desfazer administrador
   ```
      Método PATCH - [url]/user/makeadm/:id
   ```
   - #### Privacidade da rota
   ```
      - Acessivel apenas para admiistradores
      - Validação feita através do token
   ```
   - #### Informações que devem ser enviadas
   ```
      {
         "email":"[email do usuário]",
         "password": "[senha atual]",
         "newPassword": "[nova senha]"
      }
   ```
   - #### Informações que constaram na resposta
   ```
      {
         "msg": "senha alterada co sucesso",
      }
   ```
- ### Rota para apagar conta
   ```
      Método PATCH - [url]/user/del/:id
   ```
   - #### Privacidade da rota
   ```
      - Acessivel apenas para usuários conectados
      - Validação feita através do token
   ```
   - #### Informações que devem ser enviadas
   ```
      {
         "password": "[senha atual]"
      }
   ```
   - #### Informações que constaram na resposta
   ```
      {
         "msg": "Usuário apagado com sucesso",
         "data": {
            "id": "[id do usuário apagado]",
            "name": "[nome do usuário apagado]",
            "email": "[email do usuário apagado]"
         }
      }
   ```