# Modelo de Caso de Teste

## 1. Template

Use este formato para registrar novos testes do ExameCare.

| Campo | Conteúdo |
|---|---|
| Identificador | `Txx` para aceite ou `TFxx` para controle de falha |
| Título | Nome curto do comportamento testado |
| Objetivo | O que o teste precisa provar |
| Requisitos | IDs da matriz de rastreabilidade |
| Riscos/modos de falha | IDs da análise de risco, quando aplicável |
| Pré-condições | Estado necessário antes da execução |
| Dados de teste | Valores usados no formulário ou no storage |
| Passos | Ações executadas pelo testador |
| Resultado esperado | Comportamento correto do sistema |
| Evidencia sugerida | Tela, toast, entrada no storage ou item visível |
| Status | Pendente, Em execução, Aprovado ou Reprovado |

## 2. Observações para execução

- Abrir `index.html` no navegador.
- Para repetir uma suíte do zero, limpar `localStorage` e `sessionStorage` do site antes de iniciar.
- Usar datas relativas ao dia da execução:
  - Hoje: data atual do navegador.
  - Amanhã: hoje + 1 dia.
  - Daqui a 5 dias: hoje + 5 dias.
- Os dados ficam no `localStorage` na chave `examecare.state.v1`.
- A sessão fica no `sessionStorage` na chave `examecare.session.v1`.

## 3. Casos de teste de aceite

### T1 - Criar conta com consentimento

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar cadastro de responsável com senha segura e consentimento. |
| Requisitos | R1, R2 |
| Pré-condições | Storage limpo ou e-mail ainda não cadastrado. |
| Dados de teste | Nome: Ana Responsável; e-mail: ana.teste@example.com; senha: senha1234; consentimento marcado. |
| Passos | 1. Abrir a aba Cadastro. 2. Preencher nome, e-mail, senha e confirmação. 3. Marcar consentimento. 4. Clicar em Criar conta. |
| Resultado esperado | Conta criada, dashboard exibido, toast `Conta criada com sucesso.` e usuário gravado com `passwordHash`, `passwordSalt` e `consentAt`. |
| Evidencia sugerida | Dashboard com nome da usuária e chave `examecare.state.v1` no localStorage. |

### T2 - Login e logout com usuário existente

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar autenticação e encerramento da sessão. |
| Requisitos | R3 |
| Pré-condições | Usuário Ana Responsável criado. |
| Dados de teste | E-mail: ana.teste@example.com; senha: senha1234. |
| Passos | 1. Sair do sistema. 2. Informar e-mail e senha validos. 3. Clicar em Entrar. 4. Clicar em Sair. |
| Resultado esperado | Login abre dashboard e cria `sessionStorage`; logout remove a sessão e retorna para tela de acesso. |
| Evidencia sugerida | Chave `examecare.session.v1` criada e depois removida. |

### T3 - Cadastrar idoso com nascimento e CPF valido

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar cadastro de idoso com dados clínicos básicos. |
| Requisitos | R5, R6, R7 |
| Pré-condições | Usuário logado. |
| Dados de teste | Nome: Maria Oliveira; nascimento: 1950-05-10; CPF: 529.982.247-25. |
| Passos | 1. Clicar em adicionar idoso. 2. Preencher nome, nascimento e CPF. 3. Salvar. |
| Resultado esperado | Idoso aparece na lista lateral, fica selecionado e CPF aparece formatado. |
| Evidencia sugerida | Card `Maria Oliveira` e registro em `patients` com CPF salvo apenas em dígitos. |

### T4 - Agendar exame valido para amanha

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar criação de exame agendado com campos obrigatórios. |
| Requisitos | R8, R9, R12, R14 |
| Pré-condições | Usuário logado e Maria Oliveira cadastrada/selecionada. |
| Dados de teste | Data: amanhã; horário: 08:30; tipo: Hemograma completo; especialidade: Clinica medica; local: Laboratório Central; observação: Jejum de 8 horas. |
| Passos | 1. Clicar em Agendar exame. 2. Preencher os campos. 3. Salvar exame. |
| Resultado esperado | Exame aparece em Agenda com status `Agendado`; auditoria recebe `EXAM_CREATED`. |
| Evidencia sugerida | Card do exame e item `audit` no localStorage. |

### T5 - Marcar exame como realizado

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar conclusão do exame e envio para histórico. |
| Requisitos | R10, R11, R12, R14 |
| Pré-condições | Exame agendado existente. |
| Dados de teste | Exame Hemograma completo de Maria Oliveira. |
| Passos | 1. No card do exame, clicar em Realizado. 2. Confirmar a ação. 3. Acessar o filtro Histórico. |
| Resultado esperado | Exame muda para `Realizado`, aparece no Histórico, Editar e Cancelar ficam desabilitados, auditoria recebe `EXAM_COMPLETED`. |
| Evidencia sugerida | Filtro Histórico com o exame e auditoria no storage. |

