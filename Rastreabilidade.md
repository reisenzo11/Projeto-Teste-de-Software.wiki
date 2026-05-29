# Matriz de Rastreabilidade

## 1. Origem da rastreabilidade

Esta matriz foi montada a partir da analise do Git e do codigo real do ExameCare.

- Produto: MVP web local para organizacao de exames medicos de idosos.
- Entrada principal: `app.js`.
- Interface: `index.html` e `styles.css`.
- Persistencia: `localStorage` e `sessionStorage`.
- README: consultado, mas nao alterado.

## 2. Requisitos

| ID | Requisito | Evidencia no codigo |
|---|---|---|
| R1 | Permitir cadastro de responsavel com nome, e-mail, senha, confirmacao e consentimento | `registerTemplate`, `handleRegister` |
| R2 | Impedir cadastro com e-mail repetido, senha curta ou confirmacao divergente | `handleRegister` |
| R3 | Permitir login/logout e manter sessao no navegador | `handleLogin`, `handleLogout`, `saveSession` |
| R4 | Bloquear temporariamente usuario existente apos 5 logins invalidos | `failedLogins`, `lockedUntil`, `handleLogin` |
| R5 | Permitir cadastro, edicao, selecao e exclusao de idoso do usuario logado | `handlePatientSave`, `deletePatient`, `getPatients` |
| R6 | Validar nascimento obrigatorio, nao futuro e nao anterior a 1900 | `validateBirthDate`, `MIN_BIRTH_YEAR` |
| R7 | Validar CPF opcional e impedir CPF duplicado no mesmo usuario | `validateCPF`, `formatCPF`, `handlePatientSave` |
| R8 | Permitir agendamento de exame para idoso selecionado | `openExamModal`, `handleExamSave` |
| R9 | Validar exame com data futura, tipo, especialidade e local obrigatorios | `handleExamSave`, `isFutureDate` |
| R10 | Permitir editar/cancelar somente exames agendados com data futura | `getExamPermissions`, `cancelExam` |
| R11 | Permitir marcar exame agendado como realizado e exibir no Historico | `completeExam`, `patientWorkspaceTemplate` |
| R12 | Permitir filtros Agenda, Historico, Cancelados e Todos | `filterButton`, `ui.examFilter` |
| R13 | Exibir lembretes para exames agendados em 1 ou 5 dias | `getReminders`, `daysUntil` |
| R14 | Registrar auditoria de acoes de exame | `audit`, `AUDIT_MAX_ENTRIES` |
| R15 | Permitir alto contraste persistido por usuario | `toggleContrast`, `highContrast` |

## 3. Modos de falha

| ID | Modo de falha | Risco principal |
|---|---|---|
| F1 | Conta criada sem consentimento | Conformidade e transparencia de uso de dados |
| F2 | Senha fraca ou confirmacao divergente aceita | Credencial inadequada |
| F3 | Usuario valido nao consegue entrar | Bloqueio indevido de acesso |
| F4 | Tentativas repetidas de login nao bloqueadas | Ataque por tentativa de senha |
| F5 | Nascimento invalido aceito | Cadastro clinico inconsistente |
| F6 | CPF invalido ou duplicado aceito | Identificacao incorreta |
| F7 | Exame salvo sem dados obrigatorios ou sem data futura | Agenda inconsistente |
| F8 | Exame realizado/cancelado pode ser alterado | Historico sem integridade |
| F9 | Exame vencido pode ser editado/cancelado como futuro | Estado incorreto |
| F10 | Exame realizado nao aparece no Historico | Perda de rastreio de realizacao |
| F11 | Lembrete de 1 ou 5 dias nao aparece | Perda de aviso de exame proximo |
| F12 | Dados de um usuario aparecem para outro | Vazamento entre contas locais |
| F13 | Auditoria de exame nao registra acoes | Perda de rastreabilidade |
| F14 | Alto contraste nao persiste | Falha de acessibilidade |

## 4. Casos de teste

