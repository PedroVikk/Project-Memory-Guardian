# BACKEND PROFILE — nest-enterprise

> NestJS in enterprise mode. Module-per-context, strict DI, full observability.

---

## API ARCHITECTURE
- One Nest module per bounded context.
- Controller → Service → Repository chain.
- Modules expose providers via index; no deep imports.
- Public surface versioned (`/v1`).

## SERVICES
- `@Injectable()` everything; never `new ServiceX()`.
- Use case classes when service grows complex.

## REPOSITORIES
- Custom repository classes; not raw `Repository<T>` injected to services.
- All queries typed; no raw SQL outside repository layer.

## SECURITY
- `@UseGuards()` for authn + authz.
- DTO validation via `class-validator` + `ValidationPipe` (whitelist + forbidNonWhitelisted).
- Helmet, CORS, rate-limit at app bootstrap.
- Secrets via `ConfigService`, validated with Joi/Zod schema.

## DTO RULES
- Request DTO + Response DTO per endpoint.
- Mapper layer (entity ↔ DTO).
- Swagger / OpenAPI generated from DTOs (`@ApiProperty()`).

## EVENT SYSTEMS
- Nest `EventEmitter2` for in-process events.
- BullMQ / Kafka for cross-process.
- All handlers idempotent and retried with backoff.

## OBSERVABILITY
- Nest interceptors for logging + tracing.
- OpenTelemetry SDK wired.
- Health checks via `@nestjs/terminus`.
- Per-endpoint metrics.

## ANTI-PATTERNS
- Circular module imports.
- Cross-module direct provider use without re-export.
- Business logic in guards or pipes.
- Repositories returning ORM entities outside the module.
- `forwardRef` used to paper over poor boundaries.
