<p align="center">
  <a href="https://jurisforce.com.br">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-full-white.png">
      <img src=".github/assets/logo-full-navy.png" alt="JurisForce" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Acervo Jurídico Brasileiro</h1>

<p align="center">
  <b>Precedentes, enunciados, legislação e decisões judiciais em um só lugar, com a fonte oficial preservada
  e atualização todos os dias.</b>
</p>

<p align="center">
  <img src=".github/assets/acervo.svg" alt="Acervo Jurídico Brasileiro em números, atualizado diariamente" width="960">
</p>

---

## O advogado não deveria ser a ponte entre vinte portais

Súmula num site, tema repetitivo em outro, lei estadual num diário oficial, acórdão num PDF sem busca. Boa parte da
pesquisa jurídica ainda é caça: abrir aba, copiar, conferir, perder o fio.

Este acervo existe para inverter essa conta. A JurisForce reúne o material jurídico público do país, organiza tudo num
formato único e mantém em cada registro o caminho de volta até a fonte oficial. A pesquisa passa a começar pelo
conteúdo, não pela busca do conteúdo.

> **Nossa missão:** simplificar a advocacia, democratizar o acesso à Inteligência Artificial e ajudar os advogados a
> alcançarem o ápice de suas carreiras.

### Por que confiar neste acervo

