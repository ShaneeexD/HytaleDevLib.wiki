# WorldHelper

Convenient utilities for world operations and thread-safe execution.

## Overview

**What it does:**
- Executes tasks on the world's main thread
- Provides player management (get players, count)
- Broadcasts messages to all players
- Queries world state (paused, tick count)
- Simplifies logging with proper HytaleLogger API usage
- Tick tracking and delayed task execution
- Time and day system management

**When to use:**
- Need thread-safe world operations
- Broadcasting server messages
- Logging debug/warning/error messages
- Checking world state or player counts
- Scheduling delayed or periodic tasks
- Working with game time and day/night cycles

## See Full Documentation

For complete WorldHelper documentation with all methods and examples, see the [Library Documentation](https://github.com/ShaneeexD/HytaleDevLib/blob/plugin/README_LIBRARY.md#worldhelper-methods).

## Quick Examples

### Execute on World Thread
```java
WorldHelper.executeOnWorldThread(world, () -> {
    // Any world operations here are thread-safe
});
```

### Broadcast Messages
```java
WorldHelper.broadcastMessage(world, Message.raw("Server restart in 5 minutes!"));
```

### Tick Tracking
```java
// Run every second (20 ticks)
WorldHelper.onTickInterval(world, 20, currentTick -> {
    WorldHelper.log(world, "One second passed, tick: " + currentTick);
});

// Wait 3 seconds before executing
WorldHelper.waitTicks(world, 60, () -> {
    WorldHelper.broadcastMessage(world, Message.raw("Welcome!"));
});
```

### Time and Day System
```java
// Check if it's daytime
if (WorldHelper.isDaytime(world)) {
    WorldHelper.log(world, "It's daytime!");
}

// Get current hour
int hour = WorldHelper.getCurrentHour(world);

// Set time to noon
WorldHelper.setDayTime(world, 0.5);
```

## See Also

- [EventHelper](EventHelper) - For event handling
- [EntityHelper](EntityHelper) - For entity operations
- [Home](Home) - Back to main page
