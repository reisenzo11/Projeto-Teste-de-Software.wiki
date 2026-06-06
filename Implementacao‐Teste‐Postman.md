<html>
<body>
<!--StartFragment--><p dir="auto" style="white-space: pre-wrap;"><strong>-- Testes Postman - Cadastro de Idoso</strong></p>

<hr>
<h3 dir="auto">Endpoint Testado</h3>
<p dir="auto" style="white-space: pre-wrap;"><strong><span>POST http://localhost:8080/idoso/cadastro</span></strong></p>
<p dir="auto" style="white-space: pre-wrap;"><strong>Headers obrigatórios:</strong></p>
<ul dir="auto">
<li><span>Content-Type: application/json</span></li>
</ul>

## Tabela Comparativa de Status Codes

| Caso de Teste | Status Code | Significado | Mensagem Esperada (JSON) | Resposta Amigável ao Usuário |
|--------------|------------|-------------|--------------------------|------------------------------|
| Cadastro Válido | **201** | Created | `{"message": "Cadastro realizado com sucesso"}` | ✅ Cadastro realizado com sucesso! O idoso José Almeida foi cadastrado corretamente. |
| Nome Inválido | **400** | Bad Request | `{"message": "Nome inválido"}` | ❌ Nome inválido. O nome informado contém caracteres não permitidos. Por favor, utilize apenas letras, acentos e espaços. |
| Campos obrigatórios ausentes (Futuro) | **400** | Bad Request | `{"message": "Campos obrigatórios ausentes"}` | ❌ Por favor, preencha todos os campos obrigatórios. |
| Idade inválida (Futuro) | **400** | Bad Request | `{"message": "Idade inválida"}` | ❌ Idade inválida. Informe uma idade entre 60 e 120 anos. |

# Casos de Teste da API

## Caso de Teste 01 — Cadastro Válido

### Body da Requisição

```json
{
  "nome": "José Almeida",
  "idade": 70,
  "responsavel": "Maria Silva"
}
```

### Resposta Esperada

```json
{
  "mensagem": "Cadastro realizado com sucesso"
}
```

### Resposta Amigável ao Usuário

> ✅ Cadastro realizado com sucesso!
>
> O idoso José Almeida foi cadastrado corretamente no sistema.

### Script de Teste (Postman)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Cadastro realizado com sucesso");
});
```

---

## Caso de Teste 02 — Nome Inválido

### Body da Requisição

```json
{
  "nome": "@@@123",
  "idade": 70,
  "responsavel": "Maria Silva"
}
```

### Resposta Esperada

```json
{
  "mensagem": "Nome inválido"
}
```

### Resposta Amigável ao Usuário

> ❌ Nome inválido.
>
> O nome informado contém caracteres não permitidos. Por favor, utilize apenas letras, acentos e espaços.

### Script de Teste (Postman)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nome inválido");
});
```
