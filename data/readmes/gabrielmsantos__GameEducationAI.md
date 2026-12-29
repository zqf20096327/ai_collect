# GameEducationAI

Framework extensível para jogos educacionais adaptativos em Unity. O SDK Unity
publica observações do jogo; um backend ASP.NET Core avalia evidências,
atualiza o domínio do jogador e devolve intervenções tipadas.

## Arquitetura

- [High-Level Architecture](docs/architecture/HLA.md)
- [Guia de integração em um novo projeto Unity](docs/guides/UNITY_PROJECT_INTEGRATION.md)
- `unity/Packages/com.gameeducationai.framework`: Unity Package 2022.3+
- `src/GameEducationAI.Contracts`: protocolo C# compartilhado
- `src/GameEducationAI.Domain`: interfaces, BKT e UCB1
- `src/GameEducationAI.Application`: pipeline de observações
- `src/GameEducationAI.Infrastructure`: LLM plugins e stores em memória
- `src/GameEducationAI.Api`: API HTTP

## Executar o backend

Requer .NET SDK 8:

```bash
dotnet run --project src/GameEducationAI.Api
```

Endpoints iniciais:

- `GET /health`
- `POST /v1/observations`

O `NoOpLlmProvider` é seguro para desenvolvimento, mas não produz evidências.
Substitua `ILLMProvider` por um adapter de provedor real na composição da API.

O seletor adaptativo usa `C = 1` e contagens de observações BKT. Por padrão, o
LLM decide quando intervir. Para usar o limiar determinístico anterior:

```json
{
  "GameEducationAI": {
    "Adaptive": {
      "Exploration": 1.0,
      "InterventionMode": "MasteryThreshold",
      "MasteryThreshold": 0.7
    }
  }
}
```

## Instalar na Unity

Para instalar a versão pública pelo Package Manager, selecione
**Add package from git URL...** e use:

```text
https://github.com/gabrielmsantos/GameEducationAI.git?path=/unity/Packages/com.gameeducationai.framework#v0.1.3
```

Para desenvolvimento local:

1. Abra um projeto Unity 2022.3 ou superior.
2. No Package Manager, selecione **Add package from disk**.
3. Escolha
   `unity/Packages/com.gameeducationai.framework/package.json`.
4. Crie um asset por **Game Education AI > Settings**.
5. Adicione `GameEducationAIClient`, `GameObservationPublisher` e
   `InterventionDispatcher` a GameObjects da cena.
6. Registre componentes que implementem `IInterventionHandler`.

O sample **Basic Integration** contém um handler de resposta de chat.

## Executar com Docker

```bash
docker compose up --build
```

A API ficará disponível em `http://localhost:5000`. Releases publicam também
uma imagem Docker quando o workflow de release está habilitado.

## Fluxo

```text
Unity observation
  -> normalization
  -> LLM assessment
  -> BKT mastery update
  -> UCB1 adaptive decision
  -> subfield agent or quiz selector
  -> typed Unity intervention
```

## Desenvolvimento

```bash
dotnet build GameEducationAI.sln
dotnet test GameEducationAI.sln
```

As implementações em memória são destinadas a desenvolvimento. Produção deve
registrar stores persistentes, autenticação, um provedor de LLM e telemetria.

## Licença

Distribuído sob a [Apache License 2.0](LICENSE).
