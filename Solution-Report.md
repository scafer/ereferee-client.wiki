# Relatório

**By:** Sandro Ferreira - Jan. 22, 2020
<br/><br/>

## Introdução:

Este projeto foi desenvolvido no âmbito da unidade curricular de Desenvolvimento de Aplicações Móveis, lecionada pelos docentes Carlos Serrão e José Américo, com o objetivo de criar um protótipo funcional de uma aplicação móvel em ambiente Android, ficando a cargo dos estudantes a escolha do tema sob o qual se ia basear a sua aplicação. Para além da escolha do tema, os estudantes teriam também de justificar a necessidade de existência da sua aplicação.

O mundo do desporto tem vindo a evoluir continuamente ao longo dos anos, sendo a utilização de tecnologia um dos maiores potenciadores dessa evolução. Uma das áreas notáveis dessa utilização foi para a criação de mecanismos que assistam o árbitro humano a tomar decisões, minimizando erros que possam comprometer a justiça desportiva (p/ex. vídeo árbitro). Contribuindo para essa evolução, a nossa aplicação visa colmatar a necessidade existente de geração automática de relatórios de jogo, para submissão às federações responsáveis pelas modalidades. Para além disso, introduz mecanismos que melhoram a comunicação entre os vários membros da equipa de arbitragem e facilitam a sua análise e monitorização do jogo.

## Caracterização do projeto:

O projeto consistiu no desenvolvimento de uma solução que permite ao árbitro registar as incidências ocorridas durante um jogo de _futsal_. A mesma é constituída por duas aplicações, uma web desenvolvida em _.NET Core_, que fornece acesso a _endpoints_ para manipulação da base de dados, e a aplicação móvel _cross-platform_, desenvolvida usando a _framework Xamarin.Forms_. É ainda suportada por uma base de dados relacional, em _SQL Server_, responsável pelo armazenamento persistente de dados da solução.

<p align="center">
  <img src="https://i.imgur.com/r9FHHTv.png" title="High Level View" width="60%" height="60%"/>
</p>

A aplicação móvel é o único componente da solução que o árbitro percepciona, sendo que a utilização da mesma deverá ser simples e intuitiva. As páginas referentes ao jogo a decorrer têm como objetivo permitir o registo de eventos com o menor número possível de toques no ecrã, existindo a possibilidade de registar um evento sem usar o teclado, que pode ser usado para adicionar uma nota referente a um evento.

### Fatores Diferenciadores:

Quais as necessidades que a aplicação resolve?

A aplicação permite facilitar a comunicação entre os árbitros, fornecendo o armazenamento de dados de forma centralizada, acessível a todos os elementos constituintes da equipa de arbitragem. Permite também a visualização de relatórios com informações relativas a jogos anteriores, e a submissão automática de informações do jogo no fim do mesmo, não havendo necessidade de que o árbitro realize essa tarefa manualmente.

### Funcionalidades:

* Mecanismo de autenticação centralizado;
* Criação de novos jogos;
* Registo de eventos de jogo;
* Visualização de detalhes de jogos anteriores;
* Emissão de relatórios de jogo.

A solução permite ao árbitro criar jogos futuros, iniciar um jogo, registar eventos ocorridos durante o mesmo e consultar detalhes de jogos anteriores. 

**Dados das equipas armazenados:**

* Nome;
* Cor do equipamento;
* Jogadores e outros membros do clube.

**Eventos registáveis durante um jogo:**

* Inicio da 1º Parte;
* Inicio da 2º Parte;
* Inicio do Prolongamento;
* Inicio das Grandes Penalidades;
* Advertências a jogadores ou expulsões dos mesmos;
* Registo de golos marcados por cada equipa.

### Tecnologias Usadas:

**Xamarin.Forms**

Xamarin é uma plataforma de código _open-source_, exclusivamente, em C#, que possui ferramentas para elaboração de aplicações móveis em ambiente _Android_, _iOS_ e _Windows_ com interfaces de utilizadores nativas. 

Esta tecnologia foi utilizada para desenvolver a aplicação móvel, devido à sua capacidade de desenvolvimento de uma aplicação multiplataforma.

**Funcionalidades:**

