# Giao dịch

Xử lý giao dịch cơ sở dữ liệu một cách an toàn với `@galaxy-stack/orbit-database`.

## Giao dịch cơ bản

```typescript
import { Inject, Injectable } from '@galaxy-stack/orbit-core';
import { BunDataSource, DATA_SOURCE } from '@galaxy-stack/orbit-database';

@Injectable()
export class OrdersService {
  constructor(@Inject(DATA_SOURCE) private readonly dataSource: BunDataSource) {}

  async createOrder(userId: number, items: OrderItem[]) {
    return this.dataSource.transaction(async (tx) => {
      const order = await tx.getRepository(Order).create({ userId });
      
      for (const item of items) {
        await tx.getRepository(OrderItem).create({
          orderId: order.id,
          ...item,
        });
        
        await tx.query(
          'UPDATE products SET stock = stock - $1 WHERE id = $2',
          [item.quantity, item.productId],
        );
      }
      
      return order;
    });
  }
}
```

Callback của `transaction()` nhận một `BunDataSource` giao dịch (`tx`) có cùng API `getRepository()`, `query()`, `getDrizzle()`.

## Decorator giao dịch

```typescript
import { Inject, Injectable } from '@galaxy-stack/orbit-core';
import { BunDataSource, DATA_SOURCE, Transactional } from '@galaxy-stack/orbit-database';

@Injectable()
export class PaymentService {
  constructor(@Inject(DATA_SOURCE) readonly dataSource: BunDataSource) {}

  @Transactional()
  async processPayment(orderId: number, amount: number) {
    await this.dataSource.getRepository(Balance).update(orderId, { amount });
    await this.dataSource.getRepository(Order).update(orderId, { status: 'paid' });
  }
}
```

Decorator tìm `this.dataSource` (hoặc `this._dataSource`) trên instance; nếu không có, phương thức chạy bình thường. `@Transactional({ isolationLevel, readOnly })` nhận `TransactionOptions`.

## Xử lý rollback

Ném lỗi trong callback `transaction()` sẽ rollback tự động:

```typescript
async transferFunds(from: number, to: number, amount: number) {
  try {
    return await this.dataSource.transaction(async (tx) => {
      const sender = await this.getBalance(from, tx);
      
      if (sender.balance < amount) {
        throw new Error('Không đủ tiền');
      }
      
      await this.deduct(from, amount, tx);
      await this.credit(to, amount, tx);
      
      return { success: true };
    });
  } catch (error) {
    return { success: false, error: (error as Error).message };
  }
}
```

## Lưu ý

- `dataSource.transaction(fn, options?)` dựa trên `db.transaction()` của Drizzle; nếu driver không hỗ trợ, callback chạy trên chính `dataSource` (không có rollback).
- Các phương thức được bọc bởi `@Transactional()` phải truy cập dữ liệu qua `this.dataSource`, không giữ repository lấy từ ngoài phạm vi transaction.
