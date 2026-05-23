# Enterprise Naming Conventions

## Repository Prefix

Use `PFIN` as the enterprise system prefix for production management assets.

## Application Namespaces

Use PascalCase .NET namespaces:

```text
PFIN.ProductionManagement.<Layer>
```

Examples:

- `PFIN.ProductionManagement.Api`
- `PFIN.ProductionManagement.Application`
- `PFIN.ProductionManagement.Domain`
- `PFIN.ProductionManagement.Infrastructure`
- `PFIN.ProductionManagement.Contracts`
- `PFIN.ProductionManagement.Observability`

## Python Packages

Use lowercase package names with underscores:

```text
pfin_etl
```

## Environment Variables

Use uppercase variables with the `PFIN_` prefix:

```text
PFIN_<MODULE>_<SETTING>
```

For ASP.NET Core hierarchical settings, use double underscores:

```text
PFIN_AUDIT__ENABLED
PFIN_LOGGING__LEVEL
```

## Database Objects

Use lowercase SQL Server schema names and descriptive object names.

Recommended schemas:

- `core`
- `manufacturing`
- `integration`
- `audit`
- `reporting`

## Deployment Assets

Use lowercase, hyphen-separated names for container and deployment resources:

```text
pfin-backend-api
pfin-frontend-web
pfin-etl-worker
pfin-sqlserver
```