* Mapeamento de _SDK’s_ – Que permite tempos de compilação mais robustos em análise e durante o desenvolvimento, isto permite reduzir o número de erros de execução e desenvolver aplicações de alta qualidade;
* Interoperabilidade de linguagens – O _Xamarin_ possui recursos para invocar bibliotecas Java, C, C++ e Objective C, dado o poder para usar um grande leque de código de terceiros que já foi criado. Isto permite tirar vantagem de das bibliotecas existentes na plataforma;
* Construtores Modernos – C#, ao contrário de linguagens como Objective C ou Java, possui funcionalidades dinâmicas de linguagem e construtores;
* _Base Class Library_ (BCL) - As aplicações em _Xamarin_ usam as bibliotecas de classes do .NET, que possui um grande número de classes com funcionalidades de base de dados, serialização, suporte de rede e muitas outras.

**Vantagens da sua implementação:**

Em _Xamarin_, utiliza-se C# em conjunto com _framework .Net_ para criar aplicações para todas as plataformas, isto permite reutilizar 96 % do código,acelerando o ciclo de desenvolvimento. Também elimina a necessidade de mudança de ambientes de desenvolvimento para cada tecnologia.

Como é uma multiplataforma, permite que a manutenção e atualização sejam simplificadas. Só sendo necessário efetuar as mudanças e atualizações no ficheiro fonte, que o _Xamarin_ depois trata de aplicar em ambas as tecnologias as alterações efetuadas. Não existem problemas de compatibilidade de _hardware_, _plugins_, _API’s_ para trabalhar com as funcionalidades de dispositivos comuns para todas as plataformas, porque existe suporte de ligação às bibliotecas nativas das plataformas, permitindo melhor customização e funcionalidade de nível nativo.

**Microsoft Azure:**

O Microsoft Azure é uma plataforma de serviços públicos _cloud_, com soluções que incluem serviços do tipo Infraestrutura como Serviço (IaaS), Plataforma como Serviço (PaaS) e Software como Serviço (SaaS), permitindo a construção e armazenamento de soluções usando produtos Microsoft e respetivos _data centres_. Que se encontra em expansão permanente com a missão de ajudar as organizações a enfrentar os seus desafios.

Possui a liberdade para criar, gerir e implementar aplicações numa rede global em grande escala através das ferramentas e arquiteturas, sem necessidade de infraestrutura por parte das organizações.

Esta plataforma é onde está alojada a base de dados em _SQL Server_, disponibilizada como um serviço no _Azure_, e a aplicação Web desenvolvida em _.NET Core_. A mesma foi selecionada devido à facilidade de integração e disponibilização de serviços Microsoft, tais como, o _SQL Server_, alojamento de aplicações _.NET_ e o _hub_ de mensagens _SignalR_.

**Vantagens da sua implementação:**

O Microsoft Azure dispõe de uma grande variedade de serviços, mais de 30 serviços disponíveis, que podem ser configurados as necessidades dos developers. Construção de ferramentas em prazos curtos, graças à rápida implementação de serviços.

Não são necessárias infraestruturas para usufruir do serviço, já que o mesmo corre a partir da _cloud_, logo reduz custos de hardware e manutenção. serviços. A disponibilização de serviços em ambientes de _cloud_ publica garante ainda a alta disponibilidade dos mesmos.

**Swagger:**

O _Swagger_ é uma _framework open-source_ construída pela SmartBear Software, que disponibiliza um conjunto de ferramentas de desenvolvimento de API, desde do design até à documentação, para teste e desenvolvimento.

Esta _framework_ foi usada para documentar a API desenvolvida na aplicação Web em .NET Core.

**Categorias de implementação:**

Desenvolvimento de API – Para desenvolvimento de API, o Swagger utiliza uma metodologia OAS (_OpenAPI Specification_), usada para especificar e descrever API’s que utilizem uma linguagem comum fácil de ler e interpretar por humanos e máquinas. Ao contrário do JSON, o Swagger possui uma interface que aos utilizadores ver a documentação da API usando o _Web Browser_.

Interação com as APIs – O Swagger utiliza _endpoints_, que funcionam como canais de comunicação, para iteração das API’s com outros sistemas. Para API’s, estes _endpoints_ podem ser um endereço de um servidor ou serviço, representando a localização para qual estas podem aceder aos recursos para executarem as suas funções.

