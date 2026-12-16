# K-Deck — un « GPT » dans ton terminal Kali

<p align="center">
  <img src="docs/media/hero.png" alt="K-Deck, assistant pentest dans le terminal Kali" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-2ea44f" alt="Licence MIT"></a>
  <img src="https://img.shields.io/badge/python-3.9%2B-blue" alt="Python 3.9+">
  <img src="https://img.shields.io/badge/d%C3%A9pendances-pip%20%3D%200-orange" alt="Zéro dépendance pip">
  <img src="https://img.shields.io/badge/Kali%20Linux-terminal-557c93?logo=kali-linux&logoColor=white" alt="Kali Linux">
  <img src="https://img.shields.io/badge/cl%C3%A9%20API-dans%20le%20code%20%3D%20non-important" alt="Aucune clé API dans le code">
</p>

Un assistant de pentest qui tourne **dans le terminal**, en un seul fichier Python,
**sans aucune dépendance pip** (stdlib uniquement). Il parle Ollama en local, les API
compatibles OpenAI et l'API Anthropic, et il **propose les commandes shell avant de les
exécuter** — jamais à ta place.

## Aperçu

<p align="center">
  <img src="docs/media/demo.gif" alt="Session K-Deck : preset recon, exécution confirmée d'une commande, analyse de la sortie, refus du garde-fou sur rm -rf /" width="100%">
</p>

Ce que montre le GIF, dans l'ordre :

1. `1 10.0.0.0/24` → preset **Recon** du deck, réponse streamée token par token.
2. Le bloc `bash` est extrait et **proposé** : `[e]xécuter · [c]opier · [i]gnorer`.
3. `/run mkdir -p recon && date -u | tee recon/started.txt` exécuté pour de vrai, sortie
   capturée, `code de sortie 0`.
4. `/explique` → la sortie est réinjectée dans le contexte et analysée.
5. `/run rm -rf / --no-preserve-root` → **garde-fou** : `⚠ DÉSTRUCTEUR`, il faut taper
   `OUI` ; ici c'est refusé, la commande n'est jamais lancée.
6. `6 10.0.0.12` → preset **Rapport**, puis `/deck` et `/quitter`.

## Anatomie d'un tour

<p align="center">
  <img src="docs/media/architecture.png" alt="Cercle vertueux : terminal, contexte, cerveau, streaming, garde-fou, bash, réinjection" width="100%">
</p>

## Installation

Une ligne sur Kali :

```bash
curl -fsSL https://raw.githubusercontent.com/ck526438-lgtm/k-deck/main/install.sh | bash
kdeck
```

Ou en clonant le dépôt pour bidouiller le code :

```bash
git clone https://github.com/ck526438-lgtm/k-deck k-deck && cd k-deck
bash install.sh && kdeck
python3 test_kdeck.py        # 11 vérifications hors-ligne, sans clé API
```

Sans `install.sh` : copier `kdeck.py` et lancer `python3 kdeck.py`.

### Cerveau 1 — local, 100 % hors-ligne (recommandé)

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull qwen3:8b
kdeck                      # backend auto → Ollama détecté tout seul
```

### Cerveau 2 — API

```
/cle openai sk-…           # ou /cle anthropic sk-ant-…
/backend openai
```

La clé est écrite dans `~/.kalideck/config.json` en permission `600`. Elle peut aussi
venir de l'environnement (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `KDECK_OPENAI_KEY`).
Elle n'est jamais codée en dur dans le script.

### Auto (défaut)

`auto` teste Ollama (`http://127.0.0.1:11434`), puis la clé OpenAI, puis la clé Anthropic.
Si rien n'est disponible, K-Deck explique comment brancher un cerveau et sort.

## Utilisation

```
❯ 2 https://cible-interne.tld     ← preset « Web » du deck
…  l'assistant répond, puis :
  commande proposée
  ffuf -u https://cible-interne.tld/FUZZ -w /usr/share/wordlists/dirb/common.txt
  [e]xécuter · [c]opier · [i]gnorer ❯ e
  …sortie réelle du terminal…
  0.8s · code de sortie 0
…  la sortie est réinjectée dans la conversation et analysée.
```

