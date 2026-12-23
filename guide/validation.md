# Validation

Request validation with `@galaxy-stack/orbit-validation` using Zod schemas (validation pipes are also re-exported from `@galaxy-stack/orbit-core`).

## ValidationPipe

`ValidationPipe` and `ZodValidationPipe` run through `@UsePipes(...)` on a controller/method, inline on a parameter (`@Query('page', new DefaultValuePipe('1'), ParseIntPipe)`), or globally via `APP_PIPE` / `app.useGlobalPipes(...)`:

```typescript
import { Controller, Post, Body, UsePipes } from '@galaxy-stack/orbit-core';
import { ValidationPipe, createZodDto } from '@galaxy-stack/orbit-validation';
import { z } from 'zod';

const createUserSchema = z.object({
  name: z.string().min(2).max(50),
  email: z.string().email(),
  age: z.number().int().min(18).optional(),
});

export class CreateUserDto extends createZodDto(createUserSchema) {}

@Controller('users')
@UsePipes(new ValidationPipe({ schema: createUserSchema, transform: true, scope: 'body' }))
export class UsersController {
  @Post()
  createUser(@Body() data: CreateUserDto) {
    return this.usersService.create(data);
  }
}
```

`@UsePipes()` runs the pipe for **every** parameter of the method; `ValidationPipe`/`ZodValidationPipe` accept `scope` (`'body' | 'query' | 'param' | 'custom'` or an array) to restrict which argument kinds get validated — handy when a handler mixes `@Param('id')` and `@Body()`. `ValidationPipeOptions`: `schema?`, `scope?`, `transform?` (default `true`, returns parsed data), `disableErrorMessages?`, `exceptionFactory?: (errors: string[]) => any`. `whitelist`, `forbidNonWhitelisted` and `errorHttpStatusCode` are accepted for NestJS parity but are not enforced; failures always throw `BadRequestException` (400) unless `exceptionFactory` returns another error.

> **DTO class form:** `ValidationPipe` falls back to `metadata.metatype.schema` when `options.schema` is absent. The router populates `metatype` from `design:paramtypes`, so annotating the parameter with a `createZodDto()` class (`@Body() data: CreateUserDto`) validates it without `options.schema`. Make sure `emitDecoratorMetadata` is enabled and the DTO class is imported as a value (not `import type`), otherwise `metatype` is `Object` and nothing validates.

## Zod Schema Validation

`ZodValidationPipe(schema, scope?)` validates a single value:

```typescript
import { z } from 'zod';
import { Controller, Post, Body, UsePipes } from '@galaxy-stack/orbit-core';
import { ZodValidationPipe } from '@galaxy-stack/orbit-validation';

const createUserSchema = z.object({
  name: z.string().min(2).max(50),
  email: z.string().email(),
  age: z.number().int().min(18).optional(),
  role: z.enum(['user', 'admin']).default('user'),
});

type CreateUserDto = z.infer<typeof createUserSchema>;

@Controller('users')
export class UsersController {
  @Post()
  @UsePipes(new ZodValidationPipe(createUserSchema, 'body'))
  createUser(@Body() data: CreateUserDto) {
    return this.usersService.create(data);
  }
}
```

`ZodValidationPipe` checks `value === undefined` (leaves it alone) and otherwise runs `schema.safeParse(value)`, returning `result.data`. Use it inline when you want to validate one parameter only:

```typescript
@Post()
createUser(@Body('address', new ZodValidationPipe(addressSchema)) address: Address) {
  return address;
}
```

### Decorator Shorthand (NestJS v12)

Parameter decorators accept pipes directly, in the same shapes as NestJS v12:

```typescript
@Post()
create(
  @Body(new ZodValidationPipe(createUserSchema)) body: CreateUserDto,
  @Body('address', new ZodValidationPipe(addressSchema)) address: Address,
  @Query('page', new DefaultValuePipe('1'), ParseIntPipe) page: number,
) {}

// Options object: pipes + a schema carried in parameter metadata
@Post('typed')
createTyped(@Body({ pipes: [], schema: createUserSchema }) body: CreateUserDto) {}
```

