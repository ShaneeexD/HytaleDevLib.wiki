# EventHelper

Simplified event registration for common game events. Handles the boilerplate of registering global event listeners and parsing transaction data.

## Overview

**What it does:**
- Registers event listeners without manual EventRegistry calls
- Parses `LivingEntityInventoryChangeEvent` transactions to extract item details
- Provides callbacks for item drops, pickups, crafting, player joins, chat, and disconnects

**When to use:**
- Detecting when players drop, pick up, or craft items
- Tracking player join/disconnect events
- Monitoring chat messages
- Avoiding manual transaction string parsing

## Available Methods

### onItemDrop(plugin, callback)

Detects when a player drops an item from their inventory.

**Callback Parameters:**
- `String itemId` - The item ID that was dropped
- `int quantity` - The actual quantity dropped (not the full stack size)

**Example:**
```java
EventHelper.onItemDrop(this, (itemId, quantity) -> {
    getLogger().at(Level.INFO).log("Item dropped: " + itemId + " x" + quantity);
    // Example: Track dropped items, spawn custom effects, etc.
});
```

### onItemPickup(plugin, callback)

Detects when a player picks up an item.

**Callback Parameters:**
- `String itemId` - The item ID that was picked up
- `int quantity` - The quantity picked up

**Example:**
```java
EventHelper.onItemPickup(this, (itemId, quantity) -> {
    getLogger().at(Level.INFO).log("Player picked up: " + itemId + " x" + quantity);
    // Example: Award achievements, track collection progress
});
```

### onPlayerJoinWorld(plugin, callback)

Fires when a player joins the world.

**Callback Parameters:**
- `World world` - The world the player joined

**Example:**
```java
EventHelper.onPlayerJoinWorld(this, world -> {
    getLogger().at(Level.INFO).log("Player joined world: " + world.getName());
    // Example: Send welcome message, initialize player data
});
```

### onPlayerChat(plugin, callback)

Detects when a player sends a chat message.

**Callback Parameters:**
- `String username` - The player's username
- `String message` - The chat message content

**Example:**
```java
EventHelper.onPlayerChat(this, (username, message) -> {
    getLogger().at(Level.INFO).log(username + " said: " + message);
    // Example: Chat filtering, command detection, logging
});
```

### onPlayerDisconnect(plugin, callback)

Fires when a player disconnects from the server.

**Callback Parameters:**
- `String username` - The username of the player who disconnected

**Example:**
```java
EventHelper.onPlayerDisconnect(this, (username) -> {
    getLogger().at(Level.INFO).log(username + " left the server");
    // Example: Save player data, broadcast leave message
});
```

### onCraftRecipe(plugin, callback)

Detects when a player crafts an item.

**Callback Parameters:**
- `String outputItemId` - The crafted item ID (e.g., "Bench_Campfire", "Weapon_Arrow_Crude")
- `int quantity` - The quantity crafted

**How it works:**
- Detects crafting through `LivingEntityInventoryChangeEvent` transaction patterns
- Distinguishes crafting from regular item pickups by analyzing transaction structure
- Crafting creates two transactions: materials removed, then crafted item added
- Only the crafted item (output) is reported, not the materials consumed

**Example:**
```java
EventHelper.onCraftRecipe(this, (outputItemId, quantity) -> {
    getLogger().at(Level.INFO).log("Player crafted: " + quantity + "x " + outputItemId);
    
    // Example: Track crafting statistics
    if (outputItemId.contains("Weapon_")) {
        // Player crafted a weapon
        incrementWeaponsCrafted();
    }
    
    // Example: Give bonus items for specific crafts
    if ("Bench_Campfire".equals(outputItemId)) {
        // Give extra torches when crafting campfire
        InventoryHelper.giveItem(player, "Furniture_Crude_Torch", 4);
    }
});
```

**Use Cases:**
- Crafting statistics and achievements
- Custom crafting rewards or bonuses
- Economy systems (track item creation)
- Recipe unlock progression
- Crafting restrictions or limits
- Material consumption tracking

## Complete Usage Example

```java
@Override
protected void setup() {
    getLogger().at(Level.INFO).log("Setting up plugin...");
    
    // Register all event listeners
    EventHelper.onPlayerChat(this, (username, message) -> {
        getLogger().at(Level.INFO).log("[Chat] " + username + ": " + message);
    });
    
    EventHelper.onItemDrop(this, (itemId, quantity) -> {
        getLogger().at(Level.INFO).log("[Drop] " + quantity + "x " + itemId);
    });
    
    EventHelper.onItemPickup(this, (itemId, quantity) -> {
        getLogger().at(Level.INFO).log("[Pickup] " + quantity + "x " + itemId);
    });
    
    EventHelper.onCraftRecipe(this, (outputItemId, quantity) -> {
        getLogger().at(Level.INFO).log("[Craft] " + quantity + "x " + outputItemId);
    });
    
    EventHelper.onPlayerDisconnect(this, (username) -> {
        getLogger().at(Level.INFO).log("[Disconnect] " + username + " left");
    });
}
```

## See Also

- [EcsEventHelper](EcsEventHelper) - For block-related events
- [WorldHelper](WorldHelper) - For world operations
- [Home](Home) - Back to main page