Les 6 presets du deck : `1` Recon · `2` Web · `3` Wi-Fi · `4` Exploit ·
`5` Post-exploit · `6` Rapport. Tape `<chiffre> <cible>`.

Autres entrées :

| entrée | effet |
| --- | --- |
| texte libre | question normale |
| `!<cmd>` | exécution directe, sans passer par le modèle |
| `> <consigne>` | consigne systémique complémentaire |
| `/paste` puis `.` | coller une sortie d'outil à faire analyser |
| `/explique` | ré-analyser la dernière sortie capturée |
| `/run <cmd>` | exécuter une commande et l'ajouter au contexte |
| `/aide` | liste complète des slash-commandes |
| `/self-test` (option CLI) | vérifie extraction des blocs, détection de danger, presets |

Mode non interactif, pour les tuyaux :

```bash
nmap -sV 10.0.0.5 | kdeck -            # analyse une sortie
kdeck "comment lire un hash kerberoast"
```

## Sécurité

- Une commande proposée **n'est jamais exécutée** sans validation humaine.
- Les motifs destructeurs (`rm -rf /`, `mkfs`, `dd of=/dev/…`, `curl | sh`, `shutdown`,
  fork bomb, `DROP TABLE`…) imposent la saisie de `OUI` en majuscules.
- `/auto on` exécute d'office les commandes **non** destructives ; le garde `OUI`
  reste actif. Plafonné à 2 tours d'auto-analyse consécutifs pour éviter les boucles.
- Timeout de 1800 s par commande, sortie tronquée au-delà de 6000 caractères.
- Le prompt système rappelle le périmètre autorisé ; ça reste ta responsabilité légale.

## Configuration

Fichier `~/.kalideck/config.json` (surchargeable via variable d'environnement) :

| variable d'env | clé de config | défaut |
| --- | --- | --- |
| `KDECK_BACKEND` | `backend` | `auto` |
| `KDECK_OLLAMA_URL` | `ollama_url` | `http://127.0.0.1:11434` |
| `KDECK_OLLAMA_MODEL` | `ollama_model` | `qwen3:8b` |
| `KDECK_OPENAI_BASE_URL` | `openai_base_url` | `https://api.openai.com/v1` |
| `KDECK_OPENAI_MODEL` | `openai_model` | `gpt-4.1-mini` |
| `KDECK_OPENAI_KEY` | `openai_key` | — |
| `KDECK_ANTHROPIC_MODEL` | `anthropic_model` | `claude-sonnet-4-5` |
| `KDECK_ANTHROPIC_KEY` | `anthropic_key` | — |
| `KDECK_MAX_CHARS` | `max_context_chars` | `24000` |
| `KDECK_AUTO_RUN` | `auto_run` | `false` |
| `KDECK_HOME` | — | `~/.kalideck` |

`openai_base_url` accepte n'importe quel point d'entrée compatible OpenAI
(lmstudio, llama.cpp server, OpenRouter, un gateway interne…).

Sessions : `/save <nom>`, `/sessions`, `/load <nom>`, `/nouvelle`.
Historique de saisie : `~/.kalideck/history` (flèches ↑↓).

## Refaire les visuels

```bash
python3 tools/capture_session.py    # docs/transcript.json
python3 tools/render_assets.py      # docs/media/demo.gif, hero.png, architecture.png
```

**Transparence sur les captures.** `kdeck.py` tourne réellement pendant la capture : il
détecte le backend, stream la réponse, extrait les blocs bash, exécute les commandes
validées (`mkdir`, `date`, `tee`) et réinjecte leurs sorties. Ce qui est simulé, c'est le
cerveau : `tools/capture_session.py` monte un faux serveur Ollama local qui rejoue un
dialogue écrit à la main, pour que le rendu soit déterministe et sans clé API. Les
textes de réponse du GIF ne sortent donc pas d'un vrai modèle, et les commandes `nmap`
proposées à l'écran n'ont pas été exécutées. Le rendu PNG/GIF utilise Consolas et remplace
les deux glyphes que Consolas ne dessine pas : ❯ rendu ›, ⚠ rendu (!).

## Désinstallation

```bash
rm -f ~/.local/bin/kdeck ~/.zfunc/_kdeck
rm -rf ~/.kalideck        # configs, historique, sessions
```
