# Wiki ExameCare

Bem-vindo a wiki do projeto ExameCare, um MVP web responsivo para familiares que precisam organizar exames médicos de idosos. Esta página centraliza o conteúdo do projeto e direciona para as páginas detalhadas de análise de risco, modelagem, casos de teste e rastreabilidade.

## Indice da wiki

| Página | Objetivo | Quando usar |
|---|---|---|
| [Análise e Controle de Risco de Produto](Análise-e-Controle-de-Risco) | Apresentar FMEA, modos de falha, priorização de riscos e controles baseados em teste. | Para justificar os riscos do produto e os testes de controle. |
| [Modelagem de Casos de Teste](Modelagem) | Explicar as técnicas de caixa preta usadas: partição de equivalência, valor de borda, tabela de decisão e transição de estados. | Para mostrar como os casos foram derivados das regras do sistema. |
| [Modelo de Caso de Teste](Modelo-de-Caso-de-Teste) | Registrar o template e os casos de teste reais, positivos e negativos. | Para executar ou revisar os testes manualmente. |
| [Matriz de Rastreabilidade](Rastreabilidade) | Relacionar requisitos, riscos, testes e evidências no código. | Para comprovar cobertura entre implementação, riscos e casos de teste. |


## Visao geral do produto

O ExameCare é um MVP local, executado no navegador, que ajuda familiares a acompanhar idosos e seus exames médicos. A proposta é reunir cadastro, agenda, histórico, lembretes e controles básicos de segurança em uma interface simples.

### Público-alvo

- familiares e cuidadores responsáveis por idosos;
- pessoas que precisam controlar exames futuros e realizados;
- usuários que precisam de lembretes visuais para não perder compromissos médicos.

### Objetivo do MVP

Permitir validação rápida dos principais fluxos de uso sem backend, usando armazenamento local do navegador. O foco da entrega é demonstrar comportamento funcional, regras de negócio e planejamento de testes.

## Escopo funcional

O sistema permite:

- criar conta de responsável com nome, e-mail, senha, confirmação de senha e consentimento;
- armazenar senha com PBKDF2 + SHA-256 e salt;
- fazer login e logout;
- bloquear temporariamente um usuário existente após 5 tentativas invalidas de login;
- recuperar senha de forma simulada, com mensagem neutra;
- cadastrar, editar, selecionar e excluir idosos;
- validar data de nascimento obrigatória, não futura e não anterior a 1900;
- cadastrar CPF opcional, com máscara, validação e bloqueio de duplicidade por usuário;
- agendar exames para um idoso selecionado;
- exigir data futura, tipo de exame, especialidade e local no agendamento;
- editar e cancelar apenas exames agendados com data futura;
- marcar exame agendado como realizado;
- consultar exames pelos filtros Agenda, Histórico, Cancelados e Todos;
- exibir lembretes visuais para exames agendados em 1 ou 5 dias;
- registrar auditoria local de criação, edição, cancelamento e conclusão de exames;
- alternar alto contraste e manter essa prefereêcia por usuário.

## Arquivos do projeto

| Arquivo | Papel no projeto |
|---|---|
| `index.html` | Estrutura HTML mínima e ponto de montagem da aplicação. |
| `app.js` | Código principal do MVP, contendo estado, renderização, validações, autenticação, pacientes, exames, lembretes e auditoria. |
| `styles.css` | Estilos responsivos, tema visual, alto contraste, modais, cards e layout. |
| `README.md` | Instruções gerais de execução e validação manual do projeto. |
| `Home.md` | Página inicial da wiki. |
| `Análise-e-Controle-de-Risco.md` | Análise FMEA e controles de risco. |
| `Modelagem.md` | Modelagem dos testes e técnicas usadas. |
| `Modelo-de-Caso-de-Teste.md` | Template e casos de teste detalhados. |
| `Rastreabilidade.md` | Matriz de requisitos, riscos, testes e artefatos. |

## Arquitetura atual

