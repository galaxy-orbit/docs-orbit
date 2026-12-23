# @galaxy-stack/orbit-swagger

Trình tạo tài liệu OpenAPI/Swagger.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-swagger
```

## Thiết lập

```typescript
import { BunFactory } from '@galaxy-stack/orbit-core';
import { SwaggerModule, DocumentBuilder } from '@galaxy-stack/orbit-swagger';

const app = await BunFactory.create(AppModule);

const config = new DocumentBuilder()
  .setTitle('API của tôi')
  .setDescription('Tài liệu API')
  .setVersion('1.0')
  .addBearerAuth()
  .addTag('users')
  .build();

const document = SwaggerModule.createDocument(app, config);
SwaggerModule.setup('api-docs', app, document);

await app.listen(3000);
```

`SwaggerModule.createDocument(app, config, options?)` đọc controller từ `app.getRoutes()` (hoặc `app.getControllers()`, `app.controllers`, hoặc container). Truyền `{ include: [UsersController] }` để tài liệu hoá tập con cụ thể, `{ extraModels: [UserDto] }` để đăng ký schema ngoài phạm vi route, hoặc `{ ignoreGlobalPrefix: true }` để bỏ global prefix khỏi path tài liệu.

**Xử lý global prefix:** khi app có `getGlobalPrefix()` (từ `app.setGlobalPrefix(...)`), `createDocument` tự thêm prefix vào mọi path tài liệu — truyền `{ ignoreGlobalPrefix: true }` để tắt, hoặc `{ globalPrefix: 'api' }` để ghi đè tường minh. Metadata route dạng object (`@Controller({ path, host })`, `@Get({ path, host })`) được đọc đúng, nên route theo host được tài liệu hoá tại path của nó.

`SwaggerModule.setup(path, app, document, options?)` phục vụ UI tại `path` và tài liệu JSON tại `options.jsonDocumentUrl ?? path + '/json'`. `OrbitApplication` không có shortcut đăng ký route `app.get(route, handler)` — `app.get(token)` trên Orbit là tra DI, nên app Orbit luôn gắn middleware fetch khớp đường dẫn qua `app.use(...)`; nhánh `app.get(route, handler)` động chỉ áp cho app kiểu Nest (nhận diện bằng `app.get()` mà không có `getRoutes()`). Đăng ký middleware tài liệu trước middleware catch-all; gọi `setup()` sau các middleware `app.use()` khác cần chạy trước. `options`: `{ path?, useGlobalPrefix?, jsonDocumentUrl?, yamlDocumentUrl?, swaggerUiEnabled? }`. Truyền `{ useGlobalPrefix: true }` để mount UI và JSON dưới global prefix của app (vd. `api/api-docs`, `api/api-docs/json`).

Truy cập tài liệu tại: `http://localhost:3000/api-docs`

## Decorator

```typescript
import { ApiTags, ApiOperation, ApiResponse, ApiBody } from '@galaxy-stack/orbit-swagger';

@Controller('users')
@ApiTags('users')
export class UsersController {
  @Get()
  @ApiOperation({ summary: 'Lấy tất cả người dùng' })
  @ApiResponse({ status: 200, description: 'Danh sách người dùng' })
  findAll() {
    return this.usersService.findAll();
  }

  @Post()
  @ApiOperation({ summary: 'Tạo người dùng' })
  @ApiBody({ type: CreateUserDto })
  @ApiResponse({ status: 201, description: 'Người dùng đã tạo' })
  @ApiResponse({ status: 400, description: 'Lỗi xác thực' })
  create(@Body() data: CreateUserDto) {
    return this.usersService.create(data);
  }
}
```

Decorator có sẵn: `ApiTags`, `ApiOperation`, `ApiResponse`, `ApiBody`, `ApiParam`, `ApiQuery`, `ApiProperty`, `ApiPropertyOptional`, `ApiBearerAuth`, `ApiSecurity`, `ApiExcludeController`, `ApiExcludeEndpoint`, `ApiOkResponse`, `ApiCreatedResponse`, `ApiBadRequestResponse`, `ApiUnauthorizedResponse`, `ApiForbiddenResponse`, `ApiNotFoundResponse`, `ApiInternalServerErrorResponse`.

## Tài liệu DTO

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

## Xác thực

```typescript
const config = new DocumentBuilder()
  .addBearerAuth()
  .addApiKey({ type: 'apiKey', name: 'X-API-Key', in: 'header' })
  .build();

@Controller('admin')
@ApiBearerAuth()
export class AdminController {}
```

## Kiểu phản hồi

```typescript
@Get(':id')
@ApiResponse({
  status: 200,
  description: 'Người dùng được tìm thấy',
  type: UserDto,
})
@ApiResponse({ status: 404, description: 'Không tìm thấy người dùng' })
findOne(@Param('id') id: number) {
  return this.usersService.findById(id);
}
```

## Xuất khẩu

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
