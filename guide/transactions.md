# Transactions

Handle database transactions safely with `@galaxy-stack/orbit-database`.

## Basic Transaction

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

The `transaction()` callback receives a transactional `BunDataSource` (`tx`) with the same API: `getRepository()`, `query()`, `getDrizzle()`.

## Transaction Decorator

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

The decorator looks for `this.dataSource` (or `this._dataSource`) on the instance; when absent, the method runs normally. `@Transactional({ isolationLevel, readOnly })` accepts `TransactionOptions`.

## Rollback Handling

Throwing inside the `transaction()` callback rolls back automatically:

```typescript
async transferFunds(from: number, to: number, amount: number) {
  try {
    return await this.dataSource.transaction(async (tx) => {
      const sender = await this.getBalance(from, tx);
      
      if (sender.balance < amount) {
        throw new Error('Insufficient funds');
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

## Notes

- `dataSource.transaction(fn, options?)` relies on Drizzle's `db.transaction()`; if the driver does not support it, the callback runs against `dataSource` itself (no rollback).
- Methods wrapped with `@Transactional()` must access data through `this.dataSource`; repositories captured outside the transaction scope do not participate.
