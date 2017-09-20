**Versão 1.2**

## Histórico de Revisões
 **Versão** | **Data**   | **Descrição da mudança** | **Responsável** |
| -----      | -----      | -----                    | -----           |
| 0.1      | 18/09/2017 | Criação e formatação do documento, e criação do objetivo do plano | Giovanne Saraiva|  
| 0.2      | 19/09/2017 | Elaboração do esqueleto do documento e padrões do RUP | Luiz Guilherme | 
| 1.0      | 19/09/2017 | Postagem na wiki | Luiz Guilherme |
| 1.1      | 19/09/2017 | Adição de links na lista de conteúdos | Luiz Guilherme |
| 1.2      | 19/09/2017 | Finalização do documento a ser apresentado | Luiz Guilherme |


## Conteúdo
1.	[Introdução](https://github.com/mds-gpp/medicao/wiki/Plano-de-Medi%C3%A7%C3%A3o#introdu%C3%A7%C3%A3o)    
1.1	[Objetivo](https://github.com/mds-gpp/medicao/wiki/Plano-de-Medi%C3%A7%C3%A3o#objetivo)    
1.2	[Escopo](https://github.com/mds-gpp/medicao/wiki/Plano-de-Medi%C3%A7%C3%A3o#escopo)    
1.3	[Referências](https://github.com/mds-gpp/medicao/wiki/Plano-de-Medi%C3%A7%C3%A3o#refer%C3%AAncias)	  
1.4	[Visão Geral](https://github.com/mds-gpp/medicao/wiki/Plano-de-Medi%C3%A7%C3%A3o#vis%C3%A3o-geral)	 
1.	[Objetivos e Sub-objetivos da Medição](https://github.com/mds-gpp/medicao/wiki/Plano-de-Medi%C3%A7%C3%A3o#objetivos-e-sub-objetivos-da-medi%C3%A7%C3%A3o)	 
1.	[Métricas](https://github.com/mds-gpp/medicao/wiki/Plano-de-Medi%C3%A7%C3%A3o#m%C3%A9tricas)	   
1.1	[Modelo para uma métrica](https://github.com/mds-gpp/medicao/wiki/Plano-de-Medi%C3%A7%C3%A3o#modelo-para-uma-m%C3%A9trica)	 
1.	[Métricas Primitivas](https://github.com/mds-gpp/medicao/wiki/Plano-de-Medi%C3%A7%C3%A3o#m%C3%A9tricas-primitivas)    
1.1	[Modelo para uma métrica primitiva](https://github.com/mds-gpp/medicao/wiki/Plano-de-Medi%C3%A7%C3%A3o#modelo-para-uma-m%C3%A9trica-primitiva)    
1.	[Anexos](https://github.com/mds-gpp/medicao/wiki/Plano-de-Medi%C3%A7%C3%A3o#anexos)    

# Plano de Medição
## Introdução
###	Objetivo
O principal objetivo deste artefato é detalhar e relatar as atividades de medição e análise e oferecer auxílio ao time GQM na tarefa de registro, controle e análise das métricas dos projetos das matérias de MDS/GPP da turma de 1/2017 e assim elencar e avaliar os conhecimentos e evolução dos alunos e maturidade dos projetos no Campus do Gama da Universidade de Brasília.
###	Escopo
A principal função do projeto de medição é valorar e analisar a maturidade dos projetos de MDS/GPP, analisando as métricas disponibilizadas pelos grupos, que são avaliados em aspectos de qualidade de projeto e código. Este projeto propõe um comparativo, em busca de um parecer sobre a evolução dos conhecimentos na universidade.
###	Referências
CALDIERA, V. R. B. G.; ROMBACH, H. Dieter. **The goal question metric approach**. Encyclopedia of software engineering, v. 2, n. 1994, p. 528-532, 1994.

WANG, Yingxu; HE, Qing. **A practical methodology for measurement deployment in GQM**. In: Electrical and Computer Engineering, 2003. IEEE CCECE 2003. Canadian Conference on. IEEE, 2003. p. 1329-1332.

VAN SOLINGEN, Rini et al. **Goal question metric (gqm) approach**. Encyclopedia of software engineering, 2002.
###	Visão Geral
A base deste artefato será baseada na ISO / IEC 15939: 2007 que define um processo de medição aplicável às disciplinas de engenharia e gerenciamento de sistemas e software. O processo é descrito através de um modelo que define as atividades do processo de medição necessárias para especificar adequadamente quais informações de medição são necessárias, como as medidas e os resultados da análise devem ser aplicados e como determinar se os resultados da análise são válidos. O processo de medição é flexível e adaptável às necessidades de diferentes usuários.

##	Objetivos e Sub-objetivos da Medição
Os quatro principais objetivos das atividades de medição e seus sub-objetivos relacionados estão descritos abaixo: 
* Estabelecer o processo de medição, atividade a qual são definidos os requisitos para a medição e os recursos que porventura serão utilizados.
    * A medição ainda deve neste ponto, deve levantar os atores e os responsáveis pela geração dos artefatos a serem medidos.
* Planejamento do processo de medição, identificando as necessidades e fazendo um planejamento do projeto visando um bom desempenho e uma execução com qualidade.
* Executar o processo de medição, coletar e analisar os dados para gerar produtos de informação.
* Avaliar o processo de medição, que são os resultados gerados pela execução do processo e identificar as áreas que precisam de melhorias.

##	Métricas
Para uma avaliação coerente, é necessário estabelecer algumas métricas, porém nem sempre, em todos os projetos possuem as métricas necessárias para análise e estas serão descritas abaixo:

#### Métricas de Projeto
* Índice de Estabilidade de Requisitos
* Produtividade de Projeto
* Produtividade para preparação dos casos de teste
* Produtividade para execução dos casos de teste
* Produtividade para Detecção de erros
* Produtividade para Correção de erros
* Variância de esforço entre fases

#### Métricas do Processo
* Custo de Qualidade
* Custo de Má Qualidade
* Densidade de defeitos
* Eficiência de revisão
* Eficiência de testes
* Eficiência de solução de erros
* Densidade de erros residuais

#### Métricas de Produto
* Análise estática de código
* Complexidade Ciclomática de McCabe
* Estimativa de taxa de falhas

###	Modelo para uma métrica
Nome:    
*Deve se inserir o nome e possíveis sinônimos para a métrica*

Definição:    
*Deve-se relatar quais entidades serão medidas, como a métrica deve ser calculada e de qual métrica primitiva ela se deriva*	  

Metas:	  
*Lista de metas e questões relacionadas à métrica, deve conter ainda uma explicação do por quê da métrica estar sendo coletada*

Procedimento de Análise:	  
*Como a métrica pretende ser usada, pré-condições para interpretação da métrica, escalas e valores válidos para outras métricas, valores ideais.*

Responsável:	  
*Quem irá coletar e agregar aos dados de medição, preparar os relatórios e analisar os dados*

##	Métricas Primitivas
Métricas primitivas provêm dados 'crus', atributos físicos do software e servem de base para computar métricas mais elaboradas. Aqui estão as métricas primitivas a serem analisadas neste projeto:

#### Métricas Primitivas Utilizadas
* Número de Bugs
* Análise de Custo e Esforço
* Duração
* Tamanho

###	Modelo para uma métrica primitiva
Nome:	  
*Nome da métrica primitiva*

Definição:	  
*Descrição da métrica em termos do ambiente do projeto a ser analisado*

Procedimento de Coleta:    
*Descrição do procedimento de coleta da métrica, as ferramentas utilizadas e a forma que foi utilizada. Registro de em que ponto do ciclo de vida do projeto foi coletada, qual procedimento de verificação foi utilizado e onde esses dados são guardados, formatados e qual é sua precisão*

Responsável:	  
*Quem é o responsável por coletar a métrica e verificar a integridade dos dados*

##	Anexos
Nenhum anexo foi necessário até o momento
