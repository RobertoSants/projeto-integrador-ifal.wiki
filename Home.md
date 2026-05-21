# Home - Banco de Talentos Comunitário (PINT1123)

Bem-vindos ao espaço oficial de discussão, registro e tomada de decisão do nosso projeto.

## Definição de Papéis e Responsabilidades
Conforme as diretrizes da disciplina, a equipe está organizada da seguinte forma:

| Integrante | Papel Principal | Responsabilidades |
| :--- | :--- | :--- |
| **Roberto dos Santos** | Líder Técnico / Gerente | Arquitetura, Gestão de Projeto (Kanban) e Engenharia de Qualidade |
| **Wallex Kaua** | Desenvolvedor Front-end | Interface do Usuário (UI), Prototipação e Acessibilidade |
| **João Victhor** | Desenvolvedor Backend | APIs REST e Regras de Negócio |
| **Joberval Magalhães** | Tester / QA | Execução de Casos de Teste e Reporte de Qualidade |
| **Marcelo Feitoza** | Desenvolvedor de IA | Implementação do módulo de NLP (Processamento de Linguagem Natural) |
| **Thiago Luiz** | Desenvolvedor Front-end | Interface do Usuário (UI), Prototipação e Acessibilidade |
| **Leonardo Ferro** | Banco de Dados | Modelagem de Dados, SQL e Persistência |

---

## Definição do Tema
*O grupo realizou uma reunião inicial de brainstorming no dia 14/02/2026 para identificar demandas sociais. Avaliamos as seguintes propostas:*

1. **Banco de Talentos Comunitário (Escolha do Grupo):** Foco em gerar empregabilidade e renda local.
2. **Sistema de Doação de Itens Básicos:** Plataforma de "desapego social" para doações diretas.
3. **Guia de Acessibilidade Urbana Colaborativo:** Mapeamento de obstáculos para PCDs.

### ✅ Projeto Escolhido: Banco de Talentos Comunitário
**Justificativa Social:** Identificamos que muitos trabalhadores informais e prestadores de serviços em comunidades locais carecem de visibilidade digital. O projeto visa conectar esses profissionais a contratantes próximos, fortalecendo a economia do bairro e facilitando o acesso ao trabalho.

**Integração com IA:** O sistema contará com um módulo de IA (NLP) para auxiliar o trabalhador na redação de suas descrições profissionais, transformando textos informais em perfis mais atraentes para o mercado.

**Metodologia de Desenvolvimento:** O grupo utiliza a metodologia ágil Scrum/Kanban, com o fluxo de trabalho centralizado no GitHub através de Issues, Branches e Pull Requests. As tarefas são gerenciadas via GitHub Projects com visibilidade de produtividade por integrante.

---

## Alinhamento Institucional e Social (AMA)
*Seção atualizada em 25/03/2026 com base no feedback docente para potencial parceria com a Associação dos Municípios Alagoanos (AMA).*

- **Eficiência Geográfica:** O motor de busca prioriza conexões entre profissionais e contratantes do mesmo município, otimizando custos de logística e retendo o capital dentro da economia municipal.
- **Inclusão Digital via IA:** Utilização do motor de NLP para democratizar o acesso ao mercado de trabalho, permitindo que profissionais do interior criem perfis técnicos de alta qualidade.
- **Eixos Setoriais Simplificados:** Organização do catálogo em grandes áreas (Construção, Serviços Domésticos, Produção Rural/Artesanal e Logística), facilitando a indexação de talentos do interior e pequenos municípios alagoanos.

**Nota de Acessibilidade:** O grupo está em fase de estudo para a implementação futura de tecnologias Speech-to-Text (Entrada por áudio) para facilitar o uso por profissionais com baixo letramento digital. No momento, esta funcionalidade não integra o escopo inicial do MVP, permanecendo como uma proposta de evolução do sistema.

---

## Registro de Evolução (Atas)
- **14/02/2026:** Criação do ambiente oficial no GitHub. Estrutura de pastas configurada (`/docs`, `/backend`, `/frontend`, `/ai`, `/tests`). Definição inicial dos papéis da equipe e convite ao professor `leonardomedeiros`.
- **14/02/2026:** Reunião de alocação de papéis e discussão de temas sociais. Definição do projeto "Banco de Talentos Comunitário".
- **01/03/2026:** Reunião de alinhamento e expansão da equipe. Entrada de novos membros (Marcelo, Thiago e Leonardo) e redistribuição de responsabilidades técnicas.
- **16/03/2026:** Atualização da Wiki e preparação para a Avaliação 1 (Pitch do Projeto). Definição da metodologia de desenvolvimento e funções finais da equipe.
- **21/03/2026:** Refinamento da arquitetura de documentação (subpastas `/database`, `/backend` e `/prototipos`). Criação do Milestone "Avaliação 1 - Pitch" e distribuição de Issues técnicas para todo o time no Kanban.
- **25/03/2026:** Processamento do feedback do Professor Breno. Criação de Issue de Gestão para refinamento do impacto social e atualização dos requisitos técnicos (DB, BE e AI) para foco em desenvolvimento regional.
- **21/04/2026:** Avanço no Backend: Implementação da estrutura base em Django, incluindo as aplicações `accounts`, `workers`, `services`, `reviews` e `search`. Finalização do mapeamento de rotas e entrega do arquivo `ENDPOINTS.md` detalhando a comunicação entre Frontend e Backend.
- **03/05/2026:** Início da Prototipagem UX: Devido à necessidade de acelerar o desenvolvimento de interface, a liderança assumiu a criação dos protótipos de baixa/média fidelidade baseados nos endpoints mapeados, focando no fluxo de cadastro e busca regionalizada.
- **21/05/2026:** Finalização do Protótipo Visual: Entrega da Landing Page responsiva completa em HTML5/CSS3 com identidade tricolor alagoana, menu hambúrguer para dispositivos móveis e seções didáticas focadas no público do interior.