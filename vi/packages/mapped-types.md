# @galaxy-stack/orbit-mapped-types

Tiện ích suy dẫn DTO an toàn kiểu, mô phỏng `@nestjs/mapped-types`. Tạo DTO `PartialType`, `PickType`, `OmitType` và `IntersectionType` trong khi giữ nguyên metadata Orbit (`@ApiProperty()` từ `@galaxy-stack/orbit-swagger`, decorator biến đổi từ `@galaxy-stack/orbit-common`, `design:type`) và giá trị khởi tạo thuộc tính.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-mapped-types
```

Cần nạp `reflect-metadata` một lần khi khởi động ứng dụng.

## Sử dụng

```typescript
import { PartialType, PickType, OmitType, IntersectionType } from '@galaxy-stack/orbit-mapped-types';
import { ApiProperty } from '@galaxy-stack/orbit-swagger';
import { ToInt } from '@galaxy-stack/orbit-common';

export class CreateUserDto {
  @ApiProperty({ example: 'john@example.com' })
  email: string;

  @ApiProperty({ minLength: 8 })
  password: string;

  @ApiProperty()
  @ToInt()
  age: number;
}

// Mọi thuộc tính trở thành tùy chọn: PartialCreateUserDto
export class UpdateUserDto extends PartialType(CreateUserDto) {}

// Chỉ email + password: PickCreateUserDto
export class LoginDto extends PickType(CreateUserDto, ['email', 'password'] as const) {}

// Mọi thứ trừ password: OmitCreateUserDto
export class PublicUserDto extends OmitType(CreateUserDto, ['password'] as const) {}

// Gộp DTO (dạng variadic của NestJS 11): IntersectionUserWithRoleDto
export class UserWithRoleDto extends IntersectionType(CreateUserDto, RoleDto) {}

// Dạng mảng cũ vẫn được hỗ trợ:
export class LegacyUserWithRoleDto extends IntersectionType([CreateUserDto, RoleDto]) {}
```

Mỗi helper trả về một lớp thật (`Type`) dùng được với `@Body()`, `ValidationPipe`, `ZodValidationPipe`, sinh schema Swagger và decorator biến đổi.

`IntersectionType` nhận **cả hai** dạng: variadic của NestJS 11 và dạng mảng gốc của Orbit; object tùy chọn ở cuối được tự nhận diện trong cả hai dạng:

```typescript
IntersectionType(UserDto, RoleDto)                              // variadic
IntersectionType(UserDto, RoleDto, AuditDto)                    // ba class
IntersectionType(UserDto, RoleDto, { inheritInitializers: false }) // variadic + tùy chọn
IntersectionType([UserDto, RoleDto])                            // dạng mảng cũ
IntersectionType([UserDto, RoleDto], { decorator: ApiProperty })   // dạng mảng + tùy chọn
```

Gọi không có class nào, hoặc truyền đối số không phải class, sẽ ném `TypeError`.

### Tùy chọn

Mọi helper nhận object tùy chọn:

| Tùy chọn | Kiểu | Mặc định | Mô tả |
|---|---|---|---|
| `decorator` | `PropertyDecorator` | – | Áp dụng cho mọi thuộc tính được chọn trên lớp đã map (ví dụ `ApiProperty({ required: false })`). |
| `inheritInitializers` | `boolean` | `true` | Sao chép giá trị mặc định từ lớp nguồn sang instance mới (mảng/object được clone). |

`PartialType` cũng nhận `skipNullProperties` để tương thích NestJS; Orbit không có `class-validator` nên tùy chọn này không có tác dụng lúc chạy.

### Kế thừa metadata

Mặc định các helper sao chép:

- metadata `@ApiProperty()` (map `'swagger:property'` của orbit-swagger)
- metadata biến đổi của Orbit (`TRANSFORM_METADATA` từ `@galaxy-stack/orbit-common`: `@Transform`, `@ToInt`, `@Trim`, `@ToBoolean`, …)
- `design:type` cho mọi thuộc tính được chọn
- metadata theo thuộc tính (`Reflect.defineMetadata(key, value, proto, prop)`)
- giá trị khởi tạo thuộc tính

Các map metadata được clone, nên sửa metadata lớp nguồn không ảnh hưởng lớp đã map (và ngược lại).

## API

```typescript
PartialType<T>(classRef: Type<T>, options?: PartialTypeOptions): MappedType<Partial<T>>
PickType<T, K extends keyof T>(classRef: Type<T>, keys: readonly K[], options?: PickTypeOptions): MappedType<Pick<T, K>>
OmitType<T, K extends keyof T>(classRef: Type<T>, keys: readonly K[], options?: OmitTypeOptions): MappedType<Omit<T, K>>
IntersectionType<T extends readonly Type[]>(classRefs: T, options?: IntersectionTypeOptions): MappedType<IntersectClasses<T>>
IntersectionType<T extends Type[]>(...classRefs: [...T, IntersectionTypeOptions?]): MappedType<IntersectClasses<T>>
```

Helper:

- `getPropertyKeys(classRef)` — tên thuộc tính khai báo qua prototype hoặc initializer
- `getMetadataPropertyKeys(classRef, metadataKeys?)` — tên thuộc tính ghi trong map metadata
- `inheritPropertyInitializers(targetInstance, sourceClass, isPropertyInherited?)`
- `inheritPropertyMetadata(sourceClass, targetClass, isPropertyInherited?, metadataKeys?)`
- `inheritTransformationMetadata` — alias của `inheritPropertyMetadata`
- `applyDecoratorToClass(targetClass, decorator)`
- `SWAGGER_PROPERTY_METADATA`, `DEFAULT_INHERITED_METADATA_KEYS`

## Chuyển từ NestJS

Thay `@nestjs/mapped-types` bằng `@galaxy-stack/orbit-mapped-types`. Chữ ký variadic `IntersectionType(A, B)` khớp `@nestjs/mapped-types` v11, và dạng mảng cũ `IntersectionType([A, B])` vẫn hoạt động. Không có tích hợp `class-validator`: xác thực làm bằng Zod qua `orbit-validation` / `orbit-common`, nên decorator mặc định sao chép metadata Orbit thay vì decorator xác thực. Truyền `decorator` để áp dụng decorator thuộc tính riêng.

## Xuất khẩu

```typescript
export {
  PartialType,
  PickType,
  OmitType,
  IntersectionType,
  getPropertyKeys,
  getMetadataPropertyKeys,
  inheritPropertyInitializers,
  inheritPropertyMetadata,
  inheritTransformationMetadata,
  applyDecoratorToClass,
  SWAGGER_PROPERTY_METADATA,
  DEFAULT_INHERITED_METADATA_KEYS,
  type MappedType,
  type PartialTypeOptions,
  type PickTypeOptions,
  type OmitTypeOptions,
  type IntersectionTypeOptions,
};
```