Representando um papel principal em garantir que o software com qual as API’s interagem esta a funcionar corretamente. Pois, a performance de uma API depende da habilidade de comunicação eficaz com os _endpoints_, respetivos.

Documentação de API’s - Com as ferramentas disponibilizadas pelo Swagger torna se possível a geração automática de documentação da API com base no próprio código, chamando se a este processo _code-first_ ou _bottom-up approach_. Também é possível gerar código para o cliente e para o servidor, diretamente a partir do design que consta na documentação da API.

**Vantagens da sua implementação:**

Experiência de desenvolvimento - Concentração prioritária nas necessidades do cliente da API em primeira mão, permitindo assegurar uma abordagem de desenvolvimento centrada naquilo que é mais importante, antes de olhar para outros aspetos do desenvolvimento;
Independência - Redução das dependências entre diferentes equipas a trabalharem na API, graças a uma definição alinhada da API assegurando o seu propósito e funcionalidade;
Publicação - Como não existem dependências, as equipas podem executar o seu trabalho a um ritmo mais rápido e eficiente. Permitindo que estas sejam lançadas muito mais depressa.

### Solução Desenvolvida

**Base de Dados:**

O diagrama representado representa a base de dados existente em SQL Server alojada no Azure sobre a forma de uma base de dados como serviço, permitindo o armazenamento de dados de forma persistente.

<p align="center">
  <img src="https://i.imgur.com/jkdO487.png" title="Database diagram" width="60%" height="60%"/>
</p>

**Aplicação Web em .NET Core:**

A aplicação Web desenvolvida em .NET Core é responsável pela constituição dos _endpoints_ para comunicação com a aplicação móvel, a mesma encontra-se alojada no Azure sobre a forma de uma Web App. Esta foi a tecnologia usada para desenvolver a aplicação web devido ao facto de ser _open-source_ e _cross-platform_, a mesma permite o desenvolvimento de websites, serviços e aplicações de consola.

<p align="center">
  <img src="https://i.imgur.com/6zR1xJw.png" title="eReferee - Server" width="60%" height="60%"/>
</p>
 
**Os _endpoints_ disponibilizados são os seguintes:**
* Authentication
  * POST – signIn
  * POST – signUp
* Match
  * POST – createMatch
  * POST – beginMatch
  * POST – finishMatch
  * GET – getPendingMatches
  * GET – getPendingMatchByID
  * GET – getActiveMatches
  * GET – getActiveMatchByID
  * GET – getPreviousMatches
  * GET – getPreviousMatchByID
  * POST – createMatchEvents
  * POST – deleteMatch
* User
  * POST – resetPassword
  * POST – changePassword
  * GET – getUserInfo
  * GET – getAllUsers

**Autenticação:**

O método de autenticação utilizado é _token-based_. Quando o utilizador se autêntica com sucesso, obtêm um _token_ que é armazenado nas _application properties_. Após este processo, todos os pedidos feitos aos _endpoints_ da aplicação web incluem no cabeçalho esse _token_, que é válido por 2 horas. Após esse tempo, é requerido ao utilizador que se autentique novamente.

Previamente à submissão da palavra-chave para a aplicação web, esta é _hashed_ com SHA256 localmente na aplicação móvel. Depois, já na aplicação web, é novamente _hashed_ e _salted_ para segurança adicional.

_Salting_ consiste na concatenação de uma string aleatória à palavra-chave, previamente ao seu hash. Esta técnica aumenta drasticamente a segurança, tornando impossível o sucesso de alguns dos ataques mais utilizados tais como _lookup tables_ ou _rainbow tables_.
Aplicação Móvel

Desenvolvida em Xamarin.Forms, o que possibilita a sua execução nas plataformas Android, iOS e UWP (Universal Windows Platform).

**Requisitos:**

