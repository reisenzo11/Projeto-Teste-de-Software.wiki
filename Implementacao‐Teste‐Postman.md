# Testes Postman - Cadastro de Idoso

Endpoint Testado
POST http://localhost:8080/idoso/cadastro
Headers

Content-Type: application/json

Caso de Teste 01 — Cadastro Válido
Body da Requisição:
JSON{
  "nome": "José Almeida",
  "idade": 70,
  "responsavel": "Maria Silva"
}
Resposta Esperada do JSON:
JSON{
  "mensagem": "Cadastro realizado com sucesso"
}
Resposta Amigável ao Usuário:
Cadastro realizado com sucesso!
O idoso José Almeida foi cadastrado corretamente no sistema.
Status Code: 201 Created

Caso de Teste 02 — Nome Inválido
Body da Requisição:
JSON{
  "nome": "@@@123",
  "idade": 70,
  "responsavel": "Maria Silva"
}
Resposta Esperada do JSON:
JSON{
  "mensagem": "Nome inválido"
}
Resposta Amigável ao Usuário:
Nome inválido.
O nome informado contém caracteres não permitidos. Por favor, utilize apenas letras, acentos e espaços.
Status Code: 400 Bad Request

Scripts de Teste (Postman - aba Tests)
Caso de Teste 01:
JavaScriptpm.test("Status code deve ser 201", function () { 
    pm.response.to.have.status(201); 
});

pm.test("Mensagem de sucesso", function () { 
    var json = pm.response.json(); 
    pm.expect(json.mensagem).to.eql("Cadastro realizado com sucesso"); 
});
Caso de Teste 02:
JavaScriptpm.test("Status code deve ser 400", function () { 
    pm.response.to.have.status(400); 
});

pm.test("Mensagem de erro", function () { 
    var json = pm.response.json(); 
    pm.expect(json.mensagem).to.eql("Nome inválido"); 
});