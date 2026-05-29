# Analise e Controle de Risco de Produto

## 1. Base real analisada

Este documento foi preenchido a partir do repositorio Git e do codigo atual do MVP ExameCare.

- Historico Git consultado: `Initial commit`, `Add files via upload`, `Update app.js`, `Update README.md`.
- Arquivos de produto analisados: `index.html`, `app.js`, `styles.css` e `README.md`.
- Arquivos Markdown novos considerados para a entrega: `Analise-e-Controle-de-Risco.md`, `Modelagem.md`, `Modelo-de-Caso-de-Teste.md` e `Rastreabilidade.md`.
- O `README.md` nao foi alterado por solicitacao do usuario.

O produto e um MVP web local, executado pelo navegador, para familiares cadastrarem idosos e controlarem exames medicos. Os dados ficam em `localStorage` (`examecare.state.v1`) e a sessao fica em `sessionStorage` (`examecare.session.v1`). A aplicacao nao usa backend nesta versao.

## 2. Funcoes reais do sistema

| ID | Funcao real | Evidencia no codigo |
|---|---|---|
| FR1 | Criar conta de responsavel com nome, e-mail, senha, confirmacao e consentimento | `registerTemplate`, `handleRegister` |
| FR2 | Autenticar usuario, encerrar sessao e bloquear apos tentativas invalidas | `handleLogin`, `handleLogout`, `failedLogins`, `lockedUntil` |
| FR3 | Armazenar senha com PBKDF2 + SHA-256 e salt | `hashPassword`, `verifyPassword` |
| FR4 | Cadastrar idoso com nome, nascimento e CPF opcional validado | `patientFormTemplate`, `validateBirthDate`, `validateCPF`, `handlePatientSave` |
| FR5 | Impedir CPF duplicado para idosos do mesmo usuario | `handlePatientSave` |
| FR6 | Agendar exame para idoso selecionado com data futura, tipo, especialidade e local | `examFormTemplate`, `handleExamSave`, `isFutureDate` |
| FR7 | Filtrar exames por Agenda, Historico, Cancelados e Todos | `filterButton`, `patientWorkspaceTemplate` |
| FR8 | Editar/cancelar apenas exame agendado com data futura | `getExamPermissions`, `openExamModal`, `cancelExam` |
| FR9 | Marcar exame agendado como realizado e mover para historico | `completeExam` |
| FR10 | Exibir lembretes visuais para exames em 5 dias ou amanha | `getReminders`, `daysUntil` |
| FR11 | Registrar auditoria de criacao, edicao, cancelamento e conclusao de exames | `audit`, `AUDIT_MAX_ENTRIES` |
| FR12 | Alternar modo de alto contraste | `toggleContrast`, `body.high-contrast` |

## 3. Tabela FMEA

Escala usada:

- Severidade (S): 1 baixo impacto, 10 impacto critico.
- Ocorrencia (O): 1 improvavel, 10 muito provavel.
- Deteccao (D): 1 facil detectar, 10 dificil detectar.
- RPN: `S * O * D`.

| ID | Funcao | Modo de falha | Efeito para o usuario/produto | Causa provavel | S | O | D | RPN | Controle recomendado | Testes ligados |
|---|---|---|---|---|---:|---:|---:|---:|---|---|
| F1 | Cadastro de responsavel | Conta criada sem consentimento | Risco de uso sem aceite de armazenamento local de dados de saude | Campo `consent` ignorado ou validacao HTML burlada | 9 | 3 | 4 | 108 | Manter `required`, testar tentativa sem marcar o checkbox e validar que nao ha usuario em `localStorage` | TF1 |
| F2 | Cadastro de responsavel | Senha fraca ou confirmacao divergente aceita | Conta criada com credencial inadequada ou senha diferente da esperada | Falha em `minlength`, `data.password.length` ou comparacao de confirmacao | 8 | 4 | 3 | 96 | Testar senha com menos de 8 caracteres e senha/confirmacao diferentes | TF2, TF3 |
| F3 | Login | Usuario valido nao consegue entrar | Bloqueio do uso do sistema e perda de acesso aos dados locais | Erro em PBKDF2, migracao de senha legada ou gravacao da sessao | 8 | 3 | 5 | 120 | Testar login apos cadastro real e confirmar `sessionStorage` | T2 |
| F4 | Login | Ataque de tentativa repetida nao bloqueado | Aumento de risco de descoberta de senha por tentativa | Contador `failedLogins` nao incrementa ou `lockedUntil` nao e aplicado | 8 | 3 | 5 | 120 | Executar 5 logins invalidos para mesmo e-mail e validar bloqueio temporario | TF4 |
| F5 | Cadastro de idoso | Data de nascimento futura ou antes de 1900 aceita | Cadastro clinico inconsistente | Falha em `validateBirthDate` ou atributos `min`/`max` | 7 | 4 | 3 | 84 | Testar nascimento amanha, ano 1899 e data valida | TF5, T3 |
| F6 | Cadastro de idoso | CPF invalido ou duplicado aceito | Identificacao incorreta do idoso e duplicidade de cadastro | Falha em `validateCPF`, mascara ou verificacao por usuario | 8 | 4 | 3 | 96 | Testar CPF valido, repetido, sequencial e com digito verificador invalido | T3, TF6, TF7 |
| F7 | Agendamento de exame | Exame salvo sem data futura, tipo, especialidade ou local | Agenda inconsistente e risco de perda de compromisso | Falha em `handleExamSave` ou atributos `required` | 9 | 4 | 3 | 108 | Testar campos obrigatorios vazios, data hoje, data ontem e data amanha | T4, TF8, TF9 |
| F8 | Regra de estado | Exame realizado ou cancelado pode ser editado | Historico medico perde confiabilidade | `getExamPermissions` incorreto ou handler nao revalida permissao | 9 | 3 | 4 | 108 | Confirmar exame como realizado e tentar editar/cancelar; repetir para cancelado | TF10, TF11 |
| F9 | Cancelamento | Exame vencido ainda pode ser cancelado como futuro | Estado final incorreto para exame ja vencido | Comparacao de data em `isFutureDate` | 6 | 3 | 4 | 72 | Criar massa com data de hoje/passada no storage e validar botao de cancelar desabilitado | TF12 |
| F10 | Conclusao | Exame agendado nao move para historico | Usuario perde registro de realizacao | Falha em `completeExam`, filtro `Realizado` ou renderizacao | 8 | 3 | 3 | 72 | Marcar exame como realizado e validar status, filtro Historico e auditoria | T5 |
| F11 | Lembretes | Aviso de exame em 5 dias ou amanha nao aparece | Familiar pode esquecer exame proximo | Erro em `daysUntil`, `getReminders` ou renderizacao do aviso | 7 | 4 | 4 | 112 | Agendar exames para amanha, 5 dias e 2 dias; validar apenas os dois primeiros | T6, TF13 |
| F12 | Persistencia local | Dados de um usuario aparecem para outro | Vazamento de dados entre responsaveis no mesmo navegador | Filtro por `userId` ausente em pacientes/exames | 10 | 2 | 5 | 100 | Criar duas contas e confirmar isolamento de pacientes e exames | TF14 |
| F13 | Auditoria | Acoes de exame nao sao registradas | Perda de rastreabilidade de mudancas | Falha em `audit` ou limite do array | 5 | 3 | 5 | 75 | Criar, editar, cancelar e concluir exames validando entradas `EXAM_*` | T7 |
| F14 | Acessibilidade | Alto contraste nao persiste | Usuario com baixa visao perde preferencia de leitura | Campo `highContrast` nao salvo no usuario | 5 | 3 | 3 | 45 | Alternar contraste, recarregar pagina e validar classe `high-contrast` | T8 |

