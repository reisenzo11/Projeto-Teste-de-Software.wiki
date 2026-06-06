# Modelagem de Casos de Teste

## 1. Escopo da modelagem

A modelagem cobre o MVP ExameCare implementado em `index.html`, `app.js` e `styles.css`. O sistema roda no navegador, sem backend, usando:

- `localStorage` para usuários, idosos, exames e auditoria.
- `sessionStorage` para sessão autenticada.
- Web Crypto API com PBKDF2 + SHA-256 para senha.
- Regras de negócio em JavaScript puro.

## 2. Requisitos funcionais modelados

| ID | Requisito testável |
|---|---|
| R1 | Permitir cadastro de responsável com nome, e-mail, senha, confirmação de senha e consentimento. |
| R2 | Impedir cadastro com e-mail repetido, senha curta ou confirmação divergente. |
| R3 | Permitir login/logout e manter sessão no navegador. |
| R4 | Bloquear temporariamente usuário existente após 5 logins inválidos. |
| R5 | Permitir cadastro, edição, seleção e exclusão de idoso do usuário logado. |
| R6 | Validar data de nascimento obrigatória, não futura e não anterior a 1900. |
| R7 | Validar CPF opcional e impedir CPF duplicado para o mesmo usuário. |
| R8 | Permitir agendamento de exame apenas para idoso selecionado. |
| R9 | Validar exame com data futura, tipo, especialidade e local obrigatórios. |
| R10 | Permitir editar e cancelar somente exames com status `Agendado` e data futura. |
| R11 | Permitir marcar exame agendado como `Realizado` e exibi-lo no Histórico. |
| R12 | Exibir filtros Agenda, Histórico, Cancelados e Todos. |
| R13 | Exibir lembretes para exames agendados em 1 ou 5 dias. |
| R14 | Registrar auditoria para criação, edição, cancelamento e conclusão de exames. |
| R15 | Permitir alternar alto contraste e persistir preferência do usuário. |

## 3. Técnicas escolhidas

Foram usadas técnicas de caixa preta alinhadas aos dados e regras reais do código:

1. Partição de equivalência.
2. Analise de valor de borda.
3. Tabela de decisão.
4. Transição de estados.

## 4. Partição de equivalência

### 4.1 Cadastro de responsável

| Campo/regra | Classe válida | Classes inválidas | Casos |
|---|---|---|---|
| E-mail | E-mail novo em formato valido | E-mail já cadastrado; formato invalido | T1, TF15 |
| Senha | 8 ou mais caracteres | 0 a 7 caracteres | T1, TF2 |
| Confirmação | Igual a senha | Diferente da senha | T1, TF3 |
| Consentimento | Marcado | Desmarcado | T1, TF1 |

### 4.2 Cadastro de idoso

| Campo/regra | Classe válida | Classes invalidas | Casos |
|---|---|---|---|
| Nome | Texto não vazio | Vazio ou apenas espaços | T3, TF16 |
| Nascimento | Entre 1900-01-01 e hoje | Futuro; anterior a 1900; vazio | T3, TF5 |
| CPF | Vazio ou CPF válido | CPF inválido; sequência repetida; CPF duplicado | T3, TF6, TF7 |

### 4.3 Agendamento de exame

| Campo/regra | Classe válida | Classes inválidas | Casos |
|---|---|---|---|
| Data | Maior que hoje | Hoje; ontem; vazio | T4, TF8, TF9 |
| Tipo | Item da lista `EXAM_TYPES` | Vazio | T4, TF9 |
| Especialidade | Item da lista `MEDICAL_SPECIALTIES` | Vazio | T4, TF9 |
| Local | Texto não vazio | Vazio ou apenas espaços | T4, TF9 |

## 5. Analise de valor de borda

### 5.1 Senha

A senha deve possuir no mínimo 8 caracteres.

| Valor | Descrição | Esperado | Caso |
|---|---|---|---|
| Campo vazio | Nenhum caractere informado | Rejeitar | TF1 |
| 1 caractere | Muito abaixo do mínimo | Rejeitar | TF2 |
| 7 caracteres | Abaixo do limite mínimo | Rejeitar | TF3 |
| 8 caracteres | Limite mínimo aceito | Aceitar | T1 |
| 9 caracteres | Acima do limite mínimo | Aceitar | T2 |
| 20 caracteres | Valor alto válido | Aceitar | T3 |
| 50 caracteres | Limite muito grande | Aceitar | T4 |
| Caracteres especiais | Senha com símbolos | Aceitar | T5 |
| Letras e números | Senha alfanumérica | Aceitar | T6 |

### 5.2 Data de nascimento

A data de nascimento deve estar entre 1900-01-01 e a data atual.

| Valor | Descrição | Esperado | Caso |
|---|---|---|---|
| 1899-12-31 | Data abaixo do limite mínimo | Rejeitar | TF1 |
| 1900-01-01 | Limite mínimo aceito | Aceitar | T1 |
| Hoje | Data atual válida | Aceitar | T2 |
| Amanhã | Data futura inválida | Rejeitar | TF2 |
| Campo vazio | Nenhuma data informada | Rejeitar | TF3 |
| 2000-05-10 | Data válida intermediária | Aceitar | T3 |
| 2100-01-01 | Data muito futura | Rejeitar | TF4 |

### 5.3 Data de exame

A data do exame deve ser futura.

