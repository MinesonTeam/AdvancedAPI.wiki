AdvancedCommand

Advanced class for managing commands in Minecraft. It extends the functionality of CommandExecutor and TabCompleter, providing additional methods for customizing commands, subcommands, arguments, and handlers.

Core Methods

Command Information
	•	getName(): Returns the name of the command.
	•	getPermission(): Returns the permission required to execute the command.
	•	getPermissionMessage(): Returns the message displayed when the player lacks the necessary permission.
	•	getCommand(): Returns the Command object associated with this command.
	•	getAliases(): Returns a list of command aliases (shortcuts).

Command Configuration

All methods return the AdvancedCommand object for method chaining.
	•	description(String description): Sets the command description.
	•	label(String label): Sets the command label.
	•	permission(String permission): Sets the required permission for the command.
	•	permissionMessage(String permissionMessage): Sets the message displayed when permission is denied.
	•	usage(String usage): Defines the usage template for the command.
	•	addAlias(String alias): Adds a single alias for the command.
	•	addAliases(String... aliases): Adds multiple aliases for the command.

Subcommands Management
	•	getSubCommands(): Returns a map of subcommands (Map<String, ICommand>).
	•	getSubCommand(String subCommandName): Retrieves a specific subcommand by its name.
	•	subCommand(ICommand subCommand): Adds a single subcommand.
	•	subCommands(ICommand... subCommands): Adds multiple subcommands.

Arguments Management
	•	getArguments(): Returns a list of arguments (List<Argument<?>>).
	•	getArgument(String argumentName): Retrieves a specific argument by its name.
	•	argument(Argument<T> argument): Adds a single argument to the command.
	•	arguments(Argument<?>... arguments): Adds multiple arguments.

Executors and Completers
	•	getExecutors(): Returns a list of command executors.
	•	getCompleters(): Returns a list of tab completers.
	•	execute(CommandExecutor executor): Adds a command execution handler.
	•	complete(TabCompleter completer): Adds a tab completion handler.

Additional Methods
	•	hasPermission(CommandSender sender): Checks if the sender has the required permissions to execute the command.
	•	register(): Registers the command using CommandUtil.registerCommand().

Example Usage

‘’’
new AdvancedCommand()
    .description("Example command")
    .label("example")
    .permission("example.use")
    .permissionMessage("You don't have permission!")
    .addAlias("ex")
    .argument(new StringArgument("player"))
    .execute((sender, args) -> {
        sender.sendMessage("Command executed!");
        return true;
    })
    .complete((sender, args) -> List.of("player1", "player2")).register();
‘’’

Benefits of Using
	•	Streamlined setup and management of commands with method chaining.
	•	Easy addition of subcommands and arguments.
	•	Separation of execution and tab completion logic.