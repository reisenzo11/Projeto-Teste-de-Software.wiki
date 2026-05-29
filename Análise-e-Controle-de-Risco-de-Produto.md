# Análise e Controle de Risco de Produto

## 1. Base real analisada

Este documento foi preenchido a partir do repositório Git e do código atual do MVP ExameCare.

- Histórico Git consultado: `Initial commit`, `Add files via upload`, `Update app.js`, `Update README.md`.
- Arquivos de produto analisados: `index.html`, `app.js`, `styles.css` e `README.md`.
- Arquivos Markdown novos considerados para a entrega: `Análise-e-Controle-de-Risco.md`, `Modelagem.md`, `Modelo-de-Caso-de-Teste.md` e `Rastreabilidade.md`.

O produto é um MVP web local, executado pelo navegador, para familiares cadastrarem idosos e controlarem exames médicos. Os dados ficam em `localStorage` (`examecare.state.v1`) e a sessão fica em `sessionStorage` (`examecare.session.v1`). A aplicação não usa backend nesta versão.

## 2. Funções reais do sistema

| ID | Função real | Evidencia no código |
|---|---|---|
| FR1 | Criar conta de responsável com nome, e-mail, senha, confirmação e consentimento | `registerTemplate`, `handleRegister` |
| FR2 | Autenticar usuário, encerrar sessão e bloquear após tentativas invalidas | `handleLogin`, `handleLogout`, `failedLogins`, `lockedUntil` |
| FR3 | Armazenar senha com PBKDF2 + SHA-256 e salt | `hashPassword`, `verifyPassword` |
| FR4 | Cadastrar idoso com nome, nascimento e CPF opcional validado | `patientFormTemplate`, `validateBirthDate`, `validateCPF`, `handlePatientSave` |
| FR5 | Impedir CPF duplicado para idosos do mesmo usuário | `handlePatientSave` |
| FR6 | Agendar exame para idoso selecionado com data futura, tipo, especialidade e local | `examFormTemplate`, `handleExamSave`, `isFutureDate` |
| FR7 | Filtrar exames por Agenda, Histórico, Cancelados e Todos | `filterButton`, `patientWorkspaceTemplate` |
| FR8 | Editar/cancelar apenas exame agendado com data futura | `getExamPermissions`, `openExamModal`, `cancelExam` |
| FR9 | Marcar exame agendado como realizado e mover para histórico | `completeExam` |
| FR10 | Exibir lembretes visuais para exames em 5 dias ou amanhã | `getReminders`, `daysUntil` |
| FR11 | Registrar auditoria de criação, edição, cancelamento e conclusão de exames | `audit`, `AUDIT_MAX_ENTRIES` |
| FR12 | Alternar modo de alto contraste | `toggleContrast`, `body.high-contrast` |

## 3. Tabela FMEA

Escala usada:

- Severidade (S): 1 baixo impacto, 10 impacto crítico.
- Ocorrência (O): 1 improvável, 10 muito provável.
- Detecção (D): 1 fácil detectar, 10 difícil detectar.
- RPN: `S * O * D`.

| ID | Função | Modo de falha | Efeito para o usuário/produto | Causa provável | S | O | D | RPN | Controle recomendado | Testes ligados |
|---|---|---|---|---|---:|---:|---:|---:|---|---|
| F1 | Cadastro de responsável | Conta criada sem consentimento | Risco de uso sem aceite de armazenamento local de dados de saúde | Campo `consent` ignorado ou validação HTML burlada | 9 | 3 | 4 | 108 | Manter `required`, testar tentativa sem marcar o checkbox e validar que não ha usuário em `localStorage` | TF1 |
| F2 | Cadastro de responsável | Senha fraca ou confirmação divergente aceita | Conta criada com credencial inadequada ou senha diferente da esperada | Falha em `minlength`, `data.password.length` ou comparação de confirmação | 8 | 4 | 3 | 96 | Testar senha com menos de 8 caracteres e senha/confirmação diferentes | TF2, TF3 |
| F3 | Login | Usuário valido não consegue entrar | Bloqueio do uso do sistema e perda de acesso aos dados locais | Erro em PBKDF2, migração de senha legada ou gravação da sessão | 8 | 3 | 5 | 120 | Testar login após cadastro real e confirmar `sessionStorage` | T2 |
| F4 | Login | Ataque de tentativa repetida não bloqueado | Aumento de risco de descoberta de senha por tentativa | Contador `failedLogins` não incrementa ou `lockedUntil` não é aplicado | 8 | 3 | 5 | 120 | Executar 5 logins inválidos para mesmo e-mail e validar bloqueio temporário | TF4 |
| F5 | Cadastro de idoso | Data de nascimento futura ou antes de 1900 aceita | Cadastro clínico inconsistente | Falha em `validateBirthDate` ou atributos `min`/`max` | 7 | 4 | 3 | 84 | Testar nascimento amanhã, ano 1899 e data válida | TF5, T3 |
| F6 | Cadastro de idoso | CPF invalido ou duplicado aceito | Identificação incorreta do idoso e duplicidade de cadastro | Falha em `validateCPF`, máscara ou verificação por usuário | 8 | 4 | 3 | 96 | Testar CPF válido, repetido, sequencial e com dígito verificador invalido | T3, TF6, TF7 |
| F7 | Agendamento de exame | Exame salvo sem data futura, tipo, especialidade ou local | Agenda inconsistente e risco de perda de compromisso | Falha em `handleExamSave` ou atributos `required` | 9 | 4 | 3 | 108 | Testar campos obrigatórios vazios, data hoje, data ontem e data amanhã | T4, TF8, TF9 |
| F8 | Regra de estado | Exame realizado ou cancelado pode ser editado | Histórico medico perde confiabilidade | `getExamPermissions` incorreto ou handler não revalida permissão | 9 | 3 | 4 | 108 | Confirmar exame como realizado e tentar editar/cancelar; repetir para cancelado | TF10, TF11 |
| F9 | Cancelamento | Exame vencido ainda pode ser cancelado como futuro | Estado final incorreto para exame já vencido | Comparação de data em `isFutureDate` | 6 | 3 | 4 | 72 | Criar massa com data de hoje/passada no storage e validar botão de cancelar desabilitado | TF12 |
| F10 | Conclusão | Exame agendado não move para histórico | Usuário perde registro de realização | Falha em `completeExam`, filtro `Realizado` ou renderização | 8 | 3 | 3 | 72 | Marcar exame como realizado e validar status, filtro Histórico e auditoria | T5 |
| F11 | Lembretes | Aviso de exame em 5 dias ou amanhã não aparece | Familiar pode esquecer exame próximo | Erro em `daysUntil`, `getReminders` ou renderização do aviso | 7 | 4 | 4 | 112 | Agendar exames para amanhã, 5 dias e 2 dias; validar apenas os dois primeiros | T6, TF13 |
| F12 | Persistência local | Dados de um usuário aparecem para outro | Vazamento de dados entre responsáveis no mesmo navegador | Filtro por `userId` ausente em pacientes/exames | 10 | 2 | 5 | 100 | Criar duas contas e confirmar isolamento de pacientes e exames | TF14 |
| F13 | Auditoria | Ações de exame não são registradas | Perda de rastreabilidade de mudanças | Falha em `audit` ou limite do array | 5 | 3 | 5 | 75 | Criar, editar, cancelar e concluir exames validando entradas `EXAM_*` | T7 |
| F14 | Acessibilidade | Alto contraste não persiste | Usuário com baixa visão perde preferência de leitura | Campo `highContrast` não salvo no usuário | 5 | 3 | 3 | 45 | Alternar contraste, recarregar pagina e validar classe `high-contrast` | T8 |

