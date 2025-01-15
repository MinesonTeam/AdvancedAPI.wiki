EntityUtil Class Documentation

Overview

The EntityUtil class is a utility class designed to facilitate common operations related to entities within a Minecraft plugin. It provides methods for retrieving attributes, handling entity states, and managing teleportation, thereby streamlining interactions with the Bukkit API.

Methods
	1.	getBowFromArrow(final Arrow arrow): ItemStack
	•	Description: Retrieves the ItemStack representing the bow from which the specified arrow was shot.
	•	Parameters:
	•	arrow — The Arrow entity whose origin bow is to be determined.
	•	Returns: The ItemStack of the bow if available; otherwise, null.
	•	Implementation Details: This method checks the metadata of the arrow for a key named "shot-from". If the associated value is an instance of ItemStack, it returns this value as the bow used to shoot the arrow.
	2.	getAttribute(@NonNull LivingEntity entity, @NonNull Attribute attribute): double
	•	Description: Fetches the current value of a specified attribute from a living entity.
	•	Parameters:
	•	entity — The LivingEntity from which the attribute value is retrieved.
	•	attribute — The specific Attribute to be fetched.
	•	Returns: The current value of the attribute, or 0.0 if the attribute is not present.
	•	Implementation Details: The method obtains the AttributeInstance for the specified attribute from the entity. If the instance exists, it returns its current value; otherwise, it returns 0.0.
	3.	getAttributeBase(@NonNull LivingEntity entity, @NonNull Attribute attribute): double
	•	Description: Retrieves the base value of a specified attribute from a living entity.
	•	Parameters: Identical to those in getAttribute.
	•	Returns: The base value of the attribute, or 0.0 if the attribute is not present.
	•	Implementation Details: Similar to getAttribute, but returns the base value of the attribute instead of the current value.
	4.	isUnderWater(final Entity entity): boolean
	•	Description: Determines whether a given entity is currently underwater.
	•	Parameters:
	•	entity — The Entity to be checked.
	•	Returns: true if the entity is underwater; otherwise, false.
	•	Implementation Details: The method checks if the server is running Paper and if the version is 1.19.0 or higher. Depending on these conditions, it uses the appropriate method to determine if the entity is in water.
	5.	isFixed(final ItemDisplay itemDisplay): boolean
	•	Description: Checks if an ItemDisplay has its transform set to FIXED.
	•	Parameters:
	•	itemDisplay — The ItemDisplay instance to be evaluated.
	•	Returns: true if the transform is FIXED; otherwise, false.
	•	Implementation Details: Compares the ItemDisplayTransform of the itemDisplay to ItemDisplay.ItemDisplayTransform.FIXED.
	6.	isNone(final ItemDisplay itemDisplay): boolean
	•	Description: Checks if an ItemDisplay has its transform set to NONE.
	•	Parameters: Same as isFixed.
	•	Returns: true if the transform is NONE; otherwise, false.
	•	Implementation Details: Compares the ItemDisplayTransform of the itemDisplay to ItemDisplay.ItemDisplayTransform.NONE.
	7.	teleport(final Location location, final Entity entity, final PlayerTeleportEvent.TeleportCause cause): void
	•	Description: Teleports an entity to a specified location with a given teleportation cause.
	•	Parameters:
	•	location — The destination Location for the teleportation.
	•	entity — The Entity to be teleported.
	•	cause — The TeleportCause for the event.
	•	Implementation Details: The method checks if the server is running Paper or Folia and if the version is 1.19.4 or higher. Based on these conditions, it decides whether to use asynchronous teleportation or the standard synchronous method.
	8.	teleport(final Location location, final Entity entity): void
	•	Description: Teleports an entity to a specified location using PLUGIN as the teleportation cause.
	•	Parameters: Same as the previous method, excluding cause.
	•	Implementation Details: This method calls the overloaded teleport method, passing PlayerTeleportEvent.TeleportCause.PLUGIN as the cause.