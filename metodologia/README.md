<p align="center">
  <img src="assets/header-isabelly.png" alt="Isabelly de S. Rodrigues" width="700px">
</p>

## Sobre mim

Olá! Sou a **Isabelly**, tenho 20 anos e estudo **Banco de Dados na FATEC Jessen Vidal**, em São José dos Campos. Estagiei em análise de dados na **Ericsson** e hoje sou **Analista de Dados Jr. na Nestlé**.

---

<h3 align="center">Por que a FATEC</h3>

> *Meu irmão também cursou **Banco de Dados** e foi a minha primeira inspiração.*

Ele e eu pegamos gerações diferentes de código e de curso, mas o mesmo cenário: uma área de tecnologia que só se expandia. Ver o caminho dele me ensinou que a FATEC seria quem me guiaria profissionalmente.

<h3 align="center">A escolha por São José dos Campos</h3>

Escolhi a **FATEC de São José dos Campos** sabendo o que isso custava: viajar de uma cidade para outra no período noturno, ao fim do dia. Na sala eu era a mais nova, cercada de colegas que já tinham a primeira graduação.

> *Em vez de me intimidar, isso me deu pressa de aprender e a certeza de estar no lugar certo.*

---

Venho de um background em **ciência de dados**: gosto de entender o dado de ponta a ponta, de onde ele vem, como se organiza e que decisão ele precisa sustentar. Transito entre dados, código e negócio, o que me permite transformar necessidades reais em soluções que fazem sentido para quem usa.

Desde 2024, cada semestre me trouxe um cliente real e um problema novo, e passei por Python, Java, Docker, Vue e bancos relacionais e NoSQL. Fui desenvolvedora, Scrum Master e, hoje, Product Owner.

Quero me aprofundar em **back-end e engenharia de dados**, criando sistemas com código confiável o suficiente para sobreviver aos próximos releases; ou pelo menos até a próxima reunião de deploy.

## Contato