| ID | Tipo | Titulo | Status sugerido |
|---|---|---|---|
| T1 | Aceite | Criar conta com consentimento | Pronto para executar |
| T2 | Aceite | Login e logout com usuario existente | Pronto para executar |
| T3 | Aceite | Cadastrar idoso com nascimento e CPF valido | Pronto para executar |
| T4 | Aceite | Agendar exame valido para amanha | Pronto para executar |
| T5 | Aceite | Marcar exame como realizado | Pronto para executar |
| T6 | Aceite | Exibir lembretes para 1 e 5 dias | Pronto para executar |
| T7 | Aceite | Editar exame agendado futuro | Pronto para executar |
| T8 | Aceite | Alternar alto contraste | Pronto para executar |
| T9 | Aceite | Cancelar exame agendado futuro | Pronto para executar |
| TF1 | Controle de falha | Bloquear cadastro sem consentimento | Pronto para executar |
| TF2 | Controle de falha | Bloquear senha com menos de 8 caracteres | Pronto para executar |
| TF3 | Controle de falha | Bloquear confirmacao de senha divergente | Pronto para executar |
| TF4 | Controle de falha | Bloquear login apos 5 senhas incorretas | Pronto para executar |
| TF5 | Controle de falha | Bloquear nascimento invalido | Pronto para executar |
| TF6 | Controle de falha | Bloquear CPF invalido | Pronto para executar |
| TF7 | Controle de falha | Bloquear CPF duplicado no mesmo usuario | Pronto para executar |
| TF8 | Controle de falha | Bloquear exame com data hoje ou passada | Pronto para executar |
| TF9 | Controle de falha | Bloquear exame com campos obrigatorios vazios | Pronto para executar |
| TF10 | Controle de falha | Bloquear edicao/cancelamento de exame realizado | Pronto para executar |
| TF11 | Controle de falha | Bloquear edicao/conclusao de exame cancelado | Pronto para executar |
| TF12 | Controle de falha | Exame agendado vencido nao pode ser editado/cancelado | Pronto para executar |
| TF13 | Controle de falha | Nao exibir lembrete fora de 1 ou 5 dias | Pronto para executar |
| TF14 | Controle de falha | Isolar dados entre usuarios | Pronto para executar |
| TF15 | Controle de falha | Bloquear e-mail repetido | Pronto para executar |
| TF16 | Controle de falha | Bloquear idoso sem nome | Pronto para executar |

## 5. Matriz requisito x teste

Legenda: `X` cobre diretamente.

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | R11 | R12 | R13 | R14 | R15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| T1 | X | X | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T2 | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - |
| T3 | - | - | - | - | X | X | X | - | - | - | - | - | - | - | - |
| T4 | - | - | - | - | - | - | - | X | X | - | - | X | - | X | - |
| T5 | - | - | - | - | - | - | - | - | - | X | X | X | - | X | - |
| T6 | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - |
| T7 | - | - | - | - | - | - | - | - | - | X | - | - | - | X | - |
| T8 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X |
| T9 | - | - | - | - | - | - | - | - | - | X | - | X | - | X | - |
| TF1 | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF2 | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF3 | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF4 | - | - | X | X | - | - | - | - | - | - | - | - | - | - | - |
| TF5 | - | - | - | - | X | X | - | - | - | - | - | - | - | - | - |
| TF6 | - | - | - | - | X | - | X | - | - | - | - | - | - | - | - |
| TF7 | - | - | - | - | X | - | X | - | - | - | - | - | - | - | - |
| TF8 | - | - | - | - | - | - | - | X | X | - | - | - | - | - | - |
| TF9 | - | - | - | - | - | - | - | X | X | - | - | - | - | - | - |
| TF10 | - | - | - | - | - | - | - | - | - | X | X | - | - | - | - |
| TF11 | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - |
| TF12 | - | - | - | - | - | - | - | - | - | X | X | - | - | - | - |
| TF13 | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - |
| TF14 | - | - | X | - | X | - | - | X | - | - | - | - | - | - | - |
| TF15 | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF16 | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - |

## 6. Matriz risco x teste

| Risco | Testes que controlam |
|---|---|
| F1 | TF1, T1 |
| F2 | TF2, TF3, T1 |
| F3 | T2 |
| F4 | TF4 |
| F5 | TF5, T3 |
| F6 | TF6, TF7, T3 |
| F7 | TF8, TF9, T4 |
| F8 | TF10, TF11, T5, T9 |
| F9 | TF12 |
| F10 | T5 |
| F11 | T6, TF13 |
| F12 | TF14 |
| F13 | T4, T5, T7, T9 |
| F14 | T8 |

## 7. Matriz teste x artefato

| Teste | Codigo principal | Tela/componente |
|---|---|---|
| T1, TF1, TF2, TF3, TF15 | `handleRegister` | Cadastro |
| T2, TF4 | `handleLogin`, `handleLogout` | Login/topbar |
| T3, TF5, TF6, TF7, TF16 | `handlePatientSave`, `validateBirthDate`, `validateCPF` | Modal de idoso |
| T4, TF8, TF9 | `handleExamSave`, `examFormTemplate` | Modal de exame |
| T5, TF10, TF12 | `completeExam`, `getExamPermissions` | Card de exame/Historico |
| T6, TF13 | `getReminders`, `daysUntil` | Faixa de lembretes |
| T7 | `handleExamSave`, `audit` | Edicao de exame |
| T8 | `toggleContrast` | Topbar/tema |
| T9, TF11 | `cancelExam`, `getExamPermissions` | Card de exame/Cancelados |
| TF14 | `getPatients`, `getPatientExams`, filtros por `userId` | Dashboard |

## 8. Criterio de encerramento

A entrega dos documentos pode ser considerada rastreavel quando:

- Cada requisito tem pelo menos um caso de teste.
- Cada risco tem pelo menos um controle por teste.
- Os casos usam dados existentes nas listas reais do sistema.
- Os fluxos positivos e negativos podem ser executados manualmente no navegador.
- O README permanece sem alteracao.
