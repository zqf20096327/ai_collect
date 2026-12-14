<p align="center">
  <a href="https://jurisforce.com.br">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-full-white.png">
      <img src=".github/assets/logo-full-navy.png" alt="JurisForce" width="280">
    </picture>
  </a>
</p>

<h1 align="center">JurisForce Acervo Starter</h1>

<p align="center">
  <b>Comece em 60 segundos com o Acervo Jurídico Brasileiro: JSON Schemas 2020-12, amostra leve, exemplos em DuckDB/Python/RAG, catálogo completo de Releases e especificação de benchmark.</b>
</p>

<p align="center">
  Parte do ecossistema aberto do <a href="https://github.com/JurisForce/acervo-juridico-brasileiro"><b>Acervo Jurídico Brasileiro</b></a> · Mantido pela <a href="https://jurisforce.com.br"><b>JurisForce</b></a>
</p>

---
## O que vem neste kit

- **[schemas/](schemas/)** — JSON Schemas 2020-12 formais para todas as 5 entidades (`jfp`, `jfe`, `jfa`, `jfn`, `jfd`).
- **[amostra/](amostra/)** — Amostra leve (~3 MB) com CF/88, Súmulas Vinculantes do STF, Temas Repetitivos do STJ e Enunciados CJF/ENFAM para testar localmente sem baixar 28 GiB.
- **[exemplos/](exemplos/)** — Scripts prontos para rodar:
  - `01_duckdb_jurimetria.py` (análise SQL com DuckDB sobre a amostra e `releases-index.json`)
  - `02_busca_ancorada_rag.py` (busca literal ancorada em fonte oficial, filtrando `conteudo_status == "tese"` e `cancelado != True`)
  - `03_validar_amostra.py` (validação estrutural dos IDs e campos obrigatórios)
- **[releases-index.json](releases-index.json)** e **[coverage_matrix.csv](coverage_matrix.csv)** — Índice legível por máquina de todos os arquivos de decisões judiciais nos Releases + cobertura transparente por tribunal e UF.
- **[benchmark/](benchmark/)** — Especificação v0.1 do **JurisForce Legal Benchmark BR** para avaliar LLMs e pipelines de RAG jurídico sem alucinação.

## Rodar em 30 segundos

```bash
python exemplos/03_validar_amostra.py
python exemplos/02_busca_ancorada_rag.py "nepotismo"
python exemplos/01_duckdb_jurimetria.py
```

---

## Conheça a JurisForce

Este repositório é mantido pela **[JurisForce](https://jurisforce.com.br)** — o sistema operacional do caso jurídico: casos, estratégia, prazos, pesquisa ancorada em fonte oficial, investigação e financeiro no mesmo fluxo. A tecnologia assiste; o advogado decide.

- **Acervo completo (mais de 47 mi de decisões, mais de 1,2 mi de normas, precedentes e enunciados):** [JurisForce/acervo-juridico-brasileiro](https://github.com/JurisForce/acervo-juridico-brasileiro)
- **Site oficial:** [jurisforce.com.br](https://jurisforce.com.br)
- **Licença dos dados:** [Creative Commons Atribuição-NãoComercial 4.0 Internacional (CC BY-NC 4.0)](LICENSE). Ao reutilizar, cite *"JurisForce — Acervo Jurídico Brasileiro"* e preserve a fonte oficial de cada registro. **Uso comercial:** licença separada sob consulta em [jurisforce.com.br/contato](https://jurisforce.com.br/contato).
- **Código de exemplo e scripts:** MIT.
