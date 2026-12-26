---
title: "Preventing Stock Overselling in Laravel: A Senior Engineering Guide"
slug: "prevent-stock-overselling-laravel-flash-sales"
date: "2026-12-26"
canonical_url: "https://coderkhayrul.com/blog/prevent-stock-overselling-laravel-flash-sales"
tags: ["Laravel", "MySQL", "Performance", "E-Commerce"]
summary: "Master high-concurrency stock management using MySQL pessimistic locking and Laravel's database transactions to eliminate race conditions during flash sales."
---

## The High-Traffic Nightmare: Race Conditions

In my years leading Laravel teams at coderkhayrul.com, I have seen many e-commerce platforms crumble during flash sales. The scenario is always the same: you have 10 items left, but 500 users click 'Buy' at the exact same millisecond. Without proper locking mechanisms, your database will suffer from a **race condition**, allowing multiple processes to read the same stock value before any of them has finished updating it. The result? You sell 50 items when you only had 10.

## Why Simple 'If' Statements Fail

A typical junior approach looks like this:

```
$product = Product::find($id);
if ($product->stock > 0) {
    $product->decrement('stock');
    Order::create([...]);
}
```

In a high-concurrency environment, Process A reads stock as 1. Before Process A can decrement it, Process B also reads stock as 1. Both processes pass the `if` check, both decrement, and suddenly your stock is -1. This is why we must move beyond application-level logic and leverage database-level integrity.

## Solution 1: Pessimistic Locking with lockForUpdate

MySQL and PostgreSQL offer a feature called **Pessimistic Locking**. In Laravel, we implement this using the `lockForUpdate()` method. This tells the database to place a row-level lock on the selected records until the current transaction is committed or rolled back.

### Implementing lockForUpdate in Laravel

To prevent overselling, you must wrap the logic inside a database transaction. Here is how we handle it in PHP 8.4:

```
use Illuminate\Support\Facades\DB;
use App\Models\Product;

public function purchase(int $productId)
{
    DB::transaction(function () use ($productId) {
        // The lockForUpdate() ensures no other process can read/modify this row
        $product = Product::where('id', $productId)
            ->lockForUpdate()
            ->first();

        if ($product->stock decrement('stock');
        
        // Create the order while the lock is held
        auth()->user()->orders()->create([
            'product_id' => $product->id,
            'amount' => $product->price,
        ]);
    });
}
```

While the transaction is open, any other request trying to access that specific product row with `lockForUpdate()` will wait until the first transaction finishes. This guarantees that stock checks are sequential and accurate.

## Solution 2: Atomic Database Decrements

If your business logic is simple and you don't need to perform complex checks within the transaction, you can use **Atomic Updates**. This pushes the logic entirely to the database engine, which is naturally thread-safe for single statements.

```
$affected = DB::table('products')
    ->where('id', $productId)
    ->where('stock', '>', 0)
    ->decrement('stock');

if ($affected === 0) {
    return response()->json(['error' => 'Sold out'], 422);
}
```

In this approach, the database only decrements the value if the `where('stock', '>', 0)` condition is met. If the stock was already 0, the query returns 0 affected rows, and we know the purchase failed.

## Dealing with Deadlocks

Heavy use of row-level locking can lead to **deadlocks**, where two transactions are waiting for each other to release locks. As a Senior Engineer, you must prepare for this. Laravel's `DB::transaction()` accepts a second argument: the number of times a transaction should be reattempted before failing.

```
DB::transaction(function () {
    // ... logic ...
}, 5); // Retry 5 times if a deadlock occurs
```

## Scaling Further: The Redis Buffer

For extreme traffic (e.g., 10k+ requests per second), hitting the database for every stock check—even with locking—can create a bottleneck. In these cases, we use **Redis** as a high-speed counter.

- **Step 1:** Pre-load stock into Redis keys.
- **Step 2:** Use `Redis::decr($key)` which is atomic.
- **Step 3:** If the result is negative, the item is sold out.
- **Step 4:** Periodically sync Redis values back to the main SQL database.

> Note: While Redis is faster, it introduces the risk of data inconsistency if the Redis instance crashes before syncing. For high-value items, stick to Database Pessimistic Locking.

## Database Isolation Levels

Your database's isolation level significantly impacts how locks behave. Most Laravel applications run on **Repeatable Read** (MySQL default). For flash sales, ensure you are not using **Read Uncommitted**, as it allows "dirty reads," making your stock checks useless. `lockForUpdate()` works reliably across standard isolation levels by forcing the engine to treat the read as a write-intent operation.

## Conclusion

Preventing overselling is not about writing more PHP code; it is about understanding how your database handles concurrency. By using `lockForUpdate()` within transactions or leveraging atomic `decrement()` calls, you ensure that your platform remains reliable under pressure. At coderkhayrul.com, we always prioritize data integrity over raw speed, because a fast site that sells non-existent stock is a business failure.

---

*Originally published at [https://coderkhayrul.com/blog/prevent-stock-overselling-laravel-flash-sales](https://coderkhayrul.com/blog/prevent-stock-overselling-laravel-flash-sales).*