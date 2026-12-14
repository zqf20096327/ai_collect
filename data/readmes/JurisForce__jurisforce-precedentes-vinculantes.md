<p align="center">
  <a href="https://jurisforce.com.br">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-full-white.png">
      <img src=".github/assets/logo-full-navy.png" alt="JurisForce" width="280">
    </picture>
  </a>
</p>

<h1 align="center">JurisForce Precedentes Vinculantes</h1>

<p align="center">
  <b>17.268 súmulas, súmulas vinculantes, temas de repercussão geral, recursos repetitivos, IRDRs, IACs e OJs de 68 tribunais — 100% com tese ou questão jurídica, zero cascas vazias.</b>
</p>

<p align="center">
  Parte do ecossistema aberto do <a href="https://github.com/JurisForce/acervo-juridico-brasileiro"><b>Acervo Jurídico Brasileiro</b></a> · Mantido pela <a href="https://jurisforce.com.br"><b>JurisForce</b></a>
</p>

---
## Diferencial de Curadoria

Recorte curado do [Acervo Jurídico Brasileiro](https://github.com/JurisForce/acervo-juridico-brasileiro) pronto para pesquisa imediata e RAG jurídico:
- **Zero cascas vazias:** 57 registros `metadado_apenas` sem tese nem questão foram removidos deste recorte.
- **Status auditado:** `cancelado` normalizado contra `situacao`; `conteudo_status` explícito (`tese` vs `questao_apenas`).
- **Segmentação corrigida:** TJMG, TJMA, TJMS e TJMT corretamente classificados na Justiça Estadual; URLs oficiais preservadas em cada registro.

## Arquivos (2026-12-11)

| Arquivo | Registros | Tamanho |
|---|---:|---:|
| `dados/controle-concentrado-stf.jsonl.gz` | 5.192 | 2840.2 KB |
| `dados/demais-precedentes-e-sumulas-locais.jsonl.gz` | 2.452 | 653.0 KB |
| `dados/irdr-iac-puil.jsonl.gz` | 2.550 | 636.2 KB |
| `dados/ojs-e-precedentes-normativos.jsonl.gz` | 873 | 142.1 KB |
| `dados/sumulas-orgaos-administrativos-e-contas.jsonl.gz` | 552 | 111.6 KB |
| `dados/sumulas-tribunais-superiores.jsonl.gz` | 2.336 | 260.7 KB |
| `dados/temas-vinculantes-superiores.jsonl.gz` | 3.313 | 639.3 KB |

## Uso rápido com DuckDB

```sql
SELECT tribunal, tipo, COUNT(*) AS total
FROM read_json_auto('dados/*.jsonl.gz')
WHERE cancelado = false
GROUP BY 1, 2
ORDER BY total DESC
LIMIT 15;
```

---

## Conheça a JurisForce

Este repositório é mantido pela **[JurisForce](https://jurisforce.com.br)** — o sistema operacional do caso jurídico: casos, estratégia, prazos, pesquisa ancorada em fonte oficial, investigação e financeiro no mesmo fluxo. A tecnologia assiste; o advogado decide.

- **Acervo completo (mais de 47 mi de decisões, mais de 1,2 mi de normas, precedentes e enunciados):** [JurisForce/acervo-juridico-brasileiro](https://github.com/JurisForce/acervo-juridico-brasileiro)
- **Site oficial:** [jurisforce.com.br](https://jurisforce.com.br)
- **Licença dos dados:** [Creative Commons Atribuição-NãoComercial 4.0 Internacional (CC BY-NC 4.0)](LICENSE). Ao reutilizar, cite *"JurisForce — Acervo Jurídico Brasileiro"* e preserve a fonte oficial de cada registro. **Uso comercial:** licença separada sob consulta em [jurisforce.com.br/contato](https://jurisforce.com.br/contato).
- **Código de exemplo e scripts:** MIT.
