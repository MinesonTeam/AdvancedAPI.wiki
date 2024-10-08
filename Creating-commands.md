# Command registration
```
// Create our command
new SimpleCommand("broadcastmsg")
    .permission("broadcast")                                     // Required permissions
    .execute((sender, command, label, args) -> {
        String message = args.get(0, String.class, "MinesonAPI");
        Bukkit.getServer().broadcastMessage(message);
    })
    .register();
```