# @galaxy-stack/orbit-swagger

OpenAPI/Swagger documentation generator.

## Installation

```bash
bun add @galaxy-stack/orbit-swagger
```

## Setup

```typescript
import { BunFactory } from '@galaxy-stack/orbit-core';
import { SwaggerModule, DocumentBuilder } from '@galaxy-stack/orbit-swagger';

const app = await BunFactory.create(AppModule);

const config = new DocumentBuilder()
  .setTitle('My API')
  .setDescription('API documentation')
  .setVersion('1.0')
  .addBearerAuth()
  .addTag('users')
  .build();

const document = SwaggerModule.createDocument(app, config);
SwaggerModule.setup('api-docs', app, document);

await app.listen(3000);
```

`SwaggerModule.createDocument(app, config, options?)` reads controllers from `app.getRoutes()` (or `app.getControllers()`, `app.controllers`, or the container). Pass `{ include: [UsersController] }` to document a subset explicitly, or `{ extraModels: [UserDto] }` to register schemas outside the route scan.

`SwaggerModule.setup(path, app, document, options?)` serves the UI at `path` and the JSON document at `options.jsonDocumentUrl ?? path + '/json'`. `OrbitApplication` has no `app.get(route, handler)`, so it mounts a path-matching fetch middleware via `app.use(...)` (the `app.get` branch only applies to Nest-style apps). Register it before any catch-all middleware; call `setup()` after all other `app.use()` middleware that should run first. `options`: `{ path?, useGlobalPrefix?, jsonDocumentUrl?, yamlDocumentUrl?, swaggerUiEnabled? }`.

Access docs at: `http://localhost:3000/api-docs`

## Decorators

```typescript
import { ApiTags, ApiOperation, ApiResponse, ApiBody } from '@galaxy-stack/orbit-swagger';

@Controller('users')
@ApiTags('users')
export class UsersController {
  @Get()
  @ApiOperation({ summary: 'Get all users' })
  @ApiResponse({ status: 200, description: 'List of users' })
  findAll() {
    return this.usersService.findAll();
  }

  @Post()
  @ApiOperation({ summary: 'Create user' })
  @ApiBody({ type: CreateUserDto })
  @ApiResponse({ status: 201, description: 'User created' })
  @ApiResponse({ status: 400, description: 'Validation error' })
  create(@Body() data: CreateUserDto) {
    return this.usersService.create(data);
  }
}
```

Available decorators: `ApiTags`, `ApiOperation`, `ApiResponse`, `ApiBody`, `ApiParam`, `ApiQuery`, `ApiProperty`, `ApiPropertyOptional`, `ApiBearerAuth`, `ApiSecurity`, `ApiExcludeController`, `ApiExcludeEndpoint`, `ApiOkResponse`, `ApiCreatedResponse`, `ApiBadRequestResponse`, `ApiUnauthorizedResponse`, `ApiForbiddenResponse`, `ApiNotFoundResponse`, `ApiInternalServerErrorResponse`.

## DTO Documentation

```typescript
import { ApiProperty, ApiPropertyOptional } from '@galaxy-stack/orbit-swagger';

export class CreateUserDto {
  @ApiProperty({ example: 'john@example.com' })
  email: string;

  @ApiProperty({ minLength: 8 })
  password: string;

  @ApiPropertyOptional({ example: 'John Doe' })
  name?: string;
}
```

## Authentication

```typescript
const config = new DocumentBuilder()
  .addBearerAuth()
  .addApiKey({ type: 'apiKey', name: 'X-API-Key', in: 'header' })
  .build();

@Controller('admin')
@ApiBearerAuth()
export class AdminController {}
```

## Response Types

```typescript
@Get(':id')
@ApiResponse({
  status: 200,
  description: 'User found',
  type: UserDto,
})
@ApiResponse({ status: 404, description: 'User not found' })
findOne(@Param('id') id: number) {
  return this.usersService.findById(id);
}
```

## Exports

```typescript
export {
  SwaggerModule,
  SwaggerExplorer,
  DocumentBuilder,
  // decorators
  ApiTags, ApiOperation, ApiResponse, ApiBody, ApiParam, ApiQuery,
  ApiProperty, ApiPropertyOptional, ApiBearerAuth, ApiSecurity,
  ApiExcludeController, ApiExcludeEndpoint, ApiOkResponse, ApiCreatedResponse,
  ApiBadRequestResponse, ApiUnauthorizedResponse, ApiForbiddenResponse,
  ApiNotFoundResponse, ApiInternalServerErrorResponse,
  // types
  type OpenAPIDocument, type SwaggerDocumentOptions, type SwaggerModuleOptions,
};
```
