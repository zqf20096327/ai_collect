# Abitmodels

## About

[Abitmodels](https://github.com/MultipleAIModels/multimodels-nodejs-script) hosts abliterated language models with refusal behavior stripped out, served
through a simple API. Abliteration is a weight-level technique: the internal "refusal direction"
inside the model is identified and ablated, so the model stops declining requests without
needing prompt injection or jailbreak phrasing.

## Why abliteration

- Standard alignment training teaches a model to refuse certain categories of requests
- Abliteration removes that refusal circuit directly in the weights
- The result behaves like the base model, minus the built-in "no"

## Features

- Uncensored inference through a hosted API
- Several abliterated model families available
- OpenAI-compatible request and response format
- Simple API key authentication

## Disclaimer

Users are responsible for complying with applicable laws and the terms of any third-party
services they integrate with.

## Website

[Abitmodels](https://github.com/MultipleAIModels/multimodels-nodejs-script)
