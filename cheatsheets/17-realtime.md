# Real-time Features

Quick reference for real-time/WebSocket functionality, comparing ActionCable with Laravel Broadcasting.

---

## Complete Comparison: Rails ActionCable vs Laravel Broadcasting

### Rails (ActionCable)

```ruby
# Generate channel
rails generate channel Notifications

# app/channels/notifications_channel.rb
class NotificationsChannel < ApplicationCable::Channel
  def subscribed
    stream_from "notifications:#{current_user.id}"
  end
  
  def unsubscribed
    # Cleanup when channel is closed
  end
  
  def receive(data)
    # Handle data sent from client
  end
end

# Broadcast to channel (from anywhere in app)
ActionCable.server.broadcast(
  "notifications:#{user.id}",
  { message: 'New notification', data: notification }
)

# config/cable.yml
development:
  adapter: async

production:
  adapter: redis
  url: <%= ENV.fetch("REDIS_URL") { "redis://localhost:6379/1" } %>
  channel_prefix: myapp_production
```

```javascript
// app/javascript/channels/notifications_channel.js
import consumer from "./consumer"

consumer.subscriptions.create("NotificationsChannel", {
  connected() {
    console.log("Connected to notifications channel");
  },
  
  disconnected() {
    console.log("Disconnected from notifications channel");
  },
  
  received(data) {
    console.log("Received:", data);
    // Update UI with new data
  }
});
```

### Laravel (Broadcasting with Pusher/Redis)

```bash
# Install Pusher (easiest option)
composer require pusher/pusher-php-server

# Or use Redis with Laravel Echo Server / Soketi
npm install -g laravel-echo-server
# or
npm install -g @soketi/soketi
```

```php
// .env
BROADCAST_DRIVER=pusher

PUSHER_APP_ID=your-app-id
PUSHER_APP_KEY=your-app-key
PUSHER_APP_SECRET=your-app-secret
PUSHER_APP_CLUSTER=mt1

// Or for Redis/Soketi
BROADCAST_DRIVER=redis
```

```bash
# Generate event
php artisan make:event NewNotification
```

```php
// app/Events/NewNotification.php
namespace App\Events;

use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class NewNotification implements ShouldBroadcast
{
    use InteractsWithSockets, SerializesModels;
    
    public function __construct(
        public $notification,
        public $userId,
    ) {}
    
    public function broadcastOn()
    {
        return new Channel('notifications.' . $this->userId);
    }
    
    public function broadcastWith()
    {
        return [
            'message' => 'New notification',
            'data' => $this->notification,
        ];
    }
}

// Broadcast event (from anywhere in app)
event(new NewNotification($notification, $user->id));
```

```javascript
// Install Laravel Echo and Pusher
npm install --save-dev laravel-echo pusher-js

// resources/js/bootstrap.js
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'pusher',
    key: import.meta.env.VITE_PUSHER_APP_KEY,
    cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    forceTLS: true
});

// Listen to events
Echo.channel(`notifications.${userId}`)
    .listen('NewNotification', (e) => {
        console.log('Received:', e);
        // Update UI with new data
    });
```

---

## Quick Reference: ActionCable → Laravel Broadcasting

| Feature | Rails (ActionCable) | Laravel (Broadcasting) |
|---------|---------------------|------------------------|
| **Generate** | `rails g channel Notifications` | `php artisan make:event NewNotification` |
| **Broadcast** | `ActionCable.server.broadcast(...)` | `event(new NewNotification(...))` |
| **Channel Name** | `"notifications:#{user_id}"` | `new Channel('notifications.' . $userId)` |
| **Client Library** | Built into Rails | Laravel Echo + Pusher/Socket.io |
| **Backend** | Redis (production) | Pusher, Redis, Ably, etc. |
| **Config** | `config/cable.yml` | `.env` + `config/broadcasting.php` |
| **Authentication** | `identified_by :current_user` | Channel authorization |
| **Private Channels** | Stream authorization | `PrivateChannel` |
| **Presence Channels** | Built-in | `PresenceChannel` |

---

## Channel Types

### Rails (ActionCable)

```ruby
# Public channel
class PublicNotificationsChannel < ApplicationCable::Channel
  def subscribed
    stream_from "public_notifications"
  end
end

# Private/authorized channel
class PrivateNotificationsChannel < ApplicationCable::Channel
  def subscribed
    # current_user available from connection
    stream_from "notifications:#{current_user.id}"
  end
end

# Presence channel (with custom implementation)
class ChatChannel < ApplicationCable::Channel
  def subscribed
    stream_from "chat:#{params[:room_id]}"
    # Track user presence manually
  end
  
  def unsubscribed
    # Remove user from presence list
  end
end
```

