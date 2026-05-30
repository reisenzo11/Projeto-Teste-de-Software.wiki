<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentação da API — Cadastro de Usuário</h1><h2>Endpoint</h2><p>POST /cadastro</p><h2>Descrição</h2><p>Responsável pelo cadastro de novos usuários no sistema.</p><hr><h1>Requisição</h1><h2>Headers</h2>
Key | Value
-- | --
Content-Type | application/json

<h2>Body</h2><pre><code class="language-json">{
  "email": "string",
  "senha": "string",
  "dataNascimento": "YYYY-MM-DD"
}
</code></pre><hr><h1>Respostas</h1><h2>201 — Registrado com sucesso</h2><pre><code class="language-json">{
  "status": "sucesso",
  "mensagem": "Registrado com sucesso"
}
</code></pre><h2>400 — Email inválido</h2><pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Email inválido"
}
</code></pre><h2>400 — Data inválida</h2><pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Data de nascimento inválida"
}
</code></pre><h2>400 — Idade insuficiente</h2><pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Idade insuficiente"
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>