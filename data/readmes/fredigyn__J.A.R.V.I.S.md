# J.A.R.V.I.S. — Python + PyWebView + Gemini Live 4 + OpenCode + CLAUDE + CHAT GPT

Assistente pessoal por voz para Windows com avatar flutuante transparente (derivado do `Reator jarvis.html`),
cérebro de voz **Gemini Live 4** (`gemini-4-live`) e mãos **OpenCode** (executor de tarefas no computador).
Integra também com **ChatGPT + Claude** pelo painel de cérebros.

## Vídeo de demonstração

[![Jarvis 100% free e executa qualquer tarefa no PC — clique para assistir no YouTube](assets/video-capa.jpg)](https://www.youtube.com/watch?v=sjdz6Nztrhg)

**Jarvis 100% free — com ChatGPT + Claude + OpenCode (DeepSeek) executando tarefas no PC.**
Clique no botão vermelho da capa para assistir no YouTube: https://www.youtube.com/watch?v=sjdz6Nztrhg

## Antes de instalar (pré-requisitos)

O Jarvis-leve roda no **Windows 10/11 (64 bits)**. Instale primeiro, nesta ordem:

1. **Python 3.11 (64 bits)** — https://www.python.org/downloads/release/python-3119/
   - Baixe **Windows installer (64-bit)** e, na primeira tela, marque **Add python.exe to PATH**.
   - Confira no Prompt de Comando: `py -3.11 --version` (deve aparecer `Python 3.11.x`).
   - É a versão usada para criar o ambiente `.venv` do app.
2. **Node.js LTS (JavaScript, já vem com npm e npx)** — https://nodejs.org/
   - Instale com as opções padrão e confira: `node --version` e `npm --version`.
   - Necessário para o OpenCode CLI e para os servidores MCP (via `npx`) que ele usa.
3. **OpenCode Desktop** — https://opencode.ai/download
   - Baixe o instalador do Windows (`x64`; use `ARM64` só em PC com chip ARM), instale e abra uma vez.
   - É a interface do cérebro OpenCode que o Jarvis abre no painel.
4. **OpenCode CLI** — com o Node.js instalado, execute no Prompt de Comando:
   ```
   npm install -g @opencode/cli
   ```
   - Confira: `opencode --version`.
   - É quem executa as tarefas pedidas por voz. Sem ele o Jarvis abre, mas o cérebro OpenCode não roda tarefas.
   - Abra o OpenCode Desktop e deixe um modelo configurado (o padrão do Jarvis é `opencode/deepseek-v4.1-flash-free`; pode trocar em `JARVIS_OPENCODE_MODEL` no `.env`).

Sem Python 3.11, Node.js e OpenCode (Desktop + CLI) o app não funciona por completo.
Para usar também o cérebro ChatGPT é preciso ter o Google Chrome instalado (opcional).

## Como instalar

1. Baixe o projeto (botão **Code → Download ZIP**) e extraia para uma pasta, por exemplo `C:\Jarvis-leve`.
2. Copie `.env.example` para `.env` e coloque sua chave do Gemini:
   ```
   GEMINI_API_KEY=sua_chave_aqui
   ```
   (se a variável já existir no ambiente do Windows, o `.env` é opcional)
3. Dê dois cliques em `iniciar_jarvis.bat`. Na primeira execução ele:
   - cria o `.venv` usando Python 3.11 e instala as dependências (pode demorar alguns minutos);
   - cria automaticamente o atalho **J.A.R.V.I.S** na **Área de Trabalho**.
4. Daí em diante, use o atalho **J.A.R.V.I.S** da Área de Trabalho.
   - Se o atalho não aparecer (ou for apagado), dê dois cliques em `Criar icone do Jarvis.vbs`.

## Como usar

1. **Duplo clique no reator** → inicia/encerra a sessão de voz.
2. **Arraste** o reator para mover a janela.
3. **Botão direito** → menu: iniciar/encerrar sessão de voz, sair.

## O que ele faz

- **Conversa simples** (perguntas, explicações, cálculos, ideias): respondidas direto pelo Gemini, em voz alta.
- **Ações no computador** (arquivos, pastas, código, comandos, automações): o Gemini confirma em uma frase curta
  ("Encaminhando para o sistema, senhor") e chama a tool `enviar_para_opencode(tarefa, detalhes)`.
  O OpenCode executa em segundo plano e o resultado volta para o Gemini narrar em voz alta.
- **Cérebros no painel:** OpenCode (DeepSeek), ChatGPT + Claude.

## Estados visuais do avatar

| Estado      | Modo do reator | Quando                                          |
|-------------|----------------|-------------------------------------------------|
| `off`       | repouso        | sessão de voz desligada (visual esmaecido)      |
| `connecting`| ligado         | conectando ao Gemini Live                       |
| `idle`      | ligado         | sessão ativa, sem fala                          |
| `listening` | escutando      | energia do microfone acima do limiar            |
| `thinking`  | trabalhando    | OpenCode executando / aguardando narração       |
| `speaking`  | falando        | áudio do Gemini tocando (nível real no núcleo)  |

## Arquivos

| Arquivo              | Função                                                                 |
|----------------------|------------------------------------------------------------------------|
| `main.py`            | Janela PyWebView, ponte JS↔Python, threads (UI, runtime asyncio)       |
| `gemini_live.py`     | WebSocket Gemini Live 4, áudio PCM (mic 16 kHz / saída 24 kHz), tool   |
| `opencode_bridge.py` | Execução assíncrona do OpenCode CLI e resumo do resultado              |
| `config.py`          | Configuração central (modelo, voz, janela, OpenCode) + carga do `.env` |
| `avatar.html`        | Avatar flutuante (gerado a partir do `Reator jarvis.html`)             |
| `assets/video-capa.jpg` | Capa do vídeo de demonstração (com botão de play)                   |
| `requirements.txt`   | Dependências Python                                                    |
| `iniciar_jarvis.bat` | Inicializador de um clique (venv + dependências + execução)            |
| `atalho.py`          | Cria o atalho "J.A.R.V.I.S" na Área de Trabalho na primeira execução   |
| `Criar icone do Jarvis.vbs` | Cria o atalho manualmente (usado pelo `atalho.py` em modo silencioso) |
| `jarvis.log`         | Log da execução (criado ao rodar)                                      |

## Configuração rápida (`config.py` ou `.env`)

- `JARVIS_GEMINI_MODEL` (padrão `gemini-4-live`)
- `JARVIS_GEMINI_VOICE` (padrão `Charon`; opções: `Fenrir`, `Puck`, `Orus`, `Zephyr`, `Kore`, `Aoede`, ...)
- `OPENCODE_CLI` (padrão `opencode`), `JARVIS_OPENCODE_MODEL`, `JARVIS_OPENCODE_WORKDIR`
- Em `config.py`: `WINDOW_POSITION` (`bottom-right`, `bottom-left`, `top-right`, `top-left`, `center`),
  `WINDOW_WIDTH`/`WINDOW_HEIGHT`, `ALWAYS_ON_TOP`, `GREET_ON_START`, `AVATAR_CAPTIONS`, `DEVTOOLS`,
  `MIC_DEVICE`/`SPEAKER_DEVICE`, `MIC_MUTE_WHILE_SPEAKING`, `OPENCODE_AUTO_APPROVE`, `OPENCODE_TIMEOUT_S`.

## Notas técnicas

- **Transparência real**: o pywebview 6.2.1 deixa o WebView2 transparente, mas o formulário WinForms pinta fundo
  cinza. `main.py` aplica o mesmo contorno da versão master do pywebview: fundo preto + DWM blur-behind com região
  vazia (`_enable_true_transparency`).
- **DPI**: `_apply_window_geometry` redimensiona o viewport e usa as métricas lógicas do JS (`screen.width/availWidth`)
  para posicionar a janela corretamente em telas com escala > 100%.
- **Protocolo Live**: `setup` com `models/<modelo>`, `responseModalities=["AUDIO"]`, `speechConfig` (voz + `pt-BR`),
  `systemInstruction`, `tools.functionDeclarations`, transcrições de entrada/saída, `sessionResumption` e `goAway`.
- **OpenCode**: resolve o `.exe` real por trás do shim `opencode.cmd` (evita problemas de aspas do `cmd.exe`),
  usa `--format json`, `--model`, `--auto`, `CREATE_NO_WINDOW`, timeout com `taskkill /F /T`, e serializa tarefas
  com `asyncio.Lock`.
