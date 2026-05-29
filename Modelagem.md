# Modelagem de Casos de Teste

## 1. Escopo da modelagem

A modelagem cobre o MVP ExameCare implementado em `index.html`, `app.js` e `styles.css`. O sistema roda no navegador, sem backend, usando:

- `localStorage` para usuarios, idosos, exames e auditoria.
- `sessionStorage` para sessao autenticada.
- Web Crypto API com PBKDF2 + SHA-256 para senha.
- Regras de negocio em JavaScript puro.

## 2. Requisitos funcionais modelados

| ID | Requisito testavel |
|---|---|
| R1 | Permitir cadastro de responsavel com nome, e-mail, senha, confirmacao de senha e consentimento. |
| R2 | Impedir cadastro com e-mail repetido, senha curta ou confirmacao divergente. |
| R3 | Permitir login/logout e manter sessao no navegador. |
| R4 | Bloquear temporariamente usuario existente apos 5 logins invalidos. |
| R5 | Permitir cadastro, edicao, selecao e exclusao de idoso do usuario logado. |
| R6 | Validar data de nascimento obrigatoria, nao futura e nao anterior a 1900. |
| R7 | Validar CPF opcional e impedir CPF duplicado para o mesmo usuario. |
| R8 | Permitir agendamento de exame apenas para idoso selecionado. |
| R9 | Validar exame com data futura, tipo, especialidade e local obrigatorios. |
| R10 | Permitir editar e cancelar somente exames com status `Agendado` e data futura. |
| R11 | Permitir marcar exame agendado como `Realizado` e exibi-lo no Historico. |
| R12 | Exibir filtros Agenda, Historico, Cancelados e Todos. |
| R13 | Exibir lembretes para exames agendados em 1 ou 5 dias. |
| R14 | Registrar auditoria para criacao, edicao, cancelamento e conclusao de exames. |
| R15 | Permitir alternar alto contraste e persistir preferencia do usuario. |

## 3. Tecnicas escolhidas

Foram usadas tecnicas de caixa preta alinhadas aos dados e regras reais do codigo:

1. Particao de equivalencia.
2. Analise de valor de borda.
3. Tabela de decisao.
4. Transicao de estados.

## 4. Particao de equivalencia

### 4.1 Cadastro de responsavel

| Campo/regra | Classe valida | Classes invalidas | Casos |
|---|---|---|---|
| E-mail | E-mail novo em formato valido | E-mail ja cadastrado; formato invalido | T1, TF15 |
| Senha | 8 ou mais caracteres | 0 a 7 caracteres | T1, TF2 |
| Confirmacao | Igual a senha | Diferente da senha | T1, TF3 |
| Consentimento | Marcado | Desmarcado | T1, TF1 |

### 4.2 Cadastro de idoso

| Campo/regra | Classe valida | Classes invalidas | Casos |
|---|---|---|---|
| Nome | Texto nao vazio | Vazio ou apenas espacos | T3, TF16 |
| Nascimento | Entre 1900-01-01 e hoje | Futuro; anterior a 1900; vazio | T3, TF5 |
| CPF | Vazio ou CPF valido | CPF invalido; sequencia repetida; CPF duplicado | T3, TF6, TF7 |

### 4.3 Agendamento de exame

| Campo/regra | Classe valida | Classes invalidas | Casos |
|---|---|---|---|
| Data | Maior que hoje | Hoje; ontem; vazio | T4, TF8, TF9 |
| Tipo | Item da lista `EXAM_TYPES` | Vazio | T4, TF9 |
| Especialidade | Item da lista `MEDICAL_SPECIALTIES` | Vazio | T4, TF9 |
| Local | Texto nao vazio | Vazio ou apenas espacos | T4, TF9 |

## 5. Analise de valor de borda

### 5.1 Senha

| Valor | Esperado | Caso |
|---|---|---|
| 7 caracteres | Rejeitar | TF2 |
| 8 caracteres | Aceitar | T1 |
| 9 caracteres | Aceitar | T1 |

### 5.2 Data de nascimento

| Valor | Esperado | Caso |
|---|---|---|
| 1899-12-31 | Rejeitar | TF5 |
| 1900-01-01 | Aceitar | T3 |
| Hoje | Aceitar | T3 |
| Amanha | Rejeitar | TF5 |

### 5.3 Data de exame

| Valor | Esperado | Caso |
|---|---|---|
| Ontem | Rejeitar | TF8 |
| Hoje | Rejeitar | TF8 |
| Amanha | Aceitar | T4 |
| Daqui a 5 dias | Aceitar e gerar lembrete | T6 |

### 5.4 Tentativas de login

