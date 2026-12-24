---
name: postgres-database
description: Use when writing SQLAlchemy 2.0 async models, service queries (CRUD, pagination, `fastapi-filter` filtering, sorting), or generating or debugging Alembic migrations (`migrations/env.py`, autogenerate) against PostgreSQL — `Mapped[]` columns, `ondelete`, `uuidv7` keys, testcontainers-based database isolation in tests, or diagnosing `MissingGreenlet`, `lazy='raise'` / `InvalidRequestError`, or N+1 query problems.
---

# PostgreSQL Database Patterns

SQLAlchemy 2.0 async patterns for PostgreSQL. Services own queries directly — no repository layer.

> Requires Python 3.14+, SQLAlchemy 2.0 (`sqlalchemy[asyncio]`; fastapi-filter needs it below 2.1), Alembic, PostgreSQL, testcontainers 4.15+, psycopg, `fastapi-filter[sqlalchemy]` 3.0+; FastAPI for session dependencies.
> Examples use `app/` as the top-level package. Substitute your package name if different.

**Related**: `python-code-style`, `python-testing`, `python-tooling`, `fastapi-service`, `project-scaffolding`.

For HTTP routes and Pydantic schemas use `fastapi-service`. For shared test fixtures and assertion patterns use `python-testing`.

## Setup

See `references/setup.md` for the `Base` / `DeclarativeBase` with Alembic naming convention, the `lru_cache`d async engine and session factory, and the `get_session` / `open_db_session` session providers.

### Models

Models live in `app/infrastructure/db/models/<entity>.py`. Naming: `<Entity>Model`.

```python
from datetime import date, datetime

from sqlalchemy import Date, DateTime, ForeignKey, func, Integer, String, UniqueConstraint
from sqlalchemy.orm import Mapped, mapped_column, relationship


class AuthorModel(Base):
    __tablename__ = 'authors'
    __table_args__ = (
        UniqueConstraint(
            'first_name', 'last_name', 'birthday',
            name='uq_authors_full_name_birthday',
            postgresql_nulls_not_distinct=True,
        ),
    )

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    first_name: Mapped[str] = mapped_column(String(64), index=True)
    last_name: Mapped[str] = mapped_column(String(64), index=True)
    description: Mapped[str] = mapped_column(String(512))
    birthday: Mapped[date | None] = mapped_column(Date)

    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
    )

    books: Mapped[list['BookModel']] = relationship(
        back_populates='author',
        cascade='all, delete-orphan',
        passive_deletes=True,
        lazy='raise',
    )
```

