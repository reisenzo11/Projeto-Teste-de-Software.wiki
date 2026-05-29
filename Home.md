

<html>
<body>
<!--StartFragment--><h1 dir="auto">Wiki ExameCare</h1>
<p dir="auto" style="white-space: pre-wrap;">Bem-vindo à wiki do projeto <strong>ExameCare</strong>, um MVP web responsivo destinado a familiares que precisam organizar exames médicos de idosos. Esta página centraliza todo o conteúdo do projeto e direciona para as páginas detalhadas de análise de risco, modelagem, casos de teste e rastreabilidade.</p>
<h2 dir="auto">Índice da Wiki</h2>






























<div><div><div dir="auto">
Página | Objetivo | Quando usar
-- | -- | --
Análise e Controle de Risco de Produto | Apresentar FMEA, modos de falha, priorização de riscos e controles baseados em teste. | Para justificar os riscos do produto e os testes de controle.
Modelagem de Casos de Teste | Explicar as técnicas de caixa preta utilizadas: partição de equivalência, valor de borda, tabela de decisão e transição de estados. | Para mostrar como os casos foram derivados das regras do sistema.
Modelo de Caso de Teste | Registrar o template e os casos de teste reais, positivos e negativos. | Para executar ou revisar os testes manualmente.
Matriz de Rastreabilidade | Relacionar requisitos, riscos, testes e evidências no código. | Para comprovar a cobertura entre implementação, riscos e casos de teste.

</div></div><div><div style="height: 1px; width: 767px;"></div></div><div></div></div>
<blockquote dir="auto"><p dir="auto" style="white-space: pre-wrap;">As páginas de Relatório, Modelagem de Teste de Interface e Implementação não foram incluídas neste índice, conforme definido para esta entrega.</p></blockquote>
<h2 dir="auto">Visão Geral do Produto</h2>
<p dir="auto" style="white-space: pre-wrap;">O <strong>ExameCare</strong> é um MVP local, executado no navegador, que auxilia familiares no acompanhamento de idosos e seus exames médicos. A proposta é reunir cadastro, agenda, histórico, lembretes e controles básicos de segurança em uma interface simples e intuitiva.</p>
<h3 dir="auto">Público-alvo</h3>
<ul dir="auto">
<li>Familiares e cuidadores responsáveis por idosos;</li>
<li>Pessoas que precisam controlar exames futuros e realizados;</li>
<li>Usuários que necessitam de lembretes visuais para não perder compromissos médicos.</li>
</ul>
<h3 dir="auto">Objetivo do MVP</h3>
<p dir="auto" style="white-space: pre-wrap;">Permitir a validação rápida dos principais fluxos de uso sem backend, utilizando armazenamento local do navegador. O foco da entrega é demonstrar comportamento funcional, regras de negócio e planejamento de testes.</p>
<h2 dir="auto">Escopo Funcional</h2>
<p dir="auto" style="white-space: pre-wrap;">O sistema permite:</p>
<ul dir="auto">
<li>Criar conta de responsável com nome, e-mail, senha, confirmação de senha e consentimento;</li>
<li>Armazenar senha com PBKDF2 + SHA-256 e salt;</li>
<li>Fazer login e logout;</li>
<li>Bloquear temporariamente um usuário existente após 5 tentativas inválidas de login;</li>
<li>Recuperar senha de forma simulada, com mensagem neutra;</li>
<li>Cadastrar, editar, selecionar e excluir idosos;</li>
<li>Validar data de nascimento obrigatória, não futura e não anterior a 1900;</li>
<li>Cadastrar CPF opcional, com máscara, validação e bloqueio de duplicidade por usuário;</li>
<li>Agendar exames para um idoso selecionado;</li>
<li>Exigir data futura, tipo de exame, especialidade e local no agendamento;</li>
<li>Editar e cancelar apenas exames agendados com data futura;</li>
<li>Marcar exame agendado como realizado;</li>
<li>Consultar exames pelos filtros Agenda, Histórico, Cancelados e Todos;</li>
<li>Exibir lembretes visuais para exames agendados em 1 ou 5 dias;</li>
<li>Registrar auditoria local de criação, edição, cancelamento e conclusão de exames;</li>
<li>Alternar alto contraste e manter essa preferência por usuário.</li></ul><!--EndFragment-->
</body>
</html>


























