<p align="center">
  <a href="https://jurisforce.com.br">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-full-white.png">
      <img src=".github/assets/logo-full-navy.png" alt="JurisForce" width="280">
    </picture>
  </a>
</p>

<h1 align="center">JurisForce Vade Mecum</h1>

<p align="center">
  <b>CF/88 + 44 códigos e leis federais brasileiras estruturadas por artigo (11.369 dispositivos), prontas para pesquisa, RAG e agentes de IA.</b>
</p>

<p align="center">
  Parte do ecossistema aberto do <a href="https://github.com/JurisForce/acervo-juridico-brasileiro"><b>Acervo Jurídico Brasileiro</b></a> · Mantido pela <a href="https://jurisforce.com.br"><b>JurisForce</b></a>
</p>

---
## Por que este repositório existe

Em vez de raspar HTML do Planalto ou quebrar leis de 600 mil caracteres em chunks cegos, este repositório entrega as **45 normas federais mais consultadas da advocacia brasileira** já **compiladas, limpas e segmentadas artigo por artigo (`dispositivos[]`)**, com URN LexML, ID estável da JurisForce (`jfn-`) e link oficial preservado — incluindo a **Reforma Tributária (LC 214/2025 e EC 132/2023)** e a **Nova Lei de Licitações (Lei 14.133/2021)** na íntegra.

## Uso rápido em Python

```python
import json

cf = json.load(open("normas/constituicao-federal-1988.json", encoding="utf-8"))
art5 = next(d for d in cf["dispositivos"] if d["artigo_normalizado"] == "5")
print(art5["urn_dispositivo"])
print(art5["texto"][:500])
```

<!-- alteracoes:inicio -->

## Alterações Legislativas Recentes (Antes e Depois)

Este Vade Mecum monitora **diariamente** os textos oficiais do Planalto, detecta mudanças **artigo por artigo**, gera o comparativo **Antes e Depois** com explicação prática e publica um commit dedicado com a fonte oficial.

| Referência | Norma | Norma Alteradora | Mudanças | Explicação e Comparativo |
|---|---|---|---:|---|
| `2026-12-17` | **Lei 9.605/1998** | Lei nº 15.587, de 2026 | 1 | O comparativo fornecido para o art. 29-A não apresenta diferença textual identificável entre o antes e o de... · [Antes/Depois](alteracoes/2026/2026-12-17__lei-crimes-ambientais-9605-1998.md) |
| `2026-12-17` | **CF/88** | Emenda Constitucional nº 20, de 1998; Emenda Constitucional nº 141, de 2026; Emenda Constitucional nº 53, de 2006 | 1 | O comparativo fornecido para o art. 7º da CF/88 não mostra alteração textual: o trecho antes e depois é idê... · [Antes/Depois](alteracoes/2026/2026-12-17__constituicao-federal-1988.md) |
| `2026-12-16` | **Lei 9.605/1998** | Lei nº 15.587, de 2026; Lei nº 14.064, de 2020; Lei nº 15.150, de 2025 | 5 | A alteração torna mais graves algumas condutas contra a fauna, ao substituir penas de detenção por reclusão... · [Antes/Depois](alteracoes/2026/2026-12-16__lei-crimes-ambientais-9605-1998.md) |
| `2026-12-14` | **CF/88** | Emenda Constitucional nº 97, de 2017; Emenda Constitucional nº 111, de 2021; Emenda Constitucional nº 117, de 2022 | 16 | O comparativo fornecido mostra, de forma textualmente visível, a inclusão do art. 164-B, que exige que Pode... · [Antes/Depois](alteracoes/2026/2026-12-14__constituicao-federal-1988.md) |
| `2026` | **LGPD** | Lei nº 15.452, de 2026 | 1 | A alteração promovida pela Lei nº 15.452, de 2026, no art. 55-A da LGPD tem caráter exclusivamente redacion... · [Antes/Depois](alteracoes/2026/2026__lgpd-2018__lei-n-15-452-de-2026.md) |
| `2026` | **LGPD** | Lei nº 15.352, de 2026 | 4 | A alteração promovida pela Lei nº 15.352, de 2026, tem efeito formal: os dispositivos do art. 5º, XIX, e do... · [Antes/Depois](alteracoes/2026/2026__lgpd-2018__lei-n-15-352-de-2026.md) |
| `2026` | **ECA** | Lei nº 15.487, de 2026 | 31 | Alteração detectada em 31 dispositivo(s) de Estatuto da Criança e do Adolescente (Lei nº 8.069/1990) (ECA),... · [Antes/Depois](alteracoes/2026/2026__eca-1990__lei-n-15-487-de-2026.md) |
| `2026` | **ECA** | Lei nº 15.426, de 2026 | 15 | A Lei nº 15.426/2026 altera o ECA para padronizar a denominação dos Conselhos dos Direitos da Criança e do... · [Antes/Depois](alteracoes/2026/2026__eca-1990__lei-n-15-426-de-2026.md) |
| `2026` | **CTN** | Lei Complementar nº 236, de 2026 | 171 | A alteração inclui dispositivos sobre solução de consulta e pareceres jurídicos no art. 107, definindo efei... · [Antes/Depois](alteracoes/2026/2026__codigo-tributario-nacional-1966__lei-complementar-n-236-de-2026.md) |
| `2026` | **CTN** | Lei Complementar nº 227, de 2026 | 18 | A Lei Complementar nº 227/2026 revogou o parágrafo único do art. 34 do CTN, que estabelecia tantos fatos ge... · [Antes/Depois](alteracoes/2026/2026__codigo-tributario-nacional-1966__lei-complementar-n-227-de-2026.md) |

