# inemaVOX

<p align="center">
  <img src="docs/inemavox.jpg" alt="inemaVOX - Suite de Voz com IA" width="800"/>
</p>

Suite de voz com IA local. Dubla, transcreve, corta e baixa videos com modelos rodando direto na GPU — sem custo de API, sem nuvem. Interface web com monitor em tempo real.

**Versao atual: 1.9.3**

> **Esta e a versao GPU-first do inemaVOX.** Requer GPU com pelo menos ~8 GB de VRAM
> para rodar Chatterbox TTS/VC e Whisper local. Se voce precisa rodar em maquina
> **sem GPU** (VPS, laptop antigo, servidor cloud basico), use o **inemaVOX 2** —
> mesmo produto, mas tudo via API cloud (Groq, OpenAI) ou processamento em CPU.

---

## Recursos

| Recurso | Script | Descricao | Docs |
|---------|--------|-----------|------|
| **Baixar** | `baixar_v1.py` | Download de videos do YouTube, TikTok, Instagram, Facebook e +1000 sites | [docs/baixar.md](docs/baixar.md) |
| **Dublar** | `dublar_pro_v5.py` | Traduz e dubla videos com IA (10 etapas) | [docs/dublar.md](docs/dublar.md) |
| **Transcrever** | `transcrever_v1.py` | Gera legendas SRT/TXT/JSON com Whisper ou Parakeet | [docs/transcrever.md](docs/transcrever.md) |
| **Cortar** | `clipar_v1.py` | Extrai clips por timestamps ou detecta momentos virais com LLM | [docs/cortar.md](docs/cortar.md) |

---

## O que gasta IA

No uso padrão, não há cobrança de IA por chamada nem gasto de cota; o corte e a transcrição têm opção paga por uso, que só liga se você escolher. A IA roda na sua placa de vídeo ou no processador, e a voz padrão vem de um serviço online da Microsoft.

- **⚙️ IA local:** Transcreve, traduz, escolhe os melhores trechos e clona voz. Não gasta cota, o limite de uso que já vem no seu plano: gasta placa de vídeo, memória e tempo.
- **⚙️ Programa na sua máquina:** Baixa, converte, corta nos tempos que você marcou, acerta a voz com a imagem e monta o vídeo final. Não usa modelo de IA.
- **🔌 Serviço online:** A voz padrão usa um serviço online. No corte, dá para trocar a IA local por API paga por uso, com a sua chave.

