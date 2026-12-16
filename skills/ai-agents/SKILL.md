---
name: ai-agents
description: Use when adding an LLM, assistant, or chatbot endpoint to a FastAPI service, or when building, integrating, or testing pydantic-ai agents — the Agent, system prompts, typed deps, tools, model registry, agent-as-FastAPI-dependency wiring, and agent test fixtures (TestModel, FunctionModel, ModelHTTPError / provider error mapping).
---

# AI Agent Patterns

Patterns for building pydantic-ai agents integrated into FastAPI services. An agent is a module like any other (`app/domains/<feature>/`) — only its internals (builder, tools, prompt, agent/tool schemas) are agent-specific.

> Requires Python 3.14+, pydantic-ai 2.41+, FastAPI.
> Examples use `app/` as the top-level package (the reference project's convention). Substitute your package name if different.

**Related**: `python-code-style`, `fastapi-service`, `python-testing`, `project-scaffolding`.

For generic FastAPI route/service patterns use `fastapi-service`. For database queries use `postgres-database`. For shared test infrastructure use `python-testing`.

## Module layout

An agent is a module like any other feature — its builder, tools, prompt, service, route, and schemas live together in one slice. Here, `catalog_assistant`:

```text
app/domains/catalog_assistant/
  routes.py            # thin route handler
  service.py           # runs the agent with assembled deps
  agents.py            # build_*_agent (builder) + get_*_agent (FastAPI dependency)
  prompts.py           # system prompt text
  schemas/             # grew to a subpackage — API contract vs agent/tool I/O
    __init__.py        # facade re-exporting both files
    schemas_api.py     # request/response (the HTTP contract)
    schemas_agent.py   # agent deps + tool input/output models
```

Model and provider wiring stays in `app/infrastructure/llms/`.

## Agent dependencies

Define agent dependencies as a frozen dataclass in `schemas/schemas_agent.py`. The agent receives these at runtime via `deps`:

```python
from dataclasses import dataclass

from app.domains.catalog.service import CatalogService


@dataclass(frozen=True, slots=True)
class CatalogAssistantDeps:
    catalog_service: CatalogService
```

- `frozen=True` — prevents field reassignment; referenced services and sessions are not made concurrency-safe
- `slots=True` — memory efficient
- Include only what the agent's tools need (services, config, session)

## Agent factory

`agents.py` holds two functions: the **builder** below (`build_catalog_assistant_agent`), which takes a ready `Model` so tests can pass `TestModel()`, and the **FastAPI dependency** (`get_catalog_assistant_agent`, further down). The builder:

```python
from fastapi_pagination import Params
from pydantic_ai import Agent, ModelSettings, RunContext
from pydantic_ai.models import Model

from app.domains.catalog_assistant.prompts import CATALOG_ASSISTANT_SYSTEM_PROMPT
from app.domains.catalog_assistant.schemas import (
    CatalogAssistantDeps,
    CatalogAssistantResponse,
    CatalogToolItem,
    CountCatalogItemsToolInput,
    ListCatalogItemsToolInput,
)


def build_catalog_assistant_agent(model: Model) -> Agent[CatalogAssistantDeps, CatalogAssistantResponse]:
    agent = Agent[CatalogAssistantDeps, CatalogAssistantResponse](
        model=model,
        output_type=CatalogAssistantResponse,
        deps_type=CatalogAssistantDeps,
        instructions=CATALOG_ASSISTANT_SYSTEM_PROMPT,
        retries=0,
        model_settings=ModelSettings(max_tokens=4096, thinking='low'),
    )

    @agent.tool(sequential=True)
    async def count_items(ctx: RunContext[CatalogAssistantDeps], payload: CountCatalogItemsToolInput) -> int:
        """Count catalog items matching the filters. Use for "how many" questions, totals, or counts."""
        return await ctx.deps.catalog_service.count_items(payload.filters)

    @agent.tool(sequential=True)
    async def list_items(
        ctx: RunContext[CatalogAssistantDeps], payload: ListCatalogItemsToolInput
    ) -> list[CatalogToolItem]:
        """List up to `limit` catalog items matching the filters. Use for examples, names, or lists."""
        items_page = await ctx.deps.catalog_service.list_items(
            payload.filters, pagination_params=Params(page=1, size=payload.limit)
        )
        return [CatalogToolItem.model_validate(item, from_attributes=True) for item in items_page.items]

    return agent
```

Key patterns:
- `Agent[Deps, Output]` — fully typed with dependency and output types
- Tools registered with `@agent.tool` inside the builder — each tool gets `RunContext[Deps]`, and its docstring is the tool description the LLM sees
- Tool inputs are Pydantic `BaseModel` subclasses — the LLM sees their JSON schema
- Tools call services from `ctx.deps`, never import globals
- Tools sharing one `AsyncSession` through a service must each use `sequential=True` so their operations do not overlap. Tools using independent, concurrency-safe resources can run in parallel.
- `retries=0` to fail fast; `retries` budgets tool-argument and output validation retries (never provider errors), and a retry hides a malformed call
- No `temperature` with `thinking`: depending on the model, pydantic-ai drops it or the provider rejects the request; keep `max_tokens` above a fixed thinking budget (`'low'` is 2,048 tokens on Claude models without adaptive thinking)

## Tool input schemas

Tool parameters are Pydantic models. The LLM sees them as function parameter schemas. They live in `schemas/schemas_agent.py` alongside the deps and tool-output models — kept apart from `schemas_api.py` (the HTTP request/response contract):

```python
from pydantic import BaseModel, Field

from app.domains.catalog.filters import CatalogFilter


class CountCatalogItemsToolInput(BaseModel):
    filters: CatalogFilter = Field(default_factory=CatalogFilter)


class ListCatalogItemsToolInput(BaseModel):
    filters: CatalogFilter = Field(default_factory=CatalogFilter)
    limit: int = Field(default=20, ge=1, le=100)
```

## System prompts

Keep system prompts in a separate `prompts.py` module. Write them as rules, not descriptions:

```python
CATALOG_ASSISTANT_SYSTEM_PROMPT = """
You are a read-only assistant for a service catalog API.

Rules:
- Stay within the catalog domain. If the question is unrelated, refuse politely.
- Answer concisely, from tool results only; if they return nothing relevant, say so.
- Sort with `order_by`: name or created_at; prefix `-` for descending.
""".strip()
```

Rules outperform descriptions ("Use X for Y" beats "You can use X"). Pass it as `instructions=`, not `system_prompt=`: system prompt parts are stored in the message history, so a run given `message_history` reuses the stored prompt and ignores the current one; instructions are sent every run.

## Model registry

A `type` alias mapping model names to fully constructed `Model` instances, built in `app/infrastructure/llms/llm_models.py` beside the provider wiring:

```python
from typing import Annotated

from fastapi import Depends
from pydantic_ai.models import Model
from pydantic_ai.models.bedrock import BedrockConverseModel
from pydantic_ai.models.openai import OpenAIResponsesModel
from pydantic_ai.providers.bedrock import BedrockProvider
from pydantic_ai.providers.openai import OpenAIProvider

from app.core.config import get_settings, Settings
from app.core.enums import AIModelName
from app.infrastructure.llms.provider_bedrock import get_bedrock_provider
from app.infrastructure.llms.provider_openai import get_openai_provider

type ModelRegistry = dict[AIModelName, Model]


def get_llm_models_registry(
    settings: Annotated[Settings, Depends(get_settings)],
    bedrock_provider: Annotated[BedrockProvider, Depends(get_bedrock_provider)],
    openai_provider: Annotated[OpenAIProvider, Depends(get_openai_provider)],
) -> ModelRegistry:
    return {
        AIModelName.SONNET_5_5: BedrockConverseModel(
            provider=bedrock_provider, model_name=settings.BEDROCK.model_sonnet_5_5
        ),
        AIModelName.GPT_6_1_SOL: OpenAIResponsesModel(
            provider=openai_provider, model_name=settings.OPENAI.gpt_6_1_sol_model_name
        ),
    }
```

Build OpenAI models with `OpenAIResponsesModel`, not `OpenAIChatModel`: Chat Completions rejects tools, output tools included, while GPT-5.4 or later reasons, and `TestModel` tests do not catch it.

Use `StrEnum` for model names — serializes cleanly in JSON. Name each member after the model it runs, never after a role (`primary`, `fallback`): the request and the logs then say which model did the job. Every agent shares the enum, so it lives in `app/core/enums.py`:

```python
from enum import StrEnum


class AIModelName(StrEnum):
    GPT_6_1_SOL = 'gpt-6.1-sol'
    SONNET_5_5 = 'sonnet-5.5'
```

## Agent as FastAPI dependency

The dependency sits in the same `agents.py` as the builder. It reads the request payload to select the model, then calls the builder:

```python
from typing import Annotated

from fastapi import Depends
from pydantic_ai import Agent

from app.domains.catalog_assistant.schemas import (
    CatalogAssistantDeps,
    CatalogAssistantRequest,
    CatalogAssistantResponse,
)
from app.infrastructure.llms.llm_models import get_llm_models_registry, ModelRegistry


def get_catalog_assistant_agent(
    payload: CatalogAssistantRequest,
    model_registry: Annotated[ModelRegistry, Depends(get_llm_models_registry)],
) -> Agent[CatalogAssistantDeps, CatalogAssistantResponse]:
    return build_catalog_assistant_agent(model_registry[payload.model])
```

## Agent service

A thin service that calls `agent.run()` with the assembled deps:

```python
from typing import Annotated

from fastapi import Depends
from pydantic_ai import Agent, UsageLimits

from app.domains.catalog.service import CatalogService
from app.domains.catalog_assistant.schemas import (
    CatalogAssistantDeps,
    CatalogAssistantRequest,
    CatalogAssistantResponse,
)

CATALOG_ASSISTANT_USAGE_LIMITS = UsageLimits(request_limit=5)


class CatalogAssistantService:
    def __init__(self, catalog_service: Annotated[CatalogService, Depends()]) -> None:
        self._catalog_service = catalog_service

    async def answer(
        self,
        payload: CatalogAssistantRequest,
        agent: Agent[CatalogAssistantDeps, CatalogAssistantResponse],
    ) -> CatalogAssistantResponse:
        deps = CatalogAssistantDeps(catalog_service=self._catalog_service)
        result = await agent.run(payload.question, deps=deps, usage_limits=CATALOG_ASSISTANT_USAGE_LIMITS)
        return result.output
```

`request_limit` caps model requests per run (library default 50); exceeding it raises `UsageLimitExceeded`, which is not a `ModelAPIError`, so register its own handler in `app/core/exception_handlers.py` beside the domain handlers and answer 503. With `retries=0`, one malformed tool call or output raises `UnexpectedModelBehavior`; add no handler for it — the client gets the built-in 500 and the cause goes to the log.

## Agent route

The route injects both service and agent, delegates to the service:

```python
from typing import Annotated

from fastapi import APIRouter, Depends
from pydantic_ai import Agent

from app.domains.catalog_assistant.agents import get_catalog_assistant_agent
from app.domains.catalog_assistant.schemas import (
    CatalogAssistantDeps,
    CatalogAssistantRequest,
    CatalogAssistantResponse,
)
from app.domains.catalog_assistant.service import CatalogAssistantService

router = APIRouter(tags=['Catalog Assistant'])


@router.post('/assistants/conversations')
async def create_response(
    payload: CatalogAssistantRequest,
    service: Annotated[CatalogAssistantService, Depends()],
    agent: Annotated[Agent[CatalogAssistantDeps, CatalogAssistantResponse], Depends(get_catalog_assistant_agent)],
) -> CatalogAssistantResponse:
    return await service.answer(payload, agent)
```

## Testing

See `references/testing.md` for the full test pattern: blocking real model requests, `TestModel` fixture, `FunctionModel` for deterministic responses, and `agent.override()` for per-test model swaps.

## Provider-specific behavior

See `references/providers.md` for provider-specific model settings (Bedrock caching) and provider error mapping tests (`ModelHTTPError`, `ModelAPIError` → HTTP status mapping). With a Bedrock model, a `botocore.exceptions.BotoCoreError` such as `NoCredentialsError` reaches the app unwrapped and needs its own handler.

## Red Flags — STOP

These mean the agent boundary is drifting. Stop and apply the named rule:

| About to… | Rule to apply |
|---|---|
| Import a service directly inside an agent tool | Agent dependencies — tools use `ctx.deps` only |
| Write a system prompt as "You can use..." | System prompts — write rules as "Use X for Y" |
| Set `retries > 0` on the agent | Agent factory — use `retries=0` so failures surface |
| Construct a provider (`BedrockProvider`, `OpenAIProvider`) inside the model registry | Model registry — inject providers from `infrastructure/llms/` |
| Let tests run without `ALLOW_MODEL_REQUESTS = False` | Testing — block real model requests globally |
| Resolve output tools in mocks by list index | Testing — resolve output tools by schema keys |

## Gotchas

- `sequential=True` serializes tool calls within one agent run; concurrent runs need separate sessions. It does not coordinate tasks started inside a tool.
- `ALLOW_MODEL_REQUESTS = False` must be in `pytest_configure` before any agent import
- Agent tools access services through `ctx.deps` only — never import at module level
- `agent.override()` is scoped to a `with` block; original model is restored automatically
- Provider-specific model settings (e.g., `BedrockModelSettings`) live in one `isinstance` branch per provider in the settings builder (`references/providers.md`)