| Camada | Descrição |
|---|---|
| Interface | HTML gerado dinamicamente por templates JavaScript em `app.js`. |
| Estilo | CSS puro em `styles.css`, com responsividade e alto contraste. |
| Estado local | Objeto `state` em memória, carregado e salvo no `localStorage`. |
| Sessão | Objeto `session` salvo no `sessionStorage`. |
| Persistência | Chave `examecare.state.v1` para dados e `examecare.session.v1` para sessão. |
| Criptografia | Web Crypto API com PBKDF2 + SHA-256, salt aleatório e 200.000 iterações. |
| Auditoria | Array `audit` limitado a 500 entradas recentes. |

### Entidades principais

| Entidade | Campos principais |
|---|---|
| Usuário | `id`, `name`, `email`, `passwordHash`, `passwordSalt`, `consentAt`, `highContrast`, `failedLogins`, `lockedUntil` |
| Idoso | `id`, `userId`, `name`, `birthDate`, `cpf` |
| Exame | `id`, `userId`, `patientId`, `date`, `time`, `type`, `specialty`, `location`, `notes`, `status`, `createdAt`, `updatedAt` |
| Auditoria | `id`, `userId`, `action`, `examId`, `createdAt` |

## Regras de negócio principais

| Área | Regra |
|---|---|
| Cadastro | E-mail não pode repetir; senha deve ter pelo menos 8 caracteres; confirmação deve ser igual; consentimento e obrigatório. |
| Login | Credenciais inválidas geram mensagem neutra; após 5 falhas para usuário existente, o acesso fica bloqueado por 5 minutos. |
| Sessão | Login cria sessão no `sessionStorage`; logout remove a sessão. |
| Idoso | Nome e nascimento são obrigatórios; nascimento não pode ser futuro nem anterior a 1900. |
| CPF | CPF é opcional, mas quando informado deve ser válido e único para o mesmo usuário. |
| Exame | Data, tipo, especialidade e local são obrigatórios. |
| Data do exame | A data deve ser futura no momento de salvar um agendamento. |
| Estados de exame | Exames podem estar como `Agendado`, `Realizado` ou `Cancelado`. |
| Edição/cancelamento | Apenas exame `Agendado` com data futura pode ser editado ou cancelado. |
| Realização | Exame `Agendado` pode ser marcado como `Realizado`. |
| Lembretes | Somente exames `Agendado` em 1 ou 5 dias geram aviso visual. |
| Isolamento | Pacientes e exames sã2o filtrados por `userId`. |

## Requisitos rastreados

| ID | Requisito |
|---|---|
| R1 | Permitir cadastro de responsável com nome, e-mail, senha, confirmação e consentimento. |
| R2 | Impedir cadastro com e-mail repetido, senha curta ou confirmação divergente. |
| R3 | Permitir login/logout e manter sessão no navegador. |
| R4 | Bloquear temporariamente usuário existente após 5 logins invalidos. |
| R5 | Permitir cadastro, edição, seleção e exclusão de idoso do usuário logado. |
| R6 | Validar nascimento obrigatório, não futuro e não anterior a 1900. |
| R7 | Validar CPF opcional e impedir CPF duplicado no mesmo usuário. |
| R8 | Permitir agendamento de exame para idoso selecionado. |
| R9 | Validar exame com data futura, tipo, especialidade e local obrigatórios. |
| R10 | Permitir editar/cancelar somente exames agendados com data futura. |
| R11 | Permitir marcar exame agendado como realizado e exibir no Histórico. |
| R12 | Permitir filtros Agenda, Histórico, Cancelados e Todos. |
| R13 | Exibir lembretes para exames agendados em 1 ou 5 dias. |
| R14 | Registrar auditoria de ações de exame. |
| R15 | Permitir alto contraste persistido por usuário. |

## Riscos e modos de falha

