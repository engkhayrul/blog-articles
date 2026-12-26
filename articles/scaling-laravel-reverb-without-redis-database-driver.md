---
title: "Scaling Laravel Reverb Without Redis: Using the Database Driver"
slug: "scaling-laravel-reverb-without-redis-database-driver"
date: "2026-12-26"
canonical_url: "https://coderkhayrul.com/blog/scaling-laravel-reverb-without-redis-database-driver"
tags: ["Laravel", "PHP", "WebSockets", "Reverb", "Real-Time"]
summary: "Ditch Redis for simple real-time apps. Learn how to configure and optimize Laravel Reverb using the database driver for robust, low-overhead WebSockets."
---

## The Redis Default: Is It Always Necessary?

For years, the Laravel ecosystem has conditioned us to believe that real-time features require Redis. Whether it was Laravel Echo Server, Soketi, or Pusher, the underlying message broker was almost always Redis. While Redis is incredibly fast, it adds another layer to your infrastructure—another service to monitor, secure, and scale. With the introduction of **Laravel Reverb** in Laravel 11, we now have a first-party, high-performance WebSocket server. But here is the kicker: you do not need Redis to scale it. For many TALL stack applications, the **database driver** is more than sufficient and significantly simpler to manage.

## Understanding Reverb's Architecture

When we talk about "scaling" Reverb, we are usually talking about horizontal scaling—running multiple instances of the Reverb server behind a load balancer. For these instances to know about each other (e.g., if User A is connected to Server 1 and User B is connected to Server 2), they need a shared communication layer. This is where the `REVERB_SERVER_DRIVER` comes into play.

By default, Reverb uses the `ratchet` or `reverb` driver for local development, but for multi-server setups, it needs a way to pass messages between nodes. While Redis is the high-throughput choice, the database driver uses your existing SQL database (PostgreSQL or MySQL) to coordinate these messages.

## Configuring Reverb with the Database Driver

To get started, ensure you are running Laravel 11+ and have installed Reverb. Instead of reaching for the Redis configuration, we will tweak our `.env` and `config/reverb.php`. In PHP 8.4, we can leverage cleaner property hooks and simplified syntax in our supporting classes, but first, let's look at the core configuration.

```
// .env
REVERB_SERVER_DRIVER=database
REVERB_DB_CONNECTION=mysql
BROADCAST_CONNECTION=reverb

// To ensure high responsiveness, we reduce the polling interval
REVERB_DATABASE_POLLING_INTERVAL=100
```

In your `config/reverb.php`, you will see how the database driver is structured. It utilizes a specific table to manage the pub/sub-like behavior required for WebSockets.

```
'servers' => [
    'reverb' => [
        'host' => env('REVERB_SERVER_HOST', '0.0.0.0'),
        'port' => env('REVERB_SERVER_PORT', 8080),
        'options' => [
            'database' => [
                'connection' => env('REVERB_DB_CONNECTION', 'mysql'),
                'table' => 'reverb_messages',
                'polling' => env('REVERB_DATABASE_POLLING_INTERVAL', 100), // ms
            ],
        ],
    ],
],
```

## The Migration: Setting Up the Communication Table

Reverb requires a table to act as the message buffer. This table will experience high write and delete volume, so it is critical to ensure your database can handle the I/O. Run the following command to generate the necessary migrations:

```
php artisan reverb:install
```

If you are manually configuring the database driver, you need a table that tracks the payload and the target channel. Because we are using **PHP 8.4**, we can define our event DTOs (Data Transfer Objects) using property hooks to ensure data integrity before broadcasting.

## Leveraging PHP 8.4 Property Hooks in Real-Time Events

When broadcasting events in a TALL stack app, we often pass around IDs or status strings. With PHP 8.4, we can add validation logic directly into the event properties, ensuring that the Reverb database driver never stores malformed data.

```
namespace App\Events;

use Illuminate\Broadcasting\Channel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcastNow;

class OrderUpdated implements ShouldBroadcastNow
{
    public string $status {
        set {
            if (!in_array($value, ['pending', 'shipped', 'delivered'])) {
                throw new \InvalidArgumentException("Invalid order status");
            }
            $field = $value;
        }
    }

    public function __construct(string $status)
    {
        $this->status = $status;
    }

    public function broadcastOn(): array
    {
        return [new Channel('orders')];
    }
}
```

## Performance Tuning: When the Database Driver Shines

You might worry that hitting the database every 100ms for updates will kill your performance. However, modern databases like PostgreSQL handle this with ease, especially if you use **Unlogged Tables** or ensure the `reverb_messages` table is indexed correctly. The database driver is particularly effective for:

    - **Small to Medium Scale:** Applications with 100-500 concurrent WebSocket connections.

    - **Reduced Infrastructure Complexity:** No need to manage a Redis cluster or worry about eviction policies.

    - **Atomic Consistency:** In some edge cases, having your real-time state and your application state in the same ACID-compliant database prevents race conditions.

## Optimizing the Database for Reverb

To prevent the `reverb_messages` table from bloating, Reverb automatically prunes old messages. However, as a Senior Engineer, you should ensure your database autovacuum (in Postgres) or table maintenance (in MySQL) is aggressive on this specific table. Since these records are transient, you don't need long-term persistence.

> Pro Tip: If you are using PostgreSQL, consider using a dedicated schema for Reverb messages to isolate the I/O load from your primary application data.

## The Frontend: TALL Stack Integration

Using Reverb with the database driver is transparent to the frontend. Your Livewire components or Alpine.js listeners remain exactly the same. The only difference is the reliability and ease of deployment.

```
// Alpine.js example
window.Echo.channel('orders')
    .listen('OrderUpdated', (e) => {
        console.log('Order status changed to:', e.status);
    });
```

## Conclusion: Choosing the Right Tool

At **coderkhayrul.com**, we always advocate for the simplest architecture that meets the requirement. If you are building a real-time dashboard, a notification system, or a collaborative tool for a few hundred users, the **Laravel Reverb database driver** is a hidden gem. It eliminates the need for Redis, simplifies your Docker Compose or Forge setup, and scales horizontally across multiple app servers with zero friction. Redis is great, but sometimes, the best tool is the one you already have: your database.

---

*Originally published at [https://coderkhayrul.com/blog/scaling-laravel-reverb-without-redis-database-driver](https://coderkhayrul.com/blog/scaling-laravel-reverb-without-redis-database-driver).*