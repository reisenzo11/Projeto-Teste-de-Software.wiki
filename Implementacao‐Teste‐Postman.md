# Implementação do Teste no Postman

## Endpoint testado

POST http://localhost:8080/idoso/cadastro

---

# Configuração da Requisição

## Método

POST

## Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

---

# Caso de Teste 01 — Cadastro válido

## Body da Requisição

json id="2h8a4z" {   "nome": "José Almeida",   "idade": 70,   "responsavel": "Maria Silva" } 

---

# Scripts de Teste (Tests)

javascript id="pw7d2m" pm.test("Status code deve ser 201", function () {     pm.response.to.have.status(201); });  pm.test("Mensagem de sucesso", function () {     var json = pm.response.json();     pm.expect(json.mensagem).to.eql("Cadastro realizado com sucesso"); }); 

---

# Caso de Teste 02 — Nome inválido

## Body da Requisição

json id="5o1f2c" {   "nome": "@@@123",   "idade": 70,   "responsavel": "Maria Silva" } 

---

# Scripts de Teste (Tests)

javascript id="c8z1ld" pm.test("Status code deve ser 400", function () {     pm.response.to.have.status(400); });  pm.test("Mensagem de erro", function () {     var json = pm.response.json();     pm.expect(json.mensagem).to.eql("Nome inválido"); }); 