The first argument is normalized like NestJS: an **options object** (`{ pipes?, schema? }`) is treated as options; a **string** (or `undefined`/`null`) is the field name/data; a **pipe class or instance** is treated as a pipe. `@Body(pipe, ...pipes)`, `@Query(pipe)`, `@Param(pipe)`, `@Headers(pipe)`, `@UploadedFile(pipe)` / `@UploadedFiles(pipe)` and `createParamDecorator` follow the same rules. The `schema` option (any Standard Schema / Zod-like object with `safeParse`) is stored as `ParamMetadata.schema`: when no explicit pipe is attached to the parameter, Orbit runs it through `ValidationPipe` automatically (invalid input → 400); when a pipe is attached, that pipe receives `metadata.schema` and owns validation (no double validation), and explicit `options.schema` on the pipe still wins over the decorator schema. `@Res({ passthrough: true })` remains supported alongside `@Res()` — both inject the `OrbitResponse` helper; returning a value serializes it and merges buffered headers, returning `undefined` sends the buffered response (see [@Res()](/api/param-decorators#res-response)).

You can still write the explicit `(data, ...pipes)` form (`@Body(undefined, pipe)` or `@Body('address', pipe)`), and `@UsePipes` remains the way to validate every parameter of a handler.

## Global Validation

```typescript
import { Module, APP_PIPE } from '@galaxy-stack/orbit-core';
import { ValidationPipe } from '@galaxy-stack/orbit-validation';

@Module({
  providers: [
    { provide: APP_PIPE, useValue: new ValidationPipe({ scope: 'body' }) },
  ],
})
export class AppModule {}

// Or imperatively:
const app = await BunFactory.create(AppModule);
app.useGlobalPipes(new ValidationPipe({ scope: 'body' }));
```

Global pipes run before controller, method and inline pipes for every handler.

## Transform Decorators

`Transform(fn, options?)` takes the transform **positionally** (not an object `({ value })`), alongside helpers `Trim`, `ToLowerCase`, `ToUpperCase`, `ToInt`, `ToFloat`, `ToBoolean`, `ToDate`, `ToArray`, `DefaultValue` (`ToNumber` lives in `orbit-core`/`orbit-common`, not `orbit-validation`):

```typescript
import { Transform, Trim, ToLowerCase, ToInt } from '@galaxy-stack/orbit-validation';

class SearchDto {
  @Trim()
  @ToLowerCase()
  query: string;

  @ToInt()
  page: number;

  @Transform((value) => String(value).split(','))
  tags: string[];
}
```

The decorators only record `TRANSFORM_METADATA`; call `applyTransforms(instance)` (or a pipe/hook of yours) to run them on an instance. `ValidationPipe` does not apply these property transforms automatically.

## Custom Validators

```typescript
const passwordSchema = z.string()
  .min(8)
  .regex(/[A-Z]/, 'Must contain uppercase')
  .regex(/[a-z]/, 'Must contain lowercase')
  .regex(/[0-9]/, 'Must contain number');

const registrationSchema = z.object({
  email: z.string().email(),
  password: passwordSchema,
  confirmPassword: z.string(),
}).refine(data => data.password === data.confirmPassword, {
  message: 'Passwords must match',
  path: ['confirmPassword'],
});

@UsePipes(new ZodValidationPipe(registrationSchema, 'body'))
@Post('register')
register(@Body() data: z.infer<typeof registrationSchema>) {
  return this.usersService.register(data);
}
```

## Error Response

On failure `ValidationPipe` throws `BadRequestException` (400) with a message joining `path: message` entries (`ZodValidationPipe` prefixes the message with `Validation failed: `):

```json
{
  "statusCode": 400,
  "message": "email: Invalid email; age: Must be at least 18"
}
```

The default pipeline serializes an `HttpException` as `{ statusCode, message }` — `exception.getResponse()`/`toJSON()` also carries `error` (e.g. `"Bad Request"`), which a custom exception filter can include; without a filter the response has only `statusCode` and `message`.

**Zod 4 and Zod 3:** `ValidationPipe` and `ZodValidationPipe` work with both Zod 4 (current, `^4.6.6`) and Zod 3 (`^3.x`). Error extraction reads `error.issues` and falls back to the legacy `error.errors`; `schema.safeParse` is the only schema API used, so Zod 4 schemas (including `z.object`, transforms, refinements and `z.infer` types) validate without changes. `@galaxy-stack/orbit-validation` declares `zod` as an optional peer supporting `^3.0.0 || ^4.6.6` — install whichever major your project uses. Customize failures via `exceptionFactory: (errors: string[]) => new MyException(errors)` on `ValidationPipe`.

## Other Built-in Pipes

Core/common export `ParseIntPipe`, `ParseFloatPipe`, `ParseBoolPipe`, `ParseArrayPipe`, `ParseUUIDPipe`, `ParseEnumPipe`, `DefaultValuePipe`, `TrimPipe` — import from `@galaxy-stack/orbit-core` or `@galaxy-stack/orbit-common`. `ValidationPipe`, `ZodValidationPipe`, `createZodDto` are exported from `@galaxy-stack/orbit-validation` and re-exported from `@galaxy-stack/orbit-core`.

See [Pipes](/guide/pipes) for pipe execution order and [@galaxy-stack/orbit-validation](/packages/validation).
