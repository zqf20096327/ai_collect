<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="public/marca/nome-clara.svg">
    <img src="public/marca/nome-escura.svg" alt="Trato Fino" width="340">
  </picture>
</p>

<h3 align="center">O fim do design genérico.</h3>

<p align="center">
  2.452 designs prontos para mandar para a sua IA.<br>
  Grátis, de código aberto, sem cadastro.
</p>

<h3 align="center"><a href="https://ailsonjrf.github.io/trato-fino/">Abrir o Trato Fino →</a></h3>

<p align="center"><a href="https://ailsonjrf.github.io/trato-fino/video/trato-fino.mp4">▶ Assistir ao vídeo (25 segundos, com som)</a></p>

<p align="center">
  <a href="https://ailsonjrf.github.io/trato-fino/"><img src="docs/previa.gif" alt="Escolha um design, veja em um site pronto, troque de visual em um clique" width="680"></a>
</p>

Você pede um site para a IA e ela entrega sempre o mesmo: fundo branco, botão roxo, três cartões iguais. O Trato Fino resolve isso. Escolha um design, veja como ele fica em um site pronto e mande para a sua IA aplicar no seu projeto.

## Como funciona

1. **Escolha.** Navegue por 10 prateleiras ou busque do seu jeito: "café", "advogado", "azul escuro".
2. **Veja pronto.** O design aparece ao vivo em um site, painel, loja, revista ou app.
3. **Mande para a sua IA.** Baixe o `.zip`, copie a mensagem pronta e cole no Claude, ChatGPT, Cursor, Lovable, v0 ou outra.

![O catálogo do Trato Fino](docs/catalogo.jpg)

![Um design aberto, com o site pronto ao vivo e o pacote para baixar](docs/design-aberto.jpg)

## O que tem na biblioteca

| Coleção | Designs |
|---|---:|
| Sites de verdade, do mundo todo | 1.161 |
| Sites do Japão | 738 |
| Apps de celular | 200 |
| Marcas famosas | 134 |
| Temas prontos (Hallmark, tweakcn e daisyUI) | 127 |
| Estilos de design, como neobrutalismo, aurora e bauhaus | 92 |

Tudo organizado em SaaS Premium, Dark Mode & Tech, Minimalista & Editorial, Fintech & Corporativo, Dashboards & Analytics, Brutalista & Ousado, Luxo & E-commerce, Criativo & Colorido, Retrô & Glassmorphism e Apps de Lifestyle & Consumo.

