<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de API — Cadastro</h1><h2>Endpoint</h2><p>POST /cadastro</p><h2>Particionamento de Equivalência — Data de Nascimento</h2>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Data inválida | Data em formato incorreto | Data de nascimento inválida
P2 | Idade insuficiente | Usuário menor de 18 anos | Idade insuficiente
P3 | Data válida | Usuário maior de 18 anos | Registrado com sucesso

<h1>Casos de Teste</h1><h2>CT01 — Data inválida</h2><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2026-15-40"
}
</code></pre><p>Resultado esperado:</p><pre><code class="language-text">Data de nascimento inválida
</code></pre><h2>CT02 — Idade insuficiente</h2><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2012-05-10"
}
</code></pre><p>Resultado esperado:</p><pre><code class="language-text">Idade insuficiente
</code></pre><h2>CT03 — Data válida</h2><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2000-05-10"
}
</code></pre><p>Resultado esperado:</p><pre><code class="language-text">Registrado com sucesso
</code></pre></body></html><!--EndFragment-->
</body>
</html>