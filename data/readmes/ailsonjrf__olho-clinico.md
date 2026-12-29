<p align="center"><img src="docs/olho.svg" alt="" width="96"></p>

<h1 align="center">Olho Clínico</h1>

<h3 align="center">Todo projeto tem um ponto cego. Qual é o do seu?</h3>

<p align="center">
  Mostra o nome de cada parte da sua tela, sugere melhorias e mostra como ficaria.<br>
  Grátis, de código aberto, sem cadastro.
</p>

<h3 align="center"><a href="https://ailsonjrf.github.io/olho-clinico/">Experimentar agora →</a></h3>

<p align="center">
  <a href="https://ailsonjrf.github.io/olho-clinico/olho-clinico.zip">Baixar a pasta (.zip)</a> ·
  <a href="https://ailsonjrf.github.io/olho-clinico/video/olho-clinico.mp4">▶ Assistir ao vídeo (53 segundos, com som)</a>
</p>

<p align="center"><strong>Português</strong> · <a href="README.en.md">English</a> · <a href="README.zh.md">简体中文</a></p>

<p align="center">
  <a href="https://ailsonjrf.github.io/olho-clinico/"><img src="docs/previa.gif" alt="Os nomes aparecem em cada parte do site e as melhorias são ligadas uma a uma" width="680"></a>
</p>

Você olha para o seu site e sente que tem algo errado, mas não sabe o nome. Aí pede para a IA "melhorar aquele textinho em cima do título" e ela mexe em outra coisa.

O Olho Clínico é um botão que fica no canto do seu projeto enquanto você trabalha. Ele ensina o nome certo, aponta o que está ruim e escreve o pedido para a sua IA.

## Como funciona

1. **Veja os nomes.** O Raio-X escreve em cima de cada parte como ela se chama, com a tradução ao lado: "CTA · Botão principal".
2. **Veja como ficaria.** Ele encontra problemas de design. Um clique mostra a melhoria no seu próprio site, outro clique tira.
3. **Peça para a sua IA.** Copie o pedido pronto e cole no Claude, Cursor, Windsurf, Gemini ou outra.

![O Raio-X com o nome de cada parte do site](docs/raio-x-pt.jpg)

![O mesmo site antes e depois de ligar as melhorias](docs/antes-e-depois-pt.jpg)

> **É só prévia. Seus arquivos não mudam.** O que ele muda na tela some ao recarregar a página. A mudança só vira definitiva quando você cola o pedido na sua IA.

## Instalar

1. [Baixe a pasta](https://ailsonjrf.github.io/olho-clinico/olho-clinico.zip), abra o `.zip` e coloque `olho-clinico` dentro do seu projeto.
2. Abra o [INSTALAR-COM-IA.md](olho-clinico/INSTALAR-COM-IA.md), copie o texto e cole na sua IA.
3. Responda qual atalho você quer. O olho aparece no canto da tela.

Prefere fazer sozinho? Em HTML puro, basta esta linha antes de `</body>`:

```html
<script src="./olho-clinico/olho-clinico.unico.js" data-atalho="Alt+X"></script>
```

Para React, Next.js e Vue, os exemplos estão no [mesmo guia](olho-clinico/INSTALAR-COM-IA.md).

## O que ele aponta

| Problema | O que a prévia faz |
|---|---|
| Texto difícil de ler | Escurece ou clareia o texto |
| Título com pouco destaque | Aumenta o título |
| Botões demais chamando atenção | Deixa só um em destaque |
| Cartões com alturas diferentes | Iguala os cartões |
| Espaços desiguais | Iguala os espaços |
| Conteúdo que passa da largura da tela | Faz caber |
| Botão pequeno demais para o dedo | Aumenta a área de toque |
| Imagem que não carregou | Não tem prévia, só o pedido para a IA |

O Raio-X reconhece 29 partes, de Navbar a Footer. Não sabe o nome? Digite do seu jeito, como "textinho em cima do título", e ele responde: Eyebrow.

## O que ele não faz

- **Não altera seus arquivos.** Não tem como: ele só enxerga a página aberta no navegador.
- **Não envia nada para a internet.** Não tem cadastro, servidor nem coleta de dados. Suas preferências ficam no seu navegador.
- **Não vai para o site publicado.** O guia ensina a carregar só em desenvolvimento e, mesmo se a linha ficar, ele não liga fora do seu computador ou da sua rede.
- **Não usa IA por dentro.** Ele mede a página. Quem faz a mudança é a IA que você já usa.

## Onde já foi testado

No Google Chrome, com React 19 e Vue 3 (Vite 8), Next.js 16 e HTML puro. O painel tem português, inglês e chinês.

## Limites conhecidos

- Ainda não liga nas prévias na internet do Lovable, Bolt e v0. Baixe o projeto e rode no seu computador.
- No Next.js, o pedido leva o nome do componente, sem o nome do arquivo.
- Ainda não foi testado no Firefox nem no Safari.
- As medidas são automáticas e podem errar. Se um aviso não fizer sentido, clique em "Ignorar aviso".

## Rodar a demonstração no seu computador

Precisa do [Node](https://nodejs.org) 22 ou mais novo. Não há nada para instalar.

```bash
git clone https://github.com/ailsonjrf/olho-clinico.git
cd olho-clinico
npm run dev
```

Abra http://localhost:4318.

## Como está organizado

```
olho-clinico/      o plugin: é só esta pasta que vai para o seu projeto
  src/             o código, sem dependências
  olho-clinico.unico.js   tudo em um arquivo, para HTML puro
  INSTALAR-COM-IA.md      o guia para colar na IA
demo/              a oficina inventada, com defeitos de propósito
testes/            páginas e testes automáticos
ferramentas/       juntar, gerar a demonstração, montar o site e conferir no navegador
video/             o vídeo de divulgação e o código que gera tudo
docs/              imagens desta página
```

- **Mudou algo em `olho-clinico/src/`?** Rode `npm run juntar`.
- **Mudou textos da demonstração?** Edite `ferramentas/gerar-demo.mjs` e rode `npm run demo`.
- **Testar:** `npm run testar`.
- **Publicar:** cada envio para a `main` atualiza a demonstração pelo [publicar.yml](.github/workflows/publicar.yml). Numa cópia sua, ligue em *Settings → Pages → Source: GitHub Actions* e troque o endereço em `ferramentas/montar-site.mjs` e `ferramentas/gerar-demo.mjs`.

## Contribuir

Achou um aviso errado, um nome estranho ou uma tradução ruim? [Abra uma issue](https://github.com/ailsonjrf/olho-clinico/issues) ou mande um *pull request*. Revisões do inglês e do chinês são muito bem-vindas.

Se o projeto te ajudou, deixe uma estrela no repositório. É assim que mais gente encontra.

## Licença

[MIT](LICENSE).