## 4. Priorizacao dos riscos

| Prioridade | Riscos | Justificativa |
|---|---|---|
| Alta | F3, F4, F11, F1, F7, F8 | Afetam acesso, seguranca, consentimento, integridade de agenda/historico e lembretes de exame proximo |
| Media | F6, F12, F2, F5, F13 | Afetam qualidade cadastral, isolamento de dados, senha, data e rastreabilidade |
| Baixa | F9, F10, F14 | Importantes, mas com controles mais diretos na interface atual |

## 5. Controles de risco baseados em teste

| Controle | Risco coberto | Como testar de forma real |
|---|---|---|
| CT1 | F1 | Abrir Cadastro, preencher dados validos, deixar consentimento desmarcado e tentar criar conta. O navegador deve bloquear envio ou o sistema nao deve criar usuario. |
| CT2 | F2 | Testar senha `1234567` e confirmacao divergente. O sistema deve mostrar mensagem e nao gravar usuario. |
| CT3 | F3 | Criar uma conta com senha valida, sair e entrar com a mesma credencial. Deve abrir o dashboard e criar `sessionStorage`. |
| CT4 | F4 | Fazer 5 tentativas com senha incorreta para e-mail existente. A tentativa seguinte deve exibir bloqueio temporario. |
| CT5 | F5 | Tentar salvar idoso com nascimento de amanha e com `1899-12-31`. Deve bloquear; com `1950-05-10` deve salvar. |
| CT6 | F6 | Salvar CPF valido `529.982.247-25`; tentar `111.111.111-11`; tentar repetir o CPF em outro idoso do mesmo usuario. |
| CT7 | F7 | Agendar exame com data de hoje, ontem, sem tipo, sem especialidade ou sem local. Deve bloquear. Com amanha deve salvar. |
| CT8 | F8 | Marcar exame como realizado e verificar que Editar e Cancelar ficam desabilitados; tentar burlar pelo handler deve exibir mensagem. |
| CT9 | F11 | Criar exames para amanha, daqui a 5 dias e daqui a 2 dias. Devem aparecer lembretes apenas para 1 e 5 dias. |
| CT10 | F12 | Criar conta A e conta B. Paciente e exame da conta A nao devem aparecer na conta B. |
| CT11 | F13 | Verificar no `localStorage` se criacao, edicao, cancelamento e realizacao geram registros em `audit`. |
| CT12 | F14 | Alternar alto contraste, recarregar e confirmar persistencia para o mesmo usuario. |

## 6. Criterios de aceite de risco

- Nenhum caso de severidade 8 ou maior pode ser entregue sem pelo menos um teste de controle documentado.
- Fluxos de cadastro, login, paciente e exame devem ter pelo menos um caso positivo e um negativo.
- Historico de exame realizado deve ser imutavel pela interface.
- Dados devem ficar isolados por usuario usando `userId`.
- Lembretes devem aparecer somente para exames com status `Agendado` em 1 ou 5 dias.

## 7. Observacao de escopo

Como o MVP usa armazenamento local, riscos de producao como HTTPS, banco de dados, recuperacao real por e-mail, JWT, backup e envio real de notificacao ficam fora da implementacao atual. Eles devem ser tratados em uma evolucao com backend.
