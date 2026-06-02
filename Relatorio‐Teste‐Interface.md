# Relatório de Teste de Interface de Usuário

## Projeto
ExameCare

## Tipo de Teste
Teste de Interface de Usuário (UI)

## Caso de Teste
Validação do campo de e-mail na tela de login.

## Arquivo de Implementação
teste-interface-login.js

## Objetivo
Verificar se o sistema impede o login quando o usuário informa um endereço de e-mail inválido.

## Pré-condições
- Sistema carregado no navegador.
- Tela de login acessível.

## Passos Executados

1. Abrir a tela de login.
2. Informar um e-mail inválido (teste@).
3. Informar uma senha qualquer.
4. Clicar no botão "Entrar".

## Resultado Esperado
O sistema deve impedir o login e exibir mensagem informando que o e-mail é inválido.

## Resultado Obtido
O sistema validou o campo de e-mail e impediu a autenticação com dados inválidos.

## Status
APROVADO

## Evidências
- Execução realizada por meio do script automatizado teste-interface-login.js.
- O comportamento observado corresponde ao resultado esperado.

## Data da Execução
26/05/2026

## Responsável
Enzo Reis