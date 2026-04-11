# Casos de Aceite

Os casos de aceite estão descritos no formato **Given-When-Then** para facilitar o desenvolvimento e os testes.

### Casos de Aceite das Regras de Negócio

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
  When deixa qualquer campo obrigatório em branco  
  Then o sistema deve destacar os campos e impedir o salvamento.

**RN04 – Um exame pode ser cancelado apenas antes da data agendada**  
- Given que existe um exame com data futura  
  When o usuário solicita o cancelamento  
  Then o exame deve ser cancelado com sucesso.  

- Given que a data do exame já passou  
  When tenta cancelar  
  Then o sistema deve bloquear a ação e exibir mensagem informativa.

**RN06 – Um exame marcado como realizado não pode ser editado nem cancelado**  
- Given que um exame está com status "Realizado"  
  When o usuário tenta editar ou cancelar  
  Then as opções de edição e cancelamento devem ficar desabilitadas.

### Casos de Aceite dos Requisitos Funcionais (principais)

**RF03 – Agendamento de exames médicos**  
- Given que existe um idoso cadastrado  
  When o familiar seleciona o idoso, informa data futura, tipo e local do exame e confirma  
  Then o exame deve ser criado com status "Agendado".

**RF05 – Edição de exames agendados**  
- Given que existe um exame com data futura  
  When o usuário altera os dados (data futura, tipo ou local)  
  Then o exame deve ser atualizado corretamente.

**RF11 – Confirmação de realização de exame**  
- Given que existe um exame agendado com data igual ou anterior à atual  
  When o familiar marca o exame como "Realizado"  
  Then o exame deve ser movido para o histórico e bloqueado para edições/cancelamentos.