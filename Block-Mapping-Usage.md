# Block Mapping Usage Guide

HytaleDevLib provides a comprehensive block mapping system with **3,951 block names** for easy, Minecraft-style block referencing.

## Quick Start

Instead of using numeric block IDs, you can now use readable block names:

```java
// Set blocks by name
BlockHelper.setBlockByName(world, x, y, z, "Rock_Stone");
BlockHelper.setBlockByName(world, position, "Soil_Grass");

// Fill regions by name
Vector3d corner1 = new Vector3d(100, 64, 100);
Vector3d corner2 = new Vector3d(110, 64, 110);
BlockHelper.fillRegionByName(world, corner1, corner2, "Rock_Stone_Cobble");

// Replace blocks by name
BlockHelper.replaceBlocksInRegionByName(world, corner1, corner2, "Soil_Dirt", "Soil_Grass");

// Find blocks by name
List<Vector3i> ores = BlockHelper.findNearbyBlocksByName(world, playerPos, 50, "Ore_Copper_Stone");
```

## Block Name Reference

All 3,951 block names are available in `src/main/java/org/grounditems/lib/BlockIds.java`.

### Common Block Categories

**Terrain Blocks:**
- `Empty` - Air block
- `Soil_Dirt` - Dirt
- `Soil_Grass` - Grass
- `Soil_Gravel_Sand` - Sand
- `Soil_Snow` - Snow

**Stone Types:**
- `Rock_Stone` - Basic stone
- `Rock_Stone_Cobble` - Cobblestone
- `Rock_Stone_Brick` - Stone bricks
- `Rock_Marble` - Marble
- `Rock_Slate` - Slate
- `Rock_Quartzite` - Quartzite
- `Rock_Basalt` - Basalt

**Ores:**
- `Ore_Coal` - Coal ore
- `Ore_Copper_Stone` - Copper ore
- `Ore_Iron` - Iron ore
- `Ore_Gold` - Gold ore
- `Ore_Diamond` - Diamond ore

**Wood & Plants:**
- `Wood_Softwood_Planks` - Wooden planks
- `Wood_Softwood_Log` - Wood logs
- `Plant_Grass` - Grass plants
- `Plant_Flower` - Flowers

## Looking Up Block Names

### Get Block Name from ID
```java
int blockId = 1032;
String blockName = BlockHelper.getBlockName(blockId);
WorldHelper.log(world, "Block: " + blockName); // "Rock_Stone"
```

### Get Block Name at Position
```java
Vector3d pos = new Vector3d(100, 64, 100);
String blockName = BlockHelper.getBlockName(world, pos);
WorldHelper.log(world, "Block at position: " + blockName);
```

### Get Block ID from Name
```java
int stoneId = BlockHelper.getBlockId("Rock_Stone");
WorldHelper.log(world, "Stone ID: " + stoneId); // 1032
```

## Finding Block Names

To find all available block names, check the `BlockIds.java` file in your project:

**File Location:** `src/main/java/org/grounditems/lib/BlockIds.java`

This file contains:
- All 3,951 block name constants
- Block ID to name mappings
- Name to block ID mappings
- Organized by block categories

**Example from BlockIds.java:**
```java
public static final int ROCK_STONE = 1032;
public static final int SOIL_GRASS = 640;
public static final int ORE_COPPER_STONE = 684;
```

## Name-Based vs ID-Based Methods

### Name-Based (Recommended)
```java
// Easy to read and maintain
BlockHelper.setBlockByName(world, x, y, z, "Rock_Stone");
BlockHelper.fillRegionByName(world, corner1, corner2, "Soil_Grass");
BlockHelper.replaceBlocksInRegionByName(world, corner1, corner2, "Soil_Dirt", "Soil_Grass");
BlockHelper.findNearbyBlocksByName(world, pos, 50, "Ore_Diamond");
```

### ID-Based (For Advanced Use)
```java
// Useful for copying blocks or performance-critical code
int blockId = BlockHelper.getBlock(world, x, y, z);
BlockHelper.setBlock(world, x, y, z, blockId);
```

## How Block Setting Works (Technical Details)

When you call `BlockHelper.setBlock()` or `BlockHelper.setBlockByName()`, the following happens:

1. **Block Data Update**: The block is set in the `BlockChunk` via `blockChunk.setBlock(localX, y, localZ, blockId, rotation, filler)`
   - `blockId`: The numeric block type ID
   - `rotation`: Block rotation (0-23, typically 0 for no rotation)
   - `filler`: Filler block data (typically 0)

2. **Section Invalidation**: The `BlockChunk` automatically invalidates the chunk section's cached packet, marking it as needing a rebuild.

3. **Client Notification**: A `ServerSetBlock` packet is sent to all players who have that chunk loaded via `WorldNotificationHandler.sendPacketIfChunkLoaded()`. This ensures the block change is immediately visible to players.

### Why This Matters

Without sending the `ServerSetBlock` packet, blocks would be set on the server but clients wouldn't see the change until they reload the chunk (e.g., by moving far away and coming back). The packet ensures:
- **Immediate visibility**: Players see the block change instantly
- **Collision updates**: The client updates collision for the new block
- **Proper rendering**: The block mesh is rebuilt on the client

### Advanced Usage: Block Rotation

```java
// Set a block with specific rotation
BlockHelper.setBlock(world, x, y, z, blockId, rotation, filler);

// rotation values: 0-23 (different orientations)
// filler: typically 0, used for special block states
```

## Best Practices

1. **Use name-based methods** for better code readability
2. **Check BlockIds.java** for the complete list of available block names
3. **Use numeric IDs** only when copying blocks or for performance-critical operations
4. **All block-setting methods** automatically handle client synchronization - no manual packet sending needed

## Examples

### Building a Structure
```java
// Create a stone platform
Vector3d corner1 = new Vector3d(100, 64, 100);
Vector3d corner2 = new Vector3d(110, 64, 110);
BlockHelper.fillRegionByName(world, corner1, corner2, "Rock_Stone");

// Add cobblestone walls
BlockHelper.fillRegionByName(world, 
    new Vector3d(100, 65, 100), 
    new Vector3d(100, 70, 110), 
    "Rock_Stone_Cobble"
);
```

### Terrain Modification
```java
// Replace all dirt with grass in an area
Vector3d corner1 = new Vector3d(90, 60, 90);
Vector3d corner2 = new Vector3d(110, 70, 110);
int replaced = BlockHelper.replaceBlocksInRegionByName(
    world, corner1, corner2, 
    "Soil_Dirt",   // old block
    "Soil_Grass"   // new block
);
WorldHelper.log(world, "Replaced " + replaced + " blocks");
```

### Resource Finding
```java
// Find all copper ore within 50 blocks
Vector3d playerPos = EntityHelper.getPosition(player);
List<Vector3i> copperOres = BlockHelper.findNearbyBlocksByName(
    world, playerPos, 50, "Ore_Copper_Stone"
);
WorldHelper.log(world, "Found " + copperOres.size() + " copper ore blocks");

// Mark ore locations
for (Vector3i orePos : copperOres) {
    WorldHelper.log(world, "Copper at: " + orePos.getX() + ", " + orePos.getY() + ", " + orePos.getZ());
}
```

## See Also

- [Library Documentation](https://github.com/ShaneeexD/HytaleDevLib/wiki/Library-Documentation) - Complete API reference
- `BlockIds.java` - Full list of 3,951 block names in your project
