# Requisitos Funcionais (Ordenados por prioridade)

RF01 – Cadastro de usuários (familiares responsáveis)

* Classificação: Funcional
- Descrição: O sistema deve permitir o cadastro de usuários do tipo familiar responsável, armazenando nome, e-mail, senha (hash), papel (FAMILIAR) e consentimento. Validações: e-mail único, senha mínima de 8 caracteres, confirmação de senha, campos obrigatórios.
- Referência: HU01, RN01.

Critérios de Aceite:
Conta criada com sucesso → redirecionamento para tela inicial.
E-mail duplicado → erro específico.
Senhas divergentes ou campos vazios → bloqueio com destaque.


## RF02 – Login

* Classificação: Funcional
- Descrição: O sistema deve permitir login com e-mail e senha, criando sessão segura (JWT no backend futuro / sessionStorage no MVP). Bloqueio temporário após 5 tentativas inválidas.
- Referência: HU02.

Critérios de Aceite:
Credenciais corretas → acesso à área logada.
Credenciais inválidas → mensagem genérica.
Não autenticado → redirecionamento para login.


## RF03 – Recuperação de Senha

* Classificação: Funcional
- Descrição: O sistema deve permitir recuperação de senha via e-mail (simulada no MVP), com link/código válido por 24h e mensagem neutra para e-mail não cadastrado.
- Referência: HU03.

## RF04 – Cadastro de Idoso

* Classificação: Funcional
- Descrição: O sistema deve permitir o cadastro de um ou mais idosos vinculados ao usuário responsável (nome completo, data de nascimento obrigatória, CPF opcional com validação).
- Referência: HU04, RN05.

Critérios de Aceite:
Idoso cadastrado aparece na lista do usuário.
Data de nascimento válida (não futura, não anterior a 1900).
Suporte a múltiplos idosos por familiar.


## RF05 – Agendamento de Exame

* Classificação: Funcional
- Descrição: O sistema deve permitir agendar exames para um idoso específico, com data futura, tipo de exame, local e especialidade (quando aplicável). Status inicial: "Agendado".
- Referência: HU05, RN02, RN03.

Critérios de Aceite:
Data deve ser futura.
Campos obrigatórios validados.
Exame aparece na agenda ordenado por data.


## RF06 – Consultar Exames Agendados

* Classificação: Funcional
- Descrição: O sistema deve permitir visualizar lista de exames agendados por idoso, com detalhes (data, tipo, local, status).
Referência: HU06, HU09.

## RF07 – Editar Exame

* Classificação: Funcional
- Descrição: O sistema deve permitir editar exame apenas se status for "Agendado" e data ainda não ocorreu.
Referência: HU07, RN04, RN06.

## RF08 – Cancelar Exame

* Classificação: Funcional
- Descrição: O sistema deve permitir cancelar exame apenas se status for "Agendado" e data futura.
Referência: HU08.

## RF09 – Confirmar Realização de Exame

* Classificação: Funcional
- Descrição: O sistema deve permitir marcar exame como "Realizado", movendo-o para o histórico e bloqueando edições/cancelamentos futuros.
Referência: HU09, HU16.

## RF10 – Visualizar Histórico de Exames

* Classificação: Funcional
- Descrição: O sistema deve exibir histórico completo de exames realizados e cancelados, com filtros (Agenda, Histórico, Cancelados, Todos).
Referência: HU10, HU17, HU18.

## RF11 – Lembretes

* Classificação: Funcional
- Descrição: O sistema deve exibir lembretes visuais para exames agendados em 1 ou 5 dias (push notifications no futuro).
Referência: HU19, HU20.

## RF12 – Logout

* Classificação: Funcional
- Descrição: O sistema deve permitir logout seguro, finalizando a sessão.
Referência: HU21.

## RF13 – Gerenciamento de Múltiplos Idosos

* Classificação: Funcional (Should Have)
- Descrição: Um usuário pode gerenciar vários idosos.
Referência: HU12.