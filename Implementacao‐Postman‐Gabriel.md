<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Implementação do Teste no Postman</h1><h2>Endpoint testado</h2><p>POST <a href="http://localhost:8080/cadastro">http://localhost:8080/cadastro</a></p><hr><h1>Configuração da Requisição</h1><h2>Método</h2><p>POST</p><h2>Headers</h2>
Key | Value
-- | --
Content-Type | application/json

<h2>Body da Requisição</h2><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2000-05-10"
}
</code></pre><hr><h1>Scripts de Teste — Postman</h1><h2>Caso de Teste 01 — Cadastro com sucesso</h2><pre><code class="language-javascript">pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Registrado com sucesso");
});
</code></pre><hr><h2>Caso de Teste 02 — Email inválido</h2><pre><code class="language-javascript">pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de email", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Email inválido");
});
</code></pre><hr><h1>Execução</h1><ol><li><p>Abrir o Postman</p></li><li><p>Criar uma nova requisição</p></li><li><p>Selecionar o método POST</p></li><li><p>Informar a URL do endpoint</p></li><li><p>Configurar o Body em JSON</p></li><li><p>Inserir os scripts na aba Tests</p></li><li><p>Executar clicando em Send</p></li></ol></body></html><!--EndFragment-->
</body>
</html>