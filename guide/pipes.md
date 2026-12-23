# Pipes

Pipes transform and validate input data before it reaches the route handler.

## How Orbit Runs Pipes

`@UsePipes(...pipes)` attaches pipes to a controller or method. For every parameter of a matching handler, Orbit runs the pipes in this order:

1. Global pipes: `APP_PIPE` providers, then `app.useGlobalPipes(...)` instances
2. Controller pipes (`@UsePipes` on the class)
3. Method pipes (`@UsePipes` on the handler)
4. Inline parameter pipes (`@Param('id', ParseIntPipe)`, `@Query('page', new DefaultValuePipe('1'), ParseIntPipe)`)

Each pipe receives `(value, { type, data, metatype? })`; async `transform` is awaited. Because `@UsePipes` runs for **every** parameter, scope validation pipes (`scope: 'body' | 'query' | 'param' | 'custom'` or an array) when a handler mixes kinds.

```typescript
import { Controller, Get, Post, Param, Query, Body, UsePipes, ParseIntPipe, DefaultValuePipe } from '@galaxy-stack/orbit-core';
import { ZodValidationPipe } from '@galaxy-stack/orbit-validation';

@Controller('users')
export class UserController {
  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return { id };
  }

  @Get()
  @UsePipes(new DefaultValuePipe('1'), ParseIntPipe)
  findAll(@Query('page') page: number) {
    return { page };
  }

  @Post()
  @UsePipes(new ZodValidationPipe(CreateUserSchema, 'body'))
  create(@Body() body: CreateUserDto) {
    return this.usersService.create(body);
  }
}
```

## Built-in Pipes

`ParseIntPipe`, `ParseFloatPipe`, `ParseBoolPipe`, `ParseArrayPipe`, `DefaultValuePipe`, `TrimPipe`, `ParseUUIDPipe` and `ParseEnumPipe` are exported from `@galaxy-stack/orbit-core` and `@galaxy-stack/orbit-common`. Invalid values throw `BadRequestException` (400).

```typescript
@Get()
findAll(
  @Query('page', new DefaultValuePipe('1'), ParseIntPipe) page: number,
  @Query('active', ParseBoolPipe) active: boolean,
  @Query('ids', ParseArrayPipe) ids: string[],
) {
  return { page, active, ids };
}
```

- `DefaultValuePipe(defaultValue)` replaces `undefined`/`null` with a default
- `ParseArrayPipe(separator = ',')` splits strings into trimmed arrays
- `ParseEnumPipe(enumObject)` checks the value is a member of the enum
- `ParseUUIDPipe(version?)` validates UUID (optionally a specific version)
- `ParseBoolPipe` accepts `'true' | 'false'` (and boolean values)
- `TrimPipe` trims strings

Inline pipes accept classes or instances: `@Param('id', ParseIntPipe)`, `@Query('page', new DefaultValuePipe('1'), ParseIntPipe)`. NestJS v12 shorthand is supported too: `@Query(ParseIntPipe)` (no field name), `@Body(new ZodValidationPipe(schema))`, and `@Body({ pipes: [...], schema })` — see [Decorator shorthand](/guide/validation#decorator-shorthand-nestjs-v12) and [Parameter Decorators](/api/param-decorators#inline-pipes).

## Validation Pipe with Zod

```typescript
import { z } from 'zod';
import { Controller, Post, Body, UsePipes } from '@galaxy-stack/orbit-core';
import { ZodValidationPipe } from '@galaxy-stack/orbit-validation';

const CreateUserSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email(),
  age: z.number().min(18).optional(),
});

type CreateUserDto = z.infer<typeof CreateUserSchema>;

@Controller('users')
export class UserController {
  @Post()
  @UsePipes(new ZodValidationPipe(CreateUserSchema, 'body'))
  create(@Body() dto: CreateUserDto) {
    return dto;
  }
}
```

`ZodValidationPipe(schema, scope?)` parses one value with `schema.safeParse` and throws `BadRequestException` with `path: message` entries on failure. `ValidationPipe({ schema, scope, transform, ... })` is the options-object variant (see [Validation](/guide/validation)). The schema can also live as a static `schema` on a `createZodDto()` class — that class-form relies on the router passing the parameter `metatype` to pipes, so until that is wired, pass `options.schema` explicitly.

## Custom Pipes

```typescript
import { Injectable, BadRequestException, type PipeTransform, type ArgumentMetadata } from '@galaxy-stack/orbit-core';

@Injectable()
export class CustomUuidPipe implements PipeTransform<string, string> {
  transform(value: string, metadata: ArgumentMetadata): string {
    if (metadata.type !== 'param') return value;
    const uuidRegex = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;

    if (!uuidRegex.test(value)) {
      throw new BadRequestException('Invalid UUID format');
    }

    return value;
  }
}

// Usage
@Get(':id')
findOne(@Param('id', CustomUuidPipe) id: string) {
  return { id };
}
```

## Async Pipes

`transform` may return a Promise; the pipeline awaits each pipe:

```typescript
@Injectable()
export class UserExistsPipe implements PipeTransform {
  constructor(private userService: UserService) {}

  async transform(value: string, metadata: ArgumentMetadata): Promise<User> {
    if (metadata.type !== 'param') return value as any;
    const user = await this.userService.findOne(value);

    if (!user) {
      throw new NotFoundException(`User ${value} not found`);
    }

    return user;
  }
}

@Get(':id')
findOne(@Param('id', UserExistsPipe) user: User) {
  return user;
}
```

## Global Pipes

Two NestJS-compatible ways:

```typescript
// 1. APP_PIPE provider (collected from all modules; class/useValue/useFactory/useExisting)
import { Module, APP_PIPE } from '@galaxy-stack/orbit-core';

@Module({
  providers: [
    { provide: APP_PIPE, useValue: new ValidationPipe({ scope: 'body' }) },
  ],
})
export class AppModule {}

// 2. Imperative, on the application
const app = await BunFactory.create(AppModule);
app.useGlobalPipes(new ValidationPipe({ scope: 'body' }));
await app.listen(3000);
```

Global pipes run before controller/method/inline pipes and are resolved through DI per request. `app.getGlobalEnhancers()` exposes the registered tokens/instances.

## Pipe Context

`ArgumentMetadata`: `{ type: 'body' | 'query' | 'param' | 'custom', data?: string, metatype?: Type }`. The router supplies `type`, `data` and `metatype` (captured from `design:paramtypes` at decoration time), which is how `ValidationPipe` finds a DTO class's static `schema`.

```typescript
@Injectable()
export class ContextAwarePipe implements PipeTransform {
  transform(value: any, metadata: ArgumentMetadata): any {
    console.log('Type:', metadata.type); // 'body' | 'query' | 'param' | 'custom'
    console.log('Data:', metadata.data); // field name
    return value;
  }
}
```

## Combining Pipes

Pipes run in declaration order; the output of one is the input of the next:

```typescript
@Get()
findAll(
  @Query('page', new DefaultValuePipe('1'), ParseIntPipe) page: number,
) {
  // DefaultValuePipe sets '1' when missing; ParseIntPipe converts to number
  return { page };
}
```

```typescript
@Get()
@UsePipes(new DefaultValuePipe('1'), ParseIntPipe)
findAll(@Query('page') page: number) {
  return { page };
}
```
