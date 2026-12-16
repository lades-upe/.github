# Contrato de Operação dos Grupos (Charter)

**Versão:** 1.1  
**Aplicabilidade:** Todos os Grupos de Estudo e Desenvolvimento (Squads) da Liga Acadêmica de Desenvolvimento e Engenharia de Software (LADES)
**Modelo de Gestão:** Autonomia com Alinhamento

## 1. Propósito e Escopo

Este documento estabelece o acordo mínimo de operação, entregas e governança entre a Diretoria da Liga Acadêmica e os líderes (*Heads*) dos grupos temáticos.

Grupos até o momento:
- Dados (Mateus)
- Cibersegurança (João Pedro)
- DevOps (André)

O objetivo é garantir que cada grupo tenha **plena liberdade** para definir suas metodologias internas, ritmos de estudo e ferramentas de trabalho, assegurando, em contrapartida, que o conhecimento e o código gerados permaneçam como patrimônio ativo e reutilizável da liga.

## 2. Autonomia do Head

É prerrogativa exclusiva de cada *Head* e de seu respectivo grupo definir:

* A ementa, bibliografia e formato da trilha teórica (leitura de artigos, cursos, *coding dojos*, seminários internos, etc.);
* O escopo e a arquitetura do projeto prático do ciclo;
* A frequência, duração e plataforma das reuniões internas do grupo;
* A alocação interna de tarefas e o rodízio de papéis técnicos entre os membros.

## 3. Estrutura de Papéis e Responsabilidades no Ciclo

Para garantir que nenhuma frente essencial do ciclo de vida do projeto seja negligenciada, cada grupo deve distribuir claramente as seguintes frentes funcionais entre seus integrantes no início de cada ciclo:

* **Head / Tech Lead (Liderança e Arquitetura):** Ponto focal junto à diretoria; responsável por quebrar o escopo técnico em entregas menores (MVP), gerenciar o quadro Kanban, destravar impedimentos e conduzir os ritos internos.
* **Pesquisa e Fundamentação Teórica (P&D):** Responsável pela curadoria de bibliografia (artigos, livros, documentações), condução de Provas de Conceito (PoCs) e redação das sínteses teóricas ou *RFCs* que justificam as decisões técnicas do grupo.
* **Desenvolvimento (Engenharia de Software):** Responsável pela implementação do código-fonte da aplicação ou *scripts* de estudo, escrita de testes mínimos e participação ativa nas revisões por pares (*Code Review*).
* **Infraestrutura e Operações (DevOps / SecOps):** Responsável pela reprodutibilidade do ambiente (ex.: Docker, scripts de setup), automação básica de validação (CI/CD), gestão de variáveis de ambiente e segurança do repositório.
* **Documentação e Produto (Docs / DevEx):** Responsável por manter o `README.md` sincronizado com o código, atualizar o guia rápido de *onboarding* para novos membros e consolidar o material de apresentação para o *Demo Day*.

### Regras de Distribuição e Rodízio
* **Acúmulo de Papéis:** Em grupos reduzidos, um mesmo integrante pode acumular mais de uma frente funcional, desde que todas as cinco responsabilidades possuam um ponto focal explícito no `README.md` do projeto.
* **Integração de Iniciantes e Rodízio:** Recomenda-se que membros ingressantes iniciem apoiando as frentes de *Pesquisa* e *Documentação* antes de assumirem tarefas críticas de arquitetura, incentivando-se o rodízio de papéis entre ciclos semestrais para formação generalista.

## 4. Obrigações Comuns (Contrato de Interface)

### 4.1. Artefatos Teóricos e Base de Conhecimento

* **Documentação Consolidada:** Ao final de cada módulo ou ciclo teórico, o grupo deve entregar um documento estruturado (em Markdown ou na Wiki oficial da liga) contendo o resumo dos conceitos estudados, referências utilizadas e decisões técnicas tomadas.
* **Guia de Onboarding:** Cada grupo deve manter um guia rápido atualizado ("Como começar aqui") descrevendo os pré-requisitos, configuração de ambiente e materiais introdutórios para facilitar a integração de novos membros.

### 4.2. Entregas Práticas e Engenharia de Software

* **Repositório Oficial:** Todo código-fonte, infraestrutura como código (IaC), *scripts* ou artefatos técnicos devem ser hospedados exclusivamente na organização oficial do GitHub da liga.
* **Padrão de Documentação Técnica:** Todo repositório deve conter um arquivo `README.md` completo, especificando objetivo, arquitetura básica, instruções de execução local, lista de contribuidores e seus respectivos papéis no ciclo.
* **Fluxo Mínimo de Qualidade:** É obrigatório o uso de controle de versão com revisão por pares (*Pull Requests* revisados por pelo menos 1 membro antes do *merge* na branch principal).
* **Entregável Demonstrável (DoD):** Ao final do ciclo semestral, o grupo deve apresentar uma entrega funcional e reproduzível (ex.: aplicação em produção, ambiente containerizado via Docker, *pipeline* ativo ou relatório técnico/*write-up* validado).
* **Licenciamento:** Todo projeto desenvolvido nos grupos será publicado sob licença *open-source* padrão definida pela diretoria (MIT ou Apache 2.0), salvo exceções previamente acordadas.

### 4.3. Ritos de Sincronização e Transparência

* **Quadro de Gestão Visível:** O grupo deve manter um quadro Kanban (GitHub Projects, Trello ou equivalente) atualizado com as tarefas em andamento, acessível à diretoria para acompanhamento assíncrono de bloqueios.
* **Checkpoint Mensal de Heads:** O *Head* (ou representante designado) deve participar da reunião mensal de alinhamento com a diretoria (máximo de 30 minutos) para reportar progresso, solicitar recursos e identificar sinergias com outros grupos.
* **Apresentação Pública (Demo Day):** Ao menos uma vez por semestre, o grupo deve realizar uma apresentação aberta aos demais membros da liga (ou comunidade acadêmica) demonstrando os resultados teóricos e práticos do ciclo.

### 4.4. Critérios de Engajamento e Cultura

* **Acompanhamento de Frequência e Entregas:** O *Head* é responsável por monitorar a participação ativa dos membros. Caso um integrante apresente inatividade injustificada (ausência em mais de 3 encontros consecutivos ou ausência de entregas no mês), o *Head* deve notificar a diretoria para mediação ou realocação da vaga.
* **Ambiente de Aprendizado Seguro:** Todos os grupos devem seguir o Código de Conduta da liga, garantindo que membros iniciantes tenham suporte adequado na etapa teórica antes de assumirem responsabilidades críticas nas entregas práticas.

## 5. Suporte da Diretoria

Em contrapartida ao cumprimento deste contrato, a diretoria compromete-se a fornecer:

* Infraestrutura digital (acesso à organização no GitHub, canais dedicados no Discord/Slack e ferramentas de gestão);
* Apoio institucional para divulgação de eventos, *workshops* e emissão de certificados de horas complementares aos membros ativos;
* Mediação de conflitos e apoio na captação de novos integrantes durante os processos seletivos.

## 6. Aceite e Revisão

Este contrato entra em vigor no início de cada ciclo semestral. Exceções pontuais decorrentes da natureza técnica de algum grupo específico (ex.: requisitos de segurança ou infraestrutura) devem ser formalizadas junto à diretoria na primeira reunião de alinhamento do semestre.

**Data de Vigência:** \_\_ / \_\_ / 202\_\_

* **Diretoria da Liga:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
* **Head do Grupo (\[Nome do Grupo\]):** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_