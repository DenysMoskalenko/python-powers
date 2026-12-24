# PostgreSQL Test Fixtures

Reference for testcontainers-backed database isolation. Load this when setting up Postgres fixtures, migration-backed test engines, or per-test rollback sessions.

Examples use `app/` as the top-level package — substitute your package name if different.

## Contents

- Session-scoped Postgres container
- Engine fixture with migrations
- Function-scoped session with rollback
- Startup migration disabling

## Session-scoped Postgres container

One container per test session. Alembic migrations run once:

```python
from collections.abc import Generator
import os

import pytest

# testcontainers 4.15+ path; the old testcontainers.postgres import raises DeprecationWarning
from testcontainers.community.postgres import PostgresContainer


@pytest.fixture(scope='session', autouse=True)
def _postgres_container() -> Generator[PostgresContainer]:
    with PostgresContainer(
        image='postgres:18-alpine',
        username='test',
        password='test',  # noqa: S106
        dbname='TestDB',
    ) as postgres:
        os.environ['DATABASE_HOST'] = postgres.get_container_host_ip()
        os.environ['DATABASE_PORT'] = str(postgres.get_exposed_port(5432))
        os.environ['DATABASE_USER'] = postgres.username
        os.environ['DATABASE_PASSWORD'] = postgres.password
        os.environ['DATABASE_NAME'] = postgres.dbname
        get_settings.cache_clear()
        async_engine.cache_clear()
        async_session_factory.cache_clear()
        yield postgres
```

Clear all `lru_cache`d functions after setting the test `DATABASE_*` variables so the app picks up the test database.

## Engine fixture with migrations

```python
from collections.abc import AsyncIterable

from alembic.command import downgrade, upgrade
from alembic.config import Config
from sqlalchemy.ext.asyncio import AsyncEngine, create_async_engine


@pytest.fixture(scope='session')
async def _engine(_postgres_container: PostgresContainer) -> AsyncIterable[AsyncEngine]:
    alembic_config = Config()
    alembic_config.set_main_option('script_location', 'migrations')

    engine = create_async_engine(get_settings().DATABASE.url.unicode_string())
    downgrade(alembic_config, 'base')
    upgrade(alembic_config, 'head')
    try:
        yield engine
    finally:
        downgrade(alembic_config, 'base')
        await engine.dispose()
```

Alembic runs through `migrations/env.py`, which opens its own synchronous connection, so the commands are called directly.

## Function-scoped session with rollback

Each test gets a session wrapped in a transaction that rolls back after the test:

```python
from collections.abc import AsyncIterable

from sqlalchemy.ext.asyncio import async_sessionmaker, AsyncSession

from tests.dependencies import temporary_override


@pytest.fixture(scope='function')
async def session(app: FastAPI, _engine: AsyncEngine) -> AsyncIterable[AsyncSession]:
    connection = await _engine.connect()
    trans = await connection.begin()

    session_factory = async_sessionmaker(
        bind=connection,
        autoflush=False,
        expire_on_commit=False,
        join_transaction_mode='create_savepoint',
    )
    session = session_factory()

    try:
        with temporary_override(app, get_session, lambda: session):
            yield session
    finally:
        await session.close()
        await trans.rollback()
        await connection.close()
```

The `session` fixture overrides `get_session` so the app uses the test session; keep its `autoflush` equal to the one in `async_session_factory`. After the test, the transaction rolls back and the database is clean. `temporary_override` (`tests/dependencies.py`, see `python-testing`) restores the previous override on exit, so a later test without `session` hits the sentinel instead of this closed session.

`join_transaction_mode='create_savepoint'` keeps the external transaction isolated even if application code calls `session.commit()`.

The override also skips the provider's rollback. After a request in which PostgreSQL itself rejects a write, call `await session.rollback()` before the next query, and `await session.commit()` before that request to keep earlier rows.

## Startup migration disabling

```python
def pytest_configure(config: pytest.Config) -> None:
    os.environ['MIGRATION_ON_STARTUP'] = 'False'
```

Disable startup migrations in tests — the engine fixture handles them.

## Gotchas

- Always include the `session` fixture in test signatures even if the test only calls HTTP; it installs the rollback-bound session override.
- Clear cached settings, engine, and session factory after writing the `DATABASE_*` variables.
- Keep Alembic migrations as the source of truth for test schema creation; do not call `Base.metadata.create_all()`.
