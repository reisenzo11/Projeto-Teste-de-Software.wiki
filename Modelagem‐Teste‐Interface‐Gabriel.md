<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de Interface de Usuário — Tela de Login</h1><h2>Técnica utilizada</h2><p>Particionamento de Equivalência</p><hr><h1>Funcionalidade testada</h1><p>Tela de Login do sistema</p><hr><h1>Campos testados</h1><ul><li><p>Email</p></li><li><p>Senha</p></li></ul><hr><h1>Partições de Equivalência — Campo Email</h1>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Email inválido | Email sem @ | Exibir mensagem de erro
P2 | Campo vazio | Email não informado | Campo obrigatório
P3 | Email válido | Email correto | Login permitido

<hr><h1>Casos de Teste</h1><h2>CT01 — Email inválido</h2><h3>Dados de entrada</h3><pre><code class="language-text">Email: usuarioemail.com
Senha: 123456
</code></pre><h3>Resultado esperado</h3><pre><code class="language-text">Exibir mensagem "Email inválido"
</code></pre><hr><h2>CT02 — Campo vazio</h2><h3>Dados de entrada</h3><pre><code class="language-text">Email: vazio
Senha: 123456
</code></pre><h3>Resultado esperado</h3><pre><code class="language-text">Exibir mensagem "Campo obrigatório"
</code></pre><hr><h2>CT03 — Dados válidos</h2><h3>Dados de entrada</h3><pre><code class="language-text">Email: usuario@email.com
Senha: 123456
</code></pre><h3>Resultado esperado</h3><pre><code class="language-text">Login realizado com sucesso
</code></pre></body></html><!--EndFragment-->
</body>
</html>