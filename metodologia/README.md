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

<div align="justify">

No segundo semestre de 2026, desenvolvemos o **Índice**, uma plataforma de gestão e análise inteligente de documentos técnicos de engenharia (um EDMS), criada para a **Akaer**, empresa de engenharia e tecnologia que atua nos setores aeroespacial, de defesa e industrial. O projeto foi concluído e entregue em três sprints, entre setembro e novembro.

</div>

<div align="justify">

O problema do cliente eram arquivos espalhados, sem padrão de nomenclatura e sem clareza sobre a revisão vigente, o que gerava retrabalho e risco de decisão com informação desatualizada. A solução centraliza e identifica os documentos, classifica com apoio de IA, permite busca por conteúdo com resumos e controla o acesso por perfil e sigilo, conforme a LGPD.

</div>

<div align="justify">

O projeto foi desenvolvido pela equipe **Pragma**, com sete integrantes organizados em Scrum. Meu papel na equipe foi o de **Product Owner**.

</div>

<h1 align="center"> Índice </h1>

<p align="center">
  <img src="assets/indice.gif" alt="Apresentação do projeto" width="100%">
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/galeria/indice-busca.png" alt="Busca de documentos" width="100%"></td>
    <td width="50%"><img src="assets/galeria/indice-cadastro.png" alt="Cadastro de documento" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/galeria/indice-painel-revisoes.png" alt="Painel de revisões" width="100%"></td>
    <td width="50%"><img src="assets/galeria/indice-acesso-restrito.png" alt="Acesso restrito" width="100%"></td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/Pragma-Co/indice" target="_blank">
    <img src="https://img.shields.io/badge/Acesse%20o%20Repositório-white?style=for-the-badge&logo=github&logoColor=black" alt="GitHub Repo"/>
  </a>
</p>

<br>

---