> **In English:** [Trato Fino](https://ailsonjrf.github.io/trato-fino/) is a free, open-source library of 2,452 ready-made design guides for AI coding tools. Browse by style, preview each one live on a finished site, download a `.zip` with `DESIGN.md` and design tokens, and paste the prompt into your AI. The interface is in Brazilian Portuguese.

## Rodar no seu computador

Precisa só do [Node](https://nodejs.org) 18 ou mais novo. Não há nada para instalar.

```bash
git clone https://github.com/ailsonjrf/trato-fino.git
cd trato-fino
npm run dev
```

Abra http://localhost:4317.

- `/`: a abertura e o catálogo.
- `/marca/`: a logo em todas as versões, para baixar em SVG ou PNG.

Todo estado fica no endereço, então qualquer tela pode ser compartilhada: `/?p=saas-premium` abre uma prateleira, `/?q=café` uma busca e `/?d=linear` um design.

## Publicar

A pasta `public/` é o site inteiro, sem servidor e sem banco. Qualquer hospedagem de arquivos estáticos serve. Não é preciso configurar redirecionamento.

Este repositório publica sozinho no GitHub Pages: cada envio para a `main` que mexe em `public/` roda o [publicar.yml](.github/workflows/publicar.yml). Em uma cópia sua, ligue em *Settings → Pages → Source: GitHub Actions* e troque o endereço nas etiquetas `og:` do `public/index.html`.

O único pedido externo é ao Google Fonts, para as letras da interface e de cada design.

Se publicar uma cópia, mantenha [LICENSE](LICENSE) e [LICENCAS-DE-TERCEIROS.md](LICENCAS-DE-TERCEIROS.md).

## O que vem em cada pacote

| Arquivo | Para quê |
|---|---|
| `DESIGN.md` | O guia do design. Quando o original já é um `.md`, vai idêntico |
| `tokens.css` | Cores, letras, cantos e sombras prontos para usar |
| `previa.html` | O site de exemplo, para abrir no navegador |
| `MENSAGEM-PARA-A-IA.txt` | A mesma mensagem que aparece na tela |
| `LEIA-ME.txt` | Como usar, em poucas linhas |
| `LICENCA.txt` | De onde veio o design e a licença dele |
| `original.css` ou `original.json` | O arquivo de origem, quando o design não é um `.md` |

O `.zip` é montado no navegador da pessoa, na hora do clique.

## Como está organizado

```
public/            o site
  css/             interface.css (tudo)
  js/app.js        endereço, menu, busca, filtros e teclado
  js/capa.js       a abertura que vira catálogo
  js/menu.js       menu lateral: ordem, nomes curtos e ícones
  js/telas.js      início e listas
  js/gestos.js     arrastar fileiras, puxar o menu, deslizar entre designs
  js/aovivo.js     o site que liga dentro da capa ao passar o mouse
  js/grafico.js    o gráfico que filtra por cor, negócio ou prateleira
  js/ficha.js      prévia ao vivo, pacote e mensagem
  previa/          os cinco modelos (site, painel, loja, revista, app) e os textos por tipo de negócio
  capas/           uma foto do site pronto de cada design
  dados/           índice gerado: página inicial + um arquivo por prateleira
  designs/         os arquivos originais, por prateleira
  arte/            o céu da abertura
  marca/           a logo
  video/           a versão leve do vídeo, que toca no navegador
  licencas/        o texto da licença Apache 2.0, que vai em alguns pacotes
dados-fonte/       textos e escolhas feitas à mão
scripts/           importar, indexar, gerar capas, céu e logo, servir
testes/            catálogo e pacotes
video/             o vídeo de divulgação, fora do site: o vídeo horizontal, a trilha e o código que gera tudo
```

A página inicial carrega só o começo de cada prateleira. O resto chega quando a pessoa rola ou busca.

## Mudar os designs

- **Trocar um nome, descrição ou destaque:** edite `dados-fonte/curadoria.mjs`, `estilos.mjs` ou `sites.mjs` e rode `npm run indexar`.
- **Importar outro pacote:** `npm run importar -- caminho/do/pacote.zip` e depois `npm run indexar`. O pacote novo **substitui** a coleção atual. Ele precisa das mesmas dez pastas.
- **Refazer as capas:** depois de indexar, rode `npm run capas`. Só refaz as que mudaram; `npm run capas -- --tudo` refaz todas em cerca de cinco minutos. Precisa do Google Chrome.
- **Refazer a logo:** `npm run marca`. Desenha as letras no Google Chrome, guarda as curvas em `/marca/` e atualiza a cópia embutida em `public/index.html`.
- **Refazer o céu:** `npm run ceu` (precisa do ffmpeg).

## Testar

```bash
npm run testar
```

Confere o catálogo inteiro, a capa de cada design, os números do painel, o contraste das prévias e monta os pacotes.

## Refazer o vídeo de divulgação

```bash
npm run video
```

Leva uns 6 minutos e precisa do Google Chrome, do `ffmpeg` e de internet (para as letras). O resultado sai em `video/trato-fino-16x9.mp4` e **substitui** o vídeo atual, que tem pequenas diferenças em relação ao código (o cursor passa pelos cartões do catálogo). Guarde uma cópia antes.

- Textos, tempos e posições: `video/fonte/filme.js`.
- Música e efeitos, sintetizados do zero: `video/fonte/som.js`.
- Telas do site usadas nas cenas: `video/fonte/telas/`. São fotos da interface; se o visual mudar, elas precisam ser tiradas de novo.

## Limites conhecidos

- Letras pagas (Söhne, Circular e outras) aparecem na prévia com a opção gratuita mais próxima. O guia original mantém o nome certo.
- A descrição visual é tirada das cores e letras de cada arquivo. O tipo de negócio dos sites é em parte automático e pode errar.
- Quando um estilo não define cores, a prévia usa uma paleta sugerida.

## Contribuir

Achou um design com nome, cor ou descrição errada? Tem uma ideia? [Abra uma issue](https://github.com/ailsonjrf/trato-fino/issues) ou mande um *pull request*. Antes de enviar, rode `npm run testar`.

Se o projeto te ajudou, deixe uma estrela no repositório. É assim que mais gente encontra.

## Licença

Código sob licença [MIT](LICENSE). Os designs vieram de nove projetos abertos, sob MIT ou Apache 2.0: veja [CREDITOS.md](CREDITOS.md) e [LICENCAS-DE-TERCEIROS.md](LICENCAS-DE-TERCEIROS.md).
