<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório de Execução de Testes — API de Cadastro</h1><h2>Endpoint testado</h2><p>POST /cadastro</p><hr><h1>Ambiente de testes</h1>
Item | Descrição
-- | --
Ferramenta | Postman
Ambiente | Localhost
Base URL | http://localhost:8080
Data de execução | 29/05/2026

<hr><h1>Conclusão</h1><p>Os testes executados apresentaram conformidade com o comportamento esperado do endpoint da API.</p></body></html><!--EndFragment-->
</body>
</html># Relatório de Execução de Testes — API de Cadastro

## Endpoint testado

POST /cadastro

---

# Ambiente de testes

| Item             | Descrição             |
| ---------------- | --------------------- |
| Ferramenta       | Postman               |
| Ambiente         | Localhost             |
| Base URL         | http://localhost:8080/ |
| Data de execução | 29/05/2026            |

---

# Casos de Teste e Evidências

## CT01 — Cadastro com dados válidos

### Resultado esperado

201 — Registrado com sucesso

### Resultado obtido

201 — Registrado com sucesso

### Status

Aprovado

### Evidência

```json id="p4m8zk"
{
  "status": "sucesso",
  "mensagem": "Registrado com sucesso"
}
```

---

## CT02 — Email inválido

### Resultado esperado

400 — Email inválido

### Resultado obtido

400 — Email inválido

### Status

Aprovado

### Evidência

```json id="x7n2la"
{
  "status": "erro",
  "mensagem": "Email inválido"
}
```

---

## CT03 — Data inválida

### Resultado esperado

400 — Data de nascimento inválida

### Resultado obtido

400 — Data de nascimento inválida

### Status

Aprovado

### Evidência

```json id="m5v1qe"
{
  "status": "erro",
  "mensagem": "Data de nascimento inválida"
}
```

---

# Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3               | 3         | 0          |

---

# Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint da API.