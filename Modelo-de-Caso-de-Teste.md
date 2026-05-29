# Modelo de Caso de Teste

## 1. Template

Use este formato para registrar novos testes do ExameCare.

| Campo | Conteudo |
|---|---|
| Identificador | `Txx` para aceite ou `TFxx` para controle de falha |
| Titulo | Nome curto do comportamento testado |
| Objetivo | O que o teste precisa provar |
| Requisitos | IDs da matriz de rastreabilidade |
| Riscos/modos de falha | IDs da analise de risco, quando aplicavel |
| Pre-condicoes | Estado necessario antes da execucao |
| Dados de teste | Valores usados no formulario ou no storage |
| Passos | Acoes executadas pelo testador |
| Resultado esperado | Comportamento correto do sistema |
| Evidencia sugerida | Tela, toast, entrada no storage ou item visivel |
| Status | Pendente, Em execucao, Aprovado ou Reprovado |

## 2. Observacoes para execucao

- Abrir `index.html` no navegador.
- Para repetir uma suite do zero, limpar `localStorage` e `sessionStorage` do site antes de iniciar.
- Usar datas relativas ao dia da execucao:
  - Hoje: data atual do navegador.
  - Amanha: hoje + 1 dia.
  - Daqui a 5 dias: hoje + 5 dias.
- Os dados ficam no `localStorage` na chave `examecare.state.v1`.
- A sessao fica no `sessionStorage` na chave `examecare.session.v1`.

## 3. Casos de teste de aceite

### T1 - Criar conta com consentimento

| Campo | Conteudo |
|---|---|
| Objetivo | Validar cadastro de responsavel com senha segura e consentimento. |
| Requisitos | R1, R2 |
| Pre-condicoes | Storage limpo ou e-mail ainda nao cadastrado. |
| Dados de teste | Nome: Ana Responsavel; e-mail: ana.teste@example.com; senha: senha1234; consentimento marcado. |
| Passos | 1. Abrir a aba Cadastro. 2. Preencher nome, e-mail, senha e confirmacao. 3. Marcar consentimento. 4. Clicar em Criar conta. |
| Resultado esperado | Conta criada, dashboard exibido, toast `Conta criada com sucesso.` e usuario gravado com `passwordHash`, `passwordSalt` e `consentAt`. |
| Evidencia sugerida | Dashboard com nome da usuaria e chave `examecare.state.v1` no localStorage. |

### T2 - Login e logout com usuario existente

| Campo | Conteudo |
|---|---|
| Objetivo | Validar autenticacao e encerramento da sessao. |
| Requisitos | R3 |
| Pre-condicoes | Usuario Ana Responsavel criado. |
| Dados de teste | E-mail: ana.teste@example.com; senha: senha1234. |
| Passos | 1. Sair do sistema. 2. Informar e-mail e senha validos. 3. Clicar em Entrar. 4. Clicar em Sair. |
| Resultado esperado | Login abre dashboard e cria `sessionStorage`; logout remove a sessao e retorna para tela de acesso. |
| Evidencia sugerida | Chave `examecare.session.v1` criada e depois removida. |

### T3 - Cadastrar idoso com nascimento e CPF valido

| Campo | Conteudo |
|---|---|
| Objetivo | Validar cadastro de idoso com dados clinicos basicos. |
| Requisitos | R5, R6, R7 |
| Pre-condicoes | Usuario logado. |
| Dados de teste | Nome: Maria Oliveira; nascimento: 1950-05-10; CPF: 529.982.247-25. |
| Passos | 1. Clicar em adicionar idoso. 2. Preencher nome, nascimento e CPF. 3. Salvar. |
| Resultado esperado | Idoso aparece na lista lateral, fica selecionado e CPF aparece formatado. |
| Evidencia sugerida | Card `Maria Oliveira` e registro em `patients` com CPF salvo apenas em digitos. |

### T4 - Agendar exame valido para amanha