Ver linha do tempo completa em **[`alteracoes/HISTORICO.md`](alteracoes/HISTORICO.md)** ou dados estruturados em **[`alteracoes/changelog.jsonl`](alteracoes/changelog.jsonl)**.

<!-- alteracoes:fim -->

## Catálogo de Normas (2026-12-11)

| Sigla | Norma | Artigos | Versão | Arquivos |
|---|---|---:|---|---|
| **CF/88** | Constituição da República Federativa do Brasil de 1988 | 424 | `compilada (texto vigente)` | [JSON](normas/constituicao-federal-1988.json) · [MD](markdown/constituicao-federal-1988.md) |
| **CC/2002** | Código Civil (Lei nº 10.406/2002) | 2077 | `compilada (texto vigente)` | [JSON](normas/codigo-civil-2002.json) · [MD](markdown/codigo-civil-2002.md) |
| **CPC/2015** | Código de Processo Civil (Lei nº 13.105/2015) | 1073 | `compilada (texto vigente)` | [JSON](normas/codigo-processo-civil-2015.json) · [MD](markdown/codigo-processo-civil-2015.md) |
| **CP/1940** | Código Penal (Decreto-Lei nº 2.848/1940) | 433 | `compilada (texto vigente)` | [JSON](normas/codigo-penal-1940.json) · [MD](markdown/codigo-penal-1940.md) |
| **CPP/1941** | Código de Processo Penal (Decreto-Lei nº 3.689/1941) | 828 | `compilada (texto vigente)` | [JSON](normas/codigo-processo-penal-1941.json) · [MD](markdown/codigo-processo-penal-1941.md) |
| **CLT** | Consolidação das Leis do Trabalho (Decreto-Lei nº 5.452/1943) | 924 | `compilada (texto vigente)` | [JSON](normas/clt-1943.json) · [MD](markdown/clt-1943.md) |
| **CTN** | Código Tributário Nacional (Lei nº 5.172/1966) | 224 | `compilada (texto vigente)` | [JSON](normas/codigo-tributario-nacional-1966.json) · [MD](markdown/codigo-tributario-nacional-1966.md) |
| **CDC** | Código de Defesa do Consumidor (Lei nº 8.078/1990) | 131 | `compilada (texto vigente)` | [JSON](normas/codigo-defesa-consumidor-1990.json) · [MD](markdown/codigo-defesa-consumidor-1990.md) |
| **ECA** | Estatuto da Criança e do Adolescente (Lei nº 8.069/1990) | 329 | `compilada (texto vigente)` | [JSON](normas/eca-1990.json) · [MD](markdown/eca-1990.md) |
| **LGPD** | Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018) | 80 | `compilada (texto vigente)` | [JSON](normas/lgpd-2018.json) · [MD](markdown/lgpd-2018.md) |
| **Lei 14.133/2021** | Nova Lei de Licitações e Contratos Administrativos (Lei nº 14.133/2021) | 209 | `compilada (texto vigente)` | [JSON](normas/nova-lei-licitacoes-14133-2021.json) · [MD](markdown/nova-lei-licitacoes-14133-2021.md) |
| **LC 214/2025** | Reforma Tributária — IBS, CBS e IS (Lei Complementar nº 214/2025) | 600 | `compilada (texto vigente)` | [JSON](normas/reforma-tributaria-lc-214-2025.json) · [MD](markdown/reforma-tributaria-lc-214-2025.md) |
| **EC 132/2023** | Emenda Constitucional nº 132/2023 (Reforma Tributária) | 25 | `original` | [JSON](normas/ec-132-2023-reforma-tributaria.json) · [MD](markdown/ec-132-2023-reforma-tributaria.md) |
| **LINDB** | Lei de Introdução às Normas do Direito Brasileiro (DL nº 4.657/1942) | 30 | `compilada (texto vigente)` | [JSON](normas/lindb-1942.json) · [MD](markdown/lindb-1942.md) |
| **Lei 11.101/2005** | Lei de Recuperação Judicial e Falências (Lei nº 11.101/2005) | 261 | `compilada (texto vigente)` | [JSON](normas/lei-falencias-11101-2005.json) · [MD](markdown/lei-falencias-11101-2005.md) |
| **Lei 9.099/1995** | Lei dos Juizados Especiais (Lei nº 9.099/1995) | 99 | `compilada (texto vigente)` | [JSON](normas/juizados-especiais-9099-1995.json) · [MD](markdown/juizados-especiais-9099-1995.md) |
| **Lei 10.259/2001** | Lei dos Juizados Especiais Federais (Lei nº 10.259/2001) | 27 | `compilada (texto vigente)` | [JSON](normas/juizados-especiais-federais-10259-2001.json) · [MD](markdown/juizados-especiais-federais-10259-2001.md) |
| **Lei 12.153/2009** | Lei dos Juizados da Fazenda Pública (Lei nº 12.153/2009) | 19 | `original` | [JSON](normas/juizados-fazenda-publica-12153-2009.json) · [MD](markdown/juizados-fazenda-publica-12153-2009.md) |
| **Lei 11.340/2006** | Lei Maria da Penha (Lei nº 11.340/2006) | 57 | `compilada (texto vigente)` | [JSON](normas/lei-maria-da-penha-11340-2006.json) · [MD](markdown/lei-maria-da-penha-11340-2006.md) |
| **Estatuto OAB** | Estatuto da Advocacia e da OAB (Lei nº 8.906/1994) | 96 | `compilada (texto vigente)` | [JSON](normas/estatuto-oab-8906-1994.json) · [MD](markdown/estatuto-oab-8906-1994.md) |
| **MCI** | Marco Civil da Internet (Lei nº 12.965/2014) | 32 | `compilada (texto vigente)` | [JSON](normas/marco-civil-internet-12965-2014.json) · [MD](markdown/marco-civil-internet-12965-2014.md) |
| **LIA** | Lei de Improbidade Administrativa (Lei nº 8.429/1992) | 32 | `compilada (texto vigente)` | [JSON](normas/lei-improbidade-8429-1992.json) · [MD](markdown/lei-improbidade-8429-1992.md) |
| **Lei 9.307/1996** | Lei de Arbitragem (Lei nº 9.307/1996) | 47 | `compilada (texto vigente)` | [JSON](normas/lei-arbitragem-9307-1996.json) · [MD](markdown/lei-arbitragem-9307-1996.md) |
| **LEF** | Lei de Execuções Fiscais (Lei nº 6.830/1980) | 42 | `compilada (texto vigente)` | [JSON](normas/lei-execucoes-fiscais-6830-1980.json) · [MD](markdown/lei-execucoes-fiscais-6830-1980.md) |
| **LEP** | Lei de Execução Penal (Lei nº 7.210/1984) | 219 | `compilada (texto vigente)` | [JSON](normas/lei-execucao-penal-7210-1984.json) · [MD](markdown/lei-execucao-penal-7210-1984.md) |
| **Lei 8.245/1991** | Lei do Inquilinato (Lei nº 8.245/1991) | 91 | `compilada (texto vigente)` | [JSON](normas/lei-inquilinato-8245-1991.json) · [MD](markdown/lei-inquilinato-8245-1991.md) |
| **Lei 9.784/1999** | Lei do Processo Administrativo Federal (Lei nº 9.784/1999) | 80 | `compilada (texto vigente)` | [JSON](normas/processo-administrativo-federal-9784-1999.json) · [MD](markdown/processo-administrativo-federal-9784-1999.md) |
| **Lei 12.016/2009** | Lei do Mandado de Segurança (Lei nº 12.016/2009) | 29 | `compilada (texto vigente)` | [JSON](normas/mandado-seguranca-12016-2009.json) · [MD](markdown/mandado-seguranca-12016-2009.md) |
| **LACP** | Lei da Ação Civil Pública (Lei nº 7.347/1985) | 23 | `compilada (texto vigente)` | [JSON](normas/acao-civil-publica-7347-1985.json) · [MD](markdown/acao-civil-publica-7347-1985.md) |
| **LAP** | Lei da Ação Popular (Lei nº 4.717/1965) | 22 | `compilada (texto vigente)` | [JSON](normas/acao-popular-4717-1965.json) · [MD](markdown/acao-popular-4717-1965.md) |
| **LAI** | Lei de Acesso à Informação (Lei nº 12.527/2011) | 47 | `compilada (texto vigente)` | [JSON](normas/lei-acesso-informacao-12527-2011.json) · [MD](markdown/lei-acesso-informacao-12527-2011.md) |
| **Lei 12.846/2013** | Lei Anticorrupção Empresarial (Lei nº 12.846/2013) | 31 | `compilada (texto vigente)` | [JSON](normas/lei-anticorrupcao-12846-2013.json) · [MD](markdown/lei-anticorrupcao-12846-2013.md) |
| **LSA** | Lei das Sociedades por Ações (Lei nº 6.404/1976) | 314 | `compilada (texto vigente)` | [JSON](normas/lei-sociedades-anonimas-6404-1976.json) · [MD](markdown/lei-sociedades-anonimas-6404-1976.md) |
| **CTB** | Código de Trânsito Brasileiro (Lei nº 9.503/1997) | 391 | `compilada (texto vigente)` | [JSON](normas/codigo-transito-brasileiro-9503-1997.json) · [MD](markdown/codigo-transito-brasileiro-9503-1997.md) |
| **Lei 8.213/1991** | Planos de Benefícios da Previdência Social (Lei nº 8.213/1991) | 191 | `compilada (texto vigente)` | [JSON](normas/lei-beneficios-previdencia-8213-1991.json) · [MD](markdown/lei-beneficios-previdencia-8213-1991.md) |
| **Lei 8.112/1990** | Regime Jurídico dos Servidores Públicos da União (Lei nº 8.112/1990) | 263 | `compilada (texto vigente)` | [JSON](normas/regime-juridico-servidores-8112-1990.json) · [MD](markdown/regime-juridico-servidores-8112-1990.md) |
| **Lei 11.343/2006** | Lei de Drogas (Lei nº 11.343/2006) | 100 | `compilada (texto vigente)` | [JSON](normas/lei-drogas-11343-2006.json) · [MD](markdown/lei-drogas-11343-2006.md) |
| **LDA** | Lei de Direitos Autorais (Lei nº 9.610/1998) | 123 | `compilada (texto vigente)` | [JSON](normas/lei-direitos-autorais-9610-1998.json) · [MD](markdown/lei-direitos-autorais-9610-1998.md) |
| **LPI** | Lei da Propriedade Industrial (Lei nº 9.279/1996) | 248 | `compilada (texto vigente)` | [JSON](normas/lei-propriedade-industrial-9279-1996.json) · [MD](markdown/lei-propriedade-industrial-9279-1996.md) |
| **LC 123/2006** | Estatuto Nacional da Microempresa e EPP — Simples Nacional (LC nº 123/2006) | 140 | `compilada (texto vigente)` | [JSON](normas/simples-nacional-lc-123-2006.json) · [MD](markdown/simples-nacional-lc-123-2006.md) |
| **LRF** | Lei de Responsabilidade Fiscal (LC nº 101/2000) | 83 | `compilada (texto vigente)` | [JSON](normas/lei-responsabilidade-fiscal-lc-101-2000.json) · [MD](markdown/lei-responsabilidade-fiscal-lc-101-2000.md) |
| **CE** | Código Eleitoral (Lei nº 4.737/1965) | 382 | `compilada (texto vigente)` | [JSON](normas/codigo-eleitoral-4737-1965.json) · [MD](markdown/codigo-eleitoral-4737-1965.md) |
| **Lei 9.605/1998** | Lei de Crimes Ambientais (Lei nº 9.605/1998) | 87 | `compilada (texto vigente)` | [JSON](normas/lei-crimes-ambientais-9605-1998.json) · [MD](markdown/lei-crimes-ambientais-9605-1998.md) |
| **Lei 12.651/2012** | Código Florestal (Lei nº 12.651/2012) | 91 | `compilada (texto vigente)` | [JSON](normas/codigo-florestal-12651-2012.json) · [MD](markdown/codigo-florestal-12651-2012.md) |
| **LRP** | Lei de Registros Públicos (Lei nº 6.015/1973) | 315 | `compilada (texto vigente)` | [JSON](normas/lei-registros-publicos-6015-1973.json) · [MD](markdown/lei-registros-publicos-6015-1973.md) |

---

## Conheça a JurisForce

Este repositório é mantido pela **[JurisForce](https://jurisforce.com.br)** — o sistema operacional do caso jurídico: casos, estratégia, prazos, pesquisa ancorada em fonte oficial, investigação e financeiro no mesmo fluxo. A tecnologia assiste; o advogado decide.

- **Acervo completo (mais de 47 mi de decisões, mais de 1,2 mi de normas, precedentes e enunciados):** [JurisForce/acervo-juridico-brasileiro](https://github.com/JurisForce/acervo-juridico-brasileiro)
- **Site oficial:** [jurisforce.com.br](https://jurisforce.com.br)
- **Licença dos dados:** [Creative Commons Atribuição-NãoComercial 4.0 Internacional (CC BY-NC 4.0)](LICENSE). Ao reutilizar, cite *"JurisForce — Acervo Jurídico Brasileiro"* e preserve a fonte oficial de cada registro. **Uso comercial:** licença separada sob consulta em [jurisforce.com.br/contato](https://jurisforce.com.br/contato).
- **Código de exemplo e scripts:** MIT.
