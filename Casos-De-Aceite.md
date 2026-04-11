# Casos de Aceite

Os casos de aceite estão descritos no formato **Given-When-Then** (BDD) para facilitar o desenvolvimento, os testes manuais e a validação dos requisitos.

**Última atualização:** 11 de abril de 2026  
**Versão:** 1.1

---

## Casos de Aceite das Regras de Negócio

**RN01 – Apenas usuários cadastrados podem acessar o sistema**  
- Given que um usuário não está autenticado  
  When tenta acessar qualquer funcionalidade do sistema  
  Then o sistema deve redirecionar para a tela de login.

**RN02 – Um exame só poderá ser agendado para datas futuras**  
- Given que o usuário está logado  
  When tenta agendar um exame para uma data no passado  
  Then o sistema deve exibir mensagem de erro e impedir o agendamento.

**RN03 – Um exame deve conter obrigatoriamente data, tipo de exame e local**  
- Given que o usuário está preenchendo o formulário de agendamento  
  When deixa qualquer campo obrigatório (data, tipo ou local) em branco  
  Then o sistema deve destacar os campos e impedir o salvamento.

**RN04 – Um exame pode ser cancelado apenas antes da data agendada**  
- Given que existe um exame com data futura  
  When o usuário solicita o cancelamento  
  Then o exame deve ser cancelado com sucesso.  

- Given que a data do exame já passou  
  When tenta cancelar o exame  
  Then o sistema deve bloquear a ação e exibir mensagem informativa.

**RN05 – Um idoso pode ter vários exames cadastrados**  
- Given que um idoso já possui exames agendados  
  When o familiar agenda um novo exame para o mesmo idoso  
  Then o sistema deve permitir o novo agendamento sem restrição de quantidade.

**RN06 – Um exame marcado como realizado não pode ser editado nem cancelado**  
- Given que um exame está com status "Realizado"  
  When o usuário tenta editar ou cancelar o exame  
  Then as opções de edição e cancelamento devem ficar desabilitadas.

---

## Casos de Aceite dos Requisitos Funcionais

**RF01 – Cadastro de usuários (familiares responsáveis)**  
- Given que o usuário está na tela de cadastro  
  When preenche nome, e-mail, senha e confirma os dados  
  Then uma conta deve ser criada com sucesso e o usuário redirecionado para a tela de login.

**RF02 – Cadastro de dados do idoso**  
- Given que o familiar responsável está logado  
  When acessa a opção de cadastrar idoso e preenche nome, data de nascimento e outros dados básicos  
  Then o idoso deve ser cadastrado e vinculado ao familiar, podendo cadastrar múltiplos idosos.

**RF03 – Agendamento de exames médicos**  
- Given que existe um idoso cadastrado  
  When o familiar seleciona o idoso, informa data futura, tipo de exame e local, e confirma o agendamento  
  Then o exame deve ser criado com status "Agendado".

**RF04 – Visualização de exames agendados**  
- Given que existem exames agendados para um idoso  
  When o familiar acessa a tela de exames agendados  
  Then todos os exames futuros devem ser exibidos com data, horário, tipo e local.

**RF05 – Edição de exames agendados**  
- Given que existe um exame com data futura  
  When o usuário altera os dados (data futura, tipo ou local) e confirma  
  Then o exame deve ser atualizado corretamente.

**RF06 – Cancelamento de exames agendados**  
- Given que existe um exame com data futura  
  When o familiar solicita o cancelamento  
  Then o exame deve ser removido da lista de agendados e registrado como cancelado (se aplicável).

**RF07 – Exibição de informações do exame**  
- Given que existe um exame agendado ou realizado  
  When o usuário seleciona o exame para visualizar detalhes  
  Then devem ser exibidas todas as informações: data, horário, local, tipo e status.

**RF08 – Histórico de exames realizados**  
- Given que existem exames marcados como realizados  
  When o familiar acessa o histórico de exames  
  Then todos os exames realizados devem ser listados, com possibilidade de filtro por data ou tipo.

**RF09 – Autenticação de usuário**  
- Given que o usuário possui conta cadastrada  
  When informa e-mail e senha corretos na tela de login  
  Then o acesso deve ser concedido e o usuário redirecionado para a tela principal.

**RF10 – Recuperação de senha**  
- Given que o usuário esqueceu a senha  
  When solicita recuperação informando o e-mail cadastrado  
  Then o sistema deve enviar um link ou código para redefinição de senha.

**RF11 – Confirmação de realização de exame**  
- Given que existe um exame agendado com data igual ou anterior à atual  
  When o familiar marca o exame como "Realizado" (opcionalmente adicionando observação)  
  Then o exame deve ser movido automaticamente para o histórico e bloqueado para edições ou cancelamentos.

---

**Veja também:**  
[[Requisitos Funcionais]] | [[Requisitos Não Funcionais]] | [[Regras de Negócio]] | [[Histórias de Usuário]]