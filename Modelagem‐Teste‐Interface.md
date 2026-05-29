# Modelagem de Teste de Interface de Usuário

## Técnica Utilizada

Particionamento de Equivalência

---

# Tela Testada

Tela de Login do Sistema

---

# Partições de Equivalência — Campo Email

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Email inválido | Email sem @ ou formato incorreto | Mensagem de erro |
| P2 | Campo vazio | Campo email não preenchido | Campo obrigatório |
| P3 | Email válido | Email em formato correto | Login permitido |

---

# Casos de Teste

## CT01 — Email inválido

### Entrada

text id="x4w91c" usuarioemail.com 

### Resultado esperado

Mensagem: “Email inválido”

---

## CT02 — Campo vazio

### Entrada

Campo email vazio

### Resultado esperado

Mensagem: “Campo obrigatório”

---

## CT03 — Email válido

### Entrada

text id="o7n2zs" usuario@email.com 

### Resultado esperado

Usuário autorizado a prosseguir no login