|#|Nome (S.M.A.R.T.)|Descrição|Nível de Priorização|
|---|---|---|---|
|R-1|Mecanismo de autenticação centralizado|Formulário de autenticação que permita acesso a aplicação.|Alto|
|R-2|Efetuar registo de novo arbitro|Formulário que permita a um arbitro registar se na aplicação.|Alto|
|R-3|Criação de novos jogos|A aplicação terá de permitir ao arbitro a criação de novos jogos antes do início dos mesmos|Alto|
|R-4|Emissão de relatórios de jogo|No fim dos jogos, a aplicação deverá gerar e emitir um relatório que contenha todos os registos efetuados durante o jogo.|Alto|
|R-5|Registar incidências de jogo|A aplicação deverá permitir o registo de advertências, expulsões e faltas cometidas pelas equipas intervenientes no jogo.|Alto|
|R-6|Controlo do Cronômetro|Deverá existir um cronometro na aplicação que permita fazer a cronometragem dos jogos, com a possibilidade de ser ativado ou desativado.|Medio|
|R-7|Sincronizar com múltiplos dispositivos|A aplicação terá de gerar um código de jogo, que possibilita que outros dispositivos se possam juntar a esse jogo ao inserir o código.|Baixa|
|R-8|Salvaguardar registos de jogo|No caso de perda acidental ou danificação do dispositivo, a aplicação deverá salvaguardar o registo do jogo recorrendo a serviços de sincronização externos.|Alta|
|R-9|Registo de grandes penalidades|A aplicação deverá disponibilizar um formulário que permita ao arbitro registar os jogadores de cada equipa que proceder a marcação das grandes penalidades.|Baixa|
|R-10|Emitir de alertas|A aplicação deverá emitir um alerta de equipa vencedora, quando uma equipa mais golos que a outra equipa o mesmo se aplica nas grandes penalidades e quando os números de jogadores de cada equipa diferem.|Baixa|

**Diagrama de casos de uso:**

<p align="center">
  <img src="https://i.imgur.com/ZVWxECK.png" title="Use cases" width="60%" height="60%"/>
</p>

A figura anterior representa o diagrama de use cases da aplicação de móvel eReferee. Nela estão representados os requisitos funcionais da aplicação e a interação da mesma com o árbitro.

O árbitro através da aplicação terá acesso ao registo de novo utilizador, criação de novo jogo, visualização do histórico dos jogos, emissão de relatórios de jogos, registo de incidências e controlo do cronômetro do jogo. Sendo requerido que este efetue a autenticação na aplicação para aceder a essas funcionalidades.

## Mockups

<p align="center">
  <img src="https://i.imgur.com/K96IRqA.png" title="Mockup 1" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/Pgn6bjV.png" title="Mockup 2" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/V2mIMEu.png" title="Mockup 3" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/KsN9kMi.png" title="Mockup 4" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/mL3YZeP.png" title="Mockup 5" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/Lcyi1Bj.png" title="Mockup 6" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/n6RbgNw.png" title="Mockup 7" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/WY4vdRJ.png" title="Mockup 8" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/4HeqmSK.png" title="Mockup 9" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/35cwAG2.png" title="Mockup 10" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/gk8mQ9c.png" title="Mockup 11" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/6ymOMPd.png" title="Mockup 12" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/DGzy1u7.png" title="Mockup 13" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/oUvgMMg.png" title="Mockup 14" width="25%" height="25%"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/yeAYoc6.png" title="Mockup 15" width="25%" height="25%"/>
</p>

***

## Conclusão

A solução desenvolvida corresponde ao objetivo proposto de desenvolver uma aplicação que permita ao árbitro criar, iniciar jogos, registar eventos durante o jogo e obter relatórios de jogos anteriores. Ficou em falta a implementação do _hub_ de notificações, que iria enviar uma notificação aos árbitros no momento em que um evento é registado.

Neste momento sempre que um árbitro necessita de criar um jogo é necessário criar todo o conjunto de dados associados ao mesmo, ou seja, equipas e membros, no entanto, o modelo de dados foi desenvolvido com vista a suportar a reutilização das mesmas. Esse facto deve-se principalmente à falta de estruturação atualmente existente na 2 liga de _futsal_.

Futuramente, a aplicação deverá incluir a possibilidade de criar e iniciar jogos _offline_, sem necessidade de conectividade à _internet_, efetuando a sincronização com a aplicação web quando retomar a ligação à _internet_. Devendo os dados do jogo criado _offline_ ser armazenados numa base de dados local em SQL Lite.
