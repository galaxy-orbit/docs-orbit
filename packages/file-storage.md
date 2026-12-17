# @galaxy-stack/orbit-file-storage

File storage — local and memory drivers with a pluggable `StorageDriver` interface (S3-ready).

```bash
bun add @galaxy-stack/orbit-file-storage
```

## Usage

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

Driver options for `StorageModule.forRoot()` (or `forRootAsync({ useFactory, inject? })`):

- `{ driver: 'local', root: './uploads' }`
- `{ driver: 'memory' }`
- `{ driver: 'custom', driverInstance: myDriver }`

API: `put(key, data)`, `get(key)`, `getText(key)`, `getJson<T>(key)`, `putJson(key, value)`, `delete(key)`, `exists(key)`, `list(prefix?)`, `copy(from, to)`, `size(key)`. Keys are validated against traversal (`../`, absolute paths) and throw `StorageKeyError`. Implement `StorageDriver` (S3, GCS…) and pass `{ driver: 'custom', driverInstance }`.

Also exported: `LocalStorageDriver`, `MemoryStorageDriver`, `validateKey`, tokens `STORAGE_DRIVER` and `STORAGE_OPTIONS`.