| ID | Modo de falha | Controle principal |
|---|---|---|
| F1 | Conta criada sem consentimento | Testar cadastro sem marcar o aceite. |
| F2 | Senha fraca ou confirmação divergente aceita | Testar senha curta e senhas diferentes. |
| F3 | Usuario válido não consegue entrar | Testar login após cadastro real. |
| F4 | Tentativas repetidas de login não bloqueadas | Testar 5 falhas de senha. |
| F5 | Nascimento inválido aceito | Testar data futura e anterior a 1900. |
| F6 | CPF inválido ou duplicado aceito | Testar CPF inválido e repetido. |
| F7 | Exame salvo sem dados obrigatórios ou sem data futura | Testar campos vazios, hoje e ontem. |
| F8 | Exame realizado/cancelado pode ser alterado | Testar bloqueio de edição e cancelamento. |
| F9 | Exame vencido pode ser editado/cancelado como futuro | Testar exame agendado com data nao futura. |
| F10 | Exame realizado não aparece no Histrico | Testar conclusão e filtro Histórico. |
| F11 | Lembrete de 1 ou 5 dias não aparece | Testar exames para amanhã e daqui a 5 dias. |
| F12 | Dados de um usuário aparecem para outro | Testar isolamento entre duas contas. |
| F13 | Auditoria de exame não registra ações | Verificar entradas `EXAM_*` no storage. |
| F14 | Alto contraste não persiste | Recarregar página após alternar contraste. |

## Priorização de risco

| Prioridade | Riscos | Justificativa |
|---|---|---|
| Alta | F1, F3, F4, F7, F8, F11 | Afetam consentimento, acesso, segurança, agenda, histórico e lembretes. |
| Média | F2, F5, F6, F12, F13 | Afetam credenciais, qualidade cadastral, isolamento e rastreabilidade. |
| Baixa | F9, F10, F14 | Possuem controles diretos pela interface atual, mas ainda devem ser testados. |

## Estratégia de testes

As técnicas de caixa preta aplicadas no projeto são:

- partição de equivalência;
- análise de valor de borda;
- tabela de decisão;
- transição de estados.

### Exemplos de modelagem

| Técnica | Aplicação no projeto |
|---|---|
| Partição de equivalência | Senha válida/inválida, CPF válido/inválido, exame com campos completos/incompletos. |
| Valor de borda | Senha com 7 e 8 caracteres, nascimento em 1900-01-01, exame hoje/amanhã. |
| Tabela de decisão | Regras de salvamento de exame e permissões de editar/cancelar/concluir. |
| Transição de estados | Fluxo `Agendado` para `Realizado` ou `Cancelado`. |

## Casos de teste de aceite

| ID | Caso | Resultado esperado |
|---|---|---|
| T1 | Criar conta com consentimento | Conta criada, dashboard exibido e senha salva com hash/salt. |
| T2 | Login e logout com usuário existente | Sessão criada no login e removida no logout. |
| T3 | Cadastrar idoso com nascimento e CPF válido | Idoso aparece na lista com CPF formatado. |
| T4 | Agendar exame válido para amanhã | Exame aparece em Agenda com status `Agendado`. |
| T5 | Marcar exame como realizado | Exame muda para `Realizado` e aparece no Histórico. |
| T6 | Exibir lembretes para 1 e 5 dias | Avisos aparecem apenas para amanhã e 5 dias. |
| T7 | Editar exame agendado futuro | Dados alterados e auditoria `EXAM_UPDATED`. |
| T8 | Alternar alto contraste | Preferência visual persistida para o usuário. |
| T9 | Cancelar exame agendado futuro | Exame muda para `Cancelado` e aparece em Cancelados. |

## Casos de teste de controle de falha

