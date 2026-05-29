# Wiki ExameCare

Bem-vindo a wiki do projeto ExameCare, um MVP web responsivo para familiares que precisam organizar exames medicos de idosos. Esta pagina centraliza o conteudo do projeto e direciona para as paginas detalhadas de analise de risco, modelagem, casos de teste e rastreabilidade.

## Indice da wiki

| Pagina | Objetivo | Quando usar |
|---|---|---|
| [Analise e Controle de Risco de Produto](Analise-e-Controle-de-Risco) | Apresentar FMEA, modos de falha, priorizacao de riscos e controles baseados em teste. | Para justificar os riscos do produto e os testes de controle. |
| [Modelagem de Casos de Teste](Modelagem) | Explicar as tecnicas de caixa preta usadas: particao de equivalencia, valor de borda, tabela de decisao e transicao de estados. | Para mostrar como os casos foram derivados das regras do sistema. |
| [Modelo de Caso de Teste](Modelo-de-Caso-de-Teste) | Registrar o template e os casos de teste reais, positivos e negativos. | Para executar ou revisar os testes manualmente. |
| [Matriz de Rastreabilidade](Rastreabilidade) | Relacionar requisitos, riscos, testes e evidencias no codigo. | Para comprovar cobertura entre implementacao, riscos e casos de teste. |

As paginas de Relatorio, Modelagem de Teste de Interface e Implementacao nao foram incluidas neste indice, conforme definido para esta entrega.

## Visao geral do produto

O ExameCare e um MVP local, executado no navegador, que ajuda familiares a acompanhar idosos e seus exames medicos. A proposta e reunir cadastro, agenda, historico, lembretes e controles basicos de seguranca em uma interface simples.

### Publico-alvo

- familiares e cuidadores responsaveis por idosos;
- pessoas que precisam controlar exames futuros e realizados;
- usuarios que precisam de lembretes visuais para nao perder compromissos medicos.

### Objetivo do MVP

Permitir validacao rapida dos principais fluxos de uso sem backend, usando armazenamento local do navegador. O foco da entrega e demonstrar comportamento funcional, regras de negocio e planejamento de testes.

## Escopo funcional

O sistema permite:

- criar conta de responsavel com nome, e-mail, senha, confirmacao de senha e consentimento;
- armazenar senha com PBKDF2 + SHA-256 e salt;
- fazer login e logout;
- bloquear temporariamente um usuario existente apos 5 tentativas invalidas de login;
- recuperar senha de forma simulada, com mensagem neutra;
- cadastrar, editar, selecionar e excluir idosos;
- validar data de nascimento obrigatoria, nao futura e nao anterior a 1900;
- cadastrar CPF opcional, com mascara, validacao e bloqueio de duplicidade por usuario;
- agendar exames para um idoso selecionado;
- exigir data futura, tipo de exame, especialidade e local no agendamento;
- editar e cancelar apenas exames agendados com data futura;
- marcar exame agendado como realizado;
- consultar exames pelos filtros Agenda, Historico, Cancelados e Todos;
- exibir lembretes visuais para exames agendados em 1 ou 5 dias;
- registrar auditoria local de criacao, edicao, cancelamento e conclusao de exames;
- alternar alto contraste e manter essa preferencia por usuario.

## Arquivos do projeto

| Arquivo | Papel no projeto |
|---|---|
| `index.html` | Estrutura HTML minima e ponto de montagem da aplicacao. |
| `app.js` | Codigo principal do MVP, contendo estado, renderizacao, validacoes, autenticacao, pacientes, exames, lembretes e auditoria. |
| `styles.css` | Estilos responsivos, tema visual, alto contraste, modais, cards e layout. |
| `README.md` | Instrucoes gerais de execucao e validacao manual do projeto. |
| `Home.md` | Pagina inicial da wiki. |
| `Analise-e-Controle-de-Risco.md` | Analise FMEA e controles de risco. |
| `Modelagem.md` | Modelagem dos testes e tecnicas usadas. |
| `Modelo-de-Caso-de-Teste.md` | Template e casos de teste detalhados. |
| `Rastreabilidade.md` | Matriz de requisitos, riscos, testes e artefatos. |

