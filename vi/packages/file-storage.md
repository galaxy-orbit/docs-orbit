# @galaxy-stack/orbit-file-storage

Lưu trữ file — driver local và memory với interface `StorageDriver` cắm thêm (sẵn sàng S3).

```bash
bun add @galaxy-stack/orbit-file-storage
```

## Sử dụng

```ts
import { Module, Injectable } from '@galaxy-stack/orbit-core';
import { StorageModule, StorageService } from '@galaxy-stack/orbit-file-storage';

@Module({
  imports: [StorageModule.forRoot({ driver: 'local', root: './uploads' })],
})
export class AppModule {}

@Injectable()
export class UploadService {
  constructor(private storage: StorageService) {}

  async saveAvatar(userId: string, bytes: Uint8Array) {
    await this.storage.put(`avatars/${userId}.png`, bytes);
  }

  async loadConfig() {
    return this.storage.getJson('data/config.json');
  }
}
```

Tùy chọn driver cho `StorageModule.forRoot()` (hoặc `forRootAsync({ useFactory, inject? })`):

- `{ driver: 'local', root: './uploads' }`
- `{ driver: 'memory' }`
- `{ driver: 'custom', driverInstance: myDriver }`

API: `put(key, data)`, `get(key)`, `getText(key)`, `getJson<T>(key)`, `putJson(key, value)`, `delete(key)`, `exists(key)`, `list(prefix?)`, `copy(from, to)`, `size(key)`. Khóa được kiểm tra chống traversal (`../`, đường dẫn tuyệt đối) và ném `StorageKeyError`. Triển khai `StorageDriver` (S3, GCS…) và truyền `{ driver: 'custom', driverInstance }`.

Xuất khẩu thêm: `LocalStorageDriver`, `MemoryStorageDriver`, `validateKey`, token `STORAGE_DRIVER` và `STORAGE_OPTIONS`.
