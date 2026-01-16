# HytaleDevLib

A utility library that simplifies common Hytale modding tasks by providing tested helpers, utilities, and workarounds for the Hytale API.

## Documentation

- **[Library Documentation](Library-Documentation)** - Complete HytaleDevLib API reference and usage guide

## Features

This project provides a comprehensive utility library for Hytale modding with helpers for:
- **Event handling** - Item drops, pickups, player joins
- **Entity management** - Teleportation, proximity searches, player homes, entity iteration
- **World operations** - Tick tracking, messaging, logging
- **ECS component manipulation** - Type-safe component operations

## Quick Start

```java
// Example: Detect item drops
EventHelper.onItemDrop(plugin, (itemId, quantity) -> {
    WorldHelper.log(world, "Dropped: " + itemId + " x" + quantity);
});

// Example: Teleport all cows to a location
List<Entity> allEntities = EntityHelper.getAllEntities(world);
for (Entity entity : allEntities) {
    if ("Cow".equals(EntityHelper.getEntityType(entity))) {
        EntityHelper.teleport(entity, new Vector3d(100, 64, 100));
    }
}
```

## Links

- [GitHub Repository](https://github.com/ShaneeexD/Hytale-Example-Project)
- [Hytale Modding Docs](https://hytalemodding.dev)
- [Hytale API Reference](https://hytale-api.netlify.app)