## Arquitetura atual

| Camada | Descricao |
|---|---|
| Interface | HTML gerado dinamicamente por templates JavaScript em `app.js`. |
| Estilo | CSS puro em `styles.css`, com responsividade e alto contraste. |
| Estado local | Objeto `state` em memoria, carregado e salvo no `localStorage`. |
| Sessao | Objeto `session` salvo no `sessionStorage`. |
| Persistencia | Chave `examecare.state.v1` para dados e `examecare.session.v1` para sessao. |
| Criptografia | Web Crypto API com PBKDF2 + SHA-256, salt aleatorio e 200.000 iteracoes. |
| Auditoria | Array `audit` limitado a 500 entradas recentes. |

### Entidades principais

| Entidade | Campos principais |
|---|---|
| Usuario | `id`, `name`, `email`, `passwordHash`, `passwordSalt`, `consentAt`, `highContrast`, `failedLogins`, `lockedUntil` |
| Idoso | `id`, `userId`, `name`, `birthDate`, `cpf` |
| Exame | `id`, `userId`, `patientId`, `date`, `time`, `type`, `specialty`, `location`, `notes`, `status`, `createdAt`, `updatedAt` |
| Auditoria | `id`, `userId`, `action`, `examId`, `createdAt` |

## Regras de negocio principais

| Area | Regra |
|---|---|
| Cadastro | E-mail nao pode repetir; senha deve ter pelo menos 8 caracteres; confirmacao deve ser igual; consentimento e obrigatorio. |
| Login | Credenciais invalidas geram mensagem neutra; apos 5 falhas para usuario existente, o acesso fica bloqueado por 5 minutos. |
| Sessao | Login cria sessao no `sessionStorage`; logout remove a sessao. |
| Idoso | Nome e nascimento sao obrigatorios; nascimento nao pode ser futuro nem anterior a 1900. |
| CPF | CPF e opcional, mas quando informado deve ser valido e unico para o mesmo usuario. |
| Exame | Data, tipo, especialidade e local sao obrigatorios. |
| Data do exame | A data deve ser futura no momento de salvar um agendamento. |
| Estados de exame | Exames podem estar como `Agendado`, `Realizado` ou `Cancelado`. |
| Edicao/cancelamento | Apenas exame `Agendado` com data futura pode ser editado ou cancelado. |
| Realizacao | Exame `Agendado` pode ser marcado como `Realizado`. |
| Lembretes | Somente exames `Agendado` em 1 ou 5 dias geram aviso visual. |
| Isolamento | Pacientes e exames sao filtrados por `userId`. |

## Requisitos rastreados

| ID | Requisito |
|---|---|
| R1 | Permitir cadastro de responsavel com nome, e-mail, senha, confirmacao e consentimento. |
| R2 | Impedir cadastro com e-mail repetido, senha curta ou confirmacao divergente. |
| R3 | Permitir login/logout e manter sessao no navegador. |
| R4 | Bloquear temporariamente usuario existente apos 5 logins invalidos. |
| R5 | Permitir cadastro, edicao, selecao e exclusao de idoso do usuario logado. |
| R6 | Validar nascimento obrigatorio, nao futuro e nao anterior a 1900. |
| R7 | Validar CPF opcional e impedir CPF duplicado no mesmo usuario. |
| R8 | Permitir agendamento de exame para idoso selecionado. |
| R9 | Validar exame com data futura, tipo, especialidade e local obrigatorios. |
| R10 | Permitir editar/cancelar somente exames agendados com data futura. |
| R11 | Permitir marcar exame agendado como realizado e exibir no Historico. |
| R12 | Permitir filtros Agenda, Historico, Cancelados e Todos. |
| R13 | Exibir lembretes para exames agendados em 1 ou 5 dias. |
| R14 | Registrar auditoria de acoes de exame. |
| R15 | Permitir alto contraste persistido por usuario. |

