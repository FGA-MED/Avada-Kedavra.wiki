| Data | Versão | Descrição | Autor(es) |
|:----:|:------:|:---------:|:-----:|
|19/09/2017|1.0|Versão inicial|Geovanne|

## Introdução
O papel da medição de software é quantificar alguns atributos de um produto ou de um processo de software. Comparando essas informações é possível tirar conclusões sobre a qualidade do software. Possibilita ainda mensurar se mudanças organizacionais – adoção de novas ferramentas, metodologias dentre outros – estão sendo positivas ou não para os processos de desenvolvimento da mesma. Nesse caso são feitas medições antes e depois da mudança a fim de verificar se a mesma foi positiva ou não para a organização (SOMMERVILLE, 2008).

Uma métrica de software é qualquer tipo de medição que se refira a um sistema de software, processo ou documentação relacionada. Alguns exemplos são a medição do tamanho pela quantidade de linhas de código, grau de facilidade de leitura de um trecho de código, número de defeitos relatados e número de pessoas-dia necessárias para desenvolver um software (SOMMERVILLE, 2008).

Em termos gerais, medição é o processo pelo qual números ou símbolos são designados a atributos de entidades do mundo real de forma a descrevê-los de acordo com regras claramente definidas. Portanto, a medição captura informações sobre atributos de entidades. Uma entidade é um objeto, ou um evento. Um atributo é uma característica ou propriedade de uma entidade. Exemplos de atributos são a área de um quarto, o tempo de uma viagem ou o custo de um projeto de desenvolvimento de um software. Na engenharia de software existe 3 classes de entidade: processos, produtos e recursos, o processo são as atividades relacionadas ao desenvolvimento de software, produtos são artefatos que resultam de uma atividade do processo, recursos são entidades requeridas para realizar uma atividade do processo.
Dentro da classe entidade existem dois tipos de atributos, que seria o interno e o externo, a diferença é que no atributo interno o desenvolvedor consegue distinguir somente vendo o código, como o tamanho e a complexibilidade, já os atributos externos só podem ser medidos quando o código é executado, um exemplo seria o número de falhas encontrada pelos usuários.

A manutenibilidade de um software pode ser representada por várias métricas, porém existe um Índice de Manutenibilidade, que é um número composto por uma série de métricas não relacionadas sobre o sistema. Este índice é composto pela Complexidade de Halstead, Complexidade Ciclomática e Linhas de Código (LOC). (HEITLAGER, 2007). 
 Outro problema relacionado a medição é o famoso “medir por medir” que ocorre quando sabe-se que medir é importante, mas as medições são feitas sem planejamento ou sem um objetivo claro. Vale lembrar que por mais que o custo de se realizar uma certa medição seja baixo, caso esta não seja utilizada para nenhum fim, no final das contas ela se torna cara, pois significou um esforço da equipe que não serviu para nada, a padronização do processo de medição também solidifica o conceito de qualidade.

Para solucionar este problema, foi criado o GQM (Goal Question Metric). Ele é um método simples para planejar medições de forma que estas sejam baseadas em objetivos específicos de medição.

## Referência Bibliográfica
SOMMERVILLE, Ian. Engenharia de Software : 8 ed. Rio de Janeiro: Prentice-Hall, 2008    
HEITLAGER, Ilja. KUIPERS, Tobias. VISSER, Joost. A Practical Model for Measuring Maintainability
