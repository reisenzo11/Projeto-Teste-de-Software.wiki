# Wiki ExameCare

Bem-vindo a wiki do projeto ExameCare, um MVP web para familiares organizarem exames medicos de idosos. Esta documentacao apresenta a modelagem de testes, rastreabilidade, riscos do produto e casos de teste planejados a partir do comportamento real implementado no sistema.

## Paginas da wiki

| Pagina | Conteudo |
|---|---|
| [Analise e Controle de Risco de Produto](Analise-e-Controle-de-Risco) | FMEA, riscos priorizados, controles de risco e criterios de aceite. |
| [Modelagem de Casos de Teste](Modelagem) | Tecnicas de caixa preta, particoes, valores de borda, tabelas de decisao e transicao de estados. |
| [Modelo de Caso de Teste](Modelo-de-Caso-de-Teste) | Template e casos de teste reais de aceite e controle de falha. |
| [Matriz de Rastreabilidade](Rastreabilidade) | Relacao entre requisitos, riscos, casos de teste e artefatos do codigo. |

As paginas de Relatorio, Modelagem de Teste de Interface e Implementacao nao foram incluidas neste indice, conforme definido para esta entrega.

## Contexto do produto

O ExameCare permite:

- cadastro de responsavel com consentimento;
- login, logout e bloqueio temporario apos tentativas invalidas;
- cadastro de idosos com validacao de nascimento e CPF;
- agendamento, edicao, cancelamento e conclusao de exames;
- historico de exames realizados;
- lembretes visuais para exames em 1 ou 5 dias;
- auditoria local das acoes de exame;
- alto contraste persistido por usuario.

## Fluxo sugerido de leitura

1. Comece por [Analise e Controle de Risco de Produto](Analise-e-Controle-de-Risco) para entender os riscos principais.
2. Leia [Modelagem de Casos de Teste](Modelagem) para ver como os testes foram derivados.
3. Use [Modelo de Caso de Teste](Modelo-de-Caso-de-Teste) para executar os casos manualmente.
4. Consulte [Matriz de Rastreabilidade](Rastreabilidade) para confirmar cobertura de requisitos e riscos.

## Observacao

Os documentos foram elaborados a partir do repositorio Git e do codigo atual do MVP. O sistema roda localmente no navegador, usando `localStorage` para dados e `sessionStorage` para sessao.