| Campo | Conteudo |
|---|---|
| Objetivo | Validar criacao de exame agendado com campos obrigatorios. |
| Requisitos | R8, R9, R12, R14 |
| Pre-condicoes | Usuario logado e Maria Oliveira cadastrada/selecionada. |
| Dados de teste | Data: amanha; horario: 08:30; tipo: Hemograma completo; especialidade: Clinica medica; local: Laboratorio Central; observacao: Jejum de 8 horas. |
| Passos | 1. Clicar em Agendar exame. 2. Preencher os campos. 3. Salvar exame. |
| Resultado esperado | Exame aparece em Agenda com status `Agendado`; auditoria recebe `EXAM_CREATED`. |
| Evidencia sugerida | Card do exame e item `audit` no localStorage. |

### T5 - Marcar exame como realizado

| Campo | Conteudo |
|---|---|
| Objetivo | Validar conclusao do exame e envio para historico. |
| Requisitos | R10, R11, R12, R14 |
| Pre-condicoes | Exame agendado existente. |
| Dados de teste | Exame Hemograma completo de Maria Oliveira. |
| Passos | 1. No card do exame, clicar em Realizado. 2. Confirmar a acao. 3. Acessar o filtro Historico. |
| Resultado esperado | Exame muda para `Realizado`, aparece no Historico, Editar e Cancelar ficam desabilitados, auditoria recebe `EXAM_COMPLETED`. |
| Evidencia sugerida | Filtro Historico com o exame e auditoria no storage. |

### T6 - Exibir lembretes para 1 e 5 dias

| Campo | Conteudo |
|---|---|
| Objetivo | Validar avisos visuais de exame proximo. |
| Requisitos | R13 |
| Pre-condicoes | Usuario logado e idoso cadastrado. |
| Dados de teste | Exame A para amanha; Exame B para daqui a 5 dias; Exame C para daqui a 2 dias. |
| Passos | 1. Criar os tres exames. 2. Voltar ao dashboard/agenda. 3. Observar a faixa de lembretes. |
| Resultado esperado | Lembretes aparecem para amanha e 5 dias; nao aparece lembrete para 2 dias. |
| Evidencia sugerida | Texto `Simulacao de e-mail` com os exames de 1 e 5 dias. |

### T7 - Editar exame agendado futuro

| Campo | Conteudo |
|---|---|
| Objetivo | Validar edicao permitida para exame ainda agendado e futuro. |
| Requisitos | R10, R14 |
| Pre-condicoes | Exame com status `Agendado` e data futura. |
| Dados de teste | Alterar local para `Clinica Vida` e horario para `09:00`. |
| Passos | 1. Clicar em Editar no exame. 2. Alterar local e horario. 3. Salvar. |
| Resultado esperado | Exame permanece `Agendado`, dados alterados aparecem no card e auditoria recebe `EXAM_UPDATED`. |
| Evidencia sugerida | Card atualizado e auditoria no storage. |

### T8 - Alternar alto contraste

| Campo | Conteudo |
|---|---|
| Objetivo | Validar acessibilidade visual basica e persistencia da preferencia. |
| Requisitos | R15 |
| Pre-condicoes | Usuario logado. |
| Dados de teste | Botao Alto contraste. |
| Passos | 1. Clicar em Alto contraste. 2. Recarregar a pagina. |
| Resultado esperado | Classe visual de alto contraste permanece ativa para o usuario. |
| Evidencia sugerida | Botao muda para `Contraste padrao` e usuario fica com `highContrast: true`. |

### T9 - Cancelar exame agendado futuro

| Campo | Conteudo |
|---|---|
| Objetivo | Validar cancelamento de exame permitido. |
| Requisitos | R10, R12, R14 |
| Pre-condicoes | Exame com status `Agendado` e data futura. |
| Dados de teste | Exame Eletrocardiograma em data futura. |
| Passos | 1. Clicar em Cancelar. 2. Confirmar cancelamento. 3. Abrir filtro Cancelados. |
| Resultado esperado | Exame muda para `Cancelado`, aparece no filtro Cancelados e auditoria recebe `EXAM_CANCELLED`. |
| Evidencia sugerida | Card no filtro Cancelados. |

## 4. Casos de teste de controle de falha

### TF1 - Bloquear cadastro sem consentimento

