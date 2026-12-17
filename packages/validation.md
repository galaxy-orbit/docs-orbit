# @galaxy-stack/orbit-validation

Request validation using Zod schemas with transform decorators.

## Installation

```bash
bun add @galaxy-stack/orbit-validation
```

## ValidationPipe

`ValidationPipe` validates a value against a Zod schema — supplied as `options.schema` or read from `metadata.metatype.schema` (set by `createZodDto()`). Attach it with `@UsePipes(...)` (controller/method) or inline on a parameter; use `scope` when using `@UsePipes` so only the intended argument kind is validated:

```typescript
import { Controller, Post, UsePipes } from '@galaxy-stack/orbit-core';
import { ValidationPipe, createZodDto } from '@galaxy-stack/orbit-validation';
import { z } from 'zod';

const createUserSchema = z.object({
  name: z.string().min(2).max(50),
  email: z.string().email(),
});

export class CreateUserDto extends createZodDto(createUserSchema) {}

@Controller('users')
@UsePipes(new ValidationPipe({ scope: 'body' }))
export class UsersController {
  @Post()
  create(@Body() data: CreateUserDto) {
    return { data };
  }
}
```

`ValidationPipeOptions`: `schema?`, `scope?: ValidationScope | ValidationScope[]` (`'body' | 'query' | 'param' | 'custom'`), `transform?` (default `true`, returns `result.data`), `whitelist?`, `forbidNonWhitelisted?`, `disableErrorMessages?`, `errorHttpStatusCode?`, `exceptionFactory?` (`(errors: string[]) => any`). Validation failures throw `BadRequestException` (400). Falsy values (`undefined`, `null`, `''`, `0`) skip validation when no schema is supplied and return unchanged.

### Scope

A controller/method pipe runs for every parameter; `scope` filters by argument kind:

```typescript
// validates only the body, leaves @Param / @Query untouched
@UsePipes(new ValidationPipe({ schema: createUserSchema, scope: 'body' }))
@Post()
create(@Body() body: any, @Query('dryRun') dryRun?: string) {}

// validate body and query
@UsePipes(new ZodValidationPipe(schema, ['body', 'query']))
```

### Zod DTOs

`createZodDto(schema)` returns a class with a static `schema` property used by `ValidationPipe`; the class constructor also parses the passed data. Annotate the parameter with the DTO class (`@Body() dto: CreateUserDto`) so the core router passes its `metatype` to the pipe — that is how `{ scope: 'body' }` picks the schema without an explicit `options.schema`.

```typescript
const createUserSchema = z.object({
  name: z.string().min(2).max(50),
  email: z.string().email(),
  age: z.number().int().positive().optional(),
});

export class CreateUserDto extends createZodDto(createUserSchema) {}
```

## ZodValidationPipe

Validate a single parameter directly with a schema — either inline on the parameter or with `@UsePipes`:

```typescript
import { Body, Controller, Post, UsePipes } from '@galaxy-stack/orbit-core';
import { ZodValidationPipe } from '@galaxy-stack/orbit-validation';

const createUserSchema = z.object({ name: z.string().min(2) });
type CreateUserDto = z.infer<typeof createUserSchema>;

@Controller('users')
export class UsersController {
  @Post()
  @UsePipes(new ZodValidationPipe(createUserSchema, 'body'))
  create(@Body() data: CreateUserDto) {
    return this.usersService.create(data);
  }
}
```

`ZodValidationPipe(schema, scope?)` calls `schema.safeParse(value)`, throws `BadRequestException` with formatted `path: message` entries on failure, and returns `result.data`. With `@UsePipes`, pass a scope (`new ZodValidationPipe(schema, 'body')`) so non-body parameters are skipped; to validate one field inline use `@Body('field', new ZodValidationPipe(fieldSchema))` (parameter decorators take `(data?, ...pipes)`, so a pipe-only `@Body(new Pipe())` is not supported). `undefined` values pass through unchanged.

## Transform Decorators

Applied to DTO properties; run them with `applyTransforms(instance)`:

```typescript
import { Trim, ToLowerCase, ToInt, Transform, applyTransforms } from '@galaxy-stack/orbit-validation';

class SearchDto {
  @Trim()
  @ToLowerCase()
  query!: string;

  @ToInt()
  page!: number;

  @ToInt()
  limit!: number;

  @Transform((value) => String(value).split(','))
  tags!: string[];
}

const dto = applyTransforms(Object.assign(new SearchDto(), rawQuery));
```

Available decorators: `ToInt`, `ToFloat`, `ToBoolean`, `ToDate`, `ToLowerCase`, `ToUpperCase`, `Trim`, `ToArray`, `DefaultValue(value)`. `Transform(fn, options?)` takes `(value, obj) => any` as a positional function, not a `{ value }` object. (`ToNumber` is exported from `@galaxy-stack/orbit-core` / `@galaxy-stack/orbit-common`, not from `orbit-validation`.)

## Built-in Pipes

The Nest-style parse pipes live in `@galaxy-stack/orbit-core` (re-exported from `@galaxy-stack/orbit-common`). Use them per-parameter (requires core router support for `ParamMetadata.pipes`) or via `@UsePipes`; `@UsePipes` with a single `@Query`/`@Param` parameter is the portable form:

```typescript
import { ParseIntPipe, ParseBoolPipe, DefaultValuePipe } from '@galaxy-stack/orbit-core';

@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {
  return this.service.findById(id);
}

@Get()
findAll(
  @Query('active', new DefaultValuePipe(true), ParseBoolPipe) active: boolean,
) {
  return this.service.findAll({ active });
}
```

Other built-in pipes: `ParseFloatPipe`, `ParseArrayPipe(separator?)`, `TrimPipe`, `ParseUUIDPipe(version?)`, `ParseEnumPipe(enum)`. They throw `BadRequestException` (400) on invalid input. When used with `@UsePipes`, they run for every parameter — prefer parameter-level pipes for per-field parsing, and `@UsePipes` with `scope` on validation pipes when a handler has mixed argument kinds.

## Custom Error Messages

Messages come from the Zod schema itself:

```typescript
const schema = z.object({
  email: z.string().email({ message: 'Please provide a valid email' }),
  password: z.string().min(8, { message: 'Password must be at least 8 characters' }),
});
```

## Exports

```typescript
export {
  ValidationPipe,
  ZodValidationPipe,
  createZodDto,
  Transform,
  ToInt,
  ToFloat,
  ToBoolean,
  ToDate,
  ToLowerCase,
  ToUpperCase,
  Trim,
  ToArray,
  DefaultValue,
  applyTransforms,
  TRANSFORM_METADATA,
  type ValidationScope,
  type ValidationPipeOptions,
  type ZodSchema,
};
```