## Riscos e modos de falha

| ID | Modo de falha | Controle principal |
|---|---|---|
| F1 | Conta criada sem consentimento | Testar cadastro sem marcar o aceite. |
| F2 | Senha fraca ou confirmacao divergente aceita | Testar senha curta e senhas diferentes. |
| F3 | Usuario valido nao consegue entrar | Testar login apos cadastro real. |
| F4 | Tentativas repetidas de login nao bloqueadas | Testar 5 falhas de senha. |
| F5 | Nascimento invalido aceito | Testar data futura e anterior a 1900. |
| F6 | CPF invalido ou duplicado aceito | Testar CPF invalido e repetido. |
| F7 | Exame salvo sem dados obrigatorios ou sem data futura | Testar campos vazios, hoje e ontem. |
| F8 | Exame realizado/cancelado pode ser alterado | Testar bloqueio de edicao e cancelamento. |
| F9 | Exame vencido pode ser editado/cancelado como futuro | Testar exame agendado com data nao futura. |
| F10 | Exame realizado nao aparece no Historico | Testar conclusao e filtro Historico. |
| F11 | Lembrete de 1 ou 5 dias nao aparece | Testar exames para amanha e daqui a 5 dias. |
| F12 | Dados de um usuario aparecem para outro | Testar isolamento entre duas contas. |
| F13 | Auditoria de exame nao registra acoes | Verificar entradas `EXAM_*` no storage. |
| F14 | Alto contraste nao persiste | Recarregar pagina apos alternar contraste. |

## Priorizacao de risco

| Prioridade | Riscos | Justificativa |
|---|---|---|
| Alta | F1, F3, F4, F7, F8, F11 | Afetam consentimento, acesso, seguranca, agenda, historico e lembretes. |
| Media | F2, F5, F6, F12, F13 | Afetam credenciais, qualidade cadastral, isolamento e rastreabilidade. |
| Baixa | F9, F10, F14 | Possuem controles diretos pela interface atual, mas ainda devem ser testados. |

## Estrategia de testes

As tecnicas de caixa preta aplicadas no projeto sao:

- particao de equivalencia;
- analise de valor de borda;
- tabela de decisao;
- transicao de estados.

### Exemplos de modelagem

| Tecnica | Aplicacao no projeto |
|---|---|
| Particao de equivalencia | Senha valida/invalida, CPF valido/invalido, exame com campos completos/incompletos. |
| Valor de borda | Senha com 7 e 8 caracteres, nascimento em 1900-01-01, exame hoje/amanha. |
| Tabela de decisao | Regras de salvamento de exame e permissoes de editar/cancelar/concluir. |
| Transicao de estados | Fluxo `Agendado` para `Realizado` ou `Cancelado`. |

## Casos de teste de aceite

| ID | Caso | Resultado esperado |
|---|---|---|
| T1 | Criar conta com consentimento | Conta criada, dashboard exibido e senha salva com hash/salt. |
| T2 | Login e logout com usuario existente | Sessao criada no login e removida no logout. |
| T3 | Cadastrar idoso com nascimento e CPF valido | Idoso aparece na lista com CPF formatado. |
| T4 | Agendar exame valido para amanha | Exame aparece em Agenda com status `Agendado`. |
| T5 | Marcar exame como realizado | Exame muda para `Realizado` e aparece no Historico. |
| T6 | Exibir lembretes para 1 e 5 dias | Avisos aparecem apenas para amanha e 5 dias. |
| T7 | Editar exame agendado futuro | Dados alterados e auditoria `EXAM_UPDATED`. |
| T8 | Alternar alto contraste | Preferencia visual persistida para o usuario. |
| T9 | Cancelar exame agendado futuro | Exame muda para `Cancelado` e aparece em Cancelados. |

## Casos de teste de controle de falha

