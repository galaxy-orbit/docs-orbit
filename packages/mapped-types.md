# @galaxy-stack/orbit-mapped-types

Type-safe DTO derivation helpers, modelled on `@nestjs/mapped-types`. Create `PartialType`, `PickType`, `OmitType` and `IntersectionType` DTOs while preserving Orbit metadata (`@ApiProperty()` from `@galaxy-stack/orbit-swagger`, transform decorators from `@galaxy-stack/orbit-common`, `design:type`) and property initializers.

## Installation

```bash
bun add @galaxy-stack/orbit-mapped-types
```

Requires `reflect-metadata` to be loaded once at application start.

## Usage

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

// All properties become optional: PartialCreateUserDto
export class UpdateUserDto extends PartialType(CreateUserDto) {}

// Only email + password: PickCreateUserDto
export class LoginDto extends PickType(CreateUserDto, ['email', 'password'] as const) {}

// Everything except password: OmitCreateUserDto
export class PublicUserDto extends OmitType(CreateUserDto, ['password'] as const) {}

// Merge DTOs into one (NestJS 11 variadic form): IntersectionUserWithRoleDto
export class UserWithRoleDto extends IntersectionType(CreateUserDto, RoleDto) {}

// The legacy array form is still supported:
export class LegacyUserWithRoleDto extends IntersectionType([CreateUserDto, RoleDto]) {}
```

Each helper returns a real class (`Type`) that can be used with `@Body()`, `ValidationPipe`, `ZodValidationPipe`, Swagger schema generation and transform decorators.

`IntersectionType` accepts **both** NestJS 11's variadic form and Orbit's original array form; a trailing plain options object is detected automatically in either form:

```typescript
IntersectionType(UserDto, RoleDto)                              // variadic
IntersectionType(UserDto, RoleDto, AuditDto)                    // three classes
IntersectionType(UserDto, RoleDto, { inheritInitializers: false }) // variadic + options
IntersectionType([UserDto, RoleDto])                            // legacy array
IntersectionType([UserDto, RoleDto], { decorator: ApiProperty })   // legacy array + options
```

Calling it with no class references, or with a non-class argument, throws a `TypeError`.

### Options

All helpers accept an options object:

| Option | Type | Default | Description |
|---|---|---|---|
| `decorator` | `PropertyDecorator` | – | Applied to every selected property on the mapped class (e.g. `ApiProperty({ required: false })`). |
| `inheritInitializers` | `boolean` | `true` | Copy default field values from the source class onto new instances (arrays/objects are cloned). |

`PartialType` also accepts `skipNullProperties` for NestJS compatibility; Orbit has no `class-validator`, so it has no runtime effect.

### Metadata inheritance

By default the helpers copy:

- `@ApiProperty()` metadata (`'swagger:property'` map from orbit-swagger)
- Orbit transform metadata (`TRANSFORM_METADATA` from `@galaxy-stack/orbit-common`: `@Transform`, `@ToInt`, `@Trim`, `@ToBoolean`, …)
- `design:type` for every selected property
- property-scoped metadata (`Reflect.defineMetadata(key, value, proto, prop)`)
- property initializers

Metadata maps are cloned, so mutating the source class metadata never affects the mapped class (and vice versa).

## API

```typescript
PartialType<T>(classRef: Type<T>, options?: PartialTypeOptions): MappedType<Partial<T>>
PickType<T, K extends keyof T>(classRef: Type<T>, keys: readonly K[], options?: PickTypeOptions): MappedType<Pick<T, K>>
OmitType<T, K extends keyof T>(classRef: Type<T>, keys: readonly K[], options?: OmitTypeOptions): MappedType<Omit<T, K>>
IntersectionType<T extends readonly Type[]>(classRefs: T, options?: IntersectionTypeOptions): MappedType<IntersectClasses<T>>
IntersectionType<T extends Type[]>(...classRefs: [...T, IntersectionTypeOptions?]): MappedType<IntersectClasses<T>>
```

Helpers:

- `getPropertyKeys(classRef)` — property names declared via prototype or initializer
- `getMetadataPropertyKeys(classRef, metadataKeys?)` — property names recorded in metadata maps
- `inheritPropertyInitializers(targetInstance, sourceClass, isPropertyInherited?)`
- `inheritPropertyMetadata(sourceClass, targetClass, isPropertyInherited?, metadataKeys?)`
- `inheritTransformationMetadata` — alias of `inheritPropertyMetadata`
- `applyDecoratorToClass(targetClass, decorator)`
- `SWAGGER_PROPERTY_METADATA`, `DEFAULT_INHERITED_METADATA_KEYS`

## NestJS migration

Replace `@nestjs/mapped-types` with `@galaxy-stack/orbit-mapped-types`. The variadic `IntersectionType(A, B)` signature matches `@nestjs/mapped-types` v11, and the older array form `IntersectionType([A, B])` keeps working. There is no `class-validator` integration: validation is done with Zod via `orbit-validation` / `orbit-common`, so the default decorator copies Orbit metadata instead of validation decorators. Pass `decorator` to apply your own property decorator.

## Exports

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