- [LinkedIn](https://www.linkedin.com/in/isabelly-rdgs/)

## Meus Projetos

Cada semestre trouxe um desafio novo, então o domínio cresce em degraus. Nota de **1** (primeiro contato, com ajuda) a **5** (referência, ensino outras pessoas), refletindo o que apliquei naquele projeto.

<details>
  <summary><strong>2026-2 · Índice</strong></summary>

No segundo semestre de 2026, desenvolvemos o **Índice**, uma plataforma de gestão e análise inteligente de documentos técnicos de engenharia (um EDMS), criada para a **Akaer**, empresa de engenharia e tecnologia que atua nos setores aeroespacial, de defesa e industrial. O projeto foi **concluído e entregue**, organizado em três sprints entre setembro e novembro: ingestão e NoSQL, LLM e fluxo de revisão, e segurança e experiência do usuário.

O problema do cliente é conhecido de quem trabalha com documentação técnica: arquivos espalhados, sem padrão de nomenclatura e sem visão clara de qual revisão está vigente. Isso gera tempo perdido, retrabalho e o risco de decidir com base em informação desatualizada. O Índice propõe centralizar o envio dos documentos, padronizar sua identificação, classificá-los com apoio de IA, permitir busca por conteúdo com resumos e proteger o acervo com controle de acesso por perfil e nível de sigilo, em conformidade com a LGPD.

O projeto foi desenvolvido pela equipe **Pragma**, com sete integrantes organizados em Scrum, e meu papel foi o de **Product Owner**.

<h1 align="center"> Índice </h1>

<p align="center">
  <a href="https://github.com/Pragma-Co/indice" target="_blank">
    <img src="https://img.shields.io/badge/Acesse%20o%20Repositório-white?style=for-the-badge&logo=github&logoColor=black" alt="GitHub Repo"/>
  </a>
</p>

<br>

#### Tecnologias Utilizadas

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=python,django,postgres,mongodb,vue,ts,docker,git,github,githubactions,figma,jira,vscode&theme=light)](https://skillicons.dev)

</div>

#### Contribuições Pessoais

<details>
<summary><strong>Discovery e escopo do MVP</strong></summary>

Entrei no Índice como Product Owner, e o primeiro desafio foi menos técnico do que parecia: as expectativas sobre o que um EDMS deveria entregar ainda não estavam alinhadas entre o cliente e o time. Para a Akaer, um sistema de gestão documental é, antes de tudo, controle de revisão, aprovação formal e sigilo, e não apenas um lugar para guardar arquivos. Fiz o *discovery* a partir de referências de mercado sobre GED e EDMS e de um roteiro de dez passos de implantação, e com isso estabeleci a régua do MVP. Escrevi a declaração do problema, defini o KPI de sucesso (reduzir o tempo para encontrar um documento relevante) e a contra-métrica (não aumentar a taxa de documentos desatualizados ou mal classificados), e negociei o escopo com clareza sobre o que entra no MVP (envio, padrão mínimo de identificação, busca simples) e o que fica fora (exploração avançada e segurança completa, deixadas para as sprints seguintes).

</details>

<details>
<summary><strong>Planejamento e priorização</strong></summary>

Para a estratégia virar execução, fiz o **planejamento e a priorização**: o backlog do produto, com 13 user stories ranqueadas por prioridade, estimadas em story points e rastreadas até seis requisitos funcionais e cinco não funcionais. Cada história ganhou critérios de aceite no formato Dado/Quando/Então e cards quebrados em backend e frontend, com descrição, DoR, DoD e dependências explícitas no Jira. Defini também o plano de rollout, em três etapas (MVP interno, validação ampliada e camada de segurança), e mantive a matriz de riscos e dependências atualizada. Um ponto de método foi trabalhar sempre à frente do time: enquanto a equipe executava a Sprint 1, eu já refinava as sprints seguintes (histórias, critérios de aceite, DoR e dependências), para os caminhos estarem organizados de antemão e a equipe nunca ficar esperando definição. O ganho foi o time chegar a cada sprint sabendo o que fazer, em que ordem e o que significava estar pronto, com os bloqueios visíveis antes de virarem atraso.

</details>

<details>
<summary><strong>Metas por sprint</strong></summary>

O que organizou tudo foi um **sistema de metas por sprint**, o *Sprint Goal* do Scrum amarrado ao *Product Goal*: cada ciclo tinha uma meta de negócio, e não uma lista de tarefas. Com ele apliquei o que chamo de **"sorriso da Mona Lisa"**: antes de pintar o quadro inteiro, entregar com acabamento a parte que carrega mais valor e que o cliente reconhece de imediato. No mercado isso é **priorização por valor** (valor contra esforço), entrega em **fatias verticais** que atravessam banco, API e tela, e foco em *time-to-value*, o tempo até o cliente ver algo útil. Na prática, a Sprint 1 teve como meta centralizar e encontrar documentos (envio, padrão mínimo de identificação, busca simples e visualização), porque era a dor central da Akaer e o que movia o KPI. A Sprint 2 teve como meta chegar rápido ao que importa, com busca por conteúdo e resumo por IA. A Sprint 3 teve como meta proteger o acervo, com acesso e sigilo. Deixei de fora do início o que era "perfumaria", como a exploração avançada, justamente para não entregar um pouco de tudo e nada completo. O ganho foi o cliente ter valor percebido desde a primeira sprint, validar cedo e reduzir o risco de construir o que ninguém usaria, o que é o *cost of delay* em termos de negócio: cada semana sem a funcionalidade principal custa mais do que um acabamento adiado.

</details>

<details>
<summary><strong>Wireframes</strong></summary>

Antes de qualquer tela existir, fiz os **wireframes** no Figma (navbar por perfil, tabela de documentos, painel do gestor e modais), e nos cards de frontend o wireframe anexado era parte do critério de pronto. O ganho foi uma referência única para o time e para o cliente: decisões de design foram tomadas no protótipo, e não no meio do código, o que reduz retrabalho e custo de mudança.

</details>

<details>
<summary><strong>Perfis e grupos de acesso</strong></summary>

A decisão mais estrutural foi **mapear os perfis e os grupos de acesso**. A partir das respostas do cliente, que recomendou controle por perfil e permissão em vez de um simples "usuário existe", defini quatro papéis: Funcionário, Autor, Gestor e Administrador. A regra que evitou ambiguidade foi registrar que o **Autor não é um perfil separado**: todo autor é um funcionário, considerado autor apenas em relação ao documento que criou. Sobre essa base mapeei os **grupos de acesso**, por departamento ou projeto, associados aos níveis de sigilo, e deixei explícito quem aprova o quê: o gestor técnico modera envios, revisões e pedidos de acesso da própria área, e pode haver mais de um gestor por área para não gargalar a fila de aprovação. O ganho foi uma base única da qual saíram a navbar por perfil, o painel do gestor e as permissões de cada tela.

</details>

<details>
<summary><strong>Sigilo e restrições de acesso</strong></summary>

Com perfis e grupos definidos, o requisito central de segurança era o *need-to-know*: quem não tem permissão não deve nem encontrar o documento na busca. Especifiquei a classificação por níveis de sigilo (de Público a Sigiloso), o acesso por perfil e por grupo e o pedido de acesso com justificativa, aprovado ou recusado pelo gestor. O time entregou as **restrições de acesso**, e o ganho foi o cliente poder tratar um documento sensível como sensível de verdade, e não como uma pasta escondida, com governança de LGPD e segurança da informação (consentimento granular, anonimização de autoria, blacklist de hashes e auditoria imutável).

</details>

<details>
<summary><strong>Experiência do usuário</strong></summary>

Cuidei também da **experiência do usuário**, com um critério de negócio: o KPI do produto é o tempo para achar o documento certo, então cada decisão de interface tinha de reduzir esforço de interpretação. Mapeei a jornada por perfil, para que cada pessoa veja só o menu que usa; pedi destaque visual claro para os status Vigente, Em Revisão e Obsoleto, evitando o erro caro de usar uma versão antiga; e defini os campos da listagem (código, revisão, status, responsável, sigilo) para que o usuário reconheça o documento certo sem abri-lo. Para dar **acessos rápidos**, priorizei trechos destacados nos resultados de busca, biblioteca pessoal de favoritos, histórico de buscas recentes e notificações de novas versões. Trabalhei com o time para que o botão de nova revisão ficasse desabilitado, com explicação, enquanto outra revisão aguarda aprovação, evitando submissões concorrentes. O ganho é menos cliques, menos dúvida e menos retrabalho, que é exatamente o que a contra-métrica protege.

</details>

<details>
<summary><strong>Categorização automática</strong></summary>

Outra entrega do time foi a **categorização automática dos documentos no fluxo de upload**, com o treinamento do modelo de classificação. O problema era que ninguém deveria precisar ajustar manualmente a classificação de cada arquivo, e o risco era a base se encher de documentos mal classificados, exatamente a contra-métrica do projeto. Como PO, priorizei isso como débito técnico da Sprint 2 e exigi, nos cards, o dicionário e a taxonomia homologados como pré-requisito. O meio foi um pipeline de extração e pré-processamento textual seguido de um classificador que devolve categoria e tags sem depender de APIs externas. O ganho é que as tags alimentam a busca por conteúdo, os resumos e os agrupamentos temáticos.

</details>

<details>
<summary><strong>Validações com o cliente</strong></summary>

Ao longo das três sprints fui a pessoa que **direcionou as dúvidas do MVP**, no planejamento e durante o desenvolvimento. Cada sprint teve uma rodada de validação com o cliente, por exemplo o que acontece com uma revisão reprovada, se a versão vigente continua visível enquanto uma nova aguarda aprovação e o que fazer com a autoria de quem foi desativado. Conduzi a validação do fluxo completo de revisão (Elaboração → Revisão Técnica → Revisão de Qualidade → Aprovação → Publicação) e registrei cada resposta como decisão. O ganho foi reduzir ambiguidade antes de chegar ao código.

</details>

#### Hard Skills

| Área | Competência | Nível |
|---|---|:---:|
| **Gestão de produto e engenharia de requisitos** | Product Owner | ★★★★☆ |
|  | Engenharia de requisitos | ★★★★☆ |
|  | Product Backlog e user stories | ★★★★★ |
|  | Critérios de aceite, DoR e DoD | ★★★★★ |
|  | Jira | ★★★★★ |
|  | Priorização por valor (valor x esforço) | ★★★★☆ |
|  | Sprint Goal e Product Goal | ★★★★☆ |
|  | Entrega incremental em fatias verticais | ★★★★☆ |
| **Domínio de EDMS e documentos técnicos** | EDMS/GED | ★★★★☆ |
|  | Controle de revisão e fluxos de aprovação | ★★★★☆ |
|  | Need-to-know e classificação de sigilo | ★★★★☆ |
| **Prototipação e design de interface** | Figma | ★★★★☆ |
|  | Wireframes e componentes | ★★★★☆ |
|  | Design de fluxos por perfil | ★★★★☆ |
| **Perfis, permissões e controle de acesso** | Mapeamento de perfis | ★★★★☆ |
|  | Níveis de sigilo e need-to-know | ★★★★☆ |
|  | Fluxo de aprovação e revisão | ★★★★☆ |
|  | Grupos de acesso por área e projeto | ★★★★☆ |
| **Experiência do usuário e acessos rápidos** | Jornada por perfil | ★★★★☆ |
|  | Acessos rápidos (favoritos, histórico, notificações) | ★★★★☆ |
|  | Hierarquia visual de status | ★★★★☆ |
|  | Priorização guiada por KPI | ★★★★☆ |
| **Classificação de documentos e IA** | Taxonomia e classificação de documentos | ★★★☆☆ |
|  | Pré-processamento textual (conceito) | ★★★☆☆ |
|  | Critérios de qualidade para IA | ★★★☆☆ |
| **LGPD e segurança da informação** | LGPD | ★★★★☆ |
|  | Segurança da informação | ★★★★☆ |
|  | Auditoria e rastreabilidade | ★★★★☆ |
|  | Modelagem de perfis e permissões | ★★★★☆ |

<details>
<summary>Como desenvolvi cada área</summary>

**Gestão de produto e engenharia de requisitos**
Ser Product Owner de um EDMS exigiu transformar conversas com o cliente em requisitos concretos: problema, métricas, escopo, regras de negócio, requisitos funcionais e não funcionais e critérios de aceite.

**Domínio de EDMS e documentos técnicos**
Para especificar o produto, precisei aprender como funciona a gestão documental de engenharia: taxonomia, codificação, controle de revisão, fluxo de aprovação e controle de acesso.

**Prototipação e design de interface**
Prototipar o estilo visual, as telas e os componentes no Figma deu ao time uma referência única antes da implementação, evitando decisões de design no meio do código.

**Perfis, permissões e controle de acesso**
Mapear quem vê, edita, revisa e aprova, e transformar isso em níveis de sigilo e grupos, me ensinou a tratar acesso como requisito de produto desde o início.

**Experiência do usuário e acessos rápidos**
Ligar cada decisão de interface ao KPI do produto, o tempo para achar o documento certo, me ensinou a tratar UX como requisito de negócio e não como acabamento.

**Classificação de documentos e IA**
Acompanhar a categorização automática no upload mostrou que um modelo só é útil se a taxonomia por trás dele estiver bem definida e validada.

**LGPD e segurança da informação**
Traduzir exigências legais em tarefas implementáveis, como consentimento por cláusula, anonimização e auditoria imutável, e validar o resultado com o mentor, me ensinou a tratar privacidade como requisito desde o início.

</details>

#### Soft Skills

| Competência | Nível | Como apliquei |
|---|:---:|---|
| **Negociação e gestão de escopo** | ★★★★☆ | Cliente e time enxergavam o EDMS de formas diferentes, e meu papel foi aproximá-los. Usar roteiros de implantação e perguntas de validação para decidir o que entra agora e o que fica para depois me ensinou que priorizar é também dizer quando. |
| **Comunicação com stakeholders** | ★★★★★ | Formular perguntas específicas, apresentar alternativas e registrar cada resposta como decisão reduziu ambiguidades antes que chegassem ao código. |
| **Liderança por clareza** | ★★★★★ | Um DoR explícito, uma dependência visível e um wireframe anexado removeram bloqueios antes que eles aparecessem. Liderei dando contexto ao time, e não ordens. |
| **Responsabilidade e integridade** | ★★★★★ | Buscar a validação do mentor para o documento de segurança, em vez de assumir que estava tudo coberto, é uma postura que quero levar para qualquer produto que envolva dados sensíveis. |

</details>

<details>
  <summary><strong>2026-1 · SCA</strong></summary>

Em parceria com a empresa **SIATT** (Sistemas Integrados de Alto Teor Tecnológico), referência em sistemas inteligentes de defesa e segurança situada em São José dos Campos, a equipe **Steam Ducks** desenvolveu o **SCA**, um sistema web avançado de controle, auditoria e análise de custos e materiais para projetos de engenharia complexos. O sistema foi construído sobre uma arquitetura de dados robusta em camadas (silver/gold), permitindo a ingestão massiva e estruturada de dados via múltiplos formatos de arquivos CSV, o monitoramento em tempo real das execuções de importação de pipelines, o rastreio de falhas de consistência e a visualização dinâmica de indicadores financeiros em dashboards gerenciais interativos.

O ecossistema consolida rankings avançados de materiais por impacto financeiro e criticidade, custos detalhados por projeto, composição estruturada de orçamentos e histórico auditável de execuções. O backend foi desenvolvido em **Python** utilizando **Django REST Framework (DRF)**, seguindo estritamente o ciclo de desenvolvimento guiado por testes (**TDD** - *Red → Green → Refactor*), enquanto o frontend foi construído com **Vue.js 3** e **TypeScript**, garantindo alta reatividade, robustez nos serviços de API e tipagem estática ponta a ponta.

<h1 align="center"> SCA </h1>

<p align="center">
  <a href="https://github.com/Steam-Ducks/sca-server" target="_blank">
    <img src="https://img.shields.io/badge/Backend-black?style=for-the-badge&logo=github&logoColor=white" alt="sca-server"/>
  </a>
  <a href="https://github.com/Steam-Ducks/sca-client" target="_blank">
    <img src="https://img.shields.io/badge/Frontend-black?style=for-the-badge&logo=github&logoColor=black" alt="sca-client"/>
  </a>
</p>

<br>

#### Tecnologias Utilizadas

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=python,django,vue,ts,docker,postgres,git,github,vscode&theme=dark)](https://skillicons.dev)

</div>

#### Contribuições Pessoais

<details>
<summary><strong>Visão geral da atuação</strong></summary>

O projeto exigia a construção de todo o subsistema de ingestão, validação de regras de negócio de CSVs e trilhas de auditoria, além da evolução do dashboard financeiro com filtros temporais dinâmicos e rankings analíticos. Atuei de forma integral em toda a stack, desenvolvendo em paralelo no `sca-server` e no `sca-client`.

</details>

<details>
<summary><strong>Carregamento e validação de CSVs</strong></summary>

A feature de base era **colocar dado confiável dentro do sistema**. Fiz o processo de carregamento de CSVs e suas validações: no módulo de importações (`imports/`), schemas estritos para os 11 tipos de arquivo suportados e um motor de validação linha a linha que separa erros críticos de avisos operacionais, com logs persistidos de cada execução. O ganho é que dado ruim é barrado antes de chegar às camadas silver/gold, e um aviso não trava a carga inteira. O meio foi Python com Django REST Framework, sob TDD, o que manteve cada regra testada.

</details>

<details>
<summary><strong>Monitoramento e auditoria</strong></summary>

Dado carregado só gera confiança se for **visível**. Por isso criei o módulo de monitoramento (`monitoring/`), com seletores encadeados, cálculo de duração de tarefas e uma suíte de 88 testes unitários, e construí inteiramente a tela de Auditoria no frontend: upload de arquivos, aba de falhas com paginação avançada e histórico de execuções, com os carregamentos e seus eventos acompanhados de ponta a ponta. O ganho é rastreabilidade: quem opera vê o que entrou, o que falhou e por quê, sem abrir o banco. O meio foram serviços tipados em Vue 3 e TypeScript, que tornaram a tela resiliente a falhas de rede.

</details>

<details>
<summary><strong>Dashboard financeiro</strong></summary>

Fechando o ciclo do dado, estruturei os filtros de período do dashboard com queries baseadas em objetos `Q()` do Django ORM e implementei os rankings de materiais por impacto financeiro (`get_top_materials_by_financial_impact`) e os custos consolidados por projeto (`CostByProjectView`), para a análise financeira nascer do mesmo dado auditado.

</details>

<details>
<summary><strong>Identidade visual</strong></summary>

Para o sistema ter **cara de produto**, criei também a identidade visual do SCA. O ganho foi que importações, auditoria e dashboard passassem a ser percebidos como um mesmo sistema, com linguagem visual consistente para quem opera.

</details>

#### Hard Skills

| Área | Competência | Nível |
|---|---|:---:|
| **Python e Django REST Framework** | Python | ★★★★☆ |
|  | Django REST Framework | ★★★★☆ |
|  | Selectors e serializers | ★★★★☆ |
|  | TDD com Pytest | ★★★★☆ |
| **Arquitetura de dados em camadas e PostgreSQL** | PostgreSQL | ★★★★☆ |
|  | Arquitetura silver/gold | ★★★★☆ |
|  | Consultas com filtros dinâmicos e agregações | ★★★★☆ |
| **Vue.js 3 e TypeScript no Front-end** | Vue.js 3 | ★★★★☆ |
|  | TypeScript | ★★★★☆ |
|  | Serviços de API e tratamento de erros | ★★★★☆ |
| **Testes automatizados, Qualidade e DevOps** | Pytest e Vitest | ★★★★☆ |
|  | SonarCloud | ★★★☆☆ |
|  | Docker | ★★★☆☆ |
|  | Git e GitHub | ★★★★☆ |
| **Identidade visual** | Identidade visual | ★★★★☆ |
|  | Design de interface | ★★★★☆ |

<details>
<summary>Como desenvolvi cada área</summary>

**Python e Django REST Framework**
Desenvolver os módulos de ingestão (`imports/`) e monitoramento (`monitoring/`) do zero me exigiu maestria na organização de seletores, serializadores e visões, mantendo o ecossistema estritamente testado sob TDD.

**Arquitetura de dados em camadas e PostgreSQL**
Trabalhar com o modelo de dados silver/gold e consultas analíticas otimizadas aprofundou minha capacidade de lidar com ciclos completos de tratamento, agregação e exposição de dados de negócio.

**Vue.js 3 e TypeScript no Front-end**
Criar serviços tipados e estruturados para consumo de APIs complexas garantiu resiliência a falhas de rede e confiabilidade visual para o operador do sistema.

**Testes automatizados, Qualidade e DevOps**
Implementação de testes robustos com Pytest e Vitest, compartilhamento de fixtures, integração com SonarCloud e versionamento semântico integrado ao fluxo de CI/CD.

**Identidade visual**
Definir a identidade visual do sistema aproximou design e produto: as decisões de cor, forma e tom deram unidade a telas que nasceram de módulos diferentes.

</details>

#### Soft Skills

| Competência | Nível | Como apliquei |
|---|:---:|---|
| **Autonomia e entrega de ponta a ponta** | ★★★★★ | Conduzir módulos inteiros do sistema — desde a concepção do modelo de dados até os componentes visuais de interface — consolidou minha maturidade técnica para entregar valor sem dependências constantes. |
| **Visão sistêmica em camadas** | ★★★★★ | Acompanhar o ciclo do dado desde a ingestão bruta no banco até a representação visual nos gráficos permitiu manter consistência total nos contratos de API. |
| **Rigidez com qualidade e cenários limite** | ★★★★☆ | Expandir os testes para cobrir campos nulos, falhas inesperadas e exceções de contrato mudou minha percepção sobre o que realmente significa um software pronto para produção. |

</details>

<details>
  <summary><strong>2025-2 · Tráfegou</strong></summary>

O projeto "Tráfegou! – Monitoramento de Tráfego Inteligente" foi desenvolvido pela equipe **Steam Ducks** para atender a uma demanda real da **Prefeitura de São José dos Campos**.

A plataforma consolida um mapa georreferenciado com indicadores relevantes, classifica regiões por níveis de criticidade e automatiza o disparo de alertas (com integração ao bot do Telegram) vinculados a protocolos de ação previamente definidos.

<h1 align="center"> Tráfegou </h1>

<div align="center">
  <img src="./assets/trafegou-gif1.gif" width="500"/>
</div>

<p align="center">
  <a href="https://github.com/Steam-Ducks/traffic-monitoring-system" target="_blank">
    <img src="https://img.shields.io/badge/Acesse%20o%20Repositório-black?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repo"/>
  </a>
</p>

<br>

#### Tecnologias Utilizadas

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=java,spring,maven,vue,docker,git,github&theme=dark)](https://skillicons.dev)

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/oracle/oracle-original.svg" width="48" height="48" alt="Oracle"/>

</div>

#### Contribuições Pessoais

<details>
<summary><strong>Escolha dos indicadores</strong></summary>

A primeira pergunta do time foi qual dado merecia virar tela. Participei dessa decisão e estruturei os componentes da interface a partir dela, para que cada indicador sustentasse uma ação do operador e o painel não virasse um mural de números.

</details>

<details>
<summary><strong>Label dinâmico do menu</strong></summary>

Fiz parte do **menu** do sistema, e a feature que ficou comigo foi o **label dinâmico** que resume a situação da cidade: ele acompanha o status geral mais predominante entre as regiões do mapa. O problema era dar ao operador uma resposta imediata, antes de abrir qualquer detalhe, e o ganho é ler "como está a cidade" num relance. O meio foi a reatividade do Vue 3: o label é derivado do mesmo estado compartilhado do trânsito, o composable `useTrafficStatus`, então muda junto com o mapa, sem lógica duplicada e sem risco de os dois mostrarem coisas diferentes.

</details>

<details>
<summary><strong>Cards por zona</strong></summary>

Para o detalhe, incluí os **cards com os indicadores de cada zona** da cidade, cada um com a pontuação numérica e a classificação da região. O ganho é comparar as zonas lado a lado e ver de imediato qual está pior. O meio foram componentes reutilizáveis em Vue, alimentados pela mesma fonte de dados do mapa, de modo que um card, o label e o mapa sempre contam a mesma história.

</details>

<details>
<summary><strong>Vias críticas e alertas</strong></summary>

A feature mais crítica era saber **quais vias exigem atenção primeiro**. Fiz a lógica das piores ruas no *service* de levels (`LevelService`), em Java com Spring Boot, e a expus no endpoint `GET /worst`. Manter a regra na camada de service, e não no controller ou no frontend, foi a decisão de meio: a resposta saiu como contrato, uma rua por região já classificada por severidade, e o ganho foi um frontend simples e reativo. No cliente, entreguei o módulo de alertas (`TrafficAlertsSidebar.vue`), em que a via crítica já chega pronta para virar protocolo de ação.

</details>

<details>
<summary><strong>Gráficos de desempenho</strong></summary>

Para mostrar **se o trânsito está melhor ou pior que o normal**, construí o gráfico de desempenho por hora (`LineChart`) e o de comparação semanal de velocidade (`DoubleBarChart`), com Chart.js e vue-chartjs, reproduzindo com fidelidade o design feito no Figma. O recurso de design não era enfeite: ele evitou retrabalho entre o que foi prototipado e o que foi entregue.

</details>

<details>
<summary><strong>DevOps e infraestrutura</strong></summary>

Além do código, enfrentei o lado de **DevOps**. Organizei no Confluence como a equipe trabalharia e cobriria todos os critérios de um sistema bem atendido em DevOps, transformando práticas soltas em um acordo documentado e consultável. O ganho foi o time saber, antes de dar o projeto como pronto, o que ainda precisava existir. Também ajudei na configuração do banco em nuvem e no pipeline de coleta, para entender o caminho do dado até a tela.

</details>

#### Hard Skills

| Área | Competência | Nível |
|---|---|:---:|
| **Vue.js 3 e TypeScript** | Vue.js 3 | ★★★☆☆ |
|  | TypeScript | ★★★☆☆ |
|  | Composables e reatividade | ★★★☆☆ |
|  | Componentes de dashboard (cards e labels dinâmicos) | ★★★☆☆ |
| **Java e Spring Boot** | Java | ★★★★☆ |
|  | Spring Boot | ★★★☆☆ |
|  | APIs REST | ★★★☆☆ |
|  | Regras de negócio na camada de service | ★★★☆☆ |
| **Visualização de dados** | Chart.js e vue-chartjs | ★★★☆☆ |
|  | Visualização de dados | ★★★★☆ |
| **Infraestrutura e Banco de Dados** | Docker | ★★☆☆☆ |
|  | Oracle Cloud e SQL Developer | ★★☆☆☆ |
|  | Scheduled tasks | ★★☆☆☆ |
| **DevOps e documentação de processos** | DevOps | ★★★☆☆ |
|  | Confluence | ★★★☆☆ |
|  | Documentação de processos | ★★★★☆ |
|  | Git e GitHub | ★★★☆☆ |

<details>
<summary>Como desenvolvi cada área</summary>

**Vue.js 3 e TypeScript**
Compartilhar o estado do trânsito entre o dashboard e o mapa me levou a usar composables para centralizar a lógica com uma única fonte da verdade.

**Java e Spring Boot**
O endpoint de piores ruas me obrigou a pensar na resposta como um contrato: uma rua por região, já classificada por severidade, para manter o frontend simples e reativo.

**Visualização de dados**
Transformar decisões de produto sobre recortes temporais em visualizações fiéis ao Figma foi um exercício de unir dado e design.

**Infraestrutura e Banco de Dados**
Ajudar na configuração do banco em nuvem e no pipeline de coleta mostrou como os dados chegam ao sistema antes de qualquer tela.

**DevOps e documentação de processos**
Transformar os critérios de um sistema bem atendido em DevOps em uma página do Confluence deu ao time um combinado claro do que cobrir e como acompanhar.

</details>

#### Soft Skills

| Competência | Nível | Como apliquei |
|---|:---:|---|
| **Visão de produto** | ★★★★☆ | Participar da escolha dos indicadores me tirou do papel de quem apenas implementa. Passei a perguntar qual decisão cada métrica sustenta e se ela cabe no que podemos entregar. |
| **Atenção a detalhes** | ★★★★☆ | Reproduzir o design do Figma com fidelidade e sugerir melhorias de responsividade e UI/UX fez parte do cuidado com a experiência de quem usa o sistema todo dia. |

</details>

<details>
  <summary><strong>2025-1 · Pontual</strong></summary>

Em parceria com a empresa **Altave**, a equipe **Steam Ducks** desenvolveu um sistema web para monitoramento de funcionários terceirizados em áreas de manutenção. O sistema permite cadastrar empresas e profissionais com fotos, filtros completos, dashboard interativo e extração de relatórios de horas trabalhadas.

Atuei como **Scrum Master**, além de cuidar da cobertura de testes do backend.

<h1 align="center"> Pontual </h1>

<div align="center">
  <img src="./assets/pontual.gif" alt="Demonstração do Pontual" width="500">
</div>

<p align="center">
  <a href="https://github.com/Steam-Ducks/point-system" target="_blank">
    <img src="https://img.shields.io/badge/Acesse%20o%20Repositório-white?style=for-the-badge&logo=github&logoColor=black" alt="GitHub Repo"/>
  </a>
</p>

<br>

#### Tecnologias Utilizadas

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=java,spring,vue,git,supabase,postgres,figma,github,idea,vscode&theme=light)](https://skillicons.dev)

</div>

#### Contribuições Pessoais

<details>
<summary><strong>Papel de Scrum Master</strong></summary>

Assumi o papel de Scrum Master para cuidar dos dois lados: o alinhamento humano e a qualidade técnica. O projeto seguiu um modelo de **subgrupos por especialidade**, e boa parte do meu trabalho foi fazer essa estrutura funcionar.

</details>

<details>
<summary><strong>Bloqueios e retrospectivas</strong></summary>

Para o fluxo do time, mapeei os **bloqueios** e mantive um fluxo contínuo de **retrospectivas**, documentadas em atas formais. O ganho foi transformar cada atrito em ação a cada ciclo, sem deixá-lo acumular. Os subgrupos de back-end e front-end conversavam por campos de afinidade e também abriam espaço para trocas de negócio e de experiência entre eles. Isso funcionou como comunidades de prática: o ganho foi profundidade técnica em cada área sem formar silos.

</details>

<details>
<summary><strong>Relatórios e ADRs</strong></summary>

Para o cliente e o Product Owner, produzi relatórios de **disponibilidade para as validações** e de **decisões de tecnologia**, no formato de ADRs (*Architecture Decision Records*), que registram contexto, alternativas e a escolha feita. O ganho foi que as validações tinham data certa e cada decisão técnica ficava rastreável, inclusive para quem entrasse depois.

</details>

<details>
<summary><strong>Refinamento e folga de capacidade</strong></summary>

Conduzi as reuniões de **refinamento do backlog**, em que equipe e Product Owner separavam as user stories, buscando clareza entre o que era desejável e o que era viável. Também planejei uma **folga de capacidade** (*slack*) em cada sprint, para reservar reuniões a dúvidas, opiniões e melhorias, em vez de encher o ciclo só de entrega.

</details>

<details>
<summary><strong>Estimativa, Swagger e testes</strong></summary>

Mantive o time atento a registrar prazos e bloqueios e a **pontuar os cards em conjunto**, para que a estimativa não ficasse restrita ao Product Owner. Quem desenvolve sabe quantas horas consegue entregar para a sua dificuldade, e o acompanhamento no Jira passou a refletir isso. No lado técnico, tive o **primeiro contato com o Swagger**, a documentação interativa da API do Pontual, em que dá para autenticar pelo endpoint de login, usar o token no *authorize* e testar cada rota sem montar requisições à mão. O ganho foi enxergar o contrato da API como produto, algo que o time e o cliente conseguem consultar. Escrevi testes unitários em Java com JUnit e Mockito para sete controllers, configurei o banco H2 para testes locais e participei de code reviews.

</details>

#### Hard Skills

| Área | Competência | Nível |
|---|---|:---:|
| **Java, Spring Boot e Testes** | Java | ★★★☆☆ |
|  | Spring Boot | ★★☆☆☆ |
|  | JUnit e Mockito | ★★★☆☆ |
|  | Swagger / documentação de API | ★★☆☆☆ |
| **Ambiente de testes (H2)** | Banco H2 | ★★☆☆☆ |
|  | Profiles do Spring | ★★☆☆☆ |
|  | Testes de integração | ★★☆☆☆ |
| **Gestão de sprints** | Jira | ★★★★☆ |
|  | Scrum | ★★★★☆ |
|  | Estimativa e acompanhamento de sprints | ★★★★☆ |
|  | Refinamento de backlog | ★★★★☆ |
|  | Estimativa colaborativa | ★★★★☆ |
|  | Gestão de capacidade (slack) | ★★★★☆ |
|  | Registro de decisões (ADR) | ★★★☆☆ |
|  | Git e GitHub | ★★★☆☆ |

<details>
<summary>Como desenvolvi cada área</summary>

**Java, Spring Boot e Testes**
Escrever testes com JUnit e Mockito para os sete controllers me fez enxergar o teste como parte do desenho da API.

**Ambiente de testes (H2)**
Configurar o H2 em memória com um profile separado deixou os testes rápidos e reproduzíveis.

**Gestão de sprints**
Acompanhar a distribuição de pontos por membro me deu uma forma objetiva de antecipar riscos de entrega.

</details>

#### Soft Skills

| Competência | Nível | Como apliquei |
|---|:---:|---|
| **Liderança e coordenação** | ★★★★☆ | Conduzir dailies, plannings e retrospectivas me ensinou que liderar um time é manter todos olhando para a mesma direção e remover o que atrapalha. |
| **Comunicação eficaz** | ★★★★☆ | Fui a interface constante com o Product Owner e stakeholders para alinhar expectativas e esclarecer requisitos. |
| **Gestão de pessoas** | ★★★☆☆ | Perceber sinais de sobrecarga ou bloqueio exigiu conversar individualmente e redistribuir tarefas com cuidado. |
| **Facilitação e melhoria contínua** | ★★★★☆ | Mapear bloqueios e manter retrospectivas em fluxo contínuo me ensinou que facilitar é transformar incômodo em ação, a cada ciclo. |
| **Colaboração entre especialidades** | ★★★★☆ | Subgrupos de back e front com espaço para trocar experiência e visão de negócio mostraram que especialização e integração se reforçam. |

</details>

<details>
  <summary><strong>2024-2 · Pacer</strong></summary>

O projeto "Pacer" foi desenvolvido como uma aplicação desktop em JavaFX para apoiar o processo de avaliação acadêmica de alunos e equipes ao longo das sprints, pela equipe **Steam Ducks**, com os professores do curso como clientes (o CADI, cliente interno).

<h1 align="center"> PACER </h1>

<div align="center">
  <img src="assets/recap-img1.jpeg" alt="Demonstração do Pacer" width="500">
  <img src="assets/recap-img2.jpeg" alt="Demonstração do Pacer" width="500">
</div>

<p align="center">
  <a href="https://github.com/Steam-Ducks/pacer-assessment-system" target="_blank">
    <img src="https://img.shields.io/badge/Acesse%20o%20Repositório-white?style=for-the-badge&logo=github&logoColor=black" alt="GitHub Repo"/>
  </a>
</p>

<br>

#### Tecnologias Utilizadas

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=java,maven,idea,git,github&theme=light)](https://skillicons.dev)

</div>

#### Contribuições Pessoais

<details>
<summary><strong>Contexto e primeiro contato</strong></summary>

O Pacer nasceu de uma necessidade do próprio curso: apoiar a **avaliação de alunos e equipes ao longo das sprints**, com os professores como clientes. Foi o meu **primeiro contato com Java e com programação orientada a objetos**, já que no semestre anterior tinha trabalhado só com VisualG e TypeScript, e o primeiro sistema desktop em JavaFX em que precisei pensar em regra de negócio, estado da tela e dados ao mesmo tempo. Construí as duas telas principais: a de avaliação individual e a de sprints.

</details>

<details>
<summary><strong>Tela de avaliação de alunos</strong></summary>

Na tela de alunos, o problema de negócio era garantir uma avaliação justa: cada pessoa tem um **saldo de pontos** para distribuir entre os colegas e não pode passar dele. Em vez de validar só no fim e devolver um erro, implementei um listener que monitora cada alteração nos *ComboBoxes* e bloqueia o excesso na hora. O ganho é que o estado inválido nem chega a existir, e a pessoa entende o limite enquanto preenche. Complementei com popups e mensagens contextuais para reduzir dúvidas no momento da avaliação.

</details>

<details>
<summary><strong>Tela de sprints e importação CSV</strong></summary>

Na tela de sprints, a necessidade era **montar o calendário do semestre sem trabalho manual**. Fiz o pop-up de cadastro de sprint, o preenchimento da tabela e a duração definida por *date pickers* de início e fim, respeitando a periodicidade e a quantidade de sprints que cabem em um semestre. Para cadastrar tudo de uma vez, criei o **modo em lote por importação de CSV**: a classe `SprintList` abre o arquivo, lê linha a linha, separa cada linha em um objeto e integrei o resultado ao banco. O ganho foi trocar vários cadastros individuais por uma única importação. Também estruturei o carregamento dinâmico das equipes e a validação das notas, para que cada critério acadêmico virasse um limite concreto na interface, e usei layouts dinâmicos (VBox e HBox) para as telas se adaptarem a cenários diferentes.

</details>

<details>
<summary><strong>Controllers e camadas</strong></summary>

Foi aqui que entendi **controllers e camadas** em Java. Eu nunca tinha tido controle sobre camadas, e as declarações eram confusas. Separar o que é tela, o que é controle e o que é banco me deu noção de como o banco se comporta nas pastas e nas chamadas. Modelei as classes de domínio `notaAluno` e `notaSprint`, que foram a minha porta de entrada para pensar em objetos (cada nota com seu estado e suas regras) em vez de funções soltas, separando regra de negócio de layout (FXML), e usei um `styles.css` pelo recurso de *stylesheets* do JavaFX para padronizar o estilo de todas as telas. O ganho foi uma interface coerente sem repetir estilo em cada tela. E, à medida que passei a compreender melhor as camadas, consegui evitar chamadas redundantes entre elas. Configurei ainda o Maven com JavaFX, ControlsFX e JUnit, para o time executar e testar localmente.

</details>

<details>
<summary><strong>Experiência técnica</strong></summary>

**Experiência técnica:** o projeto me deu o ciclo completo de uma aplicação em Java, da interface ao banco. Os dados persistiam em **MySQL**, acessado pelo driver JDBC, de modo que cada tela que eu construí terminava numa gravação ou leitura real, e não em dados de exemplo. Aprender POO fazendo isso me ensinou o que a teoria não mostra: onde uma classe deve parar, quem chama quem e por que uma chamada repetida custa caro. Essa base de classes, camadas e acesso a dados é a que sustentou o Spring Boot dos semestres seguintes.

</details>

#### Hard Skills

| Área | Competência | Nível |
|---|---|:---:|
| **Java e JavaFX** | Java | ★★☆☆☆ |
|  | JavaFX | ★★☆☆☆ |
|  | Programação orientada a eventos | ★★☆☆☆ |
|  | Estilização com stylesheets (styles.css) | ★★☆☆☆ |
|  | DatePicker e popups modais | ★★☆☆☆ |
| **Java e programação orientada a objetos** | Programação orientada a objetos | ★★☆☆☆ |
|  | Classes de domínio e encapsulamento | ★★☆☆☆ |
|  | JDBC e MySQL | ★★☆☆☆ |
| **FXML e Arquitetura** | FXML | ★★☆☆☆ |
|  | Separação de responsabilidades | ★★★☆☆ |
|  | Modelagem de classes de domínio | ★★☆☆☆ |
|  | Controllers e arquitetura em camadas | ★★☆☆☆ |
| **Importação de dados e persistência** | Leitura de arquivos CSV | ★★☆☆☆ |
|  | Integração com banco de dados | ★★☆☆☆ |
|  | Cadastro em lote (bulk) | ★★☆☆☆ |
| **Gerenciamento de dependências** | Maven | ★★☆☆☆ |
|  | ControlsFX | ★☆☆☆☆ |
|  | JUnit | ★☆☆☆☆ |
|  | Git e GitHub | ★★☆☆☆ |

<details>
<summary>Como desenvolvi cada área</summary>

**Java e JavaFX**
Trabalhar com eventos, listeners e popups modais me ensinou como a interface reage e impede estados inválidos.

**Java e programação orientada a objetos**
Meu primeiro contato com Java foi também com POO: pensar em classes, objetos e responsabilidades, e ligar tudo a um banco real.

**FXML e Arquitetura**
Entender controllers e camadas me deu, pela primeira vez, controle sobre o caminho entre tela, regra e banco. Separar o layout declarativo da lógica deixou o código mais fácil de manter.

**Importação de dados e persistência**
Ler um CSV linha a linha, transformar cada linha em objeto e gravar no banco foi o primeiro contato com o caminho completo do dado, do arquivo até a tabela.

**Gerenciamento de dependências**
Configurar as dependências permitiu ao time executar e testar a aplicação localmente.

</details>

#### Soft Skills

| Competência | Nível | Como apliquei |
|---|:---:|---|
| **Atenção a regras de negócio** | ★★★☆☆ | Cada critério acadêmico virou uma validação concreta de limites e faixas de nota. |
| **Pensamento em componentes** | ★★☆☆☆ | Os layouts dinâmicos (VBox/HBox) me levaram a projetar telas que se adaptam a diferentes cenários. |
| **Experiência do usuário** | ★★☆☆☆ | Popups e mensagens contextuais existiam para reduzir dúvidas no momento da avaliação. |

</details>

<details>
  <summary><strong>2024-1 · Scientific Calculator</strong></summary>

O projeto "Scientific Calculator" foi desenvolvido durante o 1º semestre do curso como uma calculadora de terminal com amplo conjunto de operações matemáticas, pela equipe **Steam Ducks**, tendo os professores do curso como clientes (o CADI, cliente interno). Desenvolvida em VisualG nas duas primeiras sprints e reescrita em TypeScript nas duas últimas.

<h1 align="center"> Scientific Calculator </h1>

<div align="center">
  <img src="assets/sc-img1.jpeg" alt="Demonstração da Scientific Calculator" width="500">
</div>

<p align="center">
  <a href="https://github.com/Steam-Ducks/scientific-calculator">
    <img src="https://img.shields.io/badge/Acesse%20o%20Repositório-white?style=for-the-badge&logo=github&logoColor=black" alt="GitHub Repo"/>
  </a>
</p>

<br>

#### Tecnologias Utilizadas

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=ts,git,github&theme=light)](https://skillicons.dev)

![VisualG](https://img.shields.io/badge/VisualG-333333?style=for-the-badge&logo=visualstudio&logoColor=white)

</div>

#### Contribuições Pessoais

<details>
<summary><strong>Contexto e desafio</strong></summary>

O Scientific Calculator foi o meu primeiro projeto em equipe e o meu primeiro contato com o ritmo de entregas por sprint. O cliente eram os próprios professores, e o desafio era entregar uma calculadora de terminal com um conjunto amplo de operações, em que cada integrante ficava com uma operação que precisava conviver com as demais no mesmo menu. A minha parte foi a função de **juros compostos**, implementada nas duas fases do projeto, com uma restrição que definiu a abordagem: não usar `Math.pow` em nenhuma das duas linguagens.

</details>

<details>
<summary><strong>VisualG</strong></summary>

A fórmula é conhecida (o montante cresce com o capital multiplicado por *(1 + taxa)* elevado ao número de períodos), mas sem a função pronta de potência o problema deixa de ser decorar a fórmula e passa a ser raciocinar sobre ela. Nas duas primeiras sprints, em **VisualG**, modelei o algoritmo com variáveis tipadas e um laço `para` que acumula a potência, multiplicando o fator a cada período. O ganho foi enxergar como as estruturas de repetição sustentam qualquer cálculo e ter uma lógica que eu conseguia explicar passo a passo, o que importava para um cliente que também era avaliador.

</details>

<details>
<summary><strong>TypeScript</strong></summary>

Nas duas últimas sprints, a mesma entrega foi reescrita em **TypeScript**, e a regra de negócio não mudou: mantive o mesmo laço manual com `for`, agora com tipagem estática e a entrada do terminal tratada com `prompt-sync`. Como o resultado é um valor financeiro, formatei a saída com `.toFixed(2)`, em duas casas decimais, que é o que quem lê o resultado espera. O ganho foi uma conversão fiel: trocar a linguagem sem trocar o raciocínio, que é o que torna uma migração segura.

</details>

<details>
<summary><strong>Versionamento</strong></summary>

Foi também onde o versionamento deixou de ser teoria. Passei a trabalhar com Git e GitHub em equipe, com commits semânticos e padronização em inglês, para o histórico contar o que cada mudança fazia. Para um primeiro semestre, saí com algo além da função pronta: a disciplina de cumprir a restrição do cliente, manter a consistência entre duas linguagens e entregar um pedaço que se encaixava no todo.

</details>

#### Hard Skills

| Área | Competência | Nível |
|---|---|:---:|
| **Lógica e VisualG** | Lógica de programação | ★★☆☆☆ |
|  | VisualG | ★★☆☆☆ |
|  | Estruturas de repetição e variáveis tipadas | ★★☆☆☆ |
| **TypeScript** | TypeScript | ★☆☆☆☆ |
|  | Funções tipadas | ★★☆☆☆ |
|  | Entrada e saída em terminal | ★★☆☆☆ |
| **Versionamento** | Git e GitHub | ★☆☆☆☆ |
|  | Commits semânticos | ★★☆☆☆ |

<details>
<summary>Como desenvolvi cada área</summary>

**Lógica e VisualG**
Fazer a potenciação na mão, com um laço acumulando o fator, me mostrou como as estruturas de controle sustentam qualquer programa.

**TypeScript**
Reescrever a mesma lógica com tipagem estática e entrada via terminal me fez prestar atenção em legibilidade e organização.

**Versionamento**
O versionamento virou parte da rotina com commits semânticos e padronização em inglês.

</details>

#### Soft Skills

| Competência | Nível | Como apliquei |
|---|:---:|---|
| **Atenção às restrições** | ★★☆☆☆ | Respeitar a regra de não usar `Math.pow` em ambas as fases fez parte de entregar o que o cliente pediu. |
| **Consistência** | ★★☆☆☆ | Manter a mesma lógica nas duas linguagens exigiu disciplina para que a conversão fosse fiel. |
| **Trabalho em equipe e método ágil** | ★★☆☆☆ | Era meu primeiro projeto em equipe, e a primeira dúvida foi simples: como cada pessoa fazia uma operação da calculadora e tudo ainda cabia no mesmo menu? O método ágil respondeu em ciclos curtos. A cada sprint entregávamos algo que funcionava, mostrávamos ao cliente e ajustávamos o rumo, em vez de descobrir os problemas só no final. Foi assim que aprendi que o time só anda junto com acordos claros, e por isso o versionamento com commits semânticos e padronização em inglês virou rotina do grupo. Quando precisamos trocar o VisualG pelo TypeScript, a mudança coube em duas sprints justamente porque ninguém tinha escondido trabalho no próprio canto. |

</details>

<br>
<br>

<p align="center">
  <img src="assets/footer.svg" alt="Obrigada pela visita" width="700px">
</p>