| Valor | Esperado | Caso |
|---|---|---|
| 1 a 4 falhas | Mensagem de credenciais invalidas, sem bloqueio | TF4 |
| 5 falhas | Definir `lockedUntil` por 5 minutos | TF4 |
| Login durante bloqueio | Mensagem de bloqueio temporario | TF4 |

## 6. Tabela de decisao: salvar exame

| Regra | Idoso selecionado | Data futura | Tipo informado | Especialidade informada | Local informado | Exame existente editavel | Resultado |
|---|---|---|---|---|---|---|---|
| D1 | Sim | Sim | Sim | Sim | Sim | Sim ou novo | Salvar exame como `Agendado` |
| D2 | Nao | - | - | - | - | - | Bloquear abertura do modal de exame |
| D3 | Sim | Nao | Sim | Sim | Sim | Sim ou novo | Bloquear com mensagem de data futura |
| D4 | Sim | Sim | Nao | Sim | Sim | Sim ou novo | Bloquear campos obrigatorios |
| D5 | Sim | Sim | Sim | Nao | Sim | Sim ou novo | Bloquear campos obrigatorios |
| D6 | Sim | Sim | Sim | Sim | Nao | Sim ou novo | Bloquear campos obrigatorios |
| D7 | Sim | Sim | Sim | Sim | Sim | Nao | Bloquear edicao de realizado/cancelado |

## 7. Tabela de decisao: permissoes por estado de exame

A funcao `getExamPermissions` e a fonte de verdade para permissoes.

| Status | Data futura | Editar | Cancelar | Marcar realizado | Alerta de vencido |
|---|---|---|---|---|---|
| Agendado | Sim | Sim | Sim | Sim | Nao |
| Agendado | Nao | Nao | Nao | Sim | Sim |
| Realizado | Sim ou Nao | Nao | Nao | Nao | Nao |
| Cancelado | Sim ou Nao | Nao | Nao | Nao | Nao |

## 8. Transicao de estados de exame

Estados reais: `Agendado`, `Realizado`, `Cancelado`.

| Estado inicial | Acao | Condicao | Estado final | Caso |
|---|---|---|---|---|
| Novo | Salvar exame valido | Data futura e campos obrigatorios | Agendado | T4 |
| Agendado | Editar | Data futura | Agendado | T7 |
| Agendado | Cancelar | Data futura e confirmacao | Cancelado | T9 |
| Agendado | Marcar realizado | Confirmacao | Realizado | T5 |
| Agendado vencido | Marcar realizado | Confirmacao | Realizado | TF12 |
| Realizado | Editar ou cancelar | Qualquer data | Permanece Realizado | TF10 |
| Cancelado | Editar ou concluir | Qualquer data | Permanece Cancelado | TF11 |

## 9. Massa de dados sugerida

| Entidade | Campo | Valor |
|---|---|---|
| Usuario A | Nome | Ana Responsavel |
| Usuario A | E-mail | ana.teste@example.com |
| Usuario A | Senha | senha1234 |
| Usuario B | Nome | Bruno Responsavel |
| Usuario B | E-mail | bruno.teste@example.com |
| Usuario B | Senha | senha1234 |
| Idoso 1 | Nome | Maria Oliveira |
| Idoso 1 | Nascimento | 1950-05-10 |
| Idoso 1 | CPF valido | 529.982.247-25 |
| Idoso 2 | Nome | Jose Santos |
| Idoso 2 | Nascimento | 1942-11-03 |
| Exame 1 | Tipo | Hemograma completo |
| Exame 1 | Especialidade | Clinica medica |
| Exame 1 | Local | Laboratorio Central |
| Exame 2 | Tipo | Eletrocardiograma |
| Exame 2 | Especialidade | Cardiologia |
| Exame 2 | Local | Clinica Vida |

## 10. Casos derivados por tecnica

| Tecnica | Casos positivos | Casos negativos |
|---|---|---|
| Particao de equivalencia | T1, T3, T4 | TF1, TF2, TF3, TF6, TF7, TF9 |
| Valor de borda | T1, T3, T4, T6 | TF2, TF4, TF5, TF8 |
| Tabela de decisao | T4, T5, T7, T9 | TF8, TF9, TF10, TF11 |
| Transicao de estados | T4, T5, T7, T9 | TF10, TF11, TF12 |

## 11. Criterio de cobertura

A suite proposta cobre:

- Cadastro e autenticacao.
- Validacoes de paciente.
- Validacoes de exame.
- Regras de estado.
- Lembretes.
- Auditoria.
- Isolamento por usuario.
- Acessibilidade por alto contraste.