| Campo | Conteudo |
|---|---|
| Objetivo | Garantir que a conta nao seja criada sem aceite. |
| Requisitos | R1 |
| Riscos | F1 |
| Pre-condicoes | Tela de cadastro aberta. |
| Dados de teste | Dados validos de cadastro, consentimento desmarcado. |
| Passos | 1. Preencher todos os campos. 2. Nao marcar consentimento. 3. Clicar em Criar conta. |
| Resultado esperado | Cadastro nao e enviado e nenhum usuario novo e gravado. |

### TF2 - Bloquear senha com menos de 8 caracteres

| Campo | Conteudo |
|---|---|
| Objetivo | Validar tamanho minimo da senha. |
| Requisitos | R2 |
| Riscos | F2 |
| Dados de teste | Senha: 1234567; confirmacao: 1234567. |
| Passos | 1. Preencher cadastro com senha de 7 caracteres. 2. Marcar consentimento. 3. Tentar criar conta. |
| Resultado esperado | Sistema bloqueia e nao cria usuario. |

### TF3 - Bloquear confirmacao de senha divergente

| Campo | Conteudo |
|---|---|
| Objetivo | Validar comparacao entre senha e confirmacao. |
| Requisitos | R2 |
| Riscos | F2 |
| Dados de teste | Senha: senha1234; confirmacao: senha4321. |
| Passos | 1. Preencher cadastro com senhas diferentes. 2. Marcar consentimento. 3. Criar conta. |
| Resultado esperado | Toast `As senhas nao coincidem.` e usuario nao criado. |

### TF4 - Bloquear login apos 5 senhas incorretas

| Campo | Conteudo |
|---|---|
| Objetivo | Validar protecao contra tentativas repetidas. |
| Requisitos | R4 |
| Riscos | F4 |
| Pre-condicoes | Usuario existente. |
| Dados de teste | E-mail valido; senha incorreta: errada123. |
| Passos | 1. Tentar login 5 vezes com senha incorreta. 2. Tentar novamente. |
| Resultado esperado | Apos a quinta falha, usuario recebe `lockedUntil`; nova tentativa exibe bloqueio temporario. |

### TF5 - Bloquear nascimento invalido

| Campo | Conteudo |
|---|---|
| Objetivo | Validar limites de data de nascimento. |
| Requisitos | R6 |
| Riscos | F5 |
| Dados de teste | Amanha; 1899-12-31; vazio. |
| Passos | 1. Abrir formulario de idoso. 2. Testar cada data invalida. 3. Tentar salvar. |
| Resultado esperado | Sistema bloqueia com mensagem de data invalida, futura ou anterior a 1900. |

### TF6 - Bloquear CPF invalido

| Campo | Conteudo |
|---|---|
| Objetivo | Validar algoritmo de CPF. |
| Requisitos | R7 |
| Riscos | F6 |
| Dados de teste | 111.111.111-11 e 123.456.789-00. |
| Passos | 1. Abrir cadastro de idoso. 2. Informar CPF invalido. 3. Salvar. |
| Resultado esperado | Toast `CPF invalido. Verifique os digitos informados.` e idoso nao salvo. |

### TF7 - Bloquear CPF duplicado no mesmo usuario

| Campo | Conteudo |
|---|---|
| Objetivo | Garantir que dois idosos do mesmo responsavel nao compartilhem CPF. |
| Requisitos | R7 |
| Riscos | F6 |
| Pre-condicoes | Maria Oliveira cadastrada com CPF 529.982.247-25. |
| Dados de teste | Novo idoso Jose Santos com o mesmo CPF. |
| Passos | 1. Criar novo idoso. 2. Informar CPF ja usado. 3. Salvar. |
| Resultado esperado | Sistema bloqueia e informa que o CPF ja esta cadastrado para o idoso existente. |

### TF8 - Bloquear exame com data hoje ou passada

| Campo | Conteudo |
|---|---|
| Objetivo | Validar que exame precisa ter data futura. |
| Requisitos | R9 |
| Riscos | F7 |
| Dados de teste | Data: hoje; data: ontem. |
| Passos | 1. Abrir modal de exame. 2. Preencher campos obrigatorios. 3. Usar data hoje e tentar salvar. 4. Repetir com ontem. |
| Resultado esperado | Toast `A data do exame deve ser futura.` e exame nao salvo. |

### TF9 - Bloquear exame com campos obrigatorios vazios