#### Tecnologias Utilizadas

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=python,django,postgres,mongodb,vue,ts,docker,git,github,githubactions,figma,jira,vscode&theme=light)](https://skillicons.dev)

</div>

---

#### Contribuições Pessoais

<details>
<summary><strong>Discovery e escopo do MVP</strong></summary>

<div align="justify">

Entrei no Índice como Product Owner, e o primeiro desafio foi menos técnico do que parecia: as expectativas sobre o que um EDMS deveria entregar ainda não estavam alinhadas entre o cliente e o time. Para a Akaer, um sistema de gestão documental é, antes de tudo, controle de revisão, aprovação formal e sigilo, e não apenas um lugar para guardar arquivos. Fiz o *discovery* a partir de referências de mercado sobre GED e EDMS e de um roteiro de dez passos de implantação, e com isso estabeleci a régua do MVP. Escrevi a declaração do problema, defini o KPI de sucesso (reduzir o tempo para encontrar um documento relevante) e a contra-métrica (não aumentar a taxa de documentos desatualizados ou mal classificados), e negociei o escopo com clareza sobre o que entra no MVP (envio, padrão mínimo de identificação, busca simples) e o que fica fora (exploração avançada e segurança completa, deixadas para as sprints seguintes).

</div>

</details>

<details>
<summary><strong>Planejamento e priorização</strong></summary>

<div align="justify">

Para a estratégia virar execução, fiz o **planejamento e a priorização**: o backlog do produto, com 13 user stories ranqueadas por prioridade, estimadas em story points e rastreadas até seis requisitos funcionais e cinco não funcionais. Cada história ganhou critérios de aceite no formato Dado/Quando/Então e cards quebrados em backend e frontend, com descrição, DoR, DoD e dependências explícitas no Jira. Defini também o plano de rollout, em três etapas (MVP interno, validação ampliada e camada de segurança), e mantive a matriz de riscos e dependências atualizada. Um ponto de método foi trabalhar sempre à frente do time: enquanto a equipe executava a Sprint 1, eu já refinava as sprints seguintes (histórias, critérios de aceite, DoR e dependências), para os caminhos estarem organizados de antemão e a equipe nunca ficar esperando definição. O ganho foi o time chegar a cada sprint sabendo o que fazer, em que ordem e o que significava estar pronto, com os bloqueios visíveis antes de virarem atraso.

</div>

</details>

<details>
<summary><strong>Metas por sprint</strong></summary>

<div align="justify">

O que organizou tudo foi um **sistema de metas por sprint**, o *Sprint Goal* do Scrum amarrado ao *Product Goal*: cada ciclo tinha uma meta de negócio, e não uma lista de tarefas. Com ele apliquei o que chamo de **"sorriso da Mona Lisa"**: antes de pintar o quadro inteiro, entregar com acabamento a parte que carrega mais valor e que o cliente reconhece de imediato. No mercado isso é **priorização por valor** (valor contra esforço), entrega em **fatias verticais** que atravessam banco, API e tela, e foco em *time-to-value*, o tempo até o cliente ver algo útil. Na prática, a Sprint 1 teve como meta centralizar e encontrar documentos (envio, padrão mínimo de identificação, busca simples e visualização), porque era a dor central da Akaer e o que movia o KPI. A Sprint 2 teve como meta chegar rápido ao que importa, com busca por conteúdo e resumo por IA. A Sprint 3 teve como meta proteger o acervo, com acesso e sigilo. Deixei de fora do início o que era "perfumaria", como a exploração avançada, justamente para não entregar um pouco de tudo e nada completo. O ganho foi o cliente ter valor percebido desde a primeira sprint, validar cedo e reduzir o risco de construir o que ninguém usaria, o que é o *cost of delay* em termos de negócio: cada semana sem a funcionalidade principal custa mais do que um acabamento adiado.

</div>

</details>

<details>
<summary><strong>Wireframes</strong></summary>

<div align="justify">

Antes de qualquer tela existir, fiz os **wireframes** no Figma (navbar por perfil, tabela de documentos, painel do gestor e modais), e nos cards de frontend o wireframe anexado era parte do critério de pronto. O ganho foi uma referência única para o time e para o cliente: decisões de design foram tomadas no protótipo, e não no meio do código, o que reduz retrabalho e custo de mudança.

</div>

</details>

<details>
<summary><strong>Perfis e grupos de acesso</strong></summary>

<div align="justify">

A decisão mais estrutural foi **mapear os perfis e os grupos de acesso**. A partir das respostas do cliente, que recomendou controle por perfil e permissão em vez de um simples "usuário existe", defini quatro papéis: Funcionário, Autor, Gestor e Administrador. A regra que evitou ambiguidade foi registrar que o **Autor não é um perfil separado**: todo autor é um funcionário, considerado autor apenas em relação ao documento que criou. Sobre essa base mapeei os **grupos de acesso**, por departamento ou projeto, associados aos níveis de sigilo, e deixei explícito quem aprova o quê: o gestor técnico modera envios, revisões e pedidos de acesso da própria área, e pode haver mais de um gestor por área para não gargalar a fila de aprovação. O ganho foi uma base única da qual saíram a navbar por perfil, o painel do gestor e as permissões de cada tela.

</div>

</details>

<details>
<summary><strong>Sigilo e restrições de acesso</strong></summary>

<div align="justify">

Com perfis e grupos definidos, o requisito central de segurança era o *need-to-know*: quem não tem permissão não deve nem encontrar o documento na busca. Especifiquei a classificação por níveis de sigilo (de Público a Sigiloso), o acesso por perfil e por grupo e o pedido de acesso com justificativa, aprovado ou recusado pelo gestor. O time entregou as **restrições de acesso**, e o ganho foi o cliente poder tratar um documento sensível como sensível de verdade, e não como uma pasta escondida, com governança de LGPD e segurança da informação (consentimento granular, anonimização de autoria, blacklist de hashes e auditoria imutável).

</div>

</details>

<details>
<summary><strong>Experiência do usuário</strong></summary>

<div align="justify">

Cuidei também da **experiência do usuário**, com um critério de negócio: o KPI do produto é o tempo para achar o documento certo, então cada decisão de interface tinha de reduzir esforço de interpretação. Mapeei a jornada por perfil, para que cada pessoa veja só o menu que usa; pedi destaque visual claro para os status Vigente, Em Revisão e Obsoleto, evitando o erro caro de usar uma versão antiga; e defini os campos da listagem (código, revisão, status, responsável, sigilo) para que o usuário reconheça o documento certo sem abri-lo. Para dar **acessos rápidos**, priorizei trechos destacados nos resultados de busca, biblioteca pessoal de favoritos, histórico de buscas recentes e notificações de novas versões. Trabalhei com o time para que o botão de nova revisão ficasse desabilitado, com explicação, enquanto outra revisão aguarda aprovação, evitando submissões concorrentes. O ganho é menos cliques, menos dúvida e menos retrabalho, que é exatamente o que a contra-métrica protege.

</div>

</details>

<details>
<summary><strong>Categorização automática</strong></summary>

<div align="justify">

Outra entrega do time foi a **categorização automática dos documentos no fluxo de upload**, com o treinamento do modelo de classificação. O problema era que ninguém deveria precisar ajustar manualmente a classificação de cada arquivo, e o risco era a base se encher de documentos mal classificados, exatamente a contra-métrica do projeto. Como PO, priorizei isso como débito técnico da Sprint 2 e exigi, nos cards, o dicionário e a taxonomia homologados como pré-requisito. O meio foi um pipeline de extração e pré-processamento textual seguido de um classificador que devolve categoria e tags sem depender de APIs externas. O ganho é que as tags alimentam a busca por conteúdo, os resumos e os agrupamentos temáticos.

</div>

</details>

<details>
<summary><strong>Validações com o cliente</strong></summary>

<div align="justify">

Ao longo das três sprints fui a pessoa que **direcionou as dúvidas do MVP**, no planejamento e durante o desenvolvimento. Cada sprint teve uma rodada de validação com o cliente, por exemplo o que acontece com uma revisão reprovada, se a versão vigente continua visível enquanto uma nova aguarda aprovação e o que fazer com a autoria de quem foi desativado. Conduzi a validação do fluxo completo de revisão (Elaboração → Revisão Técnica → Revisão de Qualidade → Aprovação → Publicação) e registrei cada resposta como decisão. O ganho foi reduzir ambiguidade antes de chegar ao código.

</div>

</details>

---

#### Hard Skills

<table>
<tr>
<td width="50%" valign="top">

##### Gestão de produto e engenharia de requisitos

No início, cliente e time tinham expectativas diferentes sobre o que um EDMS deveria entregar. Por isso, antes de falar em funcionalidades, transformei as conversas com a Akaer em problema, métricas, escopo, regras de negócio, requisitos funcionais e não funcionais e critérios de aceite.

Como o projeto tinha apenas três sprints, organizei o backlog por valor e dei a cada ciclo uma meta de negócio. A Sprint 1 ficou com centralizar e encontrar documentos, porque essa era a principal dor do cliente.

Também refinei as sprints seguintes enquanto o time executava a atual, para que histórias, critérios e dependências estivessem definidos antes de o desenvolvimento precisar deles.

</td>
<td width="50%" valign="top">

##### Domínio de EDMS e documentos técnicos

Para a Akaer, gestão documental envolve controle de revisão, aprovação formal e sigilo, além de guardar arquivos. Como PO, eu precisava entender essas regras para conseguir especificá-las ao time.

Estudei referências sobre GED e EDMS e um roteiro de implantação, passando por taxonomia, codificação, controle de revisão, fluxo de aprovação e controle de acesso.

Depois validei o fluxo de revisão com o cliente, da elaboração à publicação, porque uma regra mal entendida poderia levar alguém a usar um documento desatualizado.

</td>
</tr>
<tr>
<td width="50%" valign="top">

##### Prototipação e design de interface

Fiz no Figma os wireframes da navbar por perfil, da tabela de documentos, do painel do gestor e dos modais antes da implementação.

A intenção era discutir telas e fluxos enquanto mudar ainda custava pouco. Por isso, o wireframe anexado fazia parte do critério de pronto dos cards de frontend, servindo de referência única para o time e o cliente.

</td>
<td width="50%" valign="top">

##### Perfis, permissões e controle de acesso

O cliente recomendou controle por perfil e permissão, porque apenas saber que o usuário existe não basta para proteger o acervo. A partir disso, defini os papéis de Funcionário, Autor, Gestor e Administrador.

Registrei que o Autor não é um perfil separado: é o funcionário em relação ao documento que criou. Também associei os grupos de acesso, por área ou projeto, aos níveis de sigilo.

Deixei explícito quem aprova o quê e permiti mais de um gestor por área, para a fila de aprovação não depender de uma única pessoa.

</td>
</tr>
<tr>
<td width="50%" valign="top">

##### Experiência do usuário e acessos rápidos

A métrica de sucesso era reduzir o tempo para encontrar um documento relevante, então avaliei as telas pensando no esforço de quem procura.

Mapeei a jornada por perfil, para cada pessoa ver o menu que usa, e pedi destaque aos status Vigente, Em Revisão e Obsoleto, porque confundir versões é um erro caro.

Priorizei ainda trechos destacados na busca, favoritos, histórico recente e notificações de novas versões, que encurtam o caminho até um documento já conhecido ou atualizado.

</td>
<td width="50%" valign="top">

##### Classificação de documentos e IA

O cliente exigia que o projeto fosse local e seguro, inclusive para projetos de escopo militar. Isso definiu a forma de usar IA: o treinamento da LLM para as categorizações precisava ser processado localmente, sem enviar o conteúdo dos documentos para serviços externos.

A categorização acontece no upload, para que ninguém precise ajustar manualmente cada arquivo. Como uma classificação errada prejudica a busca, priorizei a entrega na Sprint 2 e coloquei o dicionário e a taxonomia homologados como pré-requisito nos cards.

</td>
</tr>
<tr>
<td width="100%" valign="top" colspan="2">

##### LGPD e segurança da informação

Segurança era o contexto central do projeto, já que o sistema precisava servir também a documentos de escopo militar. Por isso, o requisito de funcionar localmente veio acompanhado de controle sobre quem encontra e acessa cada arquivo: sem permissão, o documento não deve nem aparecer na busca.

Especifiquei níveis de sigilo e pedidos de acesso com justificativa, avaliados pelo gestor, além de consentimento, anonimização de autoria e auditoria imutável para rastrear o que foi feito.

Como prevenir não elimina o risco, também alinhamos o plano de ação para casos de incidente, para que a resposta não precisasse ser decidida no meio do problema. Validei o documento de segurança com o mentor.

</td>
</tr>
</table>

**Competências desenvolvidas:**

- **Produto e requisitos** ★★★★☆: do problema do cliente às regras de negócio.
- **Backlog e Jira** ★★★★★: histórias, critérios de aceite, DoR e DoD.
- **Priorização e entregas** ★★★★☆: valor, KPI e meta por sprint.
- **EDMS** ★★★★☆: controle de revisão e fluxo de aprovação.
- **Perfis e sigilo** ★★★★☆: quem vê, edita e aprova cada documento.
- **Figma e UX** ★★★★☆: wireframes e jornada por perfil.
- **LGPD e segurança** ★★★★☆: privacidade, auditoria e plano para incidentes.
- **Classificação com IA** ★★★☆☆: taxonomia e critérios de qualidade.

---

#### Soft Skills

<table>
<tr>
<td width="50%" valign="top">

##### Negociação e gestão de escopo

Cliente e time enxergavam o EDMS de formas diferentes, e havia mais possibilidades do que cabia em três sprints. Usei roteiros de implantação e perguntas de validação para separar o que era necessário no MVP do que poderia vir depois, justificando a ordem pela dor que cada entrega resolvia.

</td>
<td width="50%" valign="top">

##### Comunicação com stakeholders

Em cada sprint, levei ao cliente dúvidas que mudavam o comportamento do sistema, como o que fazer com uma revisão reprovada ou se a versão vigente continua visível durante uma nova aprovação.

Apresentei alternativas e registrei as respostas como decisões, para o time não precisar supor uma regra durante o desenvolvimento.

</td>
</tr>
<tr>
<td width="50%" valign="top">

##### Liderança por clareza

Com um time de sete pessoas, uma definição ausente podia parar o trabalho de alguém. Mantive DoR, dependências, wireframes e matriz de riscos visíveis para que cada pessoa soubesse o que podia começar e o que ainda precisava ser resolvido.

</td>
<td width="50%" valign="top">

##### Adaptação a um novo time

O Índice foi meu primeiro semestre na equipe Pragma, depois dos projetos com a Steam Ducks. Precisei me reorganizar e ressocializar, conhecendo pessoas com outras formas de trabalhar.

Isso aconteceu enquanto eu assumia o papel de Product Owner. Como ainda estávamos nos conhecendo, registrar prioridades, critérios e dependências ajudava a criar um entendimento comum sem depender de costumes que o grupo ainda não tinha.

</td>
</tr>
</table>

**Competências desenvolvidas:**

- **Negociação de escopo** ★★★★☆: o que entra no MVP e o que fica para depois.
- **Comunicação com stakeholders** ★★★★★: validação de dúvidas e registro de decisões.
- **Liderança por clareza** ★★★★★: dependências e riscos visíveis ao time.
- **Adaptação a um novo time** ★★★★☆: acordos claros com pessoas novas.

</details>

<details>
<div align="justify">

  

</div>
<summary><strong>2026-1 · SCA</strong></summary>

<div align="justify">

No primeiro semestre de 2026, desenvolvemos o **SCA**, um sistema web de controle, auditoria e análise de custos e materiais para projetos de engenharia complexos, criado para a **SIATT**, empresa de sistemas inteligentes de defesa e segurança situada em São José dos Campos. O projeto foi construído com Django REST Framework, Vue.js 3 e TypeScript.

</div>

<div align="justify">

O desafio era importar grandes volumes de dados em vários arquivos CSV e analisar custos sabendo onde cada carga havia falhado. A solução organiza os dados em camadas (silver/gold), valida e monitora as importações, guarda o histórico auditável e apresenta rankings de materiais e custos por projeto em dashboards interativos.

</div>

<div align="justify">

O projeto foi desenvolvido pela equipe **Steam Ducks**, com oito integrantes organizados em Scrum. Meu papel na equipe foi o de **desenvolvedora full stack**.

</div>

<h1 align="center"> SCA </h1>

<p align="center">
  <img src="assets/sca.gif" alt="Apresentação do projeto" width="100%">
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/galeria/sca-login.png" alt="Login do SCA" width="100%"></td>
    <td width="50%"><img src="assets/galeria/sca-dashboard.png" alt="Dashboard de custos" width="100%"></td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/Steam-Ducks/sca-server" target="_blank">
    <img src="https://img.shields.io/badge/Backend-black?style=for-the-badge&logo=github&logoColor=white" alt="sca-server"/>
  </a>
  <a href="https://github.com/Steam-Ducks/sca-client" target="_blank">
    <img src="https://img.shields.io/badge/Frontend-black?style=for-the-badge&logo=github&logoColor=black" alt="sca-client"/>
  </a>
</p>

<br>

---

#### Tecnologias Utilizadas

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=python,django,vue,ts,docker,postgres,git,github,vscode&theme=dark)](https://skillicons.dev)

</div>

---

#### Contribuições Pessoais

<details>
<summary><strong>Visão geral da atuação</strong></summary>

<div align="justify">

O projeto exigia a construção de todo o subsistema de ingestão, validação de regras de negócio de CSVs e trilhas de auditoria, além da evolução do dashboard financeiro com filtros temporais dinâmicos e rankings analíticos. Atuei de forma integral em toda a stack, desenvolvendo em paralelo no `sca-server` e no `sca-client`.

</div>

</details>

<details>
<summary><strong>Carregamento e validação de CSVs</strong></summary>

<div align="justify">

A feature de base era **colocar dado confiável dentro do sistema**. Fiz o processo de carregamento de CSVs e suas validações: no módulo de importações (`imports/`), schemas estritos para os 11 tipos de arquivo suportados e um motor de validação linha a linha que separa erros críticos de avisos operacionais, com logs persistidos de cada execução. O ganho é que dado ruim é barrado antes de chegar às camadas silver/gold, e um aviso não trava a carga inteira. O meio foi Python com Django REST Framework, sob TDD, o que manteve cada regra testada.

</div>

</details>

<details>
<summary><strong>Monitoramento e auditoria</strong></summary>

<div align="justify">

Dado carregado só gera confiança se for **visível**. Por isso criei o módulo de monitoramento (`monitoring/`), com seletores encadeados, cálculo de duração de tarefas e uma suíte de 88 testes unitários, e construí inteiramente a tela de Auditoria no frontend: upload de arquivos, aba de falhas com paginação avançada e histórico de execuções, com os carregamentos e seus eventos acompanhados de ponta a ponta. O ganho é rastreabilidade: quem opera vê o que entrou, o que falhou e por quê, sem abrir o banco. O meio foram serviços tipados em Vue 3 e TypeScript, que tornaram a tela resiliente a falhas de rede.

</div>

</details>

<details>
<summary><strong>Dashboard financeiro</strong></summary>

<div align="justify">

Fechando o ciclo do dado, estruturei os filtros de período do dashboard com queries baseadas em objetos `Q()` do Django ORM e implementei os rankings de materiais por impacto financeiro (`get_top_materials_by_financial_impact`) e os custos consolidados por projeto (`CostByProjectView`), para a análise financeira nascer do mesmo dado auditado.

</div>

</details>

<details>
<summary><strong>Identidade visual</strong></summary>

<div align="justify">

Para o sistema ter **cara de produto**, criei também a identidade visual do SCA. O ganho foi que importações, auditoria e dashboard passassem a ser percebidos como um mesmo sistema, com linguagem visual consistente para quem opera.

</div>

</details>

---

#### Hard Skills

<table>
<tr>
<td width="50%" valign="top">

##### Python e Django REST Framework

O SCA dependia da carga de 11 tipos de CSV, então um arquivo com problema podia comprometer toda a análise de custos. Desenvolvi do zero os módulos de importação (`imports/`) e monitoramento (`monitoring/`), organizando seletores, serializadores e visões.

Separei erros críticos de avisos operacionais para barrar dados ruins sem travar a carga inteira por um problema menor. Trabalhei com TDD para que cada regra de validação tivesse um teste que a protegesse nas mudanças seguintes.

</td>
<td width="50%" valign="top">

##### Arquitetura de dados em camadas e PostgreSQL

Os dados chegavam por arquivos e precisavam sustentar decisões sobre custos e materiais. Na arquitetura silver/gold, trabalhei o caminho entre o tratamento, a agregação e a exposição dessas informações.

Usei filtros de período, rankings por impacto financeiro e custos consolidados por projeto, para que a análise partisse do mesmo dado que podia ser auditado.

</td>
</tr>
<tr>
<td width="50%" valign="top">

##### Vue.js 3 e TypeScript no Front-end

Quem operava o sistema precisava saber o que tinha entrado, o que falhou e por quê, sem consultar o banco. Construí a tela de Auditoria com upload, falhas paginadas e histórico de execuções.

Criei serviços tipados para consumir as APIs e tratar erros, porque uma falha de rede não deveria deixar o operador sem entender o que aconteceu.

</td>
<td width="50%" valign="top">

##### Testes automatizados, Qualidade e DevOps

Com regras de importação e cálculos que influenciavam a análise, testar apenas o caminho esperado não bastava. Usei Pytest e Vitest, com fixtures compartilhadas, para cobrir também campos nulos, falhas inesperadas e exceções de contrato.

A integração com SonarCloud e o versionamento semântico no fluxo de CI/CD ajudavam a verificar as mudanças antes que se acumulassem.

</td>
</tr>
<tr>
<td width="100%" valign="top" colspan="2">

##### Identidade visual

Importações, auditoria e dashboard nasceram como módulos diferentes, mas eram usados dentro do mesmo produto. Criei a identidade visual do SCA para que cores, formas e linguagem fossem consistentes e quem opera reconhecesse as telas como um único sistema.

</td>
</tr>
</table>

**Competências desenvolvidas:**

- **Python** ★★★★☆: escrevi a importação, a validação e o monitoramento no backend.
- **Django REST Framework** ★★★★☆: expus as APIs consumidas pelo dashboard e pela auditoria.
- **Selectors e serializers** ★★★★☆: separei a consulta dos dados do formato de resposta da API.
- **TDD com Pytest** ★★★★☆: escrevi o teste antes de cada regra de validação.
- **PostgreSQL** ★★★★☆: consultei os dados de custos e materiais.
- **Arquitetura silver/gold** ★★★★☆: trabalhei o caminho do dado tratado até o dado pronto para análise.
- **Consultas com filtros dinâmicos e agregações** ★★★★☆: montei filtros de período, rankings e custos por projeto.
- **Vue.js 3** ★★★★☆: construí a tela de Auditoria.
- **TypeScript** ★★★★☆: tipei os serviços que consomem as APIs.
- **Serviços de API e tratamento de erros** ★★★★☆: mostrei ao operador o que aconteceu quando uma chamada falhava.
- **Pytest e Vitest** ★★★★☆: testei backend e frontend, incluindo campos nulos e falhas.
- **SonarCloud** ★★★☆☆: acompanhei a qualidade do código antes de acumular problemas.
- **Docker** ★★★☆☆: usei no ambiente de execução do projeto.
- **Git e GitHub** ★★★★☆: versionamento do código, com versão semântica ligada ao CI/CD.
- **Identidade visual** ★★★★☆: defini cores, formas e linguagem do SCA.
- **Design de interface** ★★★★☆: mantive importações, auditoria e dashboard com a mesma cara.

---

#### Soft Skills

<table>
<tr>
<td width="50%" valign="top">

##### Autonomia e entrega de ponta a ponta

As funcionalidades de ingestão e auditoria passavam pelo banco, pela API e pela interface. Atuei nos dois repositórios e conduzi essas partes juntas, porque entregar só uma camada ainda não permitiria que o operador usasse a funcionalidade.

</td>
<td width="50%" valign="top">

##### Visão sistêmica em camadas

Uma mudança no modelo de dados podia afetar a resposta da API e o que aparecia nos gráficos. Acompanhei o caminho desde a ingestão até a tela para manter os contratos consistentes e identificar onde um problema começava.

</td>
</tr>
</table>

**Competências desenvolvidas:**

- **Autonomia e entrega de ponta a ponta** ★★★★★: conduzir uma funcionalidade do banco à interface.
- **Visão sistêmica em camadas** ★★★★★: prever como uma mudança no dado afeta API e gráficos.

</details>

<details>
<div align="justify">

  

</div>
<summary><strong>2025-2 · Tráfegou</strong></summary>

<div align="justify">

No segundo semestre de 2025, desenvolvemos o **Tráfegou!**, uma plataforma de monitoramento inteligente de tráfego, criada para atender a uma demanda real da **Prefeitura de São José dos Campos**. O projeto foi construído com Java e Spring Boot no backend e Vue.js no frontend, reunindo em um só lugar as informações sobre o trânsito da cidade.

</div>

<div align="justify">

O desafio era transformar os dados de trânsito em uma leitura rápida de quais regiões e vias exigiam atenção e de como agir em cada caso. A solução consolida um mapa georreferenciado com indicadores, classifica as regiões por nível de criticidade e dispara alertas, com um bot no Telegram, ligados a protocolos de ação.

</div>

<div align="justify">

O projeto foi desenvolvido pela equipe **Steam Ducks**, com oito integrantes organizados em Scrum. Meu papel na equipe foi o de **desenvolvedora**.

</div>

<h1 align="center"> Tráfegou </h1>

<p align="center">
  <img src="assets/trafegou-apresentacao.gif" alt="Apresentação do projeto" width="100%">
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/galeria/login-trafegou.png" alt="Login do Tráfegou" width="100%"></td>
    <td width="50%"><img src="assets/galeria/trafegou-gif1.gif" alt="Mapa de trânsito" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/galeria/adminscreen-trafegou.png" alt="Painel do administrador" width="100%"></td>
    <td width="50%"><img src="assets/galeria/trafegou-indicadores.png" alt="Gráficos de velocidade" width="100%"></td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/Steam-Ducks/traffic-monitoring-system" target="_blank">
    <img src="https://img.shields.io/badge/Acesse%20o%20Repositório-black?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repo"/>
  </a>
</p>

<br>

---

#### Tecnologias Utilizadas

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=java,spring,maven,vue,docker,git,github&theme=dark)](https://skillicons.dev)

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/oracle/oracle-original.svg" width="48" height="48" alt="Oracle"/>

</div>

---

#### Contribuições Pessoais

<details>
<summary><strong>Escolha dos indicadores</strong></summary>

<div align="justify">

A primeira pergunta do time foi qual dado merecia virar tela. Participei dessa decisão e estruturei os componentes da interface a partir dela, para que cada indicador sustentasse uma ação do operador e o painel não virasse um mural de números.

</div>

</details>

<details>
<summary><strong>Label dinâmico do menu</strong></summary>

<div align="justify">

Fiz parte do **menu** do sistema, e a feature que ficou comigo foi o **label dinâmico** que resume a situação da cidade: ele acompanha o status geral mais predominante entre as regiões do mapa. O problema era dar ao operador uma resposta imediata, antes de abrir qualquer detalhe, e o ganho é ler "como está a cidade" num relance. O meio foi a reatividade do Vue 3: o label é derivado do mesmo estado compartilhado do trânsito, o composable `useTrafficStatus`, então muda junto com o mapa, sem lógica duplicada e sem risco de os dois mostrarem coisas diferentes.

</div>

</details>

<details>
<summary><strong>Cards por zona</strong></summary>

<div align="justify">

Para o detalhe, incluí os **cards com os indicadores de cada zona** da cidade, cada um com a pontuação numérica e a classificação da região. O ganho é comparar as zonas lado a lado e ver de imediato qual está pior. O meio foram componentes reutilizáveis em Vue, alimentados pela mesma fonte de dados do mapa, de modo que um card, o label e o mapa sempre contam a mesma história.

</div>

</details>

<details>
<summary><strong>Vias críticas e alertas</strong></summary>

<div align="justify">

A feature mais crítica era saber **quais vias exigem atenção primeiro**. Fiz a lógica das piores ruas no *service* de levels (`LevelService`), em Java com Spring Boot, e a expus no endpoint `GET /worst`. Manter a regra na camada de service, e não no controller ou no frontend, foi a decisão de meio: a resposta saiu como contrato, uma rua por região já classificada por severidade, e o ganho foi um frontend simples e reativo. No cliente, entreguei o módulo de alertas (`TrafficAlertsSidebar.vue`), em que a via crítica já chega pronta para virar protocolo de ação.

</div>

</details>

<details>
<summary><strong>Gráficos de desempenho</strong></summary>

<div align="justify">

Para mostrar **se o trânsito está melhor ou pior que o normal**, construí o gráfico de desempenho por hora (`LineChart`) e o de comparação semanal de velocidade (`DoubleBarChart`), com Chart.js e vue-chartjs, reproduzindo com fidelidade o design feito no Figma. O recurso de design não era enfeite: ele evitou retrabalho entre o que foi prototipado e o que foi entregue.

</div>

</details>

<details>
<summary><strong>DevOps e infraestrutura</strong></summary>

<div align="justify">

Além do código, enfrentei o lado de **DevOps**. Organizei no Confluence como a equipe trabalharia e cobriria todos os critérios de um sistema bem atendido em DevOps, transformando práticas soltas em um acordo documentado e consultável. O ganho foi o time saber, antes de dar o projeto como pronto, o que ainda precisava existir. Também ajudei na configuração do banco em nuvem e no pipeline de coleta, para entender o caminho do dado até a tela.

</div>

</details>

---

#### Hard Skills

<table>
<tr>
<td width="50%" valign="top">

##### Vue.js 3 e TypeScript

O label geral, os cards e o mapa mostravam a mesma situação de formas diferentes. Centralizei o estado no composable `useTrafficStatus`, para que essas informações mudassem juntas e não houvesse duas regras divergentes.

O label resume o status predominante para uma leitura rápida; os cards mostram a pontuação por zona para quem precisa comparar as regiões.

</td>
<td width="50%" valign="top">

##### Java e Spring Boot

O operador precisava saber quais vias exigiam atenção primeiro. Implementei a classificação no `LevelService` e a expus em `GET /worst`, retornando uma rua por região conforme a severidade.

Mantive a regra no service para que o frontend recebesse o resultado já classificado e se concentrasse em apresentar o alerta.

</td>
</tr>
<tr>
<td width="50%" valign="top">

##### Visualização de dados

Um valor isolado não mostra se o trânsito está melhor ou pior que o normal. Por isso, construí o desempenho por hora e a comparação semanal de velocidade com Chart.js e vue-chartjs.

Segui o design do Figma para que os recortes combinados no protótipo aparecessem na interface e o operador pudesse comparar os períodos.

</td>
<td width="50%" valign="top">

##### Infraestrutura e Banco de Dados

As telas dependiam da coleta e do armazenamento dos dados de trânsito. Ajudei a configurar o banco em nuvem e o pipeline de coleta para entender como a informação chegava até o painel e onde a interface dependia desse processo.

</td>
</tr>
<tr>
<td width="100%" valign="top" colspan="2">

##### DevOps e documentação de processos

O time precisava de um combinado sobre o que cobrir antes de considerar o projeto pronto. Organizei no Confluence os critérios de DevOps e a forma de trabalho, para transformar práticas soltas em uma referência que todos pudessem consultar.

</td>
</tr>
</table>

**Competências desenvolvidas:**

- **Vue.js 3** ★★★☆☆: criei componentes do menu, dos cards e dos alertas.
- **TypeScript** ★★★☆☆: tipei a lógica compartilhada do frontend.
- **Composables e reatividade** ★★★☆☆: compartilhei o estado do trânsito entre dashboard e mapa.
- **Componentes de dashboard (cards e labels dinâmicos)** ★★★☆☆: mostrei o status geral e a nota de cada zona.
- **Java** ★★★★☆: escrevi a lógica das piores ruas.
- **Spring Boot** ★★★☆☆: montei o backend do endpoint de vias críticas.
- **APIs REST** ★★★☆☆: entreguei o `GET /worst` consumido pelo frontend.
- **Regras de negócio na camada de service** ★★★☆☆: deixei o ranqueamento no `LevelService`.
- **Chart.js e vue-chartjs** ★★★☆☆: construí os gráficos por hora e por semana.
- **Visualização de dados** ★★★★☆: mostrei se o trânsito estava melhor ou pior que o normal.
- **Docker** ★★☆☆☆: ajudei a preparar o ambiente de execução.
- **Oracle Cloud e SQL Developer** ★★☆☆☆: ajudei a configurar e consultar o banco em nuvem.
- **Scheduled tasks** ★★☆☆☆: ajudei no pipeline que coleta os dados periodicamente.
- **DevOps** ★★★☆☆: organizei os critérios que o time precisava cobrir.
- **Confluence** ★★★☆☆: registrei o acordo de trabalho para consulta do time.
- **Documentação de processos** ★★★★☆: transformei práticas soltas em um acordo combinado.
- **Git e GitHub** ★★★☆☆: versionamento e integração do trabalho do time.

---

#### Soft Skills

<table>
<tr>
<td width="100%" valign="top" colspan="2">

##### Visão de produto

Havia dados disponíveis que não necessariamente mereciam uma tela. Participei da escolha dos indicadores perguntando qual ação cada um sustentaria e se cabia no que podíamos entregar, para evitar um painel cheio de números sem uso para o operador.

</td>
</tr>
</table>

**Competências desenvolvidas:**

- **Visão de produto** ★★★★☆: perguntar qual decisão cada métrica sustenta.

</details>

<details>
<div align="justify">

  

</div>
<summary><strong>2025-1 · Pontual</strong></summary>

<div align="justify">

No primeiro semestre de 2025, desenvolvemos o **Pontual**, um sistema web de monitoramento de funcionários terceirizados em áreas de manutenção, criado em parceria com a empresa **Altave**. O projeto foi construído com Java e Spring Boot no backend e Vue.js no frontend, voltado ao acompanhamento de empresas, profissionais e jornadas.

</div>

<div align="justify">

O desafio era acompanhar quem eram os profissionais terceirizados, a quais empresas pertenciam e quantas horas trabalhavam nas áreas de manutenção. A solução permite cadastrar empresas e profissionais com fotos, aplicar filtros completos, visualizar as informações em um dashboard interativo e extrair relatórios de horas trabalhadas.

</div>

<div align="justify">

O projeto foi desenvolvido pela equipe **Steam Ducks**, com oito integrantes organizados em Scrum. Meu papel na equipe foi o de **Scrum Master**, cuidando também dos testes do backend.

</div>

<h1 align="center"> Pontual </h1>

<p align="center">
  <img src="assets/pontual-apresentacao.gif" alt="Apresentação do projeto" width="100%">
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/pontual.gif" alt="Login do Pontual" width="100%"></td>
    <td width="50%"><img src="assets/pontual-cadastro.gif" alt="Cadastro de funcionários" width="100%"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="assets/pontual-espelho-ponto.gif" alt="Espelho de ponto" width="50%"></td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/Steam-Ducks/point-system" target="_blank">
    <img src="https://img.shields.io/badge/Acesse%20o%20Repositório-white?style=for-the-badge&logo=github&logoColor=black" alt="GitHub Repo"/>
  </a>
</p>

<br>

---

#### Tecnologias Utilizadas

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=java,spring,vue,git,supabase,postgres,figma,github,idea,vscode&theme=light)](https://skillicons.dev)

</div>

---

#### Contribuições Pessoais

<details>
<summary><strong>Papel de Scrum Master</strong></summary>

<div align="justify">

Assumi o papel de Scrum Master para cuidar dos dois lados: o alinhamento humano e a qualidade técnica. O projeto seguiu um modelo de **subgrupos por especialidade**, e boa parte do meu trabalho foi fazer essa estrutura funcionar.

</div>

</details>

<details>
<summary><strong>Bloqueios e retrospectivas</strong></summary>

<div align="justify">

Para o fluxo do time, mapeei os **bloqueios** e mantive um fluxo contínuo de **retrospectivas**, documentadas em atas formais. O ganho foi transformar cada atrito em ação a cada ciclo, sem deixá-lo acumular. Os subgrupos de back-end e front-end conversavam por campos de afinidade e também abriam espaço para trocas de negócio e de experiência entre eles. Isso funcionou como comunidades de prática: o ganho foi profundidade técnica em cada área sem formar silos.

</div>

</details>

<details>
<summary><strong>Relatórios e ADRs</strong></summary>

<div align="justify">

Para o cliente e o Product Owner, produzi relatórios de **disponibilidade para as validações** e de **decisões de tecnologia**, no formato de ADRs (*Architecture Decision Records*), que registram contexto, alternativas e a escolha feita. O ganho foi que as validações tinham data certa e cada decisão técnica ficava rastreável, inclusive para quem entrasse depois.

</div>

</details>

<details>
<summary><strong>Refinamento e folga de capacidade</strong></summary>

<div align="justify">

Conduzi as reuniões de **refinamento do backlog**, em que equipe e Product Owner separavam as user stories, buscando clareza entre o que era desejável e o que era viável. Também planejei uma **folga de capacidade** (*slack*) em cada sprint, para reservar reuniões a dúvidas, opiniões e melhorias, em vez de encher o ciclo só de entrega.

</div>

</details>

<details>
<summary><strong>Estimativa, Swagger e testes</strong></summary>

<div align="justify">

Mantive o time atento a registrar prazos e bloqueios e a **pontuar os cards em conjunto**, para que a estimativa não ficasse restrita ao Product Owner. Quem desenvolve sabe quantas horas consegue entregar para a sua dificuldade, e o acompanhamento no Jira passou a refletir isso. No lado técnico, tive o **primeiro contato com o Swagger**, a documentação interativa da API do Pontual, em que dá para autenticar pelo endpoint de login, usar o token no *authorize* e testar cada rota sem montar requisições à mão. O ganho foi enxergar o contrato da API como produto, algo que o time e o cliente conseguem consultar. Escrevi testes unitários em Java com JUnit e Mockito para sete controllers, configurei o banco H2 para testes locais e participei de code reviews.

</div>

</details>

---

#### Hard Skills

<table>
<tr>
<td width="50%" valign="top">

##### Java, Spring Boot e Testes

Além de atuar como Scrum Master, cuidei da cobertura de testes do backend. Escrevi testes com JUnit e Mockito para sete controllers, verificando o comportamento das APIs sem depender apenas de testes manuais.

Também usei o Swagger para autenticar e testar as rotas. A documentação interativa permitia consultar o contrato da API sem montar cada requisição à mão.

</td>
<td width="50%" valign="top">

##### Ambiente de testes (H2)

Os testes locais precisavam de um ambiente que pudesse ser repetido. Configurei o H2 em memória com um profile separado, para executar os testes com rapidez e sem misturar essa configuração com a da aplicação.

</td>
</tr>
<tr>
<td width="100%" valign="top" colspan="2">

##### Gestão de sprints

A equipe estava dividida por especialidade, e acompanhar apenas o total da sprint poderia esconder um bloqueio. Observei pontos e prazos no Jira e incentivei a estimativa em conjunto, porque quem desenvolve conhece a dificuldade do próprio trabalho.

No refinamento, equipe e Product Owner discutiam o que era desejável e viável. Reservei uma folga de capacidade para dúvidas e melhorias e registrei decisões em ADRs, para que o motivo de cada escolha não se perdesse.

</td>
</tr>
</table>

**Competências desenvolvidas:**

- **Java** ★★★☆☆: escrevi os testes do backend.
- **Spring Boot** ★★☆☆☆: testei os controllers da aplicação.
- **JUnit e Mockito** ★★★☆☆: testei sete controllers isolando as dependências.
- **Swagger / documentação de API** ★★☆☆☆: primeiro contato para consultar e testar as rotas com autenticação.
- **Banco H2** ★★☆☆☆: banco para testar localmente.
- **Profiles do Spring** ★★☆☆☆: separei a configuração de teste das demais.
- **Testes de integração** ★★☆☆☆: rodei testes reproduzíveis com o banco de teste.
- **Jira** ★★★★☆: acompanhei a distribuição de pontos e os riscos de entrega.
- **Scrum** ★★★★☆: conduzi dailies, plannings e retrospectivas.
- **Estimativa e acompanhamento de sprints** ★★★★☆: comparei o planejado com a capacidade do time.
- **Refinamento de backlog** ★★★★☆: guiei a divisão das user stories entre o time e o PO.
- **Estimativa colaborativa** ★★★★☆: o time pontuou os cards em conjunto.
- **Gestão de capacidade (slack)** ★★★★☆: reservei folga para dúvidas e melhorias.
- **Registro de decisões (ADR)** ★★★☆☆: registrei decisões de tecnologia com contexto e alternativas.
- **Git e GitHub** ★★★☆☆: versionamento e code review com o time.

---

#### Soft Skills

<table>
<tr>
<td width="50%" valign="top">

##### Liderança e coordenação

Os subgrupos de back-end e front-end avançavam em assuntos diferentes. Conduzi dailies, plannings e retrospectivas para tornar dependências e bloqueios visíveis ao time e alinhar o trabalho de cada parte.

</td>
<td width="50%" valign="top">

##### Comunicação eficaz

As validações dependiam da disponibilidade do cliente e do Product Owner. Mantive essa comunicação e registrei as datas disponíveis e as decisões de tecnologia, para o time saber quando poderia validar uma entrega e por que seguiu determinado caminho.

</td>
</tr>
<tr>
<td width="50%" valign="top">

##### Gestão de pessoas

Um problema nem sempre aparecia no andamento dos cards. Quando percebia sinais de sobrecarga ou bloqueio, conversava individualmente e redistribuía tarefas com cuidado, para tratar a dificuldade antes que ela comprometesse a entrega.

</td>
<td width="50%" valign="top">

##### Facilitação e melhoria contínua

Registrei atas das retrospectivas e acompanhei os bloqueios apontados pelo time. A ideia era transformar cada problema em uma ação para o próximo ciclo, em vez de discutir novamente sem definir o que mudaria.

</td>
</tr>
<tr>
<td width="100%" valign="top" colspan="2">

##### Colaboração entre especialidades

A divisão em back-end e front-end dava profundidade a cada grupo, mas também podia criar isolamento. Abrimos espaço para trocas técnicas, de negócio e de experiência, para que uma área entendesse as necessidades da outra.

</td>
</tr>
</table>

**Competências desenvolvidas:**

- **Liderança e coordenação** ★★★★☆: conduzir as cerimônias e remover o que atrapalha.
- **Comunicação eficaz** ★★★★☆: alinhar expectativas entre time, PO e stakeholders.
- **Gestão de pessoas** ★★★☆☆: notar sobrecarga e redistribuir tarefas.
- **Facilitação e melhoria contínua** ★★★★☆: transformar incômodos em ação a cada ciclo.
- **Colaboração entre especialidades** ★★★★☆: promover trocas entre os subgrupos de back e front.

</details>

<details>
<div align="justify">

  

</div>
<summary><strong>2024-2 · Pacer</strong></summary>

<div align="justify">

No segundo semestre de 2024, desenvolvemos o **Pacer**, uma aplicação desktop de avaliação acadêmica de alunos e equipes, tendo os professores do curso como clientes (o **CADI**, cliente interno). O projeto foi construído com Java e JavaFX, com os dados armazenados em MySQL, e foi o meu primeiro contato com programação orientada a objetos.

</div>

<div align="justify">

O desafio era organizar a avaliação de alunos e equipes ao longo das sprints, respeitando os limites de pontos e os critérios acadêmicos. A solução permite cadastrar as sprints, inclusive em lote por arquivo CSV, carregar as equipes e registrar as avaliações, validando o saldo de pontos e as notas durante o preenchimento.

</div>

<div align="justify">

O projeto foi desenvolvido pela equipe **Steam Ducks**, com nove integrantes organizados em Scrum. Meu papel na equipe foi o de **desenvolvedora**.

</div>

<h1 align="center"> PACER </h1>

<table>
  <tr>
    <td width="50%"><img src="assets/recap-img1.jpeg" alt="Login do Pacer" width="100%"></td>
    <td width="50%"><img src="assets/recap-img2.jpeg" alt="Avaliação do Pacer" width="100%"></td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/Steam-Ducks/pacer-assessment-system" target="_blank">
    <img src="https://img.shields.io/badge/Acesse%20o%20Repositório-white?style=for-the-badge&logo=github&logoColor=black" alt="GitHub Repo"/>
  </a>
</p>

<br>

---

#### Tecnologias Utilizadas

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=java,maven,idea,git,github&theme=light)](https://skillicons.dev)

</div>

---

#### Contribuições Pessoais

<details>
<summary><strong>Contexto e primeiro contato</strong></summary>

<div align="justify">

O Pacer nasceu de uma necessidade do próprio curso: apoiar a **avaliação de alunos e equipes ao longo das sprints**, com os professores como clientes. Foi o meu **primeiro contato com Java e com programação orientada a objetos**, já que no semestre anterior tinha trabalhado só com VisualG e TypeScript, e o primeiro sistema desktop em JavaFX em que precisei pensar em regra de negócio, estado da tela e dados ao mesmo tempo. Construí as duas telas principais: a de avaliação individual e a de sprints.

</div>

</details>

<details>
<summary><strong>Tela de avaliação de alunos</strong></summary>

<div align="justify">

Na tela de alunos, o problema de negócio era garantir uma avaliação justa: cada pessoa tem um **saldo de pontos** para distribuir entre os colegas e não pode passar dele. Em vez de validar só no fim e devolver um erro, implementei um listener que monitora cada alteração nos *ComboBoxes* e bloqueia o excesso na hora. O ganho é que o estado inválido nem chega a existir, e a pessoa entende o limite enquanto preenche. Complementei com popups e mensagens contextuais para reduzir dúvidas no momento da avaliação.

</div>

</details>

<details>
<summary><strong>Tela de sprints e importação CSV</strong></summary>

<div align="justify">

Na tela de sprints, a necessidade era **montar o calendário do semestre sem trabalho manual**. Fiz o pop-up de cadastro de sprint, o preenchimento da tabela e a duração definida por *date pickers* de início e fim, respeitando a periodicidade e a quantidade de sprints que cabem em um semestre. Para cadastrar tudo de uma vez, criei o **modo em lote por importação de CSV**: a classe `SprintList` abre o arquivo, lê linha a linha, separa cada linha em um objeto e integrei o resultado ao banco. O ganho foi trocar vários cadastros individuais por uma única importação. Também estruturei o carregamento dinâmico das equipes e a validação das notas, para que cada critério acadêmico virasse um limite concreto na interface, e usei layouts dinâmicos (VBox e HBox) para as telas se adaptarem a cenários diferentes.

</div>

</details>

<details>
<summary><strong>Controllers e camadas</strong></summary>

<div align="justify">

Foi aqui que entendi **controllers e camadas** em Java. Eu nunca tinha tido controle sobre camadas, e as declarações eram confusas. Separar o que é tela, o que é controle e o que é banco deixou claro como o banco se comporta nas pastas e nas chamadas. Modelei as classes de domínio `notaAluno` e `notaSprint`, que foram a minha porta de entrada para pensar em objetos (cada nota com seu estado e suas regras) em vez de funções soltas, separando regra de negócio de layout (FXML), e usei um `styles.css` pelo recurso de *stylesheets* do JavaFX para padronizar o estilo de todas as telas. O ganho foi uma interface coerente sem repetir estilo em cada tela. E, à medida que passei a compreender melhor as camadas, consegui evitar chamadas redundantes entre elas. Configurei ainda o Maven com JavaFX, ControlsFX e JUnit, para o time executar e testar localmente.

</div>

</details>

<details>
<summary><strong>Experiência técnica</strong></summary>

<div align="justify">

**Experiência técnica:** percorri no projeto o ciclo completo de uma aplicação em Java, da interface ao banco. Os dados persistiam em **MySQL**, acessado pelo driver JDBC, de modo que cada tela que eu construí terminava numa gravação ou leitura real, e não em dados de exemplo. Na prática, a POO trouxe questões que a teoria não resolve sozinha: onde uma classe deve parar, quem chama quem e por que uma chamada repetida custa caro. Essa base de classes, camadas e acesso a dados é a que sustentou o Spring Boot dos semestres seguintes.

</div>

</details>

---

#### Hard Skills

<table>
<tr>
<td width="50%" valign="top">

##### Java e JavaFX

Na avaliação entre colegas, cada pessoa tinha um saldo limitado de pontos. Usei listeners nos ComboBoxes para bloquear o excesso durante o preenchimento, porque descobrir o erro só ao enviar exigiria refazer a distribuição.

Os popups e as mensagens explicavam o limite no momento em que a pessoa estava fazendo a avaliação.

</td>
<td width="50%" valign="top">

##### Java e programação orientada a objetos

O Pacer foi meu primeiro contato com Java e programação orientada a objetos. Criei as classes `notaAluno` e `notaSprint` para representar cada tipo de nota com seus próprios dados e regras.

As telas gravavam e liam dados no MySQL por JDBC, então precisei entender também onde cada responsabilidade ficava e quando uma chamada ao banco estava se repetindo.

</td>
</tr>
<tr>
<td width="50%" valign="top">

##### FXML e Arquitetura

No começo, controllers e camadas eram confusos para mim. Separei a tela em FXML, o controle e o acesso ao banco para localizar melhor cada responsabilidade e evitar chamadas redundantes.

Usei um `styles.css` compartilhado para manter o mesmo visual sem repetir o estilo em cada tela.

</td>
<td width="50%" valign="top">

##### Importação de dados e persistência

Cadastrar sprint por sprint seria um trabalho manual e repetitivo. Criei a importação em lote por CSV na `SprintList`, que lia o arquivo linha a linha, criava os objetos e integrava o resultado ao banco.

Assim, uma única importação podia substituir vários cadastros individuais.

</td>
</tr>
<tr>
<td width="100%" valign="top" colspan="2">

##### Gerenciamento de dependências

O time precisava executar e testar a aplicação localmente. Configurei o Maven com JavaFX, ControlsFX e JUnit para concentrar as dependências no projeto e facilitar que outras pessoas preparassem o mesmo ambiente.

</td>
</tr>
</table>

**Competências desenvolvidas:**

- **Java** ★★☆☆☆: primeiro sistema em Java.
- **JavaFX** ★★☆☆☆: construí as telas de avaliação e de sprints.
- **Programação orientada a eventos** ★★☆☆☆: listeners bloqueavam o excesso de pontos na hora.
- **Estilização com stylesheets (styles.css)** ★★☆☆☆: padronizei o visual das telas em um só arquivo.
- **DatePicker e popups modais** ★★☆☆☆: cadastro de sprint com datas de início e fim.
- **Programação orientada a objetos** ★★☆☆☆: passei a pensar em classes e responsabilidades.
- **Classes de domínio e encapsulamento** ★★☆☆☆: criei `notaAluno` e `notaSprint`.
- **JDBC e MySQL** ★★☆☆☆: as telas gravavam e liam dados do banco.
- **FXML** ★★☆☆☆: separei o layout da lógica.
- **Separação de responsabilidades** ★★★☆☆: dividi tela, controle e acesso ao banco.
- **Modelagem de classes de domínio** ★★☆☆☆: representei as notas como objetos.
- **Controllers e arquitetura em camadas** ★★☆☆☆: entendi quem chama quem e evitei chamadas redundantes.
- **Leitura de arquivos CSV** ★★☆☆☆: a `SprintList` lia o arquivo linha a linha.
- **Integração com banco de dados** ★★☆☆☆: gravei as sprints importadas no banco.
- **Cadastro em lote (bulk)** ★★☆☆☆: uma importação no lugar de vários cadastros.
- **Maven** ★★☆☆☆: gerenciei as dependências para o time rodar o projeto.
- **ControlsFX** ★☆☆☆☆: biblioteca de componentes de interface incluída no projeto.
- **JUnit** ★☆☆☆☆: configurei a ferramenta de testes no projeto.
- **Git e GitHub** ★★☆☆☆: versionamento do código em equipe.

</details>

<details>
<div align="justify">

  

</div>
<summary><strong>2024-1 · Scientific Calculator</strong></summary>

<div align="justify">

No primeiro semestre de 2024, desenvolvemos o **Scientific Calculator**, uma calculadora de terminal com um amplo conjunto de operações matemáticas, tendo os professores do curso como clientes (o **CADI**, cliente interno). O projeto foi desenvolvido em VisualG nas duas primeiras sprints e reescrito em TypeScript nas duas últimas.

</div>

<div align="justify">

O desafio era reunir várias operações em um mesmo menu, respeitando as restrições do cliente, enquanto o time ainda aprendia a programar e a trabalhar em equipe. A solução é um programa de terminal em que cada operação foi implementada por um integrante e integrada ao menu, mantendo o comportamento na troca de linguagem.

</div>

<div align="justify">

O projeto foi desenvolvido pela equipe **Steam Ducks**, com nove integrantes organizados em Scrum. Meu papel na equipe foi o de **desenvolvedora**.

</div>

<h1 align="center"> Scientific Calculator </h1>

<p align="center">
  <img src="assets/calculadora-apresentacao.gif" alt="Apresentação do projeto" width="100%">
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/sc-img2.jpeg" alt="Menu e divisão" width="100%"></td>
    <td width="50%"><img src="assets/sc-img1.jpeg" alt="Conversão de base" width="100%"></td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/Steam-Ducks/scientific-calculator">
    <img src="https://img.shields.io/badge/Acesse%20o%20Repositório-white?style=for-the-badge&logo=github&logoColor=black" alt="GitHub Repo"/>
  </a>
</p>

<br>

---

#### Tecnologias Utilizadas

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=ts,git,github&theme=light)](https://skillicons.dev)

![VisualG](https://img.shields.io/badge/VisualG-333333?style=for-the-badge&logo=visualstudio&logoColor=white)

</div>

---

#### Contribuições Pessoais

<details>
<summary><strong>Contexto e desafio</strong></summary>

<div align="justify">

O Scientific Calculator foi o meu primeiro projeto em equipe e o meu primeiro contato com o ritmo de entregas por sprint. O cliente eram os próprios professores, e o desafio era entregar uma calculadora de terminal com um conjunto amplo de operações, em que cada integrante ficava com uma operação que precisava conviver com as demais no mesmo menu. A minha parte foi a função de **juros compostos**, implementada nas duas fases do projeto, com uma restrição que definiu a abordagem: não usar `Math.pow` em nenhuma das duas linguagens.

</div>

</details>

<details>
<summary><strong>VisualG</strong></summary>

<div align="justify">

A fórmula é conhecida (o montante cresce com o capital multiplicado por *(1 + taxa)* elevado ao número de períodos), mas sem a função pronta de potência o problema deixa de ser decorar a fórmula e passa a ser raciocinar sobre ela. Nas duas primeiras sprints, em **VisualG**, modelei o algoritmo com variáveis tipadas e um laço `para` que acumula a potência, multiplicando o fator a cada período. O ganho foi enxergar como as estruturas de repetição sustentam qualquer cálculo e ter uma lógica que eu conseguia explicar passo a passo, o que importava para um cliente que também era avaliador.

</div>

</details>

<details>
<summary><strong>TypeScript</strong></summary>

<div align="justify">

Nas duas últimas sprints, a mesma entrega foi reescrita em **TypeScript**, e a regra de negócio não mudou: mantive o mesmo laço manual com `for`, agora com tipagem estática e a entrada do terminal tratada com `prompt-sync`. Como o resultado é um valor financeiro, formatei a saída com `.toFixed(2)`, em duas casas decimais, que é o que quem lê o resultado espera. O ganho foi uma conversão fiel: trocar a linguagem sem trocar o raciocínio, que é o que torna uma migração segura.

</div>

</details>

<details>
<summary><strong>Versionamento</strong></summary>

<div align="justify">

Foi também onde o versionamento deixou de ser teoria. Passei a trabalhar com Git e GitHub em equipe, com commits semânticos e padronização em inglês, para o histórico contar o que cada mudança fazia. Para um primeiro semestre, saí com algo além da função pronta: a disciplina de cumprir a restrição do cliente, manter a consistência entre duas linguagens e entregar um pedaço que se encaixava no todo.

</div>

</details>

---

#### Hard Skills

<table>
<tr>
<td width="50%" valign="top">

##### Lógica e VisualG

Fiquei responsável pelo cálculo de juros compostos com uma restrição: não usar `Math.pow`. Em VisualG, acumulei o fator em um laço `para`, multiplicando a cada período.

Isso permitia explicar o cálculo passo a passo aos professores, que também avaliavam o projeto.

</td>
<td width="50%" valign="top">

##### TypeScript

Nas duas últimas sprints, a calculadora foi reescrita em TypeScript. Mantive a mesma regra com um laço `for`, para mudar a linguagem sem alterar o comportamento esperado.

Tipei os valores, usei `prompt-sync` para a entrada e `.toFixed(2)` para apresentar o resultado financeiro com duas casas decimais.

</td>
</tr>
<tr>
<td width="100%" valign="top" colspan="2">

##### Versionamento

Cada pessoa trabalhava em operações que precisavam entrar no mesmo menu. Passei a usar Git e GitHub em equipe, com commits semânticos e mensagens em inglês, para que o histórico deixasse claro o que cada mudança fazia.

</td>
</tr>
</table>

**Competências desenvolvidas:**

- **Lógica de programação** ★★☆☆☆: montei o cálculo de juros compostos sem `Math.pow`.
- **VisualG** ★★☆☆☆: escrevi o algoritmo nas duas primeiras sprints.
- **Estruturas de repetição e variáveis tipadas** ★★☆☆☆: um laço `para` acumulava a potência.
- **TypeScript** ★☆☆☆☆: reescrevi o cálculo nas duas últimas sprints.
- **Funções tipadas** ★★☆☆☆: mantive a regra com tipos definidos.
- **Entrada e saída em terminal** ★★☆☆☆: li valores com `prompt-sync` e exibi com duas casas decimais.
- **Git e GitHub** ★☆☆☆☆: primeiro versionamento em equipe, ainda aprendendo os comandos.
- **Commits semânticos** ★★☆☆☆: mensagens padronizadas em inglês dizendo o que mudou.

---

#### Soft Skills

<table>
<tr>
<td width="100%" valign="top" colspan="2">

##### Trabalho em equipe e método ágil

Era meu primeiro projeto em equipe, e cada pessoa implementava uma operação que precisava funcionar com as demais. As sprints permitiam integrar partes funcionais, mostrar ao cliente e ajustar o rumo antes do final.

Combinar o padrão de commits ajudava a acompanhar essas mudanças. A passagem de VisualG para TypeScript aconteceu nas duas últimas sprints, preservando as operações que já haviam sido definidas.

</td>
</tr>
</table>

**Competências desenvolvidas:**

- **Trabalho em equipe e método ágil** ★★☆☆☆: entregar em ciclos curtos com acordos claros entre o time.

</details>

<br>
<br>

<p align="center">
<div align="justify">

  <img src="assets/footer.svg" alt="Obrigada pela visita" width="700px">

</div>

</p>