### T6 - Exibir lembretes para 1 e 5 dias

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar avisos visuais de exame próximo. |
| Requisitos | R13 |
| Pré-condições | Usuário logado e idoso cadastrado. |
| Dados de teste | Exame A para amanhã; Exame B para daqui a 5 dias; Exame C para daqui a 2 dias. |
| Passos | 1. Criar os três exames. 2. Voltar ao dashboard/agenda. 3. Observar a faixa de lembretes. |
| Resultado esperado | Lembretes aparecem para amanhã e 5 dias; não aparece lembrete para 2 dias. |
| Evidencia sugerida | Texto `Simulação de e-mail` com os exames de 1 e 5 dias. |

### T7 - Editar exame agendado futuro

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar edição permitida para exame ainda agendado e futuro. |
| Requisitos | R10, R14 |
| Pré-condições | Exame com status `Agendado` e data futura. |
| Dados de teste | Alterar local para `Clinica Vida` e horário para `09:00`. |
| Passos | 1. Clicar em Editar no exame. 2. Alterar local e horário. 3. Salvar. |
| Resultado esperado | Exame permanece `Agendado`, dados alterados aparecem no card e auditoria recebe `EXAM_UPDATED`. |
| Evidencia sugerida | Card atualizado e auditoria no storage. |

### T8 - Alternar alto contraste

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar acessibilidade visual básica e persistência da preferência. |
| Requisitos | R15 |
| Pré-condições | Usuário logado. |
| Dados de teste | Botão Alto contraste. |
| Passos | 1. Clicar em Alto contraste. 2. Recarregar a página. |
| Resultado esperado | Classe visual de alto contraste permanece ativa para o usuário. |
| Evidencia sugerida | Botão muda para `Contraste padrão` e usuário fica com `highContrast: true`. |

### T9 - Cancelar exame agendado futuro

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar cancelamento de exame permitido. |
| Requisitos | R10, R12, R14 |
| Pré-condições | Exame com status `Agendado` e data futura. |
| Dados de teste | Exame Eletrocardiograma em data futura. |
| Passos | 1. Clicar em Cancelar. 2. Confirmar cancelamento. 3. Abrir filtro Cancelados. |
| Resultado esperado | Exame muda para `Cancelado`, aparece no filtro Cancelados e auditoria recebe `EXAM_CANCELLED`. |
| Evidencia sugerida | Card no filtro Cancelados. |

## 4. Casos de teste de controle de falha

### TF1 - Bloquear cadastro sem consentimento

| Campo | Conteúdo |
|---|---|
| Objetivo | Garantir que a conta não seja criada sem aceite. |
| Requisitos | R1 |
| Riscos | F1 |
| Pré-condições | Tela de cadastro aberta. |
| Dados de teste | Dados validos de cadastro, consentimento desmarcado. |
| Passos | 1. Preencher todos os campos. 2. Não marcar consentimento. 3. Clicar em Criar conta. |
| Resultado esperado | Cadastro não é enviado e nenhum usuário novo é gravado. |

### TF2 - Bloquear senha com menos de 8 caracteres

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar tamanho mínimo da senha. |
| Requisitos | R2 |
| Riscos | F2 |
| Dados de teste | Senha: 1234567; confirmação: 1234567. |
| Passos | 1. Preencher cadastro com senha de 7 caracteres. 2. Marcar consentimento. 3. Tentar criar conta. |
| Resultado esperado | Sistema bloqueia e não cria usuário. |

### TF3 - Bloquear confirmação de senha divergente

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar comparação entre senha e confirmação. |
| Requisitos | R2 |
| Riscos | F2 |
| Dados de teste | Senha: senha1234; confirmação: senha4321. |
| Passos | 1. Preencher cadastro com senhas diferentes. 2. Marcar consentimento. 3. Criar conta. |
| Resultado esperado | Toast `As senhas não coincidem. ` e usuário não criado. |

### TF4 - Bloquear login após 5 senhas incorretas

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar proteção contra tentativas repetidas. |
| Requisitos | R4 |
| Riscos | F4 |
| Pre-condicoes | Usuário existente. |
| Dados de teste | E-mail valido; senha incorreta: errada123. |
| Passos | 1. Tentar login 5 vezes com senha incorreta. 2. Tentar novamente. |
| Resultado esperado | Após a quinta falha, usuário recebe `lockedUntil`; nova tentativa exibe bloqueio temporário. |

### TF5 - Bloquear nascimento invalido

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar limites de data de nascimento. |
| Requisitos | R6 |
| Riscos | F5 |
| Dados de teste | Amanha; 1899-12-31; vazio. |
| Passos | 1. Abrir formulário de idoso. 2. Testar cada data invalida. 3. Tentar salvar. |
| Resultado esperado | Sistema bloqueia com mensagem de data invalida, futura ou anterior a 1900. |

### TF6 - Bloquear CPF invalido

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar algoritmo de CPF. |
| Requisitos | R7 |
| Riscos | F6 |
| Dados de teste | 111.111.111-11 e 123.456.789-00. |
| Passos | 1. Abrir cadastro de idoso. 2. Informar CPF invalido. 3. Salvar. |
| Resultado esperado | Toast `CPF invalido. Verifique os dígitos informados. ` e idoso não salvo. |

### TF7 - Bloquear CPF duplicado no mesmo usuário

