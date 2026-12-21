# Jack Bailey

I build AI products. Mostly around one question: which model should
actually answer this, and how do you know?

## What I'm building

- **[Discera](https://discera.chat)** is an AI assistant that picks the
  model for you. You just send a message like you would in any chat app.
  Coding, math, research, writing, it routes each one to whatever model
  handles it best. Launching February 1, 2027.
- **[Noesira](https://noesira.org)** is where I publish model research.
  I run models through my own tests and write up how they actually did.
  181 models tested so far, plus a harder frontier test for the ones
  that max out the regular battery.

## What I work on

Model routing, mostly. Classifying prompts, sending them to the right
model, and keeping cost and latency in check while doing it.

Also evals. Deterministic ones where possible, because a score you can't
reproduce isn't worth much. And agents that use tools and do multi-step
work instead of just chatting.

## Open source

- [model-router-kit](https://github.com/jbailey5511/model-router-kit):
  small Python prompt router, no dependencies. Classifies a prompt and
  picks a model from a registry you define.
- [model-eval-harness](https://github.com/jbailey5511/model-eval-harness):
  runs the same prompts against OpenAI-compatible endpoints (OpenAI, Grok,
  OpenRouter, DeepInfra) and grades the answers with deterministic checks.
- [grok-agent-starter](https://github.com/jbailey5511/grok-agent-starter):
  a starter for building a tool-using agent on the xAI Grok API.

## Elsewhere

Discera: [discera.chat](https://discera.chat), X [@discerachat](https://x.com/discerachat)
Noesira: [noesira.org](https://noesira.org), X [@Noesiraorg](https://x.com/Noesiraorg)