<div><div><div dir="auto">
Página | Objetivo | Quando usar
-- | -- | --
Análise e Controle de Risco de Produto | Apresentar FMEA, modos de falha, priorização de riscos e controles baseados em teste. | Para justificar os riscos do produto e os testes de controle.
Modelagem de Casos de Teste | Explicar as técnicas de caixa preta utilizadas: partição de equivalência, valor de borda, tabela de decisão e transição de estados. | Para mostrar como os casos foram derivados das regras do sistema.
Modelo de Caso de Teste | Registrar o template e os casos de teste reais, positivos e negativos. | Para executar ou revisar os testes manualmente.
Matriz de Rastreabilidade | Relacionar requisitos, riscos, testes e evidências no código. | Para comprovar a cobertura entre implementação, riscos e casos de teste.

</div></div><div><div style="height: 1px; width: 767px;"></div></div><div></div></div>
<blockquote dir="auto"><p dir="auto" style="white-space: pre-wrap;">As páginas de Relatório, Modelagem de Teste de Interface e Implementação não foram incluídas neste índice, conforme definido para esta entrega.</p></blockquote>
<h2 dir="auto">Visão Geral do Produto</h2>
<p dir="auto" style="white-space: pre-wrap;">O <strong>ExameCare</strong> é um MVP local, executado no navegador, que auxilia familiares no acompanhamento de idosos e seus exames médicos. A proposta é reunir cadastro, agenda, histórico, lembretes e controles básicos de segurança em uma interface simples e intuitiva.</p>
<h3 dir="auto">Público-alvo</h3>
<ul dir="auto">
<li>Familiares e cuidadores responsáveis por idosos;</li>
<li>Pessoas que precisam controlar exames futuros e realizados;</li>
<li>Usuários que necessitam de lembretes visuais para não perder compromissos médicos.</li>
</ul>
<h3 dir="auto">Objetivo do MVP</h3>
<p dir="auto" style="white-space: pre-wrap;">Permitir a validação rápida dos principais fluxos de uso sem backend, utilizando armazenamento local do navegador. O foco da entrega é demonstrar comportamento funcional, regras de negócio e planejamento de testes.</p>
<h2 dir="auto">Escopo Funcional</h2>
<p dir="auto" style="white-space: pre-wrap;">O sistema permite:</p>
<ul dir="auto">
<li>Criar conta de responsável com nome, e-mail, senha, confirmação de senha e consentimento;</li>
<li>Armazenar senha com PBKDF2 + SHA-256 e salt;</li>
<li>Fazer login e logout;</li>
<li>Bloquear temporariamente um usuário existente após 5 tentativas inválidas de login;</li>
<li>Recuperar senha de forma simulada, com mensagem neutra;</li>
<li>Cadastrar, editar, selecionar e excluir idosos;</li>
<li>Validar data de nascimento obrigatória, não futura e não anterior a 1900;</li>
<li>Cadastrar CPF opcional, com máscara, validação e bloqueio de duplicidade por usuário;</li>
<li>Agendar exames para um idoso selecionado;</li>
<li>Exigir data futura, tipo de exame, especialidade e local no agendamento;</li>
<li>Editar e cancelar apenas exames agendados com data futura;</li>
<li>Marcar exame agendado como realizado;</li>
<li>Consultar exames pelos filtros Agenda, Histórico, Cancelados e Todos;</li>
<li>Exibir lembretes visuais para exames agendados em 1 ou 5 dias;</li>
<li>Registrar auditoria local de criação, edição, cancelamento e conclusão de exames;</li>
<li>Alternar alto contraste e manter essa preferência por usuário.</li></ul><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h2 dir="auto">Arquivos do Projeto</h2>













































<div><div><div dir="auto">
Arquivo | Papel no Projeto
-- | --
index.html | Estrutura HTML mínima e ponto de montagem da aplicação.
app.js | Código principal do MVP, contendo estado, renderização, validações, autenticação, pacientes, exames, lembretes e auditoria.
styles.css | Estilos responsivos, tema visual, alto contraste, modais, cards e layout.
README.md | Instruções gerais de execução e validação manual do projeto.
Home.md | Página inicial da wiki.
Analise-e-Controle-de-Risco.md | Análise FMEA e controles de risco.
Modelagem.md | Modelagem dos testes e técnicas utilizadas.
Modelo-de-Caso-de-Teste.md | Template e casos de teste detalhados.
Rastreabilidade.md | Matriz de requisitos, riscos, testes e artefatos.

</div></div></div><!--EndFragment-->
</body>
</html>