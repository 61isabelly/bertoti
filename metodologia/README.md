<p align="center">
  <img src="assets/header-isabelly.png" alt="Isabelly de S. Rodrigues" width="700px">
</p>

## Sobre mim

Olá! Sou a **Isabelly**, tenho 20 anos e estudo **Banco de Dados na FATEC Jessen Vidal**, em São José dos Campos. Estagiei em análise de dados na **Ericsson** e hoje sou **Analista de Dados Jr. na Nestlé**.

---

<h3 align="center">Por que a FATEC</h3>

> *Meu irmão também cursou **Banco de Dados** e foi a minha primeira inspiração.*

Ele e eu pegamos gerações diferentes de código e de curso, mas o mesmo cenário: uma área de tecnologia que só se expandia. Ao ver o caminho dele, escolhi a FATEC para guiar a minha formação profissional.

<h3 align="center">A escolha por São José dos Campos</h3>

Escolhi a **FATEC de São José dos Campos** sabendo o que isso custava: viajar de uma cidade para outra no período noturno, ao fim do dia. Na sala eu era a mais nova, cercada de colegas que já tinham a primeira graduação.

> *Em vez de me intimidar, isso me deu pressa de aprender e a certeza de estar no lugar certo.*

---

Venho de um background em **ciência de dados**: gosto de entender o dado de ponta a ponta, de onde ele vem, como se organiza e que decisão ele precisa sustentar. Transito entre dados, código e negócio, o que me permite transformar necessidades reais em soluções que fazem sentido para quem usa.

Desde 2024, cada semestre me trouxe um cliente real e um problema novo, e passei por Python, Java, Docker, Vue e bancos relacionais e NoSQL. Fui desenvolvedora, Scrum Master e, hoje, Product Owner.

Do 1º semestre de 2024 ao 1º de 2026, construí essa trajetória com a equipe **Steam Ducks**. No 2º semestre de 2026, passei para a equipe **Pragma**, onde precisei me reorganizar, me ressocializar e conquistar confiança de novo.

Quero me aprofundar em **back-end e engenharia de dados**, criando sistemas com código confiável o suficiente para sobreviver aos próximos releases; ou pelo menos até a próxima reunião de deploy.

## Contato