| ID | Caso | Resultado esperado |
|---|---|---|
| TF1 | Bloquear cadastro sem consentimento | Usuario nao e criado. |
| TF2 | Bloquear senha com menos de 8 caracteres | Cadastro rejeitado. |
| TF3 | Bloquear confirmacao de senha divergente | Toast informa divergencia. |
| TF4 | Bloquear login apos 5 senhas incorretas | Usuario recebe bloqueio temporario. |
| TF5 | Bloquear nascimento invalido | Data futura/anterior a 1900 e rejeitada. |
| TF6 | Bloquear CPF invalido | CPF invalido nao salva o idoso. |
| TF7 | Bloquear CPF duplicado no mesmo usuario | Sistema informa duplicidade. |
| TF8 | Bloquear exame com data hoje ou passada | Exame nao e salvo. |
| TF9 | Bloquear exame com campos obrigatorios vazios | Sistema impede salvamento. |
| TF10 | Bloquear edicao/cancelamento de exame realizado | Acoes ficam desabilitadas e historico permanece integro. |
| TF11 | Bloquear edicao/conclusao de exame cancelado | Status permanece `Cancelado`. |
| TF12 | Exame agendado vencido nao pode ser editado/cancelado | Editar e Cancelar ficam indisponiveis. |
| TF13 | Nao exibir lembrete fora de 1 ou 5 dias | Exame em 2 dias nao gera aviso. |
| TF14 | Isolar dados entre usuarios | Conta B nao ve dados da conta A. |
| TF15 | Bloquear e-mail repetido | Conta duplicada nao e criada. |
| TF16 | Bloquear idoso sem nome | Idoso nao e salvo. |

## Massa de dados sugerida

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

## Como executar o MVP

Abra o arquivo `index.html` diretamente no navegador.

Tambem e possivel iniciar um servidor local:

```bash
python -m http.server 5173
```

Depois acesse:

```text
http://localhost:5173
```

## Validacao manual recomendada

1. Limpar `localStorage` e `sessionStorage` para iniciar uma execucao sem dados anteriores.
2. Criar uma conta com consentimento.
3. Fazer logout e login novamente.
4. Cadastrar um idoso com nascimento valido e CPF valido.
5. Tentar cadastrar CPF invalido e CPF duplicado.
6. Agendar exame para amanha.
7. Tentar agendar exame para hoje ou ontem.
8. Editar exame agendado futuro.
9. Cancelar exame agendado futuro.
10. Criar outro exame e marcar como realizado.
11. Confirmar que o exame realizado aparece no Historico.
12. Confirmar que exame realizado nao pode ser editado/cancelado.
13. Criar exames para amanha, 5 dias e 2 dias para validar lembretes.
14. Criar uma segunda conta e confirmar isolamento dos dados.
15. Alternar alto contraste e recarregar a pagina.

## Criterios de encerramento

A documentacao e os testes atendem a entrega quando:

- cada requisito possui pelo menos um caso de teste relacionado;
- cada risco possui pelo menos um controle baseado em teste;
- os casos positivos e negativos podem ser executados manualmente;
- os dados usados nos testes existem no comportamento real do sistema;
- os fluxos de exame preservam os estados `Agendado`, `Realizado` e `Cancelado`;
- o historico de exames realizados permanece protegido contra edicao e cancelamento;
- o README permanece sem alteracao nesta entrega.

## Evolucao futura

Como o MVP atual e local, uma versao de producao deve considerar:

- backend com API REST;
- autenticacao com token seguro;
- banco de dados relacional;
- HTTPS;
- recuperacao real de senha;
- notificacoes reais por e-mail, SMS ou push;
- trilha de auditoria persistente no servidor;
- backup e politicas de retencao de dados.

## Fluxo sugerido de leitura

1. Leia esta Home para entender o projeto completo.
2. Acesse [Analise e Controle de Risco de Produto](Analise-e-Controle-de-Risco) para ver a FMEA e os controles.
3. Acesse [Modelagem de Casos de Teste](Modelagem) para entender as tecnicas de derivacao.
4. Acesse [Modelo de Caso de Teste](Modelo-de-Caso-de-Teste) para executar os casos.
5. Acesse [Matriz de Rastreabilidade](Rastreabilidade) para confirmar a cobertura.
