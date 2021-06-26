## Commands
Commands are listed along with the permission(s) required to run them.
* `/pw`
  * View information about the resource (name, version, author), and also a list of available commands.
  * No permission required.
* `/pw create <world> <normal/nether/end> [optional settings ...]`
  * `<world>` = the name of your world. e.g. `CoolWorld`
  * `<normal/nether/end>` = the environment of the world.
  * Optional Settings
    * Settings are optional arguments that you can specify when creating a world. For example, if you wanted a superflat world, you would specify the World Type as being `flat`, so the setting would be `-t:flat`.
    * You can specify as many settings as you want, they must be separated by a space and must use the correct format. e.g. superflat without structures: `-t:flat -gs:false`.
    * List of settings:
      * `-s:` seed. Spigot only allows me to accept numbers for the seed. e.g. `-s:1234567890`
      * `-t:` world type. can specify `flat` for superflat, `largebiomes` for large biomes or `amplified` for amplified terrain.
      * `-g:` generator. if you have a custom generator plugin e.g. RealisticWorldGenerator then you can specify the plugin's name e.g. `-g:Realistic_World`.
      * `-gs:` should the world generate structures such as villages? specify `true` or `false`.
  * Example Commands
    * Normal world: `/pw create NormalWorld normal`
    * Normal world with custom seed: `/pw create SeedWorld normal -s:3157139856348768`
    * Superflat world: `/pw create superflat normal -t:flat`
    * Amplified world with no generated structures: `/pw create ampNoGS normal -t:amplified -gs:false`
    * Nether world: `/pw create NetherWorld nether`
    * World with custom generator (e.g. void): `/pw create VoidWorld normal -g:void-generator`
    * Normal world with large biomes: `/pw create LargeBiomes normal -t:largebiomes`
    * End world: `/pw create EndWorld end`
  * Requires permission `phantomworlds.create`
* `/pw unload <world`
  * Unloads the world from your server, so you can modify it or delete it if you want.
  * To reload an unloaded world, restart your server or create a world with `/pw create` under the same name of the world you unloaded (make sure you match capital letters, etc.)
  * Requires permission `phantomworlds.unload`
* `/pw teleport/tp <world> [player]`
  * can use either `teleport` or `tp`, same command.
  * teleports the sender to the world - if a player is specified, it will teleport the player to the world instead.
  * Requires permission `phantomworlds.teleport` to teleport self.
  * Requires permission `phantomworlds.teleport.others` to teleport other players.
* `/pw list`
  * Lists all loaded worlds.
  * Requires permission `phantomworlds.list`
* `/pw spawn [player]`
  * Teleports the sender or the specified player to their current world's spawn point.
  * Requires permission `phantomworlds.spawn` to teleport self.
  * Requires permission `phantomworlds.spawn.others` to teleport other players.
* `/pw setspawn`
  * Sets the sender's current world's spawn point.
  * Requires permission `phantomworlds.setspawn`

## Permissions
Here are the permissions that were not listed in the Commands section above:
* `phantomworlds.*`
  * Contains all of the plugin's permissions.
  * Given to operators by default: therefore operators have all PhantomWorlds permissions by default.
* `phantomworlds.vanishbypass`
  * Users with this permission will have their commands not factor in if the user can or can't see vanished players.