- [LinkedIn](https://www.linkedin.com/in/isabelly-rdgs/)

## Meus Projetos

Cada semestre trouxe um desafio novo, então o domínio cresce em degraus. Nota de **1** (primeiro contato, com ajuda) a **5** (referência, ensino outras pessoas), refletindo o que apliquei naquele projeto.

<details>
  <summary><strong>2026-2 · Índice</strong></summary>

<p align="justify">

No segundo semestre de 2026, desenvolvemos o **Índice**, uma plataforma de gestão e análise inteligente de documentos técnicos de engenharia (um EDMS), criada para a **Akaer**, empresa de engenharia e tecnologia que atua nos setores aeroespacial, de defesa e industrial. O projeto foi concluído e entregue em três sprints, entre setembro e novembro.

</p>

<p align="justify">

O problema do cliente eram arquivos espalhados, sem padrão de nomenclatura e sem clareza sobre a revisão vigente, o que gerava retrabalho e risco de decisão com informação desatualizada. A solução centraliza e identifica os documentos, classifica com apoio de IA, permite busca por conteúdo com resumos e controla o acesso por perfil e sigilo, conforme a LGPD.

</p>

<p align="justify">

O projeto foi desenvolvido pela equipe **Pragma**, com sete integrantes organizados em Scrum. Meu papel na equipe foi o de **Product Owner**.

</p>

<h1 align="center"> Índice </h1>

<div align="center">
  <img src="assets/indice.gif" alt="Apresentação animada do Índice" width="600">
</div>

<div align="center">
  <img src="assets/indice-busca.png" alt="Busca de documentos com filtros" width="600">
</div>

<div align="center">
  <img src="assets/indice-cadastro.png" alt="Cadastro de documento" width="600">
</div>

<div align="center">
  <img src="assets/indice-painel-revisoes.png" alt="Painel de revisões pendentes" width="600">
</div>

<div align="center">
  <img src="assets/indice-acesso-restrito.png" alt="Documento sigiloso com acesso restrito" width="600">
</div>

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

##### Gestão de produto e engenharia de requisitos

No início, cliente e time tinham expectativas diferentes sobre o que um EDMS deveria entregar. Por isso, antes de falar em funcionalidades, transformei as conversas com a Akaer em problema, métricas, escopo, regras de negócio, requisitos funcionais e não funcionais e critérios de aceite.

Como o projeto tinha apenas três sprints, organizei o backlog por valor e dei a cada ciclo uma meta de negócio. A Sprint 1 ficou com centralizar e encontrar documentos, porque essa era a principal dor do cliente.

Também refinei as sprints seguintes enquanto o time executava a atual, para que histórias, critérios e dependências estivessem definidos antes de o desenvolvimento precisar deles.

**Competências desenvolvidas:**

- Product Owner (★★★★☆)
- Engenharia de requisitos (★★★★☆)
- Product Backlog e user stories (★★★★★)
- Critérios de aceite, DoR e DoD (★★★★★)
- Jira (★★★★★)
- Priorização por valor (valor x esforço) (★★★★☆)
- Sprint Goal e Product Goal (★★★★☆)
- Entrega incremental em fatias verticais (★★★★☆)

##### Domínio de EDMS e documentos técnicos

Para a Akaer, gestão documental envolve controle de revisão, aprovação formal e sigilo, além de guardar arquivos. Como PO, eu precisava entender essas regras para conseguir especificá-las ao time.

Estudei referências sobre GED e EDMS e um roteiro de implantação, passando por taxonomia, codificação, controle de revisão, fluxo de aprovação e controle de acesso.

Depois validei o fluxo de revisão com o cliente, da elaboração à publicação, porque uma regra mal entendida poderia levar alguém a usar um documento desatualizado.

**Competências desenvolvidas:**

- EDMS/GED (★★★★☆)
- Controle de revisão e fluxos de aprovação (★★★★☆)
- Need-to-know e classificação de sigilo (★★★★☆)

##### Prototipação e design de interface

Fiz no Figma os wireframes da navbar por perfil, da tabela de documentos, do painel do gestor e dos modais antes da implementação.

A intenção era discutir telas e fluxos enquanto mudar ainda custava pouco. Por isso, o wireframe anexado fazia parte do critério de pronto dos cards de frontend, servindo de referência única para o time e o cliente.

**Competências desenvolvidas:**

- Figma (★★★★☆)
- Wireframes e componentes (★★★★☆)
- Design de fluxos por perfil (★★★★☆)

##### Perfis, permissões e controle de acesso

O cliente recomendou controle por perfil e permissão, porque apenas saber que o usuário existe não basta para proteger o acervo. A partir disso, defini os papéis de Funcionário, Autor, Gestor e Administrador.

Registrei que o Autor não é um perfil separado: é o funcionário em relação ao documento que criou. Também associei os grupos de acesso, por área ou projeto, aos níveis de sigilo.

Deixei explícito quem aprova o quê e permiti mais de um gestor por área, para a fila de aprovação não depender de uma única pessoa.

**Competências desenvolvidas:**

- Mapeamento de perfis (★★★★☆)
- Níveis de sigilo e need-to-know (★★★★☆)
- Fluxo de aprovação e revisão (★★★★☆)
- Grupos de acesso por área e projeto (★★★★☆)

##### Experiência do usuário e acessos rápidos

A métrica de sucesso era reduzir o tempo para encontrar um documento relevante, então avaliei as telas pensando no esforço de quem procura.

Mapeei a jornada por perfil, para cada pessoa ver o menu que usa, e pedi destaque aos status Vigente, Em Revisão e Obsoleto, porque confundir versões é um erro caro.

Priorizei ainda trechos destacados na busca, favoritos, histórico recente e notificações de novas versões, que encurtam o caminho até um documento já conhecido ou atualizado.

**Competências desenvolvidas:**

- Jornada por perfil (★★★★☆)
- Acessos rápidos (favoritos, histórico, notificações) (★★★★☆)
- Hierarquia visual de status (★★★★☆)
- Priorização guiada por KPI (★★★★☆)

##### Classificação de documentos e IA

O cliente exigia que o projeto fosse local e seguro, inclusive para projetos de escopo militar. Isso definiu a forma de usar IA: o treinamento da LLM para as categorizações precisava ser processado localmente, sem enviar o conteúdo dos documentos para serviços externos.

A categorização acontece no upload, para que ninguém precise ajustar manualmente cada arquivo. Como uma classificação errada prejudica a busca, priorizei a entrega na Sprint 2 e coloquei o dicionário e a taxonomia homologados como pré-requisito nos cards.

**Competências desenvolvidas:**

- Taxonomia e classificação de documentos (★★★☆☆)
- Pré-processamento textual (conceito) (★★★☆☆)
- Critérios de qualidade para IA (★★★☆☆)

##### LGPD e segurança da informação

Segurança era o contexto central do projeto, já que o sistema precisava servir também a documentos de escopo militar. Por isso, o requisito de funcionar localmente veio acompanhado de controle sobre quem encontra e acessa cada arquivo: sem permissão, o documento não deve nem aparecer na busca.

Especifiquei níveis de sigilo e pedidos de acesso com justificativa, avaliados pelo gestor, além de consentimento, anonimização de autoria e auditoria imutável para rastrear o que foi feito.

Como prevenir não elimina o risco, também alinhamos o plano de ação para casos de incidente, para que a resposta não precisasse ser decidida no meio do problema. Validei o documento de segurança com o mentor.

**Competências desenvolvidas:**

- LGPD (★★★★☆)
- Segurança da informação (★★★★☆)
- Auditoria e rastreabilidade (★★★★☆)
- Modelagem de perfis e permissões (★★★★☆)

---

#### Soft Skills

##### Negociação e gestão de escopo

Cliente e time enxergavam o EDMS de formas diferentes, e havia mais possibilidades do que cabia em três sprints. Usei roteiros de implantação e perguntas de validação para separar o que era necessário no MVP do que poderia vir depois, justificando a ordem pela dor que cada entrega resolvia.

**Nível:** ★★★★☆

##### Comunicação com stakeholders

Em cada sprint, levei ao cliente dúvidas que mudavam o comportamento do sistema, como o que fazer com uma revisão reprovada ou se a versão vigente continua visível durante uma nova aprovação.

Apresentei alternativas e registrei as respostas como decisões, para o time não precisar supor uma regra durante o desenvolvimento.

**Nível:** ★★★★★

##### Liderança por clareza

Com um time de sete pessoas, uma definição ausente podia parar o trabalho de alguém. Mantive DoR, dependências, wireframes e matriz de riscos visíveis para que cada pessoa soubesse o que podia começar e o que ainda precisava ser resolvido.

**Nível:** ★★★★★

##### Adaptação a um novo time

O Índice foi meu primeiro semestre na equipe Pragma, depois dos projetos com a Steam Ducks. Precisei me reorganizar e ressocializar, conhecendo pessoas com outras formas de trabalhar.

Isso aconteceu enquanto eu assumia o papel de Product Owner. Como ainda estávamos nos conhecendo, registrar prioridades, critérios e dependências ajudava a criar um entendimento comum sem depender de costumes que o grupo ainda não tinha.

**Nível:** ★★★★☆

</details>

<details>
  <summary><strong>2026-1 · SCA</strong></summary>

<p align="justify">

No primeiro semestre de 2026, desenvolvemos o **SCA**, um sistema web de controle, auditoria e análise de custos e materiais para projetos de engenharia complexos, criado para a **SIATT**, empresa de sistemas inteligentes de defesa e segurança situada em São José dos Campos. O projeto foi construído com Django REST Framework, Vue.js 3 e TypeScript.

</p>

<p align="justify">

O desafio era importar grandes volumes de dados em vários arquivos CSV e analisar custos sabendo onde cada carga havia falhado. A solução organiza os dados em camadas (silver/gold), valida e monitora as importações, guarda o histórico auditável e apresenta rankings de materiais e custos por projeto em dashboards interativos.

</p>

<p align="justify">

O projeto foi desenvolvido pela equipe **Steam Ducks**, com oito integrantes organizados em Scrum. Meu papel na equipe foi o de **desenvolvedora full stack**.

</p>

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

##### Python e Django REST Framework

O SCA dependia da carga de 11 tipos de CSV, então um arquivo com problema podia comprometer toda a análise de custos. Desenvolvi do zero os módulos de importação (`imports/`) e monitoramento (`monitoring/`), organizando seletores, serializadores e visões.

Separei erros críticos de avisos operacionais para barrar dados ruins sem travar a carga inteira por um problema menor. Trabalhei com TDD para que cada regra de validação tivesse um teste que a protegesse nas mudanças seguintes.

**Competências desenvolvidas:**

- Python (★★★★☆)
- Django REST Framework (★★★★☆)
- Selectors e serializers (★★★★☆)
- TDD com Pytest (★★★★☆)

##### Arquitetura de dados em camadas e PostgreSQL

Os dados chegavam por arquivos e precisavam sustentar decisões sobre custos e materiais. Na arquitetura silver/gold, trabalhei o caminho entre o tratamento, a agregação e a exposição dessas informações.

Usei filtros de período, rankings por impacto financeiro e custos consolidados por projeto, para que a análise partisse do mesmo dado que podia ser auditado.

**Competências desenvolvidas:**

- PostgreSQL (★★★★☆)
- Arquitetura silver/gold (★★★★☆)
- Consultas com filtros dinâmicos e agregações (★★★★☆)

##### Vue.js 3 e TypeScript no Front-end

Quem operava o sistema precisava saber o que tinha entrado, o que falhou e por quê, sem consultar o banco. Construí a tela de Auditoria com upload, falhas paginadas e histórico de execuções.

Criei serviços tipados para consumir as APIs e tratar erros, porque uma falha de rede não deveria deixar o operador sem entender o que aconteceu.

**Competências desenvolvidas:**

- Vue.js 3 (★★★★☆)
- TypeScript (★★★★☆)
- Serviços de API e tratamento de erros (★★★★☆)

##### Testes automatizados, Qualidade e DevOps

Com regras de importação e cálculos que influenciavam a análise, testar apenas o caminho esperado não bastava. Usei Pytest e Vitest, com fixtures compartilhadas, para cobrir também campos nulos, falhas inesperadas e exceções de contrato.

A integração com SonarCloud e o versionamento semântico no fluxo de CI/CD ajudavam a verificar as mudanças antes que se acumulassem.

**Competências desenvolvidas:**

- Pytest e Vitest (★★★★☆)
- SonarCloud (★★★☆☆)
- Docker (★★★☆☆)
- Git e GitHub (★★★★☆)

##### Identidade visual

Importações, auditoria e dashboard nasceram como módulos diferentes, mas eram usados dentro do mesmo produto. Criei a identidade visual do SCA para que cores, formas e linguagem fossem consistentes e quem opera reconhecesse as telas como um único sistema.

**Competências desenvolvidas:**

- Identidade visual (★★★★☆)
- Design de interface (★★★★☆)

---

#### Soft Skills

##### Autonomia e entrega de ponta a ponta

As funcionalidades de ingestão e auditoria passavam pelo banco, pela API e pela interface. Atuei nos dois repositórios e conduzi essas partes juntas, porque entregar só uma camada ainda não permitiria que o operador usasse a funcionalidade.

**Nível:** ★★★★★

##### Visão sistêmica em camadas

Uma mudança no modelo de dados podia afetar a resposta da API e o que aparecia nos gráficos. Acompanhei o caminho desde a ingestão até a tela para manter os contratos consistentes e identificar onde um problema começava.

**Nível:** ★★★★★

</details>

<details>
  <summary><strong>2025-2 · Tráfegou</strong></summary>

<p align="justify">

No segundo semestre de 2025, desenvolvemos o **Tráfegou!**, uma plataforma de monitoramento inteligente de tráfego, criada para atender a uma demanda real da **Prefeitura de São José dos Campos**. O projeto foi construído com Java e Spring Boot no backend e Vue.js no frontend, reunindo em um só lugar as informações sobre o trânsito da cidade.

</p>

<p align="justify">

O desafio era transformar os dados de trânsito em uma leitura rápida de quais regiões e vias exigiam atenção e de como agir em cada caso. A solução consolida um mapa georreferenciado com indicadores, classifica as regiões por nível de criticidade e dispara alertas, com um bot no Telegram, ligados a protocolos de ação.

</p>

<p align="justify">

O projeto foi desenvolvido pela equipe **Steam Ducks**, com oito integrantes organizados em Scrum. Meu papel na equipe foi o de **desenvolvedora**.

</p>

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

##### Vue.js 3 e TypeScript

O label geral, os cards e o mapa mostravam a mesma situação de formas diferentes. Centralizei o estado no composable `useTrafficStatus`, para que essas informações mudassem juntas e não houvesse duas regras divergentes.

O label resume o status predominante para uma leitura rápida; os cards mostram a pontuação por zona para quem precisa comparar as regiões.

**Competências desenvolvidas:**

- Vue.js 3 (★★★☆☆)
- TypeScript (★★★☆☆)
- Composables e reatividade (★★★☆☆)
- Componentes de dashboard (cards e labels dinâmicos) (★★★☆☆)

##### Java e Spring Boot

O operador precisava saber quais vias exigiam atenção primeiro. Implementei a classificação no `LevelService` e a expus em `GET /worst`, retornando uma rua por região conforme a severidade.

Mantive a regra no service para que o frontend recebesse o resultado já classificado e se concentrasse em apresentar o alerta.

**Competências desenvolvidas:**

- Java (★★★★☆)
- Spring Boot (★★★☆☆)
- APIs REST (★★★☆☆)
- Regras de negócio na camada de service (★★★☆☆)

##### Visualização de dados

Um valor isolado não mostra se o trânsito está melhor ou pior que o normal. Por isso, construí o desempenho por hora e a comparação semanal de velocidade com Chart.js e vue-chartjs.

Segui o design do Figma para que os recortes combinados no protótipo aparecessem na interface e o operador pudesse comparar os períodos.

**Competências desenvolvidas:**

- Chart.js e vue-chartjs (★★★☆☆)
- Visualização de dados (★★★★☆)

##### Infraestrutura e Banco de Dados

As telas dependiam da coleta e do armazenamento dos dados de trânsito. Ajudei a configurar o banco em nuvem e o pipeline de coleta para entender como a informação chegava até o painel e onde a interface dependia desse processo.

**Competências desenvolvidas:**

- Docker (★★☆☆☆)
- Oracle Cloud e SQL Developer (★★☆☆☆)
- Scheduled tasks (★★☆☆☆)

##### DevOps e documentação de processos

O time precisava de um combinado sobre o que cobrir antes de considerar o projeto pronto. Organizei no Confluence os critérios de DevOps e a forma de trabalho, para transformar práticas soltas em uma referência que todos pudessem consultar.

**Competências desenvolvidas:**

- DevOps (★★★☆☆)
- Confluence (★★★☆☆)
- Documentação de processos (★★★★☆)
- Git e GitHub (★★★☆☆)

---

#### Soft Skills

##### Visão de produto

Havia dados disponíveis que não necessariamente mereciam uma tela. Participei da escolha dos indicadores perguntando qual ação cada um sustentaria e se cabia no que podíamos entregar, para evitar um painel cheio de números sem uso para o operador.

**Nível:** ★★★★☆

</details>

<details>
  <summary><strong>2025-1 · Pontual</strong></summary>

<p align="justify">

No primeiro semestre de 2025, desenvolvemos o **Pontual**, um sistema web de monitoramento de funcionários terceirizados em áreas de manutenção, criado em parceria com a empresa **Altave**. O projeto foi construído com Java e Spring Boot no backend e Vue.js no frontend, voltado ao acompanhamento de empresas, profissionais e jornadas.

</p>

<p align="justify">

O desafio era acompanhar quem eram os profissionais terceirizados, a quais empresas pertenciam e quantas horas trabalhavam nas áreas de manutenção. A solução permite cadastrar empresas e profissionais com fotos, aplicar filtros completos, visualizar as informações em um dashboard interativo e extrair relatórios de horas trabalhadas.

</p>

<p align="justify">

O projeto foi desenvolvido pela equipe **Steam Ducks**, com oito integrantes organizados em Scrum. Meu papel na equipe foi o de **Scrum Master**, cuidando também dos testes do backend.

</p>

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

##### Java, Spring Boot e Testes

Além de atuar como Scrum Master, cuidei da cobertura de testes do backend. Escrevi testes com JUnit e Mockito para sete controllers, verificando o comportamento das APIs sem depender apenas de testes manuais.

Também usei o Swagger para autenticar e testar as rotas. A documentação interativa permitia consultar o contrato da API sem montar cada requisição à mão.

**Competências desenvolvidas:**

- Java (★★★☆☆)
- Spring Boot (★★☆☆☆)
- JUnit e Mockito (★★★☆☆)
- Swagger / documentação de API (★★☆☆☆)

##### Ambiente de testes (H2)

Os testes locais precisavam de um ambiente que pudesse ser repetido. Configurei o H2 em memória com um profile separado, para executar os testes com rapidez e sem misturar essa configuração com a da aplicação.

**Competências desenvolvidas:**

- Banco H2 (★★☆☆☆)
- Profiles do Spring (★★☆☆☆)
- Testes de integração (★★☆☆☆)

##### Gestão de sprints

A equipe estava dividida por especialidade, e acompanhar apenas o total da sprint poderia esconder um bloqueio. Observei pontos e prazos no Jira e incentivei a estimativa em conjunto, porque quem desenvolve conhece a dificuldade do próprio trabalho.

No refinamento, equipe e Product Owner discutiam o que era desejável e viável. Reservei uma folga de capacidade para dúvidas e melhorias e registrei decisões em ADRs, para que o motivo de cada escolha não se perdesse.

**Competências desenvolvidas:**

- Jira (★★★★☆)
- Scrum (★★★★☆)
- Estimativa e acompanhamento de sprints (★★★★☆)
- Refinamento de backlog (★★★★☆)
- Estimativa colaborativa (★★★★☆)
- Gestão de capacidade (slack) (★★★★☆)
- Registro de decisões (ADR) (★★★☆☆)
- Git e GitHub (★★★☆☆)

---

#### Soft Skills

##### Liderança e coordenação

Os subgrupos de back-end e front-end avançavam em assuntos diferentes. Conduzi dailies, plannings e retrospectivas para tornar dependências e bloqueios visíveis ao time e alinhar o trabalho de cada parte.

**Nível:** ★★★★☆

##### Comunicação eficaz

As validações dependiam da disponibilidade do cliente e do Product Owner. Mantive essa comunicação e registrei as datas disponíveis e as decisões de tecnologia, para o time saber quando poderia validar uma entrega e por que seguiu determinado caminho.

**Nível:** ★★★★☆

##### Gestão de pessoas

Um problema nem sempre aparecia no andamento dos cards. Quando percebia sinais de sobrecarga ou bloqueio, conversava individualmente e redistribuía tarefas com cuidado, para tratar a dificuldade antes que ela comprometesse a entrega.

**Nível:** ★★★☆☆

##### Facilitação e melhoria contínua

Registrei atas das retrospectivas e acompanhei os bloqueios apontados pelo time. A ideia era transformar cada problema em uma ação para o próximo ciclo, em vez de discutir novamente sem definir o que mudaria.

**Nível:** ★★★★☆

##### Colaboração entre especialidades

A divisão em back-end e front-end dava profundidade a cada grupo, mas também podia criar isolamento. Abrimos espaço para trocas técnicas, de negócio e de experiência, para que uma área entendesse as necessidades da outra.

**Nível:** ★★★★☆

</details>

<details>
  <summary><strong>2024-2 · Pacer</strong></summary>

<p align="justify">

No segundo semestre de 2024, desenvolvemos o **Pacer**, uma aplicação desktop de avaliação acadêmica de alunos e equipes, tendo os professores do curso como clientes (o **CADI**, cliente interno). O projeto foi construído com Java e JavaFX, com os dados armazenados em MySQL, e foi o meu primeiro contato com programação orientada a objetos.

</p>

<p align="justify">

O desafio era organizar a avaliação de alunos e equipes ao longo das sprints, respeitando os limites de pontos e os critérios acadêmicos. A solução permite cadastrar as sprints, inclusive em lote por arquivo CSV, carregar as equipes e registrar as avaliações, validando o saldo de pontos e as notas durante o preenchimento.

</p>

<p align="justify">

O projeto foi desenvolvido pela equipe **Steam Ducks**, com nove integrantes organizados em Scrum. Meu papel na equipe foi o de **desenvolvedora**.

</p>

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

Foi aqui que entendi **controllers e camadas** em Java. Eu nunca tinha tido controle sobre camadas, e as declarações eram confusas. Separar o que é tela, o que é controle e o que é banco deixou claro como o banco se comporta nas pastas e nas chamadas. Modelei as classes de domínio `notaAluno` e `notaSprint`, que foram a minha porta de entrada para pensar em objetos (cada nota com seu estado e suas regras) em vez de funções soltas, separando regra de negócio de layout (FXML), e usei um `styles.css` pelo recurso de *stylesheets* do JavaFX para padronizar o estilo de todas as telas. O ganho foi uma interface coerente sem repetir estilo em cada tela. E, à medida que passei a compreender melhor as camadas, consegui evitar chamadas redundantes entre elas. Configurei ainda o Maven com JavaFX, ControlsFX e JUnit, para o time executar e testar localmente.

</details>

<details>
<summary><strong>Experiência técnica</strong></summary>

**Experiência técnica:** percorri no projeto o ciclo completo de uma aplicação em Java, da interface ao banco. Os dados persistiam em **MySQL**, acessado pelo driver JDBC, de modo que cada tela que eu construí terminava numa gravação ou leitura real, e não em dados de exemplo. Na prática, a POO trouxe questões que a teoria não resolve sozinha: onde uma classe deve parar, quem chama quem e por que uma chamada repetida custa caro. Essa base de classes, camadas e acesso a dados é a que sustentou o Spring Boot dos semestres seguintes.

</details>

#### Hard Skills

##### Java e JavaFX

Na avaliação entre colegas, cada pessoa tinha um saldo limitado de pontos. Usei listeners nos ComboBoxes para bloquear o excesso durante o preenchimento, porque descobrir o erro só ao enviar exigiria refazer a distribuição.

Os popups e as mensagens explicavam o limite no momento em que a pessoa estava fazendo a avaliação.

**Competências desenvolvidas:**

- Java (★★☆☆☆)
- JavaFX (★★☆☆☆)
- Programação orientada a eventos (★★☆☆☆)
- Estilização com stylesheets (styles.css) (★★☆☆☆)
- DatePicker e popups modais (★★☆☆☆)

##### Java e programação orientada a objetos

O Pacer foi meu primeiro contato com Java e programação orientada a objetos. Criei as classes `notaAluno` e `notaSprint` para representar cada tipo de nota com seus próprios dados e regras.

As telas gravavam e liam dados no MySQL por JDBC, então precisei entender também onde cada responsabilidade ficava e quando uma chamada ao banco estava se repetindo.

**Competências desenvolvidas:**

- Programação orientada a objetos (★★☆☆☆)
- Classes de domínio e encapsulamento (★★☆☆☆)
- JDBC e MySQL (★★☆☆☆)

##### FXML e Arquitetura

No começo, controllers e camadas eram confusos para mim. Separei a tela em FXML, o controle e o acesso ao banco para localizar melhor cada responsabilidade e evitar chamadas redundantes.

Usei um `styles.css` compartilhado para manter o mesmo visual sem repetir o estilo em cada tela.

**Competências desenvolvidas:**

- FXML (★★☆☆☆)
- Separação de responsabilidades (★★★☆☆)
- Modelagem de classes de domínio (★★☆☆☆)
- Controllers e arquitetura em camadas (★★☆☆☆)

##### Importação de dados e persistência

Cadastrar sprint por sprint seria um trabalho manual e repetitivo. Criei a importação em lote por CSV na `SprintList`, que lia o arquivo linha a linha, criava os objetos e integrava o resultado ao banco.

Assim, uma única importação podia substituir vários cadastros individuais.

**Competências desenvolvidas:**

- Leitura de arquivos CSV (★★☆☆☆)
- Integração com banco de dados (★★☆☆☆)
- Cadastro em lote (bulk) (★★☆☆☆)

##### Gerenciamento de dependências

O time precisava executar e testar a aplicação localmente. Configurei o Maven com JavaFX, ControlsFX e JUnit para concentrar as dependências no projeto e facilitar que outras pessoas preparassem o mesmo ambiente.

**Competências desenvolvidas:**

- Maven (★★☆☆☆)
- ControlsFX (★☆☆☆☆)
- JUnit (★☆☆☆☆)
- Git e GitHub (★★☆☆☆)

</details>

<details>
  <summary><strong>2024-1 · Scientific Calculator</strong></summary>

<p align="justify">

No primeiro semestre de 2024, desenvolvemos o **Scientific Calculator**, uma calculadora de terminal com um amplo conjunto de operações matemáticas, tendo os professores do curso como clientes (o **CADI**, cliente interno). O projeto foi desenvolvido em VisualG nas duas primeiras sprints e reescrito em TypeScript nas duas últimas.

</p>

<p align="justify">

O desafio era reunir várias operações em um mesmo menu, respeitando as restrições do cliente, enquanto o time ainda aprendia a programar e a trabalhar em equipe. A solução é um programa de terminal em que cada operação foi implementada por um integrante e integrada ao menu, mantendo o comportamento na troca de linguagem.

</p>

<p align="justify">

O projeto foi desenvolvido pela equipe **Steam Ducks**, com nove integrantes organizados em Scrum. Meu papel na equipe foi o de **desenvolvedora**.

</p>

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

##### Lógica e VisualG

Fiquei responsável pelo cálculo de juros compostos com uma restrição: não usar `Math.pow`. Em VisualG, acumulei o fator em um laço `para`, multiplicando a cada período.

Isso permitia explicar o cálculo passo a passo aos professores, que também avaliavam o projeto.

**Competências desenvolvidas:**

- Lógica de programação (★★☆☆☆)
- VisualG (★★☆☆☆)
- Estruturas de repetição e variáveis tipadas (★★☆☆☆)

##### TypeScript

Nas duas últimas sprints, a calculadora foi reescrita em TypeScript. Mantive a mesma regra com um laço `for`, para mudar a linguagem sem alterar o comportamento esperado.

Tipei os valores, usei `prompt-sync` para a entrada e `.toFixed(2)` para apresentar o resultado financeiro com duas casas decimais.

**Competências desenvolvidas:**

- TypeScript (★☆☆☆☆)
- Funções tipadas (★★☆☆☆)
- Entrada e saída em terminal (★★☆☆☆)

##### Versionamento

Cada pessoa trabalhava em operações que precisavam entrar no mesmo menu. Passei a usar Git e GitHub em equipe, com commits semânticos e mensagens em inglês, para que o histórico deixasse claro o que cada mudança fazia.

**Competências desenvolvidas:**

- Git e GitHub (★☆☆☆☆)
- Commits semânticos (★★☆☆☆)

---

#### Soft Skills

##### Trabalho em equipe e método ágil

Era meu primeiro projeto em equipe, e cada pessoa implementava uma operação que precisava funcionar com as demais. As sprints permitiam integrar partes funcionais, mostrar ao cliente e ajustar o rumo antes do final.

Combinar o padrão de commits ajudava a acompanhar essas mudanças. A passagem de VisualG para TypeScript aconteceu nas duas últimas sprints, preservando as operações que já haviam sido definidas.

**Nível:** ★★☆☆☆

</details>

<br>
<br>

<p align="center">
  <img src="assets/footer.svg" alt="Obrigada pela visita" width="700px">
</p>
