# Modelagem de Teste de API — Cadastro de Idoso

## Endpoint

POST /idoso/cadastro

## Técnica Utilizada

Particionamento de Equivalência

## Partições de Equivalência — Nome do Idoso

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Nome vazio | Campo nome não preenchido | Nome obrigatório |
| P2 | Nome inválido | Nome com caracteres inválidos | Nome inválido |
| P3 | Nome válido | Nome preenchido corretamente | Cadastro realizado com sucesso |

---

# Casos de Teste

## CT01 — Nome vazio

json {   "nome": "",   "idade": 70,   "responsavel": "Maria Silva" } 

### Resultado esperado

Nome obrigatório

---

## CT02 — Nome inválido

json {   "nome": "@@@123",   "idade": 70,   "responsavel": "Maria Silva" } 

### Resultado esperado

Nome inválido

---

## CT03 — Nome válido

json {   "nome": "José Almeida",   "idade": 70,   "responsavel": "Maria Silva" } 

### Resultado esperado

Cadastro realizado com sucesso