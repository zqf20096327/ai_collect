<p align="center">
  <a href="https://jurisforce.com.br">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-full-white.png">
      <img src=".github/assets/logo-full-navy.png" alt="JurisForce" width="280">
    </picture>
  </a>
</p>

<h1 align="center">JurisForce TPU CNJ</h1>

<p align="center">
  <b>As 4 Tabelas Processuais Unificadas oficiais do Conselho Nacional de Justiça (8.844 itens: Classes, Assuntos, Movimentos e Documentos) com árvore hierárquica reconstruída em JSONL.gz e CSV.</b>
</p>

<p align="center">
  Parte do ecossistema aberto do <a href="https://github.com/JurisForce/acervo-juridico-brasileiro"><b>Acervo Jurídico Brasileiro</b></a> · Mantido pela <a href="https://jurisforce.com.br"><b>JurisForce</b></a>
</p>

---
## Por que este repositório existe

Todo sistema jurídico brasileiro, peticionamento eletrônico (PJe, eproc, e-SAJ, Projudi), classificação de peças e jurimetria precisa das **Tabelas Processuais Unificadas (Resolução CNJ nº 46/2007)**. Aqui elas vêm **limpas, com trilha hierárquica completa (`hierarquia[]`), glossário oficial, `justicas[]` aplicáveis, IDs estáveis (`jft-`) e exportação dupla em JSONL.gz + CSV**.

## Tabelas (2026-12-11)

| Tabela | Itens | JSONL.gz | CSV |
|---|---:|---|---|
| **assuntos** | 5.650 | [`dados/assuntos.jsonl.gz`](dados/assuntos.jsonl.gz) | [`csv/assuntos.csv`](csv/assuntos.csv) |
| **classes** | 849 | [`dados/classes.jsonl.gz`](dados/classes.jsonl.gz) | [`csv/classes.csv`](csv/classes.csv) |
| **documentos** | 1.369 | [`dados/documentos.jsonl.gz`](dados/documentos.jsonl.gz) | [`csv/documentos.csv`](csv/documentos.csv) |
| **movimentos** | 976 | [`dados/movimentos.jsonl.gz`](dados/movimentos.jsonl.gz) | [`csv/movimentos.csv`](csv/movimentos.csv) |

## Uso rápido em Python / DuckDB

```bash
python exemplos/buscar_tpu_duckdb.py
```

---

## Conheça a JurisForce

Este repositório é mantido pela **[JurisForce](https://jurisforce.com.br)** — o sistema operacional do caso jurídico: casos, estratégia, prazos, pesquisa ancorada em fonte oficial, investigação e financeiro no mesmo fluxo. A tecnologia assiste; o advogado decide.

- **Acervo completo (mais de 47 mi de decisões, mais de 1,2 mi de normas, precedentes e enunciados):** [JurisForce/acervo-juridico-brasileiro](https://github.com/JurisForce/acervo-juridico-brasileiro)
- **Site oficial:** [jurisforce.com.br](https://jurisforce.com.br)
- **Licença dos dados:** [Creative Commons Atribuição-NãoComercial 4.0 Internacional (CC BY-NC 4.0)](LICENSE). Ao reutilizar, cite *"JurisForce — Acervo Jurídico Brasileiro"* e preserve a fonte oficial de cada registro. **Uso comercial:** licença separada sob consulta em [jurisforce.com.br/contato](https://jurisforce.com.br/contato).
- **Código de exemplo e scripts:** MIT.
