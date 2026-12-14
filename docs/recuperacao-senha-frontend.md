# Recuperacao de senha: guia para o frontend

## 1. Solicitar o email

Envie um JSON para `POST /auth/recuperar-senha`:

```json
{ "email": "usuario@email.com" }
```

A resposta e sempre HTTP 200 com a mesma mensagem, mesmo se a conta nao existir:

```json
{ "message": "Se este e-mail estiver cadastrado, enviaremos as instrucoes de recuperacao." }
```

Mostre essa mensagem ao usuario. Se o endereco pertencer a uma conta ativa, ela recebera um link para `/recuperar-senha?token=...`.

## 2. Redefinir a senha

Na pagina de recuperacao, leia `token` da query string e envie o token junto com a senha escolhida:

```http
POST /auth/redefinir-senha
Content-Type: application/json
```

```json
{ "token": "token-da-url", "nova_senha": "NovaSenha123" }
```

A senha precisa ter pelo menos 8 caracteres e conter maiuscula, minuscula e numero. Sucesso retorna HTTP 200 e `{ "message": "Senha redefinida com sucesso." }`. Token invalido, expirado (30 minutos) ou ja usado retorna HTTP 400; solicite outro email. Depois, o usuario pode entrar normalmente por `POST /auth/login`.

As duas rotas sao publicas e nao precisam enviar cookie ou token de autenticacao. Configure `FRONTEND_URL` no backend com a origem do frontend.
