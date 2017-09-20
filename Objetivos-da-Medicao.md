## Introdução
Uma conjunto de métricas precisas é sem sentido enquanto os dados não apontarem para uma análise e que possa ser utilizado para prever eventos futuros, definir os objetivos da medição é um passo importante para decidir quais métricas serão utilizadas e quais planos serão adotados para a realização do projeto proposto.

Para uma medição adequada, são definidos pontos-chave, que são metas nesse tipo de abordagem orientada à objetivos, como é o caso. Os pontos chave para uma medição precisa e possivelmente interessantes são as seguintes:

* [Identificar os objetivos do projeto](https://github.com/mds-gpp/medicao/wiki/Objetivos-da-medi%C3%A7%C3%A3o#identificar-os-objetivos-do-projeto);
* [Identificar o que deve ser aprendido e ensinado](https://github.com/mds-gpp/medicao/wiki/Objetivos-da-medi%C3%A7%C3%A3o#identificar-o-que-deve-ser-aprendido-e-ensinado);
* [Justificativa](https://github.com/mds-gpp/medicao/wiki/Objetivos-da-medi%C3%A7%C3%A3o#identificar-os-sub-objetivos);
* [Identificar as entidades e atributos associados](https://github.com/mds-gpp/medicao/wiki/Objetivos-da-medi%C3%A7%C3%A3o#identificar-as-entidades-e-atributos-associados);
* [Formalização das metas de medição](https://github.com/mds-gpp/medicao/wiki/Objetivos-da-medi%C3%A7%C3%A3o#formaliza%C3%A7%C3%A3o-das-metas-de-medi%C3%A7%C3%A3o). 

## Identificar os objetivos do projeto
Objetivo de medição - Garantir a precisão e consistência do planejamento

Analisar os dados ṕlanejados pelo grupo com o objetivo de melhorar a precisão das estimativas feitas, com a interpretação dos membros da equipe de Medição e Análise.

## Identificar o que deve ser aprendido e ensinado
A principal coisa a ser aprendida é o modo como o GQL(Goal-Question-Metric) funciona, o fluxo top-down, e as ferramentas necessárias para capturar os dados das métricas.<br />
-Coveralls é a responsável por análise de códigos de teste, onde iremos coletar a cobertura de testes e verificar o desempenho do grupo.<br />
-O github é a ferramenta utilizada para o controle de versão e acesso remoto ao software da equipe, além de ser o centro capaz de integrar todas as outras ferramentas, diretamente ou através de integração contínua, utilizando o TravisCI.<br />  
CLOC é um software que será integrado ao TravisCI, sendo responsável por calcular quantas linhas do código são de comentários, fazendo com que possamos deduzir o quão bem documentado o código está.<br />
## Justificativa
O processo de medir um software ajuda na identificação de pontos positivos e falhos da organização, na tomada de decisão baseada em fatos e a prever melhor a entrega de produtos, assim como no ciclo da melhoria de processo, o que torna todo o gerenciamento mais controlável e previsível, como em casos reais a qualidade do produto influencia diretamente na competitividade de mercado, principalmente em satisfazer as necessidades e requisitos dos clientes, a medição se tornou um dos fundamentos básicos para garantir a entrega segura do sistema, existe várias razões para que as empresas adotem esse comportamento de medir um processo, tais como: avaliar o andamento do projeto em relação aos planos, direcionar ações baseado nas informações coletadas e analisadas, identificar gargalos no processo que possam vir a causar impedimentos ou queda na qualidade do produto final.<br />
Quando se pensa em projetar algo no ramo de TI(Tecnologia da Informação) sem testar o código e sem definição de arquitetura e padrões de programação, a empresa terá grandes chances de perder dinheiro e ter que recomeçar todo o processo após certo tempo.



## Identificar as entidades e atributos associados
Uma entidade é um objeto, ou um evento. Um atributo é uma característica ou propriedade de uma entidade. Exemplos de atributos são a área de um quarto, o tempo de uma viagem ou o custo de um projeto de desenvolvimento de um software. Na engenharia de software existe 3 classes de entidade: processos, produtos e recursos, o processo são as atividades relacionadas ao desenvolvimento de software, produtos são artefatos que resultam de uma atividade do processo, recursos são entidades requeridas para realizar uma atividade do processo.
Dentro da classe entidade existem dois tipos de atributos, que seria o interno e o externo, a diferença é que no atributo interno o desenvolvedor consegue distinguir somente vendo o código, como o tamanho e a complexibilidade, já os atributos externos só podem ser medidos quando o código é executado, um exemplo seria o número de falhas encontrada pelos usuários.

## Formalização das metas de medição
As metas que procuramos com a medição é chegar em uma análise formalizada das entidades pessoa, produto e processo, ver o que precisa ser melhorado e os possíveis riscos futuros.
## Conclusão
O trabalho de medição envolve analisar um projeto feito na matéria de Métodos e Desenvolvimento de Software, do semestre de 2017.1, na Universidade de Brasília do Gama, nesta disciplina os alunos são divididos em equipes que buscam criar a solução de um problema real, utilizando técnicas de gestão, como o Scrum e método ágil, junto com ferramentas de programação em equipe, que no caso é o github.
O foco da disciplina é mostrar todas as etapas presentes na produção de um software, desde o primeiro contato com o cliente até a fase de programação, no qual a medição faz parte dela, pois tudo no software que não é medido não pode ser totalmente controlado, o que geraria bugs futuros no sistema e uma alta taxa de manutenção.
## Referências
[1] ZUBROW, David. Measurement With a Focus: Goal-Driven Software Measurement?. CrossTalk, v. 11, n. 9, p. 24-26, 1998.