# EntityUtil Class Documentation

## Overview
The `EntityUtil` class is a utility class for Minecraft plugin development, designed to streamline interactions with entities in the Bukkit API. It provides various methods to handle entity attributes, states, and teleportation.

---

## Methods

### `getBowFromArrow(final Arrow arrow): ItemStack`
**Description:**  
Retrieves the `ItemStack` representing the bow from which the specified arrow was shot.

**Parameters:**  
- `arrow`: The `Arrow` entity whose originating bow is to be determined.

**Returns:**  
- The `ItemStack` of the bow if available, or `null` if no valid metadata is present.

**Details:**  
This method accesses the metadata of the arrow with the key `"shot-from"`. If the value is an instance of `ItemStack`, it returns it as the bow used to shoot the arrow.

---

### `getAttribute(@NonNull LivingEntity entity, @NonNull Attribute attribute): double`
**Description:**  
Fetches the current value of a specific attribute from a living entity.

**Parameters:**  
- `entity`: The `LivingEntity` from which the attribute is retrieved.  
- `attribute`: The specific `Attribute` to fetch.

**Returns:**  
- The current value of the attribute, or `0.0` if the attribute is unavailable.

**Details:**  
Retrieves the `AttributeInstance` for the given attribute and returns its current value. If the attribute does not exist, the method returns `0.0`.

---

### `getAttributeBase(@NonNull LivingEntity entity, @NonNull Attribute attribute): double`
**Description:**  
Retrieves the base value of a specific attribute from a living entity.

**Parameters:**  
- Same as `getAttribute`.

**Returns:**  
- The base value of the attribute, or `0.0` if the attribute is unavailable.

**Details:**  
This method behaves similarly to `getAttribute` but returns the base value instead of the current value.

---

### `isUnderWater(final Entity entity): boolean`
**Description:**  
Checks whether an entity is underwater.

**Parameters:**  
- `entity`: The `Entity` to check.

**Returns:**  
- `true` if the entity is underwater, otherwise `false`.

**Details:**  
The method adapts based on server type (Paper or Folia) and version. For servers running Minecraft 1.19.0 or newer, it uses updated methods like `isInWater()`.

---

### `isFixed(final ItemDisplay itemDisplay): boolean`
**Description:**  
Checks if the `ItemDisplay` has its transform set to `FIXED`.

**Parameters:**  
- `itemDisplay`: The `ItemDisplay` to evaluate.

**Returns:**  
- `true` if the transform is set to `FIXED`, otherwise `false`.

---

### `isNone(final ItemDisplay itemDisplay): boolean`
**Description:**  
Checks if the `ItemDisplay` has its transform set to `NONE`.

**Parameters:**  
- Same as `isFixed`.

**Returns:**  
- `true` if the transform is set to `NONE`, otherwise `false`.

---

### `teleport(final Location location, final Entity entity, final PlayerTeleportEvent.TeleportCause cause): void`
**Description:**  
Teleports an entity to a specific location with a defined teleportation cause.

**Parameters:**  
- `location`: The destination `Location`.  
- `entity`: The `Entity` to teleport.  
- `cause`: The teleportation reason (`PlayerTeleportEvent.TeleportCause`).

**Details:**  
If the server is Paper or Folia running version 1.19.4 or newer, it attempts to use asynchronous teleportation. Otherwise, synchronous teleportation is used.

---

### `teleport(final Location location, final Entity entity): void`
**Description:**  
Teleports an entity to a specific location using the `PLUGIN` teleportation cause.

**Parameters:**  
- `location`: The destination `Location`.  
- `entity`: The `Entity` to teleport.

**Details:**  
Calls the overloaded `teleport` method, passing `PlayerTeleportEvent.TeleportCause.PLUGIN` as the reason.

---

## Suggestions for Improvement

### Code Enhancements
1. **Error Handling:**  
   - Add null checks for input parameters to avoid `NullPointerException`.
   - Ensure metadata lists are not empty to prevent `IndexOutOfBoundsException` in `getBowFromArrow`.

2. **Refactoring:**  
   - Move version-specific checks to a separate utility class for better maintainability.

3. **Expand Functionality:**  
   - Add methods to modify entity metadata for greater flexibility.  
   - Introduce utility methods for attribute manipulation.

4. **Testing:**  
   - Implement unit tests for edge cases, especially for version-specific logic and teleportation methods.

---

## Example Usage

```java
// Example 1: Retrieve the bow used to shoot an arrow
Arrow arrow = ...; // Get an arrow instance from an event
ItemStack bow = EntityUtil.getBowFromArrow(arrow);

if (bow != null) {
    System.out.println("This arrow was shot from a bow!");
}

// Example 2: Get the maximum health of a living entity
LivingEntity entity = ...; // Any LivingEntity instance
double maxHealth = EntityUtil.getAttribute(entity, Attribute.GENERIC_MAX_HEALTH);

System.out.println("Max Health: " + maxHealth);

// Example 3: Teleport an entity
Location destination = new Location(world, 100, 65, 200);
EntityUtil.teleport(destination, entity, PlayerTeleportEvent.TeleportCause.PLUGIN);