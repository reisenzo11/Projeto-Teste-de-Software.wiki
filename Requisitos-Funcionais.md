# Requisitos Funcionais (Ordenados por prioridade)

## RF01 – Cadastro de usuários (familiares responsáveis)

* Classificação: Funcional
- Descrição: O sistema deve permitir o cadastro de usuários do tipo familiar responsável, armazenando seus dados pessoais e de acesso.
- Referência: RN01 e HU01.

---

## RF02 – Cadastro de dados do idoso

- Classificação: Funcional
- Descrição: O sistema deve permitir o cadastro de dados do idoso vinculado a um usuário responsável. Um mesmo usuário pode cadastrar mais de um idoso.
- Referência: RN05 e HU02.

---

## RF03 – Agendamento de exames médicos

- Classificação: Funcional
- Descrição: O sistema deve permitir o agendamento de exames médicos para o idoso. O exame deve obrigatoriamente conter data, tipo e local, e somente poderá ser agendado para datas futuras.
- Referência: RN02, RN03 e HU03.

---

## RF04 – Visualização de exames agendados

- Classificação: Funcional
- Descrição: O sistema deve permitir a visualização dos exames médicos agendados para o idoso.
- Referência: HU04.

---

## RF05 – Edição de exames agendados

- Classificação: Funcional
- Descrição: O sistema deve permitir a edição dos dados de exames previamente agendados, desde que a data do exame ainda não tenha ocorrido. Os campos de data, tipo e local continuam obrigatórios após a edição, e a nova data deve ser futura.
- Referência: RN02, RN03, RN04 e HU05.

---

## RF06 – Cancelamento de exames agendados

- Classificação: Funcional
- Descrição: O sistema deve permitir o cancelamento de exames médicos agendados.
- Referência: RN04 e HU06.

---

## RF07 – Exibição de informações do exame

- Classificação: Funcional
- Descrição: O sistema deve exibir as informações detalhadas do exame, incluindo data, horário, local e tipo.
- Referência: HU07.

---

## RF08 – Histórico de exames realizados

- Classificação: Funcional
- Descrição: O sistema deve armazenar e permitir a consulta do histórico de exames realizados pelo idoso.
- Referência: RN05 e HU07.

---

## RF09 – Autenticação de usuário

- Classificação: Funcional
- Descrição: O sistema deve permitir que o usuário autentique-se com e-mail e senha previamente cadastrados. O acesso a qualquer funcionalidade do sistema deve ser restrito a usuários autenticados.
- Referência: RN01 e HU08.

---

## RF10 – Recuperação de senha

- Classificação: Funcional
- Descrição: O sistema deve permitir que o usuário solicite a redefinição de senha por meio do e-mail cadastrado, recebendo um link ou código para criação de nova senha.
- Referência: HU09.

---

## RF11 – Confirmação de realização de exame

- Classificação: Funcional
- Descrição: O sistema deve permitir que o familiar marque um exame agendado como realizado. Após a confirmação, o exame deve ser movido automaticamente para o histórico e não poderá ser editado ou cancelado.
- Referência: RN06 e HU10.