Key rules:
- `Mapped[]` for all columns — modern SQLAlchemy 2.0 style
- `DateTime(timezone=True)` with `server_default=func.now()` for timestamps — DB generates the value; a naive column hands back naive datetimes that cannot be compared with `datetime.now(UTC)`
- Explicit `String(N)` lengths matching schema `max_length`
- Under the naming convention (`references/setup.md`), name every `CheckConstraint` and multi-column unique or foreign key: it raises on the first and can repeat names on the others. Without it, name every constraint. PostgreSQL 15+ supports `postgresql_nulls_not_distinct=True` to treat missing birthdays as equal
- `TYPE_CHECKING` guard for forward references in relationships — a string target (`'BookModel'`) resolves only against model modules already imported, so the app imports them all at startup (`load_all_models()` from `app/infrastructure/db/models/__init__.py`, called in `create_app()` as well as in `migrations/env.py`)
- Every `relationship(...)` declares `lazy='raise'` — no implicit loading; see [Loading relationships](#loading-relationships)
- `passive_deletes=True` needs `ondelete='CASCADE'` on the child `ForeignKey` — services delete with Core `delete()`, which bypasses ORM cascades, so without the DB rule the delete raises `IntegrityError`

One-to-one example (Book ↔ Cover — each book has at most one cover):

```python
class BookModel(Base):
    __tablename__ = 'books'

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    title: Mapped[str] = mapped_column(String(256))
    author_id: Mapped[int] = mapped_column(Integer, ForeignKey('authors.id', ondelete='CASCADE'), index=True)

    author: Mapped['AuthorModel'] = relationship(back_populates='books', lazy='raise')
    cover: Mapped['CoverModel | None'] = relationship(back_populates='book', lazy='raise')


class CoverModel(Base):
    __tablename__ = 'covers'

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    book_id: Mapped[int] = mapped_column(Integer, ForeignKey('books.id', ondelete='CASCADE'), unique=True)
    image_url: Mapped[str] = mapped_column(String(512))

    book: Mapped['BookModel'] = relationship(
        back_populates='cover',
        lazy='raise',
    )
```

### Primary key choice

Integer surrogate keys (shown above) are the default — simple, small, fast. Choose a UUID primary key when identifiers must be generated outside Postgres (client-side, across services, pre-commit) or when they leak through public URLs and sequential IDs would expose internals.

When you do use a UUID, prefer UUIDv7 over v4 — v7 is time-ordered, so B-tree indexes stay efficient on insert:

```python
import uuid

from sqlalchemy import func, Uuid
from sqlalchemy.orm import Mapped, mapped_column


class AuthorModel(Base):
    __tablename__ = 'authors'

    id: Mapped[uuid.UUID] = mapped_column(Uuid, primary_key=True, server_default=func.uuidv7())
```

If your PostgreSQL exposes native `uuidv7()` (PG 18+; the `pg_uuidv7` extension names it `uuid_generate_v7()`), prefer generating it in the database via `server_default`; otherwise generate in Python with `uuid.uuid7()` (stdlib since Python 3.14).

## Usage

### Service Query Patterns

Services query through `AsyncSession` injected with `Depends(get_session, scope='function')`. See `references/service-queries.md` for the author read, create, update, and delete methods, including concurrent duplicate handling.

- Request-scoped write methods that receive `get_session` do not call `commit()` or `rollback()`
- `open_db_session()` or the caller-owned session defines the transaction boundary
- Do not wrap single-statement CRUD writes in `begin_nested()`. Reach for it only when you need partial rollback inside a larger transaction — bulk import that should continue past a per-row failure, or catching `IntegrityError` and keeping the outer transaction usable. For test isolation against accidental `session.commit()` calls, use `join_transaction_mode='create_savepoint'` in the test session fixture, not service-level savepoints.
- `insert(...).returning(Model)` — single query for insert+read. On an `insert` or `update`, load a relationship with `selectinload`, to-one included: `joinedload` there raises `MissingGreenlet`
- Wrap a write in `raise_on_duplicate()` (`references/service-queries.md`) when any duplicate key should produce a domain conflict; a pre-check alone answers 500 when two requests race. Other integrity errors propagate. Keep database exceptions out of HTTP handlers.
- Domain exceptions (`NotFoundError`) — never `HTTPException` in services

### Loading relationships

**No hidden loads.** Every relationship attribute the service or response touches must be loaded explicitly in the query that fetches the parent, via `.options(joinedload(...))` or `.options(selectinload(...))`. Lazy loading is forbidden — all `relationship(...)` declarations set `lazy='raise'` so a missed eager-load fails at the call site with `InvalidRequestError` (`ValidationError` inside a response model) instead of leaking N+1 queries.

**`selectinload` is the default.** Use `joinedload` only where related rows can't multiply: a one-to-one, or a many-to-one you fetch for a single parent. The two damage cases are `joinedload` on a collection (duplicates parent rows, wraps `LIMIT` in a subquery) and `joinedload` on a many-to-one across a list (re-transmits each shared parent's columns on every child row — `O(rows × parent_width)`, over an order of magnitude slower with wide, shared parents).

| Relationship | get-by-id (one parent) | list / paginated |
|---|---|---|
| one-to-one | `joinedload` | `joinedload` |
| many-to-one | `joinedload` | `selectinload` |
| one-to-many / many-to-many | `selectinload` | `selectinload` |

