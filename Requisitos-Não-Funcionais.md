## Requisitos Não Funcionais (RNF)

| ID     | Requisito Não Funcional                                                                 | Prioridade | Justificativa |
|--------|------------------------------------------------------------------------------------------|------------|---------------|
| RNF01  | O sistema deve ser responsivo (mobile-first) e funcionar corretamente em smartphones Android e iOS (versões recentes). | Alta      | O público-alvo (familiares de idosos) utiliza principalmente o celular. |
| RNF02  | O tempo de resposta para agendamento, visualização e cancelamento de exames deve ser inferior a 2 segundos (95% das requisições). | Alta      | Garantir experiência fluida e simples. |
| RNF03  | A interface deve seguir padrões de acessibilidade (WCAG 2.1 nível AA), incluindo suporte a alto contraste, fontes ajustáveis e leitores de tela. | Alta      | Muitos usuários podem ser idosos ou possuir limitações visuais/motoras. |
| RNF04  | Os dados de pacientes e exames devem ser armazenados com criptografia em repouso e em trânsito (HTTPS). | Crítica   | Proteção de dados sensíveis de saúde. |
| RNF05  | O sistema deve estar em conformidade com a **LGPD** (consentimento, direito ao esquecimento e portabilidade de dados). | Crítica   | Tratamento de dados pessoais e de saúde. |
| RNF06  | Autenticação via e-mail/senha com recuperação de senha. | Alta      | Segurança acessível ao usuário. |
| RNF07  | Notificações push para lembretes de exames (1 dia antes e no dia do exame). | Alta      | Principal valor percebido pelo familiar. |
| RNF08  | O aplicativo deve permitir visualização offline dos exames já sincronizados, com sincronização automática ao reconectar. | Média     | Utilidade em locais com conexão instável. |
| RNF09  | Logs de auditoria para registrar agendamentos, edições, cancelamentos e marcações como "realizado". | Alta      | Rastreabilidade e compliance. |

---
