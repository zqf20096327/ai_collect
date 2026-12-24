# JIRA-GPT

Turn a one-line summary into a Jira user story, a dev task with starter code, and a test task with test steps. The text comes from a GPT4All-J model on your own machine, so no OpenAI API key is needed.

![JIRA-GPT overview](./images/JIRA_GPT.png)

> This is a 2023 experiment, not a finished product. Review what it writes before you rely on it.

## What it does

Enter a summary, pick a language, and submit. JIRA-GPT then:

1. Writes a user story and creates it in Jira.
2. Writes starter code in Java, Python, C or C++ and adds it as a dev sub-task.
3. Writes test steps and adds them as a test sub-task.
4. Commits the code to a new `feature/<ticket>` branch in your Git repository and pushes it.

If no Jira environment is set up, the results are only shown on screen. The code branch is still pushed.

The app also has a playground page for chatting with the model.

## Requirements

- Python 3.11 or newer
- About 4 GB of disk space for the model
- A GitHub repository with a `main` branch, for the generated code. Use a test repository.
- Optional: Jira Server or Data Center with a personal access token

## Install

```bash
git clone https://github.com/ajvikram/JIRA-GPT.git
cd JIRA-GPT
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
mkdir -p git_repo
```

Download the model (3.8 GB). The app looks for this exact file name:

```bash
curl -L https://gpt4all.io/models/ggml-gpt4all-j-v1.3-groovy.bin -o model/ggml-gpt4all-j.bin
```

## Run

```bash
export git_dir_name=<repository name>
export GIT_USERNAME=<GitHub user name>
export GIT_PASSWORD=<GitHub token>
export git_remote_url=https://${GIT_USERNAME}:${GIT_PASSWORD}@github.com/<owner>/${git_dir_name}.git

streamlit run main.py --server.port=8090 --server.address=127.0.0.1
```

Open http://127.0.0.1:8090.

## Connect Jira

Open **Jira Env Setup** and enter an identifier, your Jira URL and a personal access token. To set them before you start the app instead:

```bash
export local_JIRA_ENDPOINT=https://jira.example.com
export local_JIRA_TOKEN=<personal access token>
```

The part before `_JIRA_` is the identifier. Each identifier needs two templates in `jira/templates/`:

- `<identifier>_user_story.json`
- `<identifier>_user_story_subtask.json`

Templates for `local` are included. For another identifier, or if your project has required fields, add your own in the same format.

On **Generate User Story**, enter the project key and the assignee as JSON:

```json
{"assignee": "jsmith"}
```

## Security

- The app has no login. Keep it on `127.0.0.1`: anyone who can open it can create tickets and push code as you.
- The GitHub token is part of the remote URL, so Git saves it in `git_repo/<repository>/.git/config`. Use a token limited to one test repository.

## Limits

- Bulk requests from Excel or CSV appear in the diagram but are not built.
- Jira Cloud is not supported, because the app signs in with a personal access token.
- Java code is saved as `code.java`. Every other language is saved as `code.py`.
- To use another model, change `gpt.py`.

## License

[MIT](LICENSE)