> Matches SQLAlchemy's guidance that `joinedload` is the general-purpose strategy for many-to-one — with one carve-out: lists use `selectinload` to dodge the wide-shared-parent transfer blow-up.

**`joinedload` — to-one on a single-object fetch** (one round-trip via LEFT OUTER JOIN, one joined row per parent):

```python
from sqlalchemy import select
from sqlalchemy.orm import joinedload


async def get_book_by_id(self, book_id: int) -> Book:
    query = (
        select(BookModel)
        .options(joinedload(BookModel.author))
        .filter(BookModel.id == book_id)
    )
    book = await self._session.scalar(query)
    if book is None:
        raise NotFoundError(f'Book(id={book_id}) not found')
    return Book.model_validate(book)
```

**`selectinload` — collections, and a many-to-one on a list** (parent SELECT + one `WHERE id IN (...)` SELECT per relationship; no row duplication, dedupes shared parents):

```python
from sqlalchemy.orm import selectinload


async def list_books(self, book_filter: BookFilter, pagination_params: Params) -> Page[Book]:
    query = (
        select(BookModel)
        .options(selectinload(BookModel.author))  # many-to-one on a list — selectinload (dedupes shared parents)
        .options(selectinload(BookModel.tags))    # M2M — selectinload
    )
    query = book_filter.sort(book_filter.filter(query)).order_by(BookModel.id)
    return await apaginate(
        self._session, query, params=pagination_params,
        transformer=lambda books: self.BOOK_LIST_ADAPTER.validate_python(books, from_attributes=True),
    )
```

Explicit joins can repeat parent entities even with `selectinload`. For relationship-existence filters, prefer `.any()` / `.has()` (`EXISTS`). For an intentional join, use `.unique()` when the result needs distinct parent entities.

### Pagination

Use `fastapi_pagination` with a `TypeAdapter` transformer:

```python
from fastapi_pagination import Page, Params
from fastapi_pagination.ext.sqlalchemy import apaginate
from pydantic import TypeAdapter


async def list_authors(self, author_filter: AuthorFilter, pagination_params: Params) -> Page[Author]:
    query = author_filter.filter(select(AuthorModel))
    query = author_filter.sort(query).order_by(AuthorModel.id)
    return await apaginate(
        self._session, query, params=pagination_params,
        transformer=lambda authors: self.AUTHOR_LIST_ADAPTER.validate_python(authors, from_attributes=True),
    )
```

The transformer validates ORM objects into Pydantic models — outside a `Page[Author]` route nothing else does.

Paginated queries need a unique ordering: default to the primary key, or append it as a tie-breaker after the requested sorting. This stabilizes ordering for unchanged data; concurrent writes can still shift offset-based pages.

Result-level `.unique()` does not remove duplicate SQL rows before `LIMIT` / `OFFSET`. Make the query return one row per parent before paginating so page sizes and totals remain correct.

### List filters

A list endpoint declares one `fastapi-filter` class in the module's `filters.py`. `BaseFilter` (`app/infrastructure/db/filters.py`, code in `references/setup.md`) rejects sorting outside `allowed_order_by_fields` and escapes `search`:

```python
class AuthorFilter(BaseFilter):
    id__in: list[int] | None = None
    search: str | None = Field(default=None, min_length=1, max_length=64)
    created_at__gte: AwareDatetime | None = None
    created_at__lte: AwareDatetime | None = None
    order_by: list[str] | None = Field(default=['-created_at'])

    class Constants(BaseFilter.Constants):
        model = AuthorModel
        search_model_fields = ['first_name', 'last_name']  # noqa: RUF012
        allowed_order_by_fields = ('first_name', 'last_name', 'created_at', 'updated_at')
```