| Campo | Conteudo |
|---|---|
| Objetivo | Validar obrigatoriedade de data, tipo, especialidade e local. |
| Requisitos | R9 |
| Riscos | F7 |
| Dados de teste | Exame sem tipo; sem especialidade; sem local. |
| Passos | 1. Abrir modal de exame. 2. Omitir um campo obrigatorio por vez. 3. Tentar salvar. |
| Resultado esperado | Sistema bloqueia salvamento por validacao HTML ou toast de campos obrigatorios. |

### TF10 - Bloquear edicao/cancelamento de exame realizado

| Campo | Conteudo |
|---|---|
| Objetivo | Proteger integridade do historico. |
| Requisitos | R10, R11 |
| Riscos | F8 |
| Pre-condicoes | Exame marcado como `Realizado`. |
| Passos | 1. Abrir filtro Historico. 2. Observar botoes do exame. 3. Tentar editar ou cancelar, se disponivel. |
| Resultado esperado | Editar e Cancelar ficam desabilitados; se o handler for chamado, sistema nao altera o exame. |

### TF11 - Bloquear edicao/conclusao de exame cancelado

| Campo | Conteudo |
|---|---|
| Objetivo | Garantir que exame cancelado nao volte ao fluxo normal indevidamente. |
| Requisitos | R10 |
| Riscos | F8 |
| Pre-condicoes | Exame com status `Cancelado`. |
| Passos | 1. Abrir filtro Cancelados. 2. Verificar botoes. 3. Tentar editar ou marcar realizado, se possivel. |
| Resultado esperado | Acoes ficam desabilitadas e status permanece `Cancelado`. |

### TF12 - Exame agendado vencido nao pode ser editado/cancelado

| Campo | Conteudo |
|---|---|
| Objetivo | Validar permissao de exame agendado com data nao futura. |
| Requisitos | R10, R11 |
| Riscos | F9 |
| Pre-condicoes | Massa no localStorage com exame `Agendado` em data de hoje ou passada. |
| Passos | 1. Carregar aplicacao com a massa. 2. Abrir Agenda. 3. Observar acoes do exame vencido. |
| Resultado esperado | Editar e Cancelar desabilitados; Realizado habilitado; aviso de data vencida exibido. |

### TF13 - Nao exibir lembrete fora de 1 ou 5 dias

| Campo | Conteudo |
|---|---|
| Objetivo | Validar regra exata de lembretes. |
| Requisitos | R13 |
| Riscos | F11 |
| Dados de teste | Exame para daqui a 2 dias. |
| Passos | 1. Agendar exame para daqui a 2 dias. 2. Verificar faixa de lembretes. |
| Resultado esperado | Nenhum lembrete e exibido para esse exame. |

### TF14 - Isolar dados entre usuarios

| Campo | Conteudo |
|---|---|
| Objetivo | Garantir que pacientes e exames sao filtrados por usuario logado. |
| Requisitos | R3, R5, R8 |
| Riscos | F12 |
| Pre-condicoes | Conta Ana com paciente e exame cadastrados. |
| Dados de teste | Criar conta Bruno com e-mail bruno.teste@example.com. |
| Passos | 1. Sair da conta Ana. 2. Criar/logar conta Bruno. 3. Observar lista de idosos e exames. |
| Resultado esperado | Bruno nao ve pacientes nem exames da Ana. |

### TF15 - Bloquear e-mail repetido

| Campo | Conteudo |
|---|---|
| Objetivo | Impedir duplicidade de conta por e-mail. |
| Requisitos | R2 |
| Dados de teste | E-mail ja usado: ana.teste@example.com. |
| Passos | 1. Abrir Cadastro. 2. Preencher novo nome com e-mail existente. 3. Tentar criar conta. |
| Resultado esperado | Toast `Este e-mail ja esta em uso.` e nenhuma conta duplicada e criada. |

### TF16 - Bloquear idoso sem nome

| Campo | Conteudo |
|---|---|
| Objetivo | Validar nome obrigatorio do idoso. |
| Requisitos | R5 |
| Dados de teste | Nome vazio; nascimento valido. |
| Passos | 1. Abrir formulario de idoso. 2. Deixar nome vazio. 3. Tentar salvar. |
| Resultado esperado | Sistema bloqueia salvamento e idoso nao e criado. |
