# Requisitos Funcionais (Ordenados por prioridade)

## RF01 – Cadastro de usuários (familiares responsáveis)
* Classificação: Funcional
- Descrição: O sistema deve permitir o cadastro de usuários do tipo familiar responsável, armazenando seus dados pessoais e de acesso.
- Referência: RN01 e HU01.

## RF02 – Cadastro de dados do idoso
* Classificação: Funcional
- Descrição: O sistema deve permitir o cadastro de dados do idoso vinculado a um usuário responsável. Um mesmo usuário pode cadastrar mais de um idoso.
- Referência: RN05 e HU04.

## RF03 – Consultar dados pessoais do idoso
* Classificação: Funcional
- Descrição: O sistema deve permitir a consulta de dados pessoais do idoso vinculado a um usuário responsável. Um mesmo usuário pode consultar mais de um idoso.
- Referência: RN05 e HU05.

## RF04 – Editar dados pessoais do idoso
* Classificação: Funcional
- Descrição: O sistema deve permitir que o familiar consulte os dados do idoso vinculado. Um mesmo usuário pode consultar mais de um idoso.
- Referência: RN05 e HU06.

## RF05 – Excluir idoso do sistema
* Classificação: Funcional
- Descrição: O sistema deve permitir que o familiar possa excluir um idoso vinculado a qualquer momento. Um mesmo usuário pode excluir mais de um idoso.
- Referência: RN05 e HU07.

## RF06 – Agendamento de exames médicos
* Classificação: Funcional
- Descrição: O sistema deve permitir o agendamento de exames médicos para o idoso. O exame deve obrigatoriamente conter data, local, selecionando o tipo de exame e a especialidade do médico que o solicitou a partir de listas padronizadas, e somente poderá ser agendado para datas futuras.
- Referência: RN02, RN03 e HU08.

## RF07 – Visualização de exames agendados
* Classificação: Funcional
- Descrição: O sistema deve permitir a visualização dos exames médicos agendados para o idoso.
- Referência: HU09.

## RF08 – Edição de exames agendados
* Classificação: Funcional
- Descrição: O sistema deve permitir a edição dos dados de exames previamente agendados, desde que a data do exame ainda não tenha ocorrido. Os campos de data, tipo e local continuam obrigatórios após a edição, e a nova data deve ser futura.
- Referência: RN02, RN03, RN04 e HU10.

## RF09 – Cancelamento de exames agendados
* Classificação: Funcional
- Descrição: O sistema deve permitir o cancelamento de exames médicos agendados.
- Referência: RN04 e HU11.

## RF10 – Exibição de informações do exame
* Classificação: Funcional
- Descrição: O sistema deve exibir as informações detalhadas do exame, incluindo data, horário, local, tipo de exame selecionado e a especialidade do medico que solicitou o exame.
- Referência: HU06 e HU09.

## RF11 – Histórico de exames realizados
* Classificação: Funcional
- Descrição: O sistema deve armazenar e permitir a consulta do histórico de exames realizados pelo idoso.
- Referência: RN05 e HU13.

## RF12 – Autenticação de usuário
* Classificação: Funcional
- Descrição: O sistema deve permitir que o usuário autentique-se com e-mail e senha previamente cadastrados. O acesso a qualquer funcionalidade do sistema deve ser restrito a usuários autenticados.
- Referência: RN01 e HU02.
/
## RF13 – Recuperação de senha
* Classificação: Funcional
- Descrição: O sistema deve permitir que o usuário solicite a redefinição de senha por meio do e-mail cadastrado, recebendo um link ou código para criação de nova senha.
- Referência: HU03.

## RF14 – Confirmação de realização de exame
* Classificação: Funcional
- Descrição: O sistema deve permitir que o familiar marque um exame agendado como realizado. Após a confirmação, o exame deve ser movido automaticamente para o histórico e não poderá ser editado ou cancelado.
- Referência: RN06 e HU12.

---

**Última atualização:** 07 de maio de 2026.