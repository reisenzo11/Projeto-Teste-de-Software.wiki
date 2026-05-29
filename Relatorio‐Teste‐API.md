# Relatório de Execução de Testes — API Cadastro de Idoso

## Endpoint testado

POST /idoso/cadastro

---

# Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Localhost |
| Base URL | http://localhost:8080 |
| Data de execução | 28/05/2026 |

---

# Casos de Teste e Evidências

## CT01 — Cadastro válido

### Resultado esperado

201 — Cadastro realizado com sucesso

### Resultado obtido

201 — Cadastro realizado com sucesso

### Status

Aprovado

### Evidência

json id="df7s9q" {   "status": "sucesso",   "mensagem": "Cadastro realizado com sucesso" } 

---

## CT02 — Nome inválido

### Resultado esperado

400 — Nome inválido

### Resultado obtido

400 — Nome inválido

### Status

Aprovado

### Evidência

json id="9d0a2m" {   "status": "erro",   "mensagem": "Nome inválido" } 

---

# Resumo dos Resultados

| Total | Aprovados | Reprovados |
|---|---|---|
| 2 | 2 | 0 |

---

# Conclusão

Os testes executados apresentaram comportamento conforme o esperado para o endpoint testado.