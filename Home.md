<!-- WIKIDOC CONFIG
--filename documentation.pdf
--page-size A4
--margin-top 2cm
--margin-left 2cm
--margin-bottom 2cm
--margin-right 2cm
--footer-font-name Verdana
--footer-font-size 6
--footer-spacing 10
--footer-right [page]
WIKIDOC CONFIG -->

<!-- WIKIDOC HTMLHEAD
<html>
 <head>
  <STYLE type='text/css'>
	html { font-family: Verdana, Geneva, sans-serif; font-size: 13px; }
	.covertitle { padding-top: 40%; text-align: right; font-size: 40px; }
	.generated { font-size: 12px; }

	table { border-collapse: collapse;  margin: 1em auto 1em auto; width: 90%; border: 1px solid #ccc; }
	tr td:first-child { border-right: 1px solid #ccc; width: 2.5cm !important;  }
	table tr:first-child { background-color: #ddd; }
	table td { font-family: Verdana,Geneva,sans-serif; font-size: 8pt; vertical-align: top; padding: 5px; }

	h1 { page-break-before: always; font-size: 26.6px; }
	h2 { margin-top: 3ex; font-size: 20px; }
	h3 { margin-top: 3ex; 13.3px}

	.breakbefore { page-break-before: always; }
	.wiki_only { display: none; }
  </STYLE>
 </head>
 <body>
WIKIDOC HTMLHEAD -->

<!-- WIKIDOC HTMLFOOT
 </body>
</html>
WIKIDOC HTMLFOOT -->

<!-- the following WIKIDOC comments are optional -->

<!-- WIKIDOC COVER
<div class='covertitle'><b>Example</b> Documentation<br><span class='generated'>generated from github wiki: ###_WIKIDOC_GENDATE_###</span></div>
WIKIDOC COVER -->

<!-- WIKIDOC TOCXSL
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="2.0"
                xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
                xmlns:outline="http://wkhtmltopdf.org/outline"
                xmlns="http://www.w3.org/1999/xhtml">
  <xsl:output doctype-public="-//W3C//DTD XHTML 1.0 Strict//EN"
              doctype-system="http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"
              indent="yes" />
  <xsl:template match="outline:outline">
    <html>
      <head>
        <title>Contents</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <style>
          h1 {
            text-align: left;
            font-size: 26.6px;
            font-family: verdana;
          }
          div {border-bottom: 1px dashed rgb(200,200,200);}
          span {float: right;}
          li {list-style: none;}
          ul {
            font-size: 13px;
            font-family: verdana;
          }
          ul ul {font-size: 85%; }
          ul {padding-left: 0em; }
          ul ul {padding-left: 1em;}
          a {text-decoration:none; color: black;}
          ul.toplevel li { margin-bottom: 1em;  }
          ul.sublevels li { margin-bottom: 0em;  }
          ul li:last-child { margin-bottom: 1em; }
        </style>
      </head>
      <body>
        <h1>Contents</h1>
        <ul class="toplevel"><xsl:apply-templates select="outline:item/outline:item"/></ul>
      </body>
    </html>
  </xsl:template>
  <xsl:template match="outline:item">
     <li>
      <xsl:if test="(@title!='') and (@title!='Contents')">
        <div>
          <a>
            <xsl:if test="@link">
              <xsl:attribute name="href"><xsl:value-of select="@link"/></xsl:attribute>
            </xsl:if>
            <xsl:if test="@backLink">
              <xsl:attribute name="name"><xsl:value-of select="@backLink"/></xsl:attribute>
            </xsl:if>
            <xsl:value-of select="@title" /> 
          </a>
          <span> <xsl:value-of select="@page" /> </span>
        </div>
      </xsl:if>
      <ul class="sublevels">
        <xsl:comment>added to prevent self-closing tags in QtXmlPatterns</xsl:comment>
        <xsl:apply-templates select="outline:item"/>
      </ul>
    </li>
  </xsl:template>
</xsl:stylesheet>
WIKIDOC TOCXSL -->

# MDS/GPP 1/2017: Medição e Análise

<img src="http://www.grantcraft.org/assets/content/measurement.jpg" align="left" height="100" hspace="10" vspace="6">

**Métodos de Desenvolvimento de Software (MDS)** e **Gestão de Portfólios e Projetos (GPP)** são disciplinas ministradas em conjunto na **Universidade de Brasília**, no curso de Engenharia de Software, e elas consistem de um longo projeto, num ciclo de 4 meses, que busca, retornar à sociedade o investimento em educação aos alunos da UnB, com projetos que ensinam, de forma prática, o graduando os processos de desenvolvimento de um projeto de software. Onde em MDS, o foco é no desenvolvimento e suas metodologias enquanto GPP se concentra em disseminar conhecimentos, gerenciar o projeto e propor um bom ambiente aos alunos de MDS, os quais são tutorados pelos de GPP.

O projeto encontrado neste repositório busca condensar, analisar, medir e elencar os projetos realizados no primeiro semestre de 2017 para estas matérias e entender a evolução de conhecimentos dos alunos com a maturidade das disciplinas para poder indicar problemas e propor possíveis melhorias ao ensino do desenvolvimento de software na Universidade de Brasília. Todos os projetos analisados possuem seu código e documentações livres para consulta em seus respectivos repositórios.

## Projetos Abordados
* [Cadernos](https://github.com/fga-gpp-mds/2017.1-Cadernos-API/wiki)
* [Escola X](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki)
* [Fórum Coordenadores DEG](https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/wiki)
* [Onde é - UnB](https://github.com/fga-gpp-mds/2017.1-OndeE-UnB/wiki)
* [SIGS](https://github.com/fga-gpp-mds/2017.1-SIGS/wiki)
* [Trezentos](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki)
* [UnBGames](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki)

## Integrantes da Equipe

| Developer           | Github                                                 | Email                         |
|---------------------|--------------------------------------------------------|-------------------------------|
| Emanuel Holanda     | [@manueng](https://github.com/manueng) | email@gmail.com |
| Geovanne            | [@saraivinha97](https://github.com/saraivinha97) | geovannessaraiva97@gmail.com |
| Lucas Oliveira      | [@lucaaas](https://github.com/lucaaas)     | lucasoliveira2306@gmail.com |
| Luiz Guilherme      | [@luizguilherme5](https://github.com/luizguilherme5)   | do.guilherme@hotmail.com      |
| Miguel Horta        | [@MiguelNery](https://github.com/MiguelNery)  | emai@gmail.com |

#### Universidade de Brasília - Faculdade do Gama - Medição e Análise 2/2017