- Fields are `<column>` or `<column>__<operator>` (`neq`, `gt`, `gte`, `lt`, `lte`, `in`, `not_in`, `isnull`)
- `search` runs `ILIKE '%value%'` on each of `search_model_fields`. No `__like` / `__ilike` fields: a value without `%` raises a `DeprecationWarning`
- A condition the operators cannot express (a full-name match) comes from its own route parameter, not a filter field, between `filter()` and `sort()`: `query.filter(full_name.icontains(name, autoescape=True))`

Both timestamp bounds include the supplied instant. Require timezone-aware values in the filter so the comparison is independent of the database session’s time zone.

### Migrations

Always generate with Alembic autogenerate:

```bash
make migration MSG="add authors"
```

Never hand-write migration files. Ensure `migrations/env.py` imports all models so metadata is complete. Read the URL from `DatabaseSettings()` there, not `get_settings()`, so a migration job needs only database secrets; never put it in the Alembic `Config`, where a `%` from a percent-encoded password raises `invalid interpolation syntax` and the error prints the URL. Always review the generated `upgrade()` and `downgrade()` operations before applying them; correct renames, operation ordering, and required data changes as needed.

## Testing

See `references/testing.md` for testcontainers-backed database isolation: session-scoped Postgres container,
migration-backed engine fixture, function-scoped rollback session, and startup-migration disabling.
Import the container as `from testcontainers.community.postgres import PostgresContainer`; the old
`testcontainers.postgres` path raises a `DeprecationWarning`, which fails a suite run with `filterwarnings = ["error"]`.

## Red Flags — STOP

These mean the database boundary is drifting. Stop and apply the named rule:

| About to… | Rule to apply |
|---|---|
| Add `Column(...)` instead of `Mapped[]` / `mapped_column()` | Models — use SQLAlchemy 2.0 style |
| Leave `String` length implicit | Models — match schema `max_length` with explicit `String(N)` |
| Declare `relationship(...)` without `lazy='raise'` | Loading relationships — every relationship is opt-in per query; no implicit loads |
| Touch a relationship attribute that the originating query did not eager-load | Loading relationships — add `.options(joinedload(...))` (to-one on a single fetch) or `.options(selectinload(...))` (collections, or a many-to-one on a list) to the query, do not work around the error |
| Use `joinedload` on a collection, or on a many-to-one in a list / paginated query | Loading relationships — use `selectinload`; `joinedload` is only for one-to-one, or a to-one on a single-object fetch |
| Add `.unique()` without checking why rows repeat | Loading relationships — inspect the query first; `selectinload` does not prevent duplication from explicit joins |
| Soften `lazy='raise'` to `'select'` / `'raise_on_sql'` to make an error go away | Loading relationships — the rule stands; fix the originating query, do not weaken the model |
| Hand-write a migration without autogenerate | Migrations — run `make migration MSG="..."` first |
| Add a repository layer between services and SQLAlchemy | Usage — services own queries directly |
| Paginate with manual `limit` / `offset` math | Pagination — use `apaginate()` with a transformer |
| Use `==` for requested case-insensitive text search | List filters — use `search` or `icontains` |
| Hand-write `_apply_filters` or a `sort_by` / `sort_order` schema | List filters — declare a `BaseFilter` subclass |
| Move request-scoped `commit()` / `rollback()` from the session provider into CRUD service methods | Setup — keep request transaction ownership in `open_db_session()`; see `references/setup.md` |
| Wrap a single-statement CRUD write in `begin_nested()` / SAVEPOINT for "safety" or "test rollback" | Service Query Patterns — `begin_nested()` is for partial rollback inside a larger transaction; for test isolation use `join_transaction_mode='create_savepoint'` in the fixture |
| Replace Postgres tests with SQLite or mocks | Testing — use testcontainers; see `references/testing.md` |

## Gotchas

- Always include `session` fixture in test signatures even if the test doesn't query the DB directly — it sets up transaction rollback
- `get_settings().DATABASE.url` returns a `PostgresDsn` holding the raw password — call `.unicode_string()` when a plain string is needed, and never log it
- `expire_on_commit=False` on the session factory prevents attribute-expiration errors after commit