| Etapa | Quem faz | O que gasta | Onde se troca o modelo |
|---|---|---|---|
| Baixar o vídeo | ⚙️ Programa | internet e tempo de máquina | não usa modelo |
| Transcrever | ⚙️ IA local (Whisper; opcional, Parakeet) | placa de vídeo; sem ela, processador | no terminal: `INEMA_TRANSCRICAO_MOTOR`, `INEMA_TRANSCRICAO_MODELO` e, se falhar, `INEMA_TRANSCRICAO_RESERVA` (vazia: para e avisa); `--whisper-model` força o Whisper local; na tela: a escolha do formulário. `--asr parakeet` força esse outro motor local |
| Cortar nos tempos marcados ou em partes iguais | ⚙️ Programa | tempo de máquina | não usa modelo |
| Escolher os melhores trechos ou separar por assunto | ⚙️ IA local (Whisper e Ollama) | placa de vídeo ou processador | quem escolhe os trechos: `--ollama-model`; quem transcreve: `--whisper-model`. Na tela, os dois ficam no formulário |
| Escolher os trechos por serviço externo (opcional) | 🔌 API de modelo de texto, à sua escolha | API paga por uso, cobrada na conta da sua chave | `--llm-provider` escolhe o serviço e `--llm-model` o modelo; só liga se você trocar o padrão e der a chave |
| Dublagem: transcrever a fala | ⚙️ IA local (Whisper; opcional, Parakeet) | placa de vídeo; sem ela, processador | `--whisper-model` ou a escolha da tela. A dublagem não lê a `INEMA_TRANSCRICAO_MODELO` |
| Dublagem: separar quem fala (opcional) | ⚙️ IA local | processador; no motor alternativo, placa de vídeo se houver | `--diarize` liga e `--diarize-engine` troca o motor; o modelo é fixo no código. O motor padrão pede uma chave do Hugging Face, `HF_TOKEN` |
| Dublagem: traduzir | ⚙️ IA local (tradutor embutido; opcional, Ollama) | placa de vídeo ou processador | `--tradutor` escolhe o motor. No Ollama, `--modelo` escolhe o modelo; no tradutor embutido ele é fixo no código e `--large-model` pede o maior |
| Gerar a voz padrão, no texto ou na dublagem | 🔌 Serviço de voz online da Microsoft (Edge TTS) | internet; o código não usa chave nem conta. O texto sai da sua máquina | não há modelo a escolher: `--voice` escolhe a voz |
| Clonar uma voz ou falar com voz local | ⚙️ IA local (Chatterbox; na dublagem com clone, XTTS) | placa de vídeo; sem memória livre, processador. Na dublagem, se a voz local falhar, o programa passa para a voz online da Microsoft, e o texto sai da sua máquina | `--engine` no texto para voz; `--tts` e `--clonar-voz` na dublagem. O modelo de cada motor é fixo no código. O motor `chatterbox-vc` gera a fala no serviço online da Microsoft e só troca o timbre na sua máquina |
| Dublagem: resumo falado e explicação da análise (opcionais) | ⚙️ IA local (Ollama); sem ele, programa usa textos prontos ou frases do vídeo | placa de vídeo ou processador | resumo: `--summary` liga e `--modelo` escolhe; se falhar, tenta uma lista fixa no código. Análise: `--analyze` liga e o modelo é fixo no código |
| Sincronizar e montar o vídeo | ⚙️ Programa | tempo de máquina | não usa modelo |

A transcrição avulsa lê as variáveis `INEMA_TRANSCRICAO_*` do arquivo central `~/.config/inema/modelos.env`; se você escolher `groq` ou `gemini` nelas, o áudio vai para a API da Groq ou do Gemini (na camada grátis, o Google usa o áudio para melhorar os produtos dele), que pode cobrar por uso. O `whisper_daemon.py` (Whisper que fica ligado) usa só o modelo local. Corte e dublagem não leem essas variáveis. Os nomes que começam com `--` são opções da linha de comando de `transcrever_v1.py`, `clipar_v1.py`, `dublar_pro_v5.py` e `tts_direct.py`; na tela, a escolha fica no formulário. Os valores padrão dessas opções, inclusive os do Ollama, e os modelos de voz e do tradutor embutido estão fixos no código.

## Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (Next.js)                         │
│                    http://localhost:3010                      │
│  Dashboard | Dublar | Transcrever | Cortar | Baixar | Jobs  │
└──────────────────────────┬──────────────────────────────────┘
                           │ REST + WebSocket
                           │ (proxy /api/* → :8010)
┌──────────────────────────▼──────────────────────────────────┐
│                   Backend (FastAPI)                           │
│                   http://localhost:8010                       │
│  Job Manager | Model Manager | System Monitor | WebSocket    │
└──────────┬───────────────────────────────────┬──────────────┘
           │ subprocess (venv Python)           │ HTTP
┌──────────▼──────────────────┐  ┌─────────────▼──────────────┐
│  Pipelines (Python + venv)  │  │  Ollama (Docker container)  │
│  dublar_pro_v5.py           │  │  http://localhost:11434      │
│  clipar_v1.py               │  │  qualquer modelo GGUF        │
│  transcrever_v1.py          │  │  GPU: NVIDIA GB10 (iGPU)    │
│  baixar_v1.py               │  └────────────────────────────┘
└──────────┬──────────────────┘
           │
┌──────────▼──────────────────────────────────────────────────┐
│                     Motores de IA (GPU)                       │
│  ASR: Whisper large-v3, Parakeet 1.1B                        │
│  TTS: Edge TTS, Chatterbox, XTTS, Piper                      │
│  Traducao: M2M100, Ollama (LLM local)                        │
│  LLM: Ollama, OpenAI, Anthropic, Groq, DeepSeek, OpenRouter  │
│  Clone de Voz: Chatterbox TTS + Voice Conversion (S3Gen)     │
└─────────────────────────────────────────────────────────────┘
```

### Como o projeto roda

O inemavox roda **diretamente no host** (sem Docker para API e frontend). O Ollama e unico componente em Docker:

| Componente | Modo | Porta |
|---|---|---|
| Frontend (Next.js) | processo local (`npm run dev`) | `:3010` |
| API (FastAPI + uvicorn) | processo local (venv Python) | `:8010` |
| Ollama | Docker container `openclaw-ollama` | `:11434` |

O projeto tambem tem suporte a modo Docker completo (`./start.sh --docker`) via `docker-compose.yml`, mas para hardware GB10 o modo local e preferido por facilitar o acesso direto a GPU e ao venv com patches de compatibilidade ja aplicados.

---

## Inicio Rapido

### Opcao 1: Script de inicializacao

```bash
./start.sh
# API: http://localhost:8010
# Web: http://localhost:3010
```

### Opcao 2: Manual

```bash
# Ollama (Docker)
docker start openclaw-ollama

# Backend (usar o venv do projeto)
./venv/bin/uvicorn api.server:app --host 0.0.0.0 --port 8010 --reload &

# Frontend
cd web && npm install && npm run dev -- -p 3010 -H 0.0.0.0 &
```

### Opcao 3: Docker completo (API + Frontend)

```bash
./start.sh --docker
```

---

## Interface Web

### Dashboard (`/`)
- Status do sistema: GPU, CPU, RAM, Ollama
- Cards de acao rapida para cada funcionalidade
- Tabela de jobs recentes com tipo, status e link para detalhes

### Baixar Video (`/download`) — *novo em v5.3.0*
- Cole o link do video (YouTube, TikTok, Instagram, Facebook, Twitter/X, Twitch, +1000 sites)
- Escolha a qualidade: Melhor, 1080p, 720p, 480p ou So Audio (MP3)
- Acompanhe o progresso do download em tempo real
- Player inline e download direto ao concluir

### Dublar Video (`/new`)
- URL do YouTube ou upload de arquivo local
- Idioma de origem (auto-detect) e destino
- Motor TTS: Edge (online), Bark (GPU), XTTS (clone de voz), Piper (leve)
- Motor de traducao: M2M100 (offline) ou Ollama (LLM local)
- Modelo Whisper: tiny, small, medium, large, large-v3
- Opcoes avancadas: sync mode, diarizacao, stretch maximo, seed

### Transcrever Video (`/transcribe`)
- URL ou upload de arquivo
- Motor ASR: Whisper ou Parakeet (NVIDIA)
- Modelo Whisper configuravel
- Idioma de origem (auto-detect ou especifico)
- Download da transcricao em SRT, TXT ou JSON

### Cortar Video (`/cut`)
- **Modo Manual**: informe timestamps no formato `MM:SS-MM:SS` separados por virgula
- **Modo Viral (IA)**: LLM analisa a transcricao e identifica os N melhores momentos
  - Providers: Ollama (local), OpenAI, Anthropic, Groq, DeepSeek, Together, OpenRouter, Custom
  - Configuravel: numero de clips, duracao minima/maxima, modelo Whisper
- Download individual ou ZIP com todos os clips

### Lista de Jobs (`/jobs`)
- Historico completo com tipo (Dublagem/Transcricao/Corte/Download) e status
- **Filtro por tipo**: Todos / Dublagem / Corte / Transcricao / Download (com contador)
- **Filtro por status**: Todos / Running / Queued / Completed / Failed (com contador)
- Barra de progresso inline para jobs em execucao (etapa atual, %, ETA)
- Tag GPU/CPU por job
- Info especifica por tipo (idiomas, modo, ASR...)
- Botao de excluir job direto na lista (sem entrar no detalhe)
- Link direto para detalhes de cada job

### Detalhe do Job (`/jobs/[id]`)
- Barra de progresso por etapa com tempo decorrido e estimativas para etapas pendentes
- Progresso detalhado de ferramentas em tempo real (%, velocidade, ETA dentro da etapa)
- Titulo e resumo automatico do video (para jobs de Dublagem e Transcricao)
- Player inline para clips (modo Corte) com lista, timecodes e descricoes geradas por IA
- Logs expansiveis via WebSocket em tempo real
- Secao de resultado especifica por tipo de job
- Acoes: cancelar (job ativo), re-tentar (job falho/cancelado), excluir

---

## Scripts CLI

Cada script tem documentacao detalhada com todos os parametros, exemplos e dicas:

| Script | Documentacao |
|--------|-------------|
| `baixar_v1.py` | [docs/baixar.md](docs/baixar.md) — qualidades, sites suportados, exemplos |
| `dublar_pro_v5.py` | [docs/dublar.md](docs/dublar.md) — pipeline, TTS, sync, traducao |
| `transcrever_v1.py` | [docs/transcrever.md](docs/transcrever.md) — ASR, formatos de saida, idiomas |
| `clipar_v1.py` | [docs/cortar.md](docs/cortar.md) — modo manual, modo viral, providers LLM |

### Exemplos rapidos

```bash
# Baixar video
python baixar_v1.py --url "https://youtube.com/watch?v=ID" --outdir ./download --quality 1080p

# Dublar
python dublar_pro_v5.py --in "https://youtube.com/watch?v=ID" --tgt pt --tts edge

# Transcrever
python transcrever_v1.py --in video.mp4 --outdir ./transcription --whisper-model large-v3

# Cortar (manual)
python clipar_v1.py --in video.mp4 --outdir ./clips --mode manual --timestamps "00:30-02:15, 05:00-07:30"

# Cortar (viral com IA)
python clipar_v1.py --in video.mp4 --outdir ./clips --mode viral --ollama-model qwen2.5:7b --num-clips 5
```

---

## API REST

### Sistema

| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| GET | `/api/health` | Health check e versao |
| GET | `/api/system/status` | Status GPU, CPU, RAM, disco, Ollama |
| GET | `/api/stats` | Estatisticas e ETAs aprendidos |

### Modelos e Ollama

| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| GET | `/api/models/options` | Todas opcoes: TTS, vozes, Whisper, idiomas |
| GET | `/api/models/ollama` | Modelos Ollama disponiveis |
| POST | `/api/models/ollama/unload` | Descarregar modelo (liberar VRAM) |
| GET | `/api/ollama/status` | Status do Ollama |
| POST | `/api/ollama/start` | Iniciar servico Ollama |
| POST | `/api/ollama/stop` | Parar servico Ollama |
| POST | `/api/ollama/pull` | Baixar modelo Ollama |

### Jobs — Criar

| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| POST | `/api/jobs` | Criar job de dublagem |
| POST | `/api/jobs/upload` | Criar job de dublagem com upload de arquivo |
| POST | `/api/jobs/download` | Criar job de download de video |
| POST | `/api/jobs/transcribe` | Criar job de transcricao |
| POST | `/api/jobs/transcribe/upload` | Criar job de transcricao com upload |
| POST | `/api/jobs/cut` | Criar job de corte de clips |
| POST | `/api/jobs/cut/upload` | Criar job de corte com upload |

### Jobs — Gerenciar

| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| GET | `/api/jobs` | Listar todos os jobs |
| GET | `/api/jobs/{id}` | Status e progresso do job |
| GET | `/api/jobs/{id}/logs` | Logs do job |
| DELETE | `/api/jobs/{id}` | Cancelar job |
| DELETE | `/api/jobs/{id}?delete=true` | Excluir job e arquivos |
| POST | `/api/jobs/{id}/retry` | Re-tentar job falho |

### Jobs — Resultados

| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| GET | `/api/jobs/{id}/download` | Download do video dublado |
| GET | `/api/jobs/{id}/download-file` | Download do video baixado |
| GET | `/api/jobs/{id}/subtitles?lang=trad` | Download de legendas SRT |
| GET | `/api/jobs/{id}/transcript?format=srt` | Transcricao (srt/txt/json) |
| GET | `/api/jobs/{id}/clips` | Lista de clips gerados |
| GET | `/api/jobs/{id}/clips/{nome}` | Download de clip individual |
| GET | `/api/jobs/{id}/clips/zip` | Download de todos os clips em ZIP |
| GET | `/api/jobs/{id}/transcript-summary` | Titulo e preview da transcricao (gerado on-the-fly) |
| GET | `/api/jobs/{id}/video-summary` | Titulo e resumo do video dublado |

### WebSocket

| Endpoint | Descricao |
|----------|-----------|
| `WS /ws/jobs/{id}` | Progresso em tempo real |

---

## Exemplos via cURL

### Criar job de download

```bash
curl -X POST http://localhost:8010/api/jobs/download \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.youtube.com/watch?v=VIDEO_ID", "quality": "1080p"}'
```

### Criar job de dublagem (URL)

```bash
curl -X POST http://localhost:8010/api/jobs \
  -H "Content-Type: application/json" \
  -d '{
    "input": "https://www.youtube.com/watch?v=VIDEO_ID",
    "tgt_lang": "pt",
    "tts_engine": "edge",
    "translation_engine": "m2m100",
    "whisper_model": "large-v3",
    "sync_mode": "smart"
  }'
```

### Criar job de transcricao com upload

```bash
curl -X POST http://localhost:8010/api/jobs/transcribe/upload \
  -F "file=@video.mp4" \
  -F 'config_json={"asr_engine":"whisper","whisper_model":"large-v3"}'
```

### Criar job de corte com timestamps

```bash
curl -X POST http://localhost:8010/api/jobs/cut \
  -H "Content-Type: application/json" \
  -d '{
    "input": "https://www.youtube.com/watch?v=VIDEO_ID",
    "mode": "manual",
    "timestamps": "00:30-02:15, 05:00-07:30"
  }'
```

### Consultar status do job

```bash
curl http://localhost:8010/api/jobs/JOB_ID
```

---

## Estrutura de Arquivos por Job

```
jobs/
└── {job_id}/
    ├── config.json          # Configuracao do job
    ├── output.log           # Logs de execucao
    ├── stage_times.json     # Tempo por etapa
    ├── dub_work/
    │   └── checkpoint.json  # Progresso (last_step_num)
    │
    ├── dublado/             # Jobs de dublagem
    │   └── video_dublado.mp4
    │
    ├── transcription/       # Jobs de transcricao
    │   ├── transcript.srt
    │   ├── transcript.txt
    │   └── transcript.json
    │
    ├── clips/               # Jobs de corte
    │   ├── clip_01.mp4
    │   ├── clip_02.mp4
    │   └── clips.zip
    │
    └── download/            # Jobs de download
        └── video.mp4
```

---

## Estrutura do Projeto

```
inemavox/
├── dublar_pro_v5.py          # Pipeline de dublagem (10 etapas)
├── transcrever_v1.py         # Pipeline de transcricao (4 etapas)
├── clipar_v1.py              # Pipeline de corte de clips
├── baixar_v1.py              # Download via yt-dlp
├── requirements.txt          # Dependencias Python do pipeline
├── Dockerfile                # Container GPU (base: nvidia/pytorch:25.01-py3)
│
├── api/                      # Backend FastAPI
│   ├── server.py             # Endpoints REST + WebSocket (versao APP_VERSION)
│   ├── job_manager.py        # Gerenciador de fila e execucao dos jobs
│   ├── model_manager.py      # Opcoes de modelos, vozes, idiomas, Ollama
│   ├── system_monitor.py     # Monitor GPU/CPU/RAM/disco
│   └── stats_tracker.py      # Estatisticas e ETAs aprendidos
│
└── web/                      # Frontend Next.js
    ├── next.config.ts        # Proxy reverso para /api → :8000
    └── src/
        ├── app/
        │   ├── layout.tsx        # Navbar + tema escuro
        │   ├── page.tsx          # Dashboard
        │   ├── nav-version.tsx   # Versao dinamica no navbar
        │   ├── new/page.tsx      # Formulario de dublagem
        │   ├── transcribe/page.tsx  # Formulario de transcricao
        │   ├── cut/page.tsx      # Formulario de corte
        │   ├── download/page.tsx # Formulario de download
        │   └── jobs/
        │       ├── page.tsx      # Lista de jobs
        │       └── [id]/page.tsx # Detalhe + progresso em tempo real
        └── lib/
            └── api.ts            # Funcoes de acesso a API
```

---

## Funcoes da API Frontend (`web/src/lib/api.ts`)

| Funcao | Descricao |
|--------|-----------|
| `createJob(config)` | Criar job de dublagem |
| `createJobWithUpload(file, config, onProgress)` | Dublagem com upload |
| `createDownloadJob(config)` | Criar job de download |
| `createTranscriptionJob(config)` | Criar job de transcricao |
| `createTranscriptionJobWithUpload(file, config, onProgress)` | Transcricao com upload |
| `createCutJob(config)` | Criar job de corte |
| `createCutJobWithUpload(file, config, onProgress)` | Corte com upload |
| `listJobs()` | Listar todos os jobs |
| `getJob(jobId)` | Buscar job por ID |
| `getJobLogs(jobId, lastN)` | Buscar logs do job |
| `cancelJob(jobId)` | Cancelar job |
| `deleteJob(jobId)` | Excluir job e arquivos |
| `retryJob(jobId)` | Re-tentar job falho |
| `getDownloadUrl(jobId)` | URL do video dublado |
| `getDownloadFileUrl(jobId)` | URL do video baixado |
| `getSubtitlesUrl(jobId, lang)` | URL das legendas |
| `getTranscriptUrl(jobId, format)` | URL da transcricao |
| `getClips(jobId)` | Listar clips do job |
| `getClipUrl(jobId, clipName)` | URL de clip individual |
| `getClipsZipUrl(jobId)` | URL do ZIP de clips |
| `getTranscriptSummary(jobId)` | Titulo e preview da transcricao |
| `getVideoSummary(jobId)` | Titulo e resumo do video dublado |
| `getSystemStatus()` | Status do sistema |
| `getOptions()` | Opcoes de modelos |
| `getOllamaStatus()` | Status do Ollama |
| `startOllama()` | Iniciar Ollama |
| `stopOllama()` | Parar Ollama |
| `pullOllamaModel(model)` | Baixar modelo Ollama |
| `createJobWebSocket(jobId)` | WebSocket de progresso |

---

## Motores de IA

| Tipo | Motores | Detalhes |
|------|---------|----------|
| **TTS** | Edge TTS, Bark, XTTS, Piper | Ver [docs/dublar.md#motores-tts](docs/dublar.md#motores-tts) |
| **ASR** | Whisper (tiny→large-v3), Parakeet 1.1B | Ver [docs/transcrever.md#modelos-asr](docs/transcrever.md#modelos-asr) |
| **Traducao** | M2M100 418M/1.2B, Ollama | Ver [docs/dublar.md#motores-de-traducao](docs/dublar.md#motores-de-traducao) |
| **LLM (corte viral)** | Ollama, OpenAI, Anthropic, Groq, DeepSeek, OpenRouter | Ver [docs/cortar.md#providers-llm-modo-viral](docs/cortar.md#providers-llm-modo-viral) |

---

## Configuracao

### Variaveis de Ambiente

| Variavel | Padrao | Descricao |
|----------|--------|-----------|
| `JOBS_DIR` | `jobs/` | Diretorio para armazenar os jobs |
| `DOCKER_GPU_IMAGE` | `inemavox:gpu` | Imagem Docker com GPU |
| `OLLAMA_HOST` | `http://localhost:11434` | URL do servidor Ollama |
| `NEXT_PUBLIC_API_URL` | `""` (relativo) | URL do backend para o frontend |

### Docker — Flags obrigatorias

```bash
docker run \
  --gpus all \
  --ipc=host \
  --ulimit memlock=-1 \
  --ulimit stack=67108864 \
  --network host \
  inemavox:gpu
```

---

## Troubleshooting

### API offline no frontend

```bash
curl http://localhost:8010/api/health
# Se falhar, iniciar com o venv do projeto:
./venv/bin/uvicorn api.server:app --host 0.0.0.0 --port 8010 --reload
# ATENCAO: nao usar python3 do sistema — dependencias estao no venv
```

### Ollama nao responde

```bash
curl http://localhost:11434/api/tags
# Se falhar, iniciar o container:
docker start openclaw-ollama

# Se a porta estiver ocupada pelo ollama.service do sistema:
systemctl stop ollama && systemctl disable ollama
docker start openclaw-ollama
```

### Ollama nao usa GPU (GB10 iGPU — CUDA backend)

O Ollama (v0.17.4+) no GB10 usa `cuda_v13` para inferencia. Se a GPU nao for detectada (`library=cpu` nos logs), aplicar o fix:

```bash
# Copiar libs CUDA 12 do cuda_jetpack6 para cuda_v13 (nao remover as .so.13 originais)
docker exec openclaw-ollama bash -c "
  cp /usr/lib/ollama/cuda_jetpack6/libcudart.so.12* /usr/lib/ollama/cuda_v13/
  cp /usr/lib/ollama/cuda_jetpack6/libcublas* /usr/lib/ollama/cuda_v13/
"
docker restart openclaw-ollama

# Verificar — deve aparecer "library=CUDA" e "NVIDIA GB10":
docker logs openclaw-ollama 2>&1 | grep "inference compute"
```

**Nota:** Nao substituir o `libggml-cuda.so` — o do jetpack6 quebra o NVML discovery.

### Job preso em "queued"

```bash
# Verificar processos Python do job
ps aux | grep dublar_pro
# Matar se necessario:
kill <PID>
```

### yt-dlp desatualizado (falha em novos sites)

```bash
./venv/bin/pip install -U yt-dlp
```

---

## Hardware Testado

| Componente | Detalhes |
|------------|----------|
| GPU | NVIDIA GB10 Blackwell — CUDA 12.8, driver 580.95 |
| CPU | ARM64 — 20 cores |
| RAM | 119 GB |
| OS | Ubuntu 24.04 LTS |
| Base Image | `nvcr.io/nvidia/pytorch:25.01-py3` |

---

## Historico de Versoes

| Versao | Descricao |
|--------|-----------|
| **1.9.3** | Fix download prefill + tratamento erro Facebook Reels |
| 1.9.2 | Prefill no retentar do download |
| 1.9.1 | Fix topics mode tiny clips e context window dinamico |
| 1.9.0 | Cut page topics mode, ASR engine selector, retry prefill |
| 1.8.3 | Diarizacao funcionando (pyannote 3.1.1 + torchaudio 2.10 patches) |
| 1.8.0 | Clone de voz: Chatterbox TTS + Voice Conversion (S3Gen) |
| 1.7.x | Facebook Reels com cookies do Firefox; fixes de compatibilidade |
| 1.0.0 | Interface web com todas as funcionalidades principais |