| Campo | Conteúdo |
|---|---|
| Objetivo | Garantir que dois idosos do mesmo responsável não compartilhem CPF. |
| Requisitos | R7 |
| Riscos | F6 |
| Pré-condições | Maria Oliveira cadastrada com CPF 529.982.247-25. |
| Dados de teste | Novo idoso Jose Santos com o mesmo CPF. |
| Passos | 1. Criar novo idoso. 2. Informar CPF já usado. 3. Salvar. |
| Resultado esperado | Sistema bloqueia e informa que o CPF já está cadastrado para o idoso existente. |

### TF8 - Bloquear exame com data hoje ou passada

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar que exame precisa ter data futura. |
| Requisitos | R9 |
| Riscos | F7 |
| Dados de teste | Data: hoje; data: ontem. |
| Passos | 1. Abrir modal de exame. 2. Preencher campos obrigatórios. 3. Usar data hoje e tentar salvar. 4. Repetir com ontem. |
| Resultado esperado | Toast `A data do exame deve ser futura. ` e exame não salvo. |

### TF9 - Bloquear exame com campos obrigatórios vazios

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar obrigatoriedade de data, tipo, especialidade e local. |
| Requisitos | R9 |
| Riscos | F7 |
| Dados de teste | Exame sem tipo; sem especialidade; sem local. |
| Passos | 1. Abrir modal de exame. 2. Omitir um campo obrigatório por vez. 3. Tentar salvar. |
| Resultado esperado | Sistema bloqueia salvamento por validação HTML ou toast de campos obrigatórios. |

### TF10 - Bloquear edição/cancelamento de exame realizado

| Campo | Conteúdo |
|---|---|
| Objetivo | Proteger integridade do histórico. |
| Requisitos | R10, R11 |
| Riscos | F8 |
| Pré-condições | Exame marcado como `Realizado`. |
| Passos | 1. Abrir filtro Histórico. 2. Observar botões do exame. 3. Tentar editar ou cancelar, se disponível. |
| Resultado esperado | Editar e Cancelar ficam desabilitados; se o handler for chamado, sistema não altera o exame. |

### TF11 - Bloquear edição/conclusão de exame cancelado

| Campo | Conteúdo |
|---|---|
| Objetivo | Garantir que exame cancelado não volte ao fluxo normal indevidamente. |
| Requisitos | R10 |
| Riscos | F8 |
| Pré-condições | Exame com status `Cancelado`. |
| Passos | 1. Abrir filtro Cancelados. 2. Verificar botões. 3. Tentar editar ou marcar realizado, se possível. |
| Resultado esperado | Ações ficam desabilitadas e status permanece `Cancelado`. |

### TF12 - Exame agendado vencido não pode ser editado/cancelado

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar permissão de exame agendado com data não futura. |
| Requisitos | R10, R11 |
| Riscos | F9 |
| Pré-condições | Massa no localStorage com exame `Agendado` em data de hoje ou passada. |
| Passos | 1. Carregar aplicação com a massa. 2. Abrir Agenda. 3. Observar ações do exame vencido. |
| Resultado esperado | Editar e Cancelar desabilitados; Realizado habilitado; aviso de data vencida exibido. |

### TF13 - Não exibir lembrete fora de 1 ou 5 dias

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar regra exata de lembretes. |
| Requisitos | R13 |
| Riscos | F11 |
| Dados de teste | Exame para daqui a 2 dias. |
| Passos | 1. Agendar exame para daqui a 2 dias. 2. Verificar faixa de lembretes. |
| Resultado esperado | Nenhum lembrete e exibido para esse exame. |

### TF14 - Isolar dados entre usuários

| Campo | Conteúdo |
|---|---|
| Objetivo | Garantir que pacientes e exames são filtrados por usuário logado. |
| Requisitos | R3, R5, R8 |
| Riscos | F12 |
| Pré-condições | Conta Ana com paciente e exame cadastrados. |
| Dados de teste | Criar conta Bruno com e-mail bruno.teste@example.com. |
| Passos | 1. Sair da conta Ana. 2. Criar/logar. conta Bruno. 3. Observar lista de idosos e exames. |
| Resultado esperado | Bruno não vê pacientes nem exames da Ana. |

### TF15 - Bloquear e-mail repetido

| Campo | Conteúdo |
|---|---|
| Objetivo | Impedir duplicidade de conta por e-mail. |
| Requisitos | R2 |
| Dados de teste | E-mail já usado: ana.teste@example.com. |
| Passos | 1. Abrir Cadastro. 2. Preencher novo nome com e-mail existente. 3. Tentar criar conta. |
| Resultado esperado | Toast `Este e-mail já está em uso.` e nenhuma conta duplicada e criada. |

### TF16 - Bloquear idoso sem nome

| Campo | Conteúdo |
|---|---|
| Objetivo | Validar nome obrigatório do idoso. |
| Requisitos | R5 |
| Dados de teste | Nome vazio; nascimento valido. |
| Passos | 1. Abrir formulário de idoso. 2. Deixar nome vazio. 3. Tentar salvar. |
| Resultado esperado | Sistema bloqueia salvamento e idoso não é criado. |.