- **Fonte oficial em cada registro.** Ementa, enunciado e texto de norma entram literais, sem reescrita, com o link da
  origem: tribunais superiores, TRFs, TJs, TRTs, CJF, ENFAM, TCU, CNJ (Banco Nacional de Precedentes), Senado Federal, o projeto aberto
  [ctresb/leis](https://github.com/ctresb/leis) (MIT) e as demais fontes indicadas em cada arquivo.
- **Nada inventado.** Data ausente fica vazia; nenhum texto gerado por IA entra como dado oficial.
- **Atualizado todos os dias.** Um processo diário coleta o que é novo e publica só o que mudou, então o acervo
  acompanha o ritmo dos tribunais.
- **Identidade própria e estável.** Cada registro tem um ID JurisForce que não muda entre atualizações, para citar,
  cruzar e versionar sem retrabalho.

## Este acervo também é seu

Feito para quem advoga, pesquisa ou constrói ferramentas para o Direito. Se você estuda jurimetria, monta uma base de
pesquisa para o escritório ou quer entender como os tribunais decidem um tema, comece por aqui: os dados estão
organizados para isso.

## O que tem no repositório

<!-- acervo:inicio -->

**Retrato do acervo em 17/12/2026** (gerado automaticamente a cada atualização)

| Conteúdo | Registros |
|---|---:|
| Decisões judiciais (Releases) | 47.477.507 |
| Normas (federais, estaduais, municipais, atos de órgãos e tratados) | 1.203.148 |
| Enunciados | 29.475 |
| Precedentes qualificados | 17.336 |
| Decisões administrativas | 595 |
| Taxonomias oficiais (TPU CNJ) | 8.844 |

### O que tem aqui

- [x] **Precedentes qualificados**: súmulas, súmulas vinculantes, temas repetitivos e de repercussão geral, IRDR, IAC e afins, de 68 tribunais (17.336)
- [x] **Enunciados**: CJF, ENFAM, FONAJE, PGFN, TCU (29.475)
- [x] **Decisões administrativas**: CVM (595)
- [x] **Legislação federal** (191.716 normas)
- [x] **Legislação estadual**: 27 unidades da federação (698.420)
- [x] **Legislação municipal**: 911 municípios em 26 estados (38.623)
- [x] **Atos de órgãos federais**: 91 órgãos e agências (272.669)
- [x] **Tratados internacionais** (1.720)
- [x] **Taxonomias oficiais (TPU CNJ)**: Classes, Assuntos, Movimentos e Documentos (8.844 itens)
- [x] **Decisões judiciais de 2º grau e tribunais superiores** nos [Releases](../../releases): 47.477.507 decisões de 79 tribunais e órgãos, em 1.678 arquivos (29,0 GiB)
- [x] **Turmas recursais** dos juizados, incluídas nas decisões
- [x] **ID próprio e estável** em cada registro (prefixos `jfp-`, `jfe-`, `jfa-`, `jfn-`, `jfd-`, `jft-`)
- [x] **Fonte oficial preservada** em cada registro, com texto literal e datas em ISO 8601
- [x] **Atualização diária**, com novas partições publicadas sem reenviar o acervo inteiro
- [x] **Licença** CC BY-NC 4.0 ([LICENSE](LICENSE))

<!-- acervo:fim -->

## Como os dados estão organizados

Todos os arquivos são **JSON Lines comprimidos** (`.jsonl.gz`): um registro por linha, em UTF-8.

```text
precedentes/<segmento>/<tribunal>/<tipo>.jsonl.gz
enunciados/<órgão>/<tipo>.jsonl.gz
decisoes-administrativas/<órgão>/<tipo>.jsonl.gz
legislacao/federal/<tipo>/<ano>.jsonl.gz
legislacao/estadual/<UF>/<tipo>/<década>.jsonl.gz
legislacao/municipal/<UF>/<município>/<tipo>.jsonl.gz
legislacao/atos-de-orgaos-federais/<órgão>/<tipo>/<década>.jsonl.gz
legislacao/tratados/<pasta>.jsonl.gz
taxonomias/CNJ/<tabela>.jsonl.gz
```

As **decisões judiciais** ficam nos [Releases](../../releases), em arquivos
`<segmento>__<tribunal>__<período>.jsonl.gz` (período = ano até 2025; mês a partir de 2026), cada um com menos de 2 GB.
Exemplo para baixar todas as decisões de 2024 do TRF4:

```bash
gh release list -R JurisForce/acervo-juridico-brasileiro
gh release download <tag> -R JurisForce/acervo-juridico-brasileiro -p 'justica-federal__TRF4__2024*'
```

Processos em segredo de justiça não entram no acervo.

## Documentação, Schemas e Cobertura

- **[Dicionário de Dados (`DATA_DICTIONARY.md`)](DATA_DICTIONARY.md)** — especificação de campos, datas ISO 8601, prefixos de IDs e `conteudo_status`.
- **[JSON Schemas 2020-12 (`schemas/`)](schemas/)** — validação formal para precedentes, enunciados, decisões administrativas, normas e decisões judiciais.
- **[Cobertura Real e Limitações (`COVERAGE.md`)](COVERAGE.md)** e **[`coverage_matrix.csv`](coverage_matrix.csv)** — retrato transparente por tribunal, UF e pilar (o que existe, o que está completo e o que está em expansão).
- **[`catalog.json`](catalog.json)** e **[`releases-index.json`](releases-index.json)** — índices legíveis por máquina com SHA-256, contagens e URLs diretas dos assets nos Releases.
- **[`CITATION.cff`](CITATION.cff)** e **[`NOTICE`](NOTICE)** — citação acadêmica e créditos completos das fontes oficiais.

## Ecossistema Aberto da JurisForce (Repositórios Curados)

Se você quer começar rápido sem baixar o acervo inteiro:

- **[`JurisForce/jurisforce-vade-mecum`](https://github.com/JurisForce/jurisforce-vade-mecum)** — CF/88 + 44 códigos e leis federais vigentes estruturados **artigo por artigo (`dispositivos[]`)**, com **histórico de alterações legislativas ("Antes e Depois")**, explicação prática e monitor diário do Planalto.
- **[`JurisForce/jurisforce-precedentes-vinculantes`](https://github.com/JurisForce/jurisforce-precedentes-vinculantes)** — súmulas, súmulas vinculantes, controle concentrado do STF enriquecido, repercussão geral, repetitivos, IRDR, IAC, OJs e súmulas administrativas/contas (CARF, AGU, TCDF, PGDF, CFOAB) — 100% com tese ou questão jurídica, zero cascas vazias.
- **[`JurisForce/jurisforce-enunciados-juridicos`](https://github.com/JurisForce/jurisforce-enunciados-juridicos)** — enunciados CJF, ENFAM, FONAJE (Cíveis, Criminais e Fazenda Pública), PGFN e TCU saneados, sem duplicatas e com URL oficial.
- **[`JurisForce/jurisforce-tpu-cnj`](https://github.com/JurisForce/jurisforce-tpu-cnj)** — as 4 Tabelas Processuais Unificadas oficiais do CNJ (Classes, Assuntos, Movimentos e Documentos — 8.844 itens) com hierarquia reconstruída em JSONL.gz e CSV.
- **[`JurisForce/jurisforce-acervo-starter`](https://github.com/JurisForce/jurisforce-acervo-starter)** — kit de início rápido com amostra leve, scripts DuckDB/Python/RAG, JSON Schemas 2020-12 e especificação do benchmark jurídico brasileiro.

## Conheça a JurisForce

Este acervo é uma das bases da JurisForce, o sistema operacional do caso jurídico: casos, estratégia, prazos, equipe,
financeiro e pesquisa trabalhando no mesmo fluxo, com o contexto preservado do começo ao próximo passo.
A tecnologia assiste; o advogado decide.

<p align="center">
  <a href="https://jurisforce.com.br">
    <img src=".github/assets/landing-jurisforce.png" alt="Página inicial da JurisForce" width="900">
  </a>
</p>

<p align="center"><a href="https://jurisforce.com.br"><b>Conheça a JurisForce em jurisforce.com.br →</b></a></p>

---

<blockquote>
  <p><i>“Liberty is not a means to a higher political end. It is itself the highest political end.”</i></p>
  <p>“A liberdade não é um meio para um fim político mais elevado. Ela própria é o fim político mais elevado.”</p>
  <p>— Lord Acton (John Emerich Edward Dalberg-Acton), <i>The History of Freedom in Antiquity</i>, 1877</p>
</blockquote>

---

## Licença e LGPD

Conteúdo organizado pela JurisForce em regime de **acesso aberto não comercial**, licenciado sob
**[Creative Commons Atribuição-NãoComercial 4.0 Internacional (CC BY-NC 4.0)](LICENSE)** (não se trata de licença open-source OSI irrestrita para exploração comercial). Ao reutilizar, cite *"Acervo Jurídico Brasileiro, JurisForce"* e mantenha a fonte original de cada registro (ver [`NOTICE`](NOTICE)).

- **Uso comercial (escritórios em escala comercial, SaaS, APIs pagas, treinamento de modelos comerciais):** licença separada sob consulta em [jurisforce.com.br/contato](https://jurisforce.com.br/contato).
- **Pedidos de remoção ou correção (LGPD — Arts. 18 e 41):** envie a solicitação identificando o ID JurisForce (`jfd-...` / `jfp-...`) ou número do processo pelo canal [jurisforce.com.br/contato](https://jurisforce.com.br/contato). Registros excluídos são removidos do repositório e dos Releases nas atualizações subsequentes.
