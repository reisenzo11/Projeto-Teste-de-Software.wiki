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
<hr>
<h3 dir="auto">Tabela Comparativa de Status Codes</h3>








































<html>
<body>
<!--StartFragment--><html><head><style type="text/css"><!--br {mso-data-placement:same-cell;}--></style></head><body>
Caso de Teste | Status Code | Significado | Mensagem Esperada (JSON) | Resposta Amigável ao Usuário
-- | -- | -- | -- | --
Cadastro Válido | 201 | Created | Cadastro realizado com sucesso | ✅ Cadastro realizado com sucesso! O idoso José Almeida foi cadastrado corretamente.
Nome Inválido | 400 | Bad Request | Nome inválido | ❌ Nome inválido. O nome informado contém caracteres não permitidos. Por favor, utilize apenas letras, acentos e espaços.
Campos obrigatórios ausentes (Futuro) | 400 | Bad Request | Campos obrigatórios ausentes | ❌ Por favor, preencha todos os campos obrigatórios.
Idade inválida (Futuro) | 400 | Bad Request | Idade inválida | ❌ Idade inválida. Informe uma idade entre 60 e 120 anos.

</body></html><!--EndFragment-->
</body>
</html>

</div></div><div><div style="height: 1px; width: 766px;"></div></div><div></div></div>
<hr>
<h3 dir="auto">Caso de Teste 01 — Cadastro Válido</h3>
<p dir="auto" style="white-space: pre-wrap;"><strong>Body da Requisição:</strong></p>
<div dir="auto"><div data-testid="code-block"><div><div><span>JSON</span><div><div style="opacity: 1;"></div></div></div><div style="border-radius: 0px 0px 12px 12px; border-top-color: currentcolor; border-top-style: none; border-top-width: medium; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; padding: 0px 16px 16px; margin-top: 0px; font-size: 0.9em; font-family: var(--font-ibm-plex-mono); line-height: 1.5em; background-color: white; color: var(--fg-primary); display: block; overflow: auto;"><pre tabindex="0" style="background-color: rgb(255, 255, 255); color: rgb(0, 35, 57);"><code><span><span style="color: rgb(0, 35, 57);">{</span></span>
<span><span style="color: rgb(220, 62, 183);">  "nome"</span><span style="color: rgb(0, 35, 57);">: </span><span style="color: rgb(0, 130, 15);">"José Almeida"</span><span style="color: rgb(0, 35, 57);">,</span></span>
<span><span style="color: rgb(220, 62, 183);">  "idade"</span><span style="color: rgb(0, 35, 57);">: </span><span style="color: rgb(23, 71, 129);">70</span><span style="color: rgb(0, 35, 57);">,</span></span>
<span><span style="color: rgb(220, 62, 183);">  "responsavel"</span><span style="color: rgb(0, 35, 57);">: </span><span style="color: rgb(0, 130, 15);">"Maria Silva"</span></span>
<span><span style="color: rgb(0, 35, 57);">}</span></span></code></pre></div><div></div></div><div></div></div></div>
<p dir="auto" style="white-space: pre-wrap;"><strong>Resposta Esperada (JSON):</strong></p>
<div dir="auto"><div data-testid="code-block"><div><div><span>JSON</span><div><div style="opacity: 1;"></div></div></div><div style="border-radius: 0px 0px 12px 12px; border-top-color: currentcolor; border-top-style: none; border-top-width: medium; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; padding: 0px 16px 16px; margin-top: 0px; font-size: 0.9em; font-family: var(--font-ibm-plex-mono); line-height: 1.5em; background-color: white; color: var(--fg-primary); display: block; overflow: auto;"><pre tabindex="0" style="background-color: rgb(255, 255, 255); color: rgb(0, 35, 57);"><code><span><span style="color: rgb(0, 35, 57);">{</span></span>
<span><span style="color: rgb(220, 62, 183);">  "mensagem"</span><span style="color: rgb(0, 35, 57);">: </span><span style="color: rgb(0, 130, 15);">"Cadastro realizado com sucesso"</span></span>
<span><span style="color: rgb(0, 35, 57);">}</span></span></code></pre></div><div></div></div><div></div></div></div>
<p dir="auto" style="white-space: pre-wrap;"><strong>Resposta Amigável ao Usuário:</strong></p>
<blockquote dir="auto"><p dir="auto" style="white-space: pre-wrap;"> <strong>Cadastro realizado com sucesso!</strong>
O idoso <strong>José Almeida</strong> foi cadastrado corretamente no sistema.</p></blockquote>
<hr>
<h3 dir="auto">Caso de Teste 02 — Nome Inválido</h3>
<p dir="auto" style="white-space: pre-wrap;"><strong>Body da Requisição:</strong></p>
<div dir="auto"><div data-testid="code-block"><div><div><span>JSON</span><div><div style="opacity: 1;"></div></div></div><div style="border-radius: 0px 0px 12px 12px; border-top-color: currentcolor; border-top-style: none; border-top-width: medium; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; padding: 0px 16px 16px; margin-top: 0px; font-size: 0.9em; font-family: var(--font-ibm-plex-mono); line-height: 1.5em; background-color: white; color: var(--fg-primary); display: block; overflow: auto;"><pre tabindex="0" style="background-color: rgb(255, 255, 255); color: rgb(0, 35, 57);"><code><span><span style="color: rgb(0, 35, 57);">{</span></span>
<span><span style="color: rgb(220, 62, 183);">  "nome"</span><span style="color: rgb(0, 35, 57);">: </span><span style="color: rgb(0, 130, 15);">"@@@123"</span><span style="color: rgb(0, 35, 57);">,</span></span>
<span><span style="color: rgb(220, 62, 183);">  "idade"</span><span style="color: rgb(0, 35, 57);">: </span><span style="color: rgb(23, 71, 129);">70</span><span style="color: rgb(0, 35, 57);">,</span></span>
<span><span style="color: rgb(220, 62, 183);">  "responsavel"</span><span style="color: rgb(0, 35, 57);">: </span><span style="color: rgb(0, 130, 15);">"Maria Silva"</span></span>
<span><span style="color: rgb(0, 35, 57);">}</span></span></code></pre></div><div></div></div><div></div></div></div>
<p dir="auto" style="white-space: pre-wrap;"><strong>Resposta Esperada (JSON):</strong></p>
<div dir="auto"><div data-testid="code-block"><div><div><span>JSON</span><div><div style="opacity: 1;"></div></div></div><div style="border-radius: 0px 0px 12px 12px; border-top-color: currentcolor; border-top-style: none; border-top-width: medium; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; padding: 0px 16px 16px; margin-top: 0px; font-size: 0.9em; font-family: var(--font-ibm-plex-mono); line-height: 1.5em; background-color: white; color: var(--fg-primary); display: block; overflow: auto;"><pre tabindex="0" style="background-color: rgb(255, 255, 255); color: rgb(0, 35, 57);"><code><span><span style="color: rgb(0, 35, 57);">{</span></span>
<span><span style="color: rgb(220, 62, 183);">  "mensagem"</span><span style="color: rgb(0, 35, 57);">: </span><span style="color: rgb(0, 130, 15);">"Nome inválido"</span></span>
<span><span style="color: rgb(0, 35, 57);">}</span></span></code></pre></div><div></div></div><div></div></div></div>
<p dir="auto" style="white-space: pre-wrap;"><strong>Resposta Amigável ao Usuário:</strong></p>
<blockquote dir="auto"><p dir="auto" style="white-space: pre-wrap;"> <strong>Nome inválido.</strong>
O nome informado contém caracteres não permitidos. Por favor, utilize apenas letras, acentos e espaços.</p></blockquote>
<hr>
<h3 dir="auto">Scripts de Teste (Postman - Aba <strong>Tests</strong>)</h3>
<p dir="auto" style="white-space: pre-wrap;"><strong>Caso de Teste 01:</strong></p>
<div dir="auto"><div data-testid="code-block"><div><div><span>JavaScript</span><div><div style="opacity: 1;"></div></div></div><div style="border-radius: 0px 0px 12px 12px; border-top-color: currentcolor; border-top-style: none; border-top-width: medium; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; padding: 0px 16px 16px; margin-top: 0px; font-size: 0.9em; font-family: var(--font-ibm-plex-mono); line-height: 1.5em; background-color: white; color: var(--fg-primary); display: block; overflow: auto;"><pre tabindex="0" style="background-color: rgb(255, 255, 255); color: rgb(0, 35, 57);"><code><span><span style="color: rgb(47, 134, 210);">pm</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(126, 178, 51);">test</span><span style="color: rgb(0, 35, 57);">(</span><span style="color: rgb(164, 65, 133);">"Status code deve ser 201"</span><span style="color: rgb(0, 35, 57);">, </span><span style="color: rgb(9, 145, 182);">function</span><span style="color: rgb(0, 35, 57);"> () { </span></span>
<span><span style="color: rgb(47, 134, 210);">    pm</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(47, 134, 210);">response</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(47, 134, 210);">to</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(47, 134, 210);">have</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(126, 178, 51);">status</span><span style="color: rgb(0, 35, 57);">(</span><span style="color: rgb(23, 71, 129);">201</span><span style="color: rgb(0, 35, 57);">); </span></span>
<span><span style="color: rgb(0, 35, 57);">});</span></span>
<span></span>
<span><span style="color: rgb(47, 134, 210);">pm</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(126, 178, 51);">test</span><span style="color: rgb(0, 35, 57);">(</span><span style="color: rgb(164, 65, 133);">"Mensagem de sucesso"</span><span style="color: rgb(0, 35, 57);">, </span><span style="color: rgb(9, 145, 182);">function</span><span style="color: rgb(0, 35, 57);"> () { </span></span>
<span><span style="color: rgb(9, 145, 182);">    var</span><span style="color: rgb(47, 134, 210);"> json</span><span style="color: rgb(123, 48, 208);"> =</span><span style="color: rgb(47, 134, 210);"> pm</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(47, 134, 210);">response</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(126, 178, 51);">json</span><span style="color: rgb(0, 35, 57);">(); </span></span>
<span><span style="color: rgb(47, 134, 210);">    pm</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(126, 178, 51);">expect</span><span style="color: rgb(0, 35, 57);">(</span><span style="color: rgb(47, 134, 210);">json</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(47, 134, 210);">mensagem</span><span style="color: rgb(0, 35, 57);">).</span><span style="color: rgb(47, 134, 210);">to</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(126, 178, 51);">eql</span><span style="color: rgb(0, 35, 57);">(</span><span style="color: rgb(164, 65, 133);">"Cadastro realizado com sucesso"</span><span style="color: rgb(0, 35, 57);">); </span></span>
<span><span style="color: rgb(0, 35, 57);">});</span></span></code></pre></div><div></div></div><div></div></div></div>
<p dir="auto" style="white-space: pre-wrap;"><strong>Caso de Teste 02:</strong></p>
<div dir="auto"><div data-testid="code-block"><div><div><span>JavaScript</span><div><div style="opacity: 1;"></div></div></div><div style="border-radius: 0px 0px 12px 12px; border-top-color: currentcolor; border-top-style: none; border-top-width: medium; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; padding: 0px 16px 16px; margin-top: 0px; font-size: 0.9em; font-family: var(--font-ibm-plex-mono); line-height: 1.5em; background-color: white; color: var(--fg-primary); display: block; overflow: auto;"><pre tabindex="0" style="background-color: rgb(255, 255, 255); color: rgb(0, 35, 57);"><code><span><span style="color: rgb(47, 134, 210);">pm</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(126, 178, 51);">test</span><span style="color: rgb(0, 35, 57);">(</span><span style="color: rgb(164, 65, 133);">"Status code deve ser 400"</span><span style="color: rgb(0, 35, 57);">, </span><span style="color: rgb(9, 145, 182);">function</span><span style="color: rgb(0, 35, 57);"> () { </span></span>
<span><span style="color: rgb(47, 134, 210);">    pm</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(47, 134, 210);">response</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(47, 134, 210);">to</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(47, 134, 210);">have</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(126, 178, 51);">status</span><span style="color: rgb(0, 35, 57);">(</span><span style="color: rgb(23, 71, 129);">400</span><span style="color: rgb(0, 35, 57);">); </span></span>
<span><span style="color: rgb(0, 35, 57);">});</span></span>
<span></span>
<span><span style="color: rgb(47, 134, 210);">pm</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(126, 178, 51);">test</span><span style="color: rgb(0, 35, 57);">(</span><span style="color: rgb(164, 65, 133);">"Mensagem de erro"</span><span style="color: rgb(0, 35, 57);">, </span><span style="color: rgb(9, 145, 182);">function</span><span style="color: rgb(0, 35, 57);"> () { </span></span>
<span><span style="color: rgb(9, 145, 182);">    var</span><span style="color: rgb(47, 134, 210);"> json</span><span style="color: rgb(123, 48, 208);"> =</span><span style="color: rgb(47, 134, 210);"> pm</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(47, 134, 210);">response</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(126, 178, 51);">json</span><span style="color: rgb(0, 35, 57);">(); </span></span>
<span><span style="color: rgb(47, 134, 210);">    pm</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(126, 178, 51);">expect</span><span style="color: rgb(0, 35, 57);">(</span><span style="color: rgb(47, 134, 210);">json</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(47, 134, 210);">mensagem</span><span style="color: rgb(0, 35, 57);">).</span><span style="color: rgb(47, 134, 210);">to</span><span style="color: rgb(0, 35, 57);">.</span><span style="color: rgb(126, 178, 51);">eql</span><span style="color: rgb(0, 35, 57);">(</span><span style="color: rgb(164, 65, 133);">"Nome inválido"</span><span style="color: rgb(0, 35, 57);">); </span></span>
<span><span style="color: rgb(0, 35, 57);">});</span></span></code></pre></div></div></div></div><!--EndFragment-->
</body>
</html>