## 4. Priorização dos riscos

| Prioridade | Riscos | Justificativa |
|---|---|---|
| Alta | F3, F4, F11, F1, F7, F8 | Afetam acesso, segurança, consentimento, integridade de agenda/histórico e lembretes de exame próximo |
| Media | F6, F12, F2, F5, F13 | Afetam qualidade cadastral, isolamento de dados, senha, data e rastreabilidade |
| Baixa | F9, F10, F14 | Importantes, mas com controles mais diretos na interface atual |

## 5. Controles de risco baseados em teste

| Controle | Risco coberto | Como testar de forma real |
|---|---|---|
| CT1 | F1 | Abrir Cadastro, preencher dados validos, deixar consentimento desmarcado e tentar criar conta. O navegador deve bloquear envio ou o sistema não deve criar usuário. |
| CT2 | F2 | Testar senha `1234567` e confirmação divergente. O sistema deve mostrar mensagem e não gravar usuário. |
| CT3 | F3 | Criar uma conta com senha válida, sair e entrar com a mesma credencial. Deve abrir o dashboard e criar `sessionStorage`. |
| CT4 | F4 | Fazer 5 tentativas com senha incorreta para e-mail existente. A tentativa seguinte deve exibir bloqueio temporário. |
| CT5 | F5 | Tentar salvar idoso com nascimento de amanhã e com `1899-12-31`. Deve bloquear; com `1950-05-10` deve salvar. |
| CT6 | F6 | Salvar CPF valido `529.982.247-25`; tentar `111.111.111-11`; tentar repetir o CPF em outro idoso do mesmo usuário. |
| CT7 | F7 | Agendar exame com data de hoje, ontem, sem tipo, sem especialidade ou sem local. Deve bloquear. Com amanhã deve salvar. |
| CT8 | F8 | Marcar exame como realizado e verificar que Editar e Cancelar ficam desabilitados; tentar burlar pelo handler deve exibir mensagem. |
| CT9 | F11 | Criar exames para amanhã, daqui a 5 dias e daqui a 2 dias. Devem aparecer lembretes apenas para 1 e 5 dias. |
| CT10 | F12 | Criar conta A e conta B. Paciente e exame da conta A não devem aparecer na conta B. |
| CT11 | F13 | Verificar no `localStorage` se criação, edição, cancelamento e realização geram registros em `audit`. |
| CT12 | F14 | Alternar alto contraste, recarregar e confirmar persistência para o mesmo usuário. |

## 6. Critérios de aceite de risco

- Nenhum caso de severidade 8 ou maior pode ser entregue sem pelo menos um teste de controle documentado.
- Fluxos de cadastro, login, paciente e exame devem ter pelo menos um caso positivo e um negativo.
- Histórico de exame realizado deve ser imutável pela interface.
- Dados devem ficar isolados por usuário usando `userId`.
- Lembretes devem aparecer somente para exames com status `Agendado` em 1 ou 5 dias.

## 7. Observação de escopo

Como o MVP usa armazenamento local, riscos de produção como HTTPS, banco de dados, recuperação real por e-mail, JWT, backup e envio real de notificação ficam fora da implementação atual. Eles devem ser tratados em uma evolução com backend.
