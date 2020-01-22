# Descrição do Projeto

**By:** Sandro Ferreira - Jan. 22, 2020
<br/><br/>

### Objetivo:
Desenvolver uma aplicação cross-platform, utilizando a framework Xamarin.Forms, que permita ao árbitro registar as incidências ocorridas durante um jogo de futsal. A aplicação irá fazer uso do serviço SignalR e de base de dados SQL disponibilizado no Microsoft Azure, permitindo a comunicação em tempo real entre múltiplos dispositivos.

### Necessidade:
O projeto surge da necessidade de automatizar a geração dos relatórios de jogo para submissão nas plataformas das federações responsáveis pelas modalidades. Permitindo ainda ao arbitro melhorar os mecanismos de comunicação com a restante equipa de arbitragem e monitorização do jogo.

## Requisitos do Projeto:

**Constituição da aplicação:**

* Mecanismo de autenticação centralizado;
* Criação de novos jogos;
* Visualização de detalhes de jogos anteriores;
* Emissão de relatórios de jogo.

É necessário que o arbitro registe as incidências de jogo que abaixo se encontram transcritas, considerando os seguintes pontos estruturais:

* A aplicação deverá estar dividida nos seguintes separadores/componentes:
  * 1ª parte;
  * 2ª parte;
  * Prolongamento;
  * Grandes Penalidades.

  Toda a informação registada tem que ser transmitida para o separador/componente seguinte. A única exceção a esta regra são as faltas acumuladas na 1ª parte, pois as mesmas não são consideradas para a 2ª parte. No entanto, as faltas da 2º parte transitam para o prolongamento, no caso de o mesmo ocorrer.

* **O seguinte ponto é uma funcionalidade importante, não sendo fulcral, pelo que havendo necessidade de exclusão por falta de tempo ou outros constrangimentos, esta será a escolhida.** Nenhuma informação deverá ser transmitida para o separador das grandes penalidades. Este separador deverá incluir um alerta a indicar que “O nº de jogadores de ambas as equipas deve ser igual”. Neste é necessário criar um quadro com 3 células editáveis para cada equipa, preenchidas pelo arbitro com o nº dos 3 jogadores de cada equipa que vão marcar as penalidades. Ao criar o quadro é necessário ter as seguintes considerações:
  * se no decorrer da marcação das grandes penalidades, uma das equipas marcar mais golos do que a outra equipa poderia marcar mesmo que concretizasse todos os restantes pontapés, a marcação não deve continuar. Nestas situações deve surgir um aviso dando conta da equipa vencedora.
  * caso se chegue ao fim da série de 3 grandes penalidades com uma igualdade de golos, a aplicação deve ir criando (ou dando acesso) a mais 1 quadrado editável para cada equipa (mantendo sempre visíveis os restantes quadrados e os Nºs que aí foram inseridos) até que uma das equipas ganhe vantagem de um golo após o mesmo nº de marcações.
  * Capacidade de sincronização com múltiplos dispositivos, onde existiria um código de jogo ao qual outros dispositivos se poderiam juntar ao jogo criado.

* A aplicação deverá implementar mecanismos capazes de prevenir a perda acidental do registo do jogo, assegurando que as mesmas não são perdidas se, por exemplo, o dispositivo ficar danificado. A solução passa por existir uma sincronização constante com serviços externos.
* **Deverá ser possível ativar ou desativar as seguintes funções;**
  * Possibilidade de iniciar ou jogo com ou sem cronometro. Isto é necessário pois alguns jogos têm cronometrista e outros não, portanto, no caso de existir cronometrista deixa de existir a necessidade de registar esse dado.

## Considerações – Funcionalidades da aplicação:

1. **Advertências e expulsões:**
   * Sempre que o árbitro advirta ou expulse alguém, deve poder abrir um campo que o obrigue a registar as seguintes incidências de jogo por esta ordem:
     * O Nº da camisola do jogador ou Nome do elemento oficial (treinador, massagista, etc.) que vê o cartão amarelo, o 2º cartão amarelo ou o vermelho direto. No caso de ser elemento oficial, só a expulsão pode ser opção.
     * Se essa pessoa é da equipa A (Visitado) ou B (Visitante). Aqui deve ser também visível a cor de cada equipa para que não haja dúvidas no momento de registar a informação.
     * Qual o Minuto de Jogo em que ocorreu a admoestação.
     * Qual a Razão da admoestação. (Aqui deverá haver uma forma de o árbitro poder escrever o que se passou), sendo que seria ideal conseguir associar uma destas etiquetas àquilo que escreveu/gravou: “Rasteirar”, “Agarrar”, “Verbal”, “Mão”, “Persistência” e “Retardar” no caso de advertência…e “Agredir”, “Insultar”, “Golo Certo” e “Cuspir” no caso de expulsão. De realçar que o texto deve ser facultativo caso o árbitro decida escolher uma das 6 etiquetas.
2. **Registo dos golos marcados por cada equipa;**
3. **Faltas cometidas por cada equipa:**
   * Cada equipa pode cometer até 5 (cinco) faltas. Em todas as faltas subsequentes há lugar à marcação de uma dupla penalidade que é uma espécie de pontapé de grande penalidade, mas a 10m de distância em vez de a 6 metros. Na 4ª e 5ª faltas deverá haver um mecanismo de alerta a dar conhecimento ao árbitro que se atingiu essa falta específica.
4. **Nome de cada equipa;**
   * Esta informação deve estar sempre visível na Home Page da aplicação.
5. **Cor do equipamento de cada equipa;**
6. **Equipa que inicia o jogo;**
   * Um botão tipo "radio" seria suficiente.
7. **Nome e o nº do capitão e sub-capitão de cada equipa:**
   * Se o capitão for expulso, um aviso deve ser mostrado no ecrã informando que a braçadeira deve passar para o sub-capitão (informando logo o nº dele).
8. **Numero de substitutos no banco:**
   * No máximo podem ser 10.
9. **Que elementos oficiais vão estar sentados no banco:**
    * Aqui o árbitro deverá poder escolher entre 10 funções fixas: Treinador, Treinador Adjunto, Treinador Estagiário, 1º Delegado, 2º Delegado, Médico, Enfermeiro, Fisioterapeuta, Massagista e Preparador Físico. De realçar que só podem ser inscritos 5 elementos técnicos por cada equipa. Deve também ser possível registar o nome de todos os Elementos Oficiais que sejam inscritos.
10. **Notas aleatórias:**
    * Para registar qualquer outra informação que o árbitro sinta necessidade.
    * As 5 incidências mencionadas acima vão ser registadas enquanto o jogo está a decorrer pelo que o processo de cada uma delas deve ser o mais simples, claro, intuitivo e rápido possível para que não haja enganos e para que o jogo possa ser reatado o quanto antes.
    * As próximas 6 incidências são registadas antes do jogo ter início pelo que não há tanta necessidade de tornar o processo de inserir a informação simples e rápido, embora esta informação deva poder ser acedida durante o jogo com relativa facilidade (talvez criando um separador específico tipo “home” apenas para estas informações?).