### Laravel (Broadcasting)

```php
// Public channel
public function broadcastOn()
{
    return new Channel('public-notifications');
}

// Private channel (requires authorization)
public function broadcastOn()
{
    return new PrivateChannel('notifications.' . $this->userId);
}

// Presence channel (tracks who is subscribed)
public function broadcastOn()
{
    return new PresenceChannel('chat.' . $this->roomId);
}
```

---

## Channel Authorization

### Rails (ActionCable)

```ruby
# app/channels/application_cable/connection.rb
module ApplicationCable
  class Connection < ActionCable::Connection::Base
    identified_by :current_user
    
    def connect
      self.current_user = find_verified_user
    end
    
    private
    
    def find_verified_user
      if verified_user = User.find_by(id: cookies.encrypted[:user_id])
        verified_user
      else
        reject_unauthorized_connection
      end
    end
  end
end

# Channel can access current_user
class NotificationsChannel < ApplicationCable::Channel
  def subscribed
    stream_from "notifications:#{current_user.id}"
  end
end
```

### Laravel (Broadcasting)

```php
// routes/channels.php
use Illuminate\Support\Facades\Broadcast;

// Public channel (no authorization)
Broadcast::channel('public-notifications', function () {
    return true;
});

// Private channel (user-specific)
Broadcast::channel('notifications.{userId}', function ($user, $userId) {
    return (int) $user->id === (int) $userId;
});

// Presence channel (with user data)
Broadcast::channel('chat.{roomId}', function ($user, $roomId) {
    if ($user->canJoinRoom($roomId)) {
        return [
            'id' => $user->id,
            'name' => $user->name,
            'avatar' => $user->avatar_url
        ];
    }
});
```

---

## Client-Side Implementation

### Rails (ActionCable)

```javascript
// app/javascript/channels/consumer.js
import { createConsumer } from "@rails/actioncable"
export default createConsumer()

// app/javascript/channels/notifications_channel.js
import consumer from "./consumer"

const subscription = consumer.subscriptions.create("NotificationsChannel", {
  connected() {
    console.log("Connected to notifications");
  },
  
  disconnected() {
    console.log("Disconnected");
  },
  
  received(data) {
    console.log("Received:", data);
    this.updateUI(data);
  },
  
  updateUI(data) {
    // Update DOM
    document.getElementById('notifications').innerHTML += 
      `<div>${data.message}</div>`;
  }
});

// Send data to server
subscription.send({ action: 'mark_as_read', id: 123 });

// Unsubscribe
subscription.unsubscribe();
```

### Laravel (Laravel Echo)

```javascript
// resources/js/bootstrap.js
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

window.Pusher = Pusher;
window.Echo = new Echo({
    broadcaster: 'pusher',
    key: import.meta.env.VITE_PUSHER_APP_KEY,
    cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    forceTLS: true
});

// Public channel
Echo.channel('public-notifications')
    .listen('PublicNotification', (e) => {
        console.log('Public notification:', e);
    });

// Private channel (requires authentication)
Echo.private(`notifications.${userId}`)
    .listen('NewNotification', (e) => {
        console.log('Private notification:', e);
        updateUI(e);
    });

// Presence channel
Echo.join(`chat.${roomId}`)
    .here((users) => {
        console.log('Currently in room:', users);
    })
    .joining((user) => {
        console.log('User joined:', user.name);
    })
    .leaving((user) => {
        console.log('User left:', user.name);
    })
    .listen('MessageSent', (e) => {
        console.log('New message:', e.message);
    });

// Leave channel
Echo.leave(`chat.${roomId}`);

function updateUI(data) {
    document.getElementById('notifications').innerHTML += 
        `<div>${data.message}</div>`;
}
```

---

## Broadcasting from Models

### Rails (ActionCable)

```ruby
# app/models/message.rb
class Message < ApplicationRecord
  belongs_to :user
  belongs_to :room
  
  after_create_commit { broadcast_message }
  
  private
  
  def broadcast_message
    ActionCable.server.broadcast(
      "chat:#{room_id}",
      {
        id: id,
        body: body,
        user: user.name,
        created_at: created_at
      }
    )
  end
end
```

### Laravel (Broadcasting)

