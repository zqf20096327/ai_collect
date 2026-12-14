<p align="center">
  <a href="https://jurisforce.com.br">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-full-white.png">
      <img src=".github/assets/logo-full-navy.png" alt="JurisForce" width="280">
    </picture>
  </a>
</p>

<h1 align="center">JurisForce Enunciados Jurídicos</h1>

<p align="center">
  <b>29.475 enunciados oficiais das Jornadas do CJF, ENFAM, FONAJE (Cíveis, Criminais e Fazenda Pública), PGFN (Lei 14.133/21) e jurisprudência selecionada/boletins do TCU — saneados, sem duplicatas e com URL oficial.</b>
</p>

<p align="center">
  Parte do ecossistema aberto do <a href="https://github.com/JurisForce/acervo-juridico-brasileiro"><b>Acervo Jurídico Brasileiro</b></a> · Mantido pela <a href="https://jurisforce.com.br"><b>JurisForce</b></a>
</p>

---
## O que foi saneado neste dataset

- **FONAJE e PGFN incluídos:** 328 enunciados oficiais dos Juizados Especiais (FONAJE/CNJ) e 18 enunciados administrativos da PGFN (Licitações e Contratos — Lei nº 14.133/2021 e Lei nº 8.666/1993).
- **Arrays JSON reais:** `referencias_legais` e `indexacao` normalizados como listas nativas (não strings serializadas).
- **Sem duplicação no TCU:** súmulas e respostas a consultas removidas da jurisprudência selecionada para não duplicar registros.
- **100% com fonte oficial preservada:** campo `fonte.url` preenchido para todas as coleções (CJF, ENFAM, FONAJE, PGFN e TCU).

## Coleções (2026-12-11)

| Órgão | Arquivo | Registros | Tamanho |
|---|---|---:|---:|
| **CJF** | `dados/cjf__jornadas-de-direito.jsonl.gz` | 1.777 | 562.1 KB |
| **ENFAM** | `dados/enfam__enunciados-da-enfam.jsonl.gz` | 162 | 25.1 KB |
| **FONAJE** | `dados/fonaje__enunciados-civeis.jsonl.gz` | 178 | 16.1 KB |
| **FONAJE** | `dados/fonaje__enunciados-criminais.jsonl.gz` | 133 | 11.4 KB |
| **FONAJE** | `dados/fonaje__enunciados-fazenda-publica.jsonl.gz` | 17 | 2.4 KB |
| **PGFN** | `dados/pgfn__enunciados-lei-14133.jsonl.gz` | 9 | 3.3 KB |
| **PGFN** | `dados/pgfn__enunciados-lei-8666.jsonl.gz` | 7 | 2.0 KB |
| **PGFN** | `dados/pgfn__enunciados-revogados.jsonl.gz` | 2 | 0.9 KB |
| **TCU** | `dados/tcu__boletim-de-jurisprudencia.jsonl.gz` | 6.080 | 939.8 KB |
| **TCU** | `dados/tcu__boletim-de-pessoal.jsonl.gz` | 1.556 | 228.6 KB |
| **TCU** | `dados/tcu__informativo-de-licitacoes-e-contratos.jsonl.gz` | 1.996 | 2069.5 KB |
| **TCU** | `dados/tcu__jurisprudencia-selecionada.jsonl.gz` | 17.029 | 26399.4 KB |
| **TCU** | `dados/tcu__respostas-a-consultas.jsonl.gz` | 529 | 1393.1 KB |

---

## Conheça a JurisForce

Este repositório é mantido pela **[JurisForce](https://jurisforce.com.br)** — o sistema operacional do caso jurídico: casos, estratégia, prazos, pesquisa ancorada em fonte oficial, investigação e financeiro no mesmo fluxo. A tecnologia assiste; o advogado decide.

- **Acervo completo (mais de 47 mi de decisões, mais de 1,2 mi de normas, precedentes e enunciados):** [JurisForce/acervo-juridico-brasileiro](https://github.com/JurisForce/acervo-juridico-brasileiro)
- **Site oficial:** [jurisforce.com.br](https://jurisforce.com.br)
- **Licença dos dados:** [Creative Commons Atribuição-NãoComercial 4.0 Internacional (CC BY-NC 4.0)](LICENSE). Ao reutilizar, cite *"JurisForce — Acervo Jurídico Brasileiro"* e preserve a fonte oficial de cada registro. **Uso comercial:** licença separada sob consulta em [jurisforce.com.br/contato](https://jurisforce.com.br/contato).
- **Código de exemplo e scripts:** MIT.