| ID | Caso | Resultado esperado |
|---|---|---|
| TF1 | Bloquear cadastro sem consentimento | Usuário não é criado. |
| TF2 | Bloquear senha com menos de 8 caracteres | Cadastro rejeitado. |
| TF3 | Bloquear confirmação de senha divergente | Toast informa divergência. |
| TF4 | Bloquear login após 5 senhas incorretas | Usuário recebe bloqueio temporário. |
| TF5 | Bloquear nascimento inválido | Data futura/anterior a 1900 e rejeitada. |
| TF6 | Bloquear CPF inválido | CPF inválido não salva o idoso. |
| TF7 | Bloquear CPF duplicado no mesmo usuário | Sistema informa duplicidade. |
| TF8 | Bloquear exame com data hoje ou passada | Exame não é salvo. |
| TF9 | Bloquear exame com campos obrigatórios vazios | Sistema impede salvamento. |
| TF10 | Bloquear edição/cancelamento de exame realizado | Ações ficam desabilitadas e histórico permanece íntegro. |
| TF11 | Bloquear edição/conclusão de exame cancelado | Status permanece `Cancelado`. |
| TF12 | Exame agendado vencido não pode ser editado/cancelado | Editar e Cancelar ficam indisponíveis. |
| TF13 | Não exibir lembrete fora de 1 ou 5 dias | Exame em 2 dias não gera aviso. |
| TF14 | Isolar dados entre usuários | Conta B não vê dados da conta A. |
| TF15 | Bloquear e-mail repetido | Conta duplicada não e criada. |
| TF16 | Bloquear idoso sem nome | Idoso não é salvo. |

## Massa de dados sugerida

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
| Idoso 2 | Nome | José Santos |
| Idoso 2 | Nascimento | 1942-11-03 |
| Exame 1 | Tipo | Hemograma completo |
| Exame 1 | Especialidade | Clínica médica |
| Exame 1 | Local | Laboratório Central |
| Exame 2 | Tipo | Eletrocardiograma |
| Exame 2 | Especialidade | Cardiologia |
| Exame 2 | Local | Clínica Vida |

## Como executar o MVP

Abra o arquivo `index.html` diretamente no navegador.

Também é possivel iniciar um servidor local:

```bash
python -m http.server 5173
```

Depois acesse:

```text
http://localhost:5173
```

## Validação manual recomendada

1. Limpar `localStorage` e `sessionStorage` para iniciar uma execução sem dados anteriores.
2. Criar uma conta com consentimento.
3. Fazer logout e login novamente.
4. Cadastrar um idoso com nascimento válido e CPF válido.
5. Tentar cadastrar CPF inválido e CPF duplicado.
6. Agendar exame para amanhã.
7. Tentar agendar exame para hoje ou ontem.
8. Editar exame agendado futuro.
9. Cancelar exame agendado futuro.
10. Criar outro exame e marcar como realizado.
11. Confirmar que o exame realizado aparece no Histórico.
12. Confirmar que exame realizado não pode ser editado/cancelado.
13. Criar exames para amanhã, 5 dias e 2 dias para validar lembretes.
14. Criar uma segunda conta e confirmar isolamento dos dados.
15. Alternar alto contraste e recarregar a página.

## Critérios de encerramento

A documentação e os testes atendem a entrega quando:

- cada requisito possui pelo menos um caso de teste relacionado;
- cada risco possui pelo menos um controle baseado em teste;
- os casos positivos e negativos podem ser executados manualmente;
- os dados usados nos testes existem no comportamento real do sistema;
- os fluxos de exame preservam os estados `Agendado`, `Realizado` e `Cancelado`;
- o histórico de exames realizados permanece protegido contra edição e cancelamento;
- o README permanece sem alteração nesta entrega.

## Evolução futura

Como o MVP atual e local, uma versão de produção deve considerar:

- backend com API REST;
- autenticação com token seguro;
- banco de dados relacional;
- HTTPS;
- recuperação real de senha;
- notifições reais por e-mail, SMS ou push;
- trilha de auditoria persistente no servidor;
- backup e políticas de retenção de dados.

## Fluxo sugerido de leitura

1. Leia esta Home para entender o projeto completo.
2. Acesse [Análise e Controle de Risco de Produto](Análise-e-Controle-de-Risco) para ver a FMEA e os controles.
3. Acesse [Modelagem de Casos de Teste](Modelagem) para entender as técnicas de derivação.
4. Acesse [Modelo de Caso de Teste](Modelo-de-Caso-de-Teste) para executar os casos.
5. Acesse [Matriz de Rastreabilidade](Rastreabilidade) para confirmar a cobertura.