```php
// app/Models/Message.php
namespace App\Models;

use App\Events\MessageSent;
use Illuminate\Database\Eloquent\Model;

class Message extends Model
{
    protected $dispatchesEvents = [
        'created' => MessageSent::class,
    ];
    
    public function user()
    {
        return $this->belongsTo(User::class);
    }
    
    public function room()
    {
        return $this->belongsTo(Room::class);
    }
}

// app/Events/MessageSent.php
class MessageSent implements ShouldBroadcast
{
    use InteractsWithSockets, SerializesModels;
    
    public function __construct(
        public Message $message
    ) {}
    
    public function broadcastOn()
    {
        return new PresenceChannel('chat.' . $this->message->room_id);
    }
    
    public function broadcastWith()
    {
        return [
            'id' => $this->message->id,
            'body' => $this->message->body,
            'user' => $this->message->user->name,
            'created_at' => $this->message->created_at,
        ];
    }
}
```

---

## Private Messaging Example

### Rails (ActionCable)

```ruby
# app/channels/chat_channel.rb
class ChatChannel < ApplicationCable::Channel
  def subscribed
    stream_from "chat:#{params[:room_id]}"
  end
  
  def speak(data)
    message = current_user.messages.create!(
      room_id: params[:room_id],
      body: data['message']
    )
    # Broadcasting happens via model callback
  end
end
```

```javascript
// Client
const chatChannel = consumer.subscriptions.create(
  { channel: "ChatChannel", room_id: roomId },
  {
    received(data) {
      appendMessage(data);
    },
    
    speak(message) {
      this.perform('speak', { message: message });
    }
  }
);

document.querySelector('#send-btn').addEventListener('click', () => {
  const input = document.querySelector('#message-input');
  chatChannel.speak(input.value);
  input.value = '';
});
```

### Laravel (Broadcasting)

```php
// app/Http/Controllers/MessageController.php
public function store(Request $request, Room $room)
{
    $message = $room->messages()->create([
        'user_id' => auth()->id(),
        'body' => $request->body,
    ]);
    
    // MessageSent event automatically broadcasts
    
    return response()->json($message, 201);
}
```

```javascript
// Client
Echo.join(`chat.${roomId}`)
    .listen('MessageSent', (e) => {
        appendMessage(e);
    });

document.querySelector('#send-btn').addEventListener('click', async () => {
    const input = document.querySelector('#message-input');
    
    await fetch(`/api/rooms/${roomId}/messages`, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${token}`
        },
        body: JSON.stringify({ body: input.value })
    });
    
    input.value = '';
});
```

---

## Broadcasting Drivers

### Rails (ActionCable)

```yaml
# config/cable.yml
development:
  adapter: async

test:
  adapter: test

production:
  adapter: redis
  url: <%= ENV.fetch("REDIS_URL") { "redis://localhost:6379/1" } %>
  channel_prefix: myapp_production
```

### Laravel (Broadcasting)

```php
// config/broadcasting.php
'default' => env('BROADCAST_DRIVER', 'pusher'),

'connections' => [
    'pusher' => [
        'driver' => 'pusher',
        'key' => env('PUSHER_APP_KEY'),
        'secret' => env('PUSHER_APP_SECRET'),
        'app_id' => env('PUSHER_APP_ID'),
        'options' => [
            'cluster' => env('PUSHER_APP_CLUSTER'),
            'encrypted' => true,
        ],
    ],
    
    'redis' => [
        'driver' => 'redis',
        'connection' => 'default',
    ],
    
    'log' => [
        'driver' => 'log',
    ],
],
```

---

## Testing

### Rails (ActionCable)

```ruby
RSpec.describe NotificationsChannel, type: :channel do
  it "subscribes to a stream" do
    user = create(:user)
    subscribe(room_id: 42)
    
    expect(subscription).to be_confirmed
    expect(subscription).to have_stream_from("notifications:#{user.id}")
  end
  
  it "broadcasts messages" do
    expect {
      ActionCable.server.broadcast("notifications:1", message: "Hello")
    }.to have_broadcasted_to("notifications:1")
  end
end
```

### Laravel (Broadcasting)

```php
use Illuminate\Support\Facades\Event;

public function test_event_is_broadcast()
{
    Event::fake();
    
    $notification = Notification::factory()->create();
    
    event(new NewNotification($notification, 1));
    
    Event::assertDispatched(NewNotification::class, function ($e) {
        return $e->userId === 1;
    });
}
```

---

## Remember

1. **ActionCable** built into Rails, **Broadcasting** requires setup in Laravel
2. **Redis** recommended for production in both frameworks
3. **Pusher** easiest option for Laravel (managed service)
4. **Laravel Echo** is the client library (like ActionCable JS)
5. **Presence channels** track who's subscribed (useful for "who's online")
6. **Private channels** require authentication/authorization
7. **Broadcasting** can be queued in Laravel for better performance
8. **ActionCable** uses WebSocket connections directly
9. **Soketi** is free, open-source Pusher alternative for Laravel
10. **Both frameworks** support Redis, making scaling easier