| Valor | Descrição | Esperado | Caso |
|---|---|---|---|
| Ontem | Data anterior à atual | Rejeitar | TF1 |
| Hoje | Data atual inválida | Rejeitar | TF2 |
| Amanhã | Limite mínimo válido | Aceitar | T1 |
| Daqui a 5 dias | Data válida com lembrete | Aceitar e gerar lembrete | T2 |
| Campo vazio | Nenhuma data informada | Rejeitar | TF3 |
| Daqui a 30 dias | Data futura válida | Aceitar | T3 |
| Daqui a 1 ano | Data muito futura | Aceitar | T4 |

### 5.4 Tentativas de login

### Regra:
Após 5 tentativas inválidas, a conta deve ser bloqueada por 5 minutos.

| Valor | Descrição | Esperado | Caso |
|---|---|---|---|
| Campo vazio | Login não informado | Rejeitar tentativa | TF1 |
| 1 a 4 falhas | Tentativas inválidas | Exibir mensagem de credenciais inválidas | TF2 |
| 5 falhas | Limite atingido | Bloquear conta por 5 minutos | TF3 |
| Login durante bloqueio | Tentativa antes do desbloqueio | Exibir mensagem de bloqueio | TF4 |
| Login após 5 minutos | Bloqueio expirado | Permitir nova tentativa | T1 |
| Login correto | Credenciais válidas | Permitir acesso | T2 |

## 6. Tabela de decisão: salvar exame

| Regra | Idoso selecionado | Data futura | Tipo informado | Especialidade informada | Local informado | Exame existente editável | Resultado |
|---|---|---|---|---|---|---|---|
| D1 | Sim | Sim | Sim | Sim | Sim | Sim ou novo | Salvar exame como `Agendado` |
| D2 | Não | - | - | - | - | - | Bloquear abertura do modal de exame |
| D3 | Sim | Não | Sim | Sim | Sim | Sim ou novo | Bloquear com mensagem de data futura |
| D4 | Sim | Sim | Não | Sim | Sim | Sim ou novo | Bloquear campos obrigatórios |
| D5 | Sim | Sim | Sim | Não | Sim | Sim ou novo | Bloquear campos obrigatórios |
| D6 | Sim | Sim | Sim | Sim | Não | Sim ou novo | Bloquear campos obrigatórios |
| D7 | Sim | Sim | Sim | Sim | Sim | Não | Bloquear edição de realizado/cancelado |

## 7. Tabela de decisão: permissões por estado de exame

A função `getExamPermissions` e a fonte de verdade para permissões.

| Status | Data futura | Editar | Cancelar | Marcar realizado | Alerta de vencido |
|---|---|---|---|---|---|
| Agendado | Sim | Sim | Sim | Sim | Não |
| Agendado | Não | Não | Não | Sim | Sim |
| Realizado | Sim ou Não | Não | Não | Não | Não |
| Cancelado | Sim ou Não | Não | Não | Não | Não |

## 8. Transição de estados de exame

Estados reais: `Agendado`, `Realizado`, `Cancelado`.

| Estado inicial | Ação | Condição | Estado final | Caso |
|---|---|---|---|---|
| Novo | Salvar exame valido | Data futura e campos obrigatórios | Exame marcado com sucesso| T4 |
| Agendado | Editar | Data futura | Exame marcado com sucesso | T7 |
| Agendado | Cancelar | Data futura e confirmação | Exame cancelado pelo usuário | T9 |
| Agendado | Marcar realizado | Confirmação | Exame concluído com sucesso | T5 |
| Agendado vencido | Marcar realizado | Confirmação | Exame concluído com sucesso | TF12 |
| Realizado | Editar ou cancelar | Qualquer data | O exame continua concluído | TF10 |
| Cancelado | Editar ou concluir | Qualquer data | O exame continua cancelado | TF11 |

## 9. Massa de dados sugerida

| Entidade | Campo | Valor |
|---|---|---|
| Usuário A | Nome | Ana Responsável |
| Usuário A | E-mail | ana.teste@example.com |
| Usuário A | Senha | senha1234 |
| Usuário B | Nome | Bruno Responsável |
| Usuário B | E-mail | bruno.teste@example.com |
| Usuário B | Senha | senha1234 |
| Idoso 1 | Nome | Maria Oliveira |
| Idoso 1 | Nascimento | 1950-05-10 |
| Idoso 1 | CPF valido | 529.982.247-25 |
| Idoso 2 | Nome | Jose Santos |
| Idoso 2 | Nascimento | 1942-11-03 |
| Exame 1 | Tipo | Hemograma completo |
| Exame 1 | Especialidade | Clinica medica |
| Exame 1 | Local | Laboratório Central |
| Exame 2 | Tipo | Eletrocardiograma |
| Exame 2 | Especialidade | Cardiologia |
| Exame 2 | Local | Clínica Vida |

## 10. Casos derivados por técnica

| Tecnica | Casos positivos | Casos negativos |
|---|---|---|
| Partição de equivalência | T1, T3, T4 | TF1, TF2, TF3, TF6, TF7, TF9 |
| Valor de borda | T1, T3, T4, T6 | TF2, TF4, TF5, TF8 |
| Tabela de decisão | T4, T5, T7, T9 | TF8, TF9, TF10, TF11 |
| Transição de estados | T4, T5, T7, T9 | TF10, TF11, TF12 |

## 11. Critério de cobertura

A suíte proposta cobre:

- Cadastro e autenticação.
- Validações de paciente.
- Validações de exame.
- Regras de estado.
- Lembretes.
- Auditoria.
- Isolamento por usuário.
- Acessibilidade por alto contraste
