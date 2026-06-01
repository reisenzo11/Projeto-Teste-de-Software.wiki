Modelagem de Teste de Interface de Usuário

Funcionalidade Testada

Tela de Cadastro de Usuário

Técnica Utilizada

Particionamento de Equivalência

Campo Testado

Nome do Usuário

Partições de Equivalência
<head></head>
artição | Descrição | Resultado Esperado
-- | -- | --
P1 | Nome vazio | Exibir mensagem “Campo obrigatório”
P2 | Nome inválido (números ou caracteres especiais) | Exibir mensagem “Nome inválido”
P3 | Nome válido | Permitir continuar o cadastro

Casos de Teste

CT01 — Nome vazio

Entrada

* Nome: “”

Resultado Esperado

* Exibir mensagem: “Campo obrigatório”

⸻

CT02 — Nome inválido

Entrada

* Nome: “12345”

Resultado Esperado

* Exibir mensagem: “Nome inválido”

⸻

CT03 — Nome válido

Entrada

* Nome: “João Silva”

Resultado Esperado

* Cadastro realizado com sucesso