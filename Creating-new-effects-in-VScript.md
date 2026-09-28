VScript effects are Squirrel scripts. They need no compiling, and Chaos loads your script again every time the effect starts.

Before you write one, check whether an existing class or script already does what you want with different `data`, as described in [Adding effects without code](https://github.com/Mikusch/ChaosModTF2/wiki/Effect-Configuration#adding-effects-without-code). For the config keys that all effects share, see [Effect Configuration](https://github.com/Mikusch/ChaosModTF2/wiki/Effect-Configuration).

Scripts can't hook into Chaos itself, for example to change other effects' durations. That needs a SourcePawn class. See [Creating new effects in SourcePawn](https://github.com/Mikusch/ChaosModTF2/wiki/Creating-new-effects-in-SourcePawn).

## Config entry

Add an entry to [effects.cfg](https://github.com/Mikusch/ChaosModTF2/blob/master/addons/sourcemod/configs/chaos/effects.cfg) and point `script_file` at your script. This is the entry for the [example](https://github.com/Mikusch/ChaosModTF2/wiki/Creating-new-effects-in-VScript#example) at the end of this page:

```
	"taunt_on_kill"
	{
		"name"			"#Chaos_Effect_TauntOnKill"
		"duration"		"60"
		"script_file"	"taunt_on_kill"
	}
```

- `script_file` is the file name in [scripts/vscripts/chaos/effects](https://github.com/Mikusch/ChaosModTF2/tree/master/scripts/vscripts/chaos/effects) without `.nut`. Use lowercase snake_case file names like the existing scripts.
- Leave out `duration` or set it to `0` to make a [one-shot](https://github.com/Mikusch/ChaosModTF2/wiki/Effect-Configuration#one-shots).
- Several entries can use the same script with different `data`.
- A script can't declare claims in code. If your effect changes something other effects also touch, list [claims](https://github.com/Mikusch/ChaosModTF2/wiki/Effect-Configuration#claims-and-conflicts) in the `claims` key.

### Data

For script effects, `data` is a string that holds a Squirrel table literal. A KeyValues `data` section only reaches SourcePawn classes, never the script.

```
		"data"			"{ chance = 0.5 }"
```

Read it with `Chaos_GetData("chance", 1.0)`, which falls back to the default if the key is missing. See [The effect scope](https://github.com/Mikusch/ChaosModTF2/wiki/Creating-new-effects-in-VScript#the-effect-scope).

The string can't see anything defined in your script. If it doesn't compile, throws an error or doesn't evaluate to a table, the script gets an empty table. See [Data](https://github.com/Mikusch/ChaosModTF2/wiki/Effect-Configuration#data) for how it is evaluated and quoted.

## The effect scope

Every time the effect starts, your file is included into a new table, the effect scope. Everything you define in the file lives there, so your names never clash with other effects. Code at file level runs on every start. Use it for precaching and for file-level `local` settings.

Chaos adds these to the scope:

| Name | Value |
|---|---|
| `Chaos_EffectId` | The effect ID, the section name in `effects.cfg` |
| `Chaos_EffectName` | The name of the scope in the root table. This is not the display name. |
| `Chaos_Data` | The table from `data`, or an empty table if there is none |
| `Chaos_GetData(key, default_val)` | `Chaos_Data[key]` if the key exists, `default_val` otherwise. Pass both arguments. |

`Chaos_Data` and `Chaos_GetData` are added after your file has run, so read data inside functions, not at file level.

Keep your state in the scope or in file-level `local` variables. Each effect ID gets its own scope, so entries that share a script can't overwrite each other's values. The scope is deleted when the effect ends, so nothing carries over to the next activation. Avoid globals created with `::`. They are shared by every effect and stay after your effect ends.

The constants in [const.nut](https://github.com/Mikusch/ChaosModTF2/blob/master/scripts/vscripts/chaos/const.nut) and the helpers in [util.nut](https://github.com/Mikusch/ChaosModTF2/blob/master/scripts/vscripts/chaos/util.nut) are global, so every effect can use them without an include.

## Callbacks

Chaos calls up to three functions in your scope. All of them are optional and take no arguments.

```squirrel
function ChaosEffect_OnStart()
{
	// Return false to refuse to start
	if (!GameModeUsesCurrency())
		return false
}

function ChaosEffect_Update()
{
	// Return the delay until the next call
}

function ChaosEffect_OnEnd()
{
	// Undo everything your effect changed
}
```

### ChaosEffect_OnStart

Called once when the effect starts.

- Return nothing, `null` or `true` to start. Return `false` to refuse.
- If you refuse, `ChaosEffect_OnEnd` is never called and the scope is deleted right away. Undo anything you already changed before you return `false`.
- A script file that is missing or fails to load also refuses the start.
- An error inside `ChaosEffect_OnStart` refuses it too, but the scope isn't deleted, so your event handlers keep running until the effect starts again or the map changes. Return `false` instead of relying on an error.
- If the effect was picked at random, Chaos tries another effect instead.

### ChaosEffect_Update

Called repeatedly while a timed effect is active, including during setup and while waiting for players. The return value sets the delay until the next call:

| Return value | Next call |
|---|---|
| nothing, `null` or `0` | after `sm_chaos_effect_update_interval` seconds |
| a positive number | after that many seconds |
| `CHAOS_UPDATE_EVERY_FRAME` or any negative number | on the next server frame |

The return value never ends the effect.

### ChaosEffect_OnEnd

Called once when a timed effect ends, whether its duration ran out or it was ended early, for example with `sm_chaos_expire` or by a map change. The scope is deleted right after.

Deleting the scope removes your functions and event handlers, but nothing else. Undo everything else here, such as changes to players, entities you spawned and think functions you added. Effects carry over into new rounds, and a round restart can remove entities you spawned, so check stored entity handles with `IsValid()` before you use them.

## One-shot effects

In a [one-shot](https://github.com/Mikusch/ChaosModTF2/wiki/Effect-Configuration#one-shots), only `ChaosEffect_OnStart` runs, and the scope is deleted as soon as it returns. `ChaosEffect_Update` and `ChaosEffect_OnEnd` never run, and your event handlers only catch events fired during `ChaosEffect_OnStart` itself. Anything that calls into the scope by name later fails because the scope no longer exists.

## Game events and script hooks

Define `OnGameEvent_<event>`, `OnScriptHook_<hook>` or `OnScriptEvent_<event>` functions at file level. [chaos.nut](https://github.com/Mikusch/ChaosModTF2/blob/master/scripts/vscripts/chaos.nut) registers them when the effect starts, before `ChaosEffect_OnStart`, and they stop firing once the scope is deleted. They run in your effect scope, so they can use `Chaos_GetData` and your other functions. Functions you add later, for example inside a callback, are not registered.

Don't call `__CollectGameEventCallbacks` or `ClearGameEventCallbacks` yourself.

Effects that change players usually also define `OnGameEvent_player_spawn` to re-apply the change to players who spawn while the effect is active. The scripts in [scripts/vscripts/chaos/effects](https://github.com/Mikusch/ChaosModTF2/tree/master/scripts/vscripts/chaos/effects) show the pattern.

Think functions and the `RunScriptCode` and `CallScriptFunction` inputs run in the entity's scope, so they can't find your functions by name. Copy the function into the entity's scope before you use it as a think function, or call back into your effect through `Chaos_EffectName`:

```squirrel
EntFireByHandle(player, "RunScriptCode", Chaos_EffectName + ".ApplyToPlayer(self)", -1, null, null)
```

A copied function can still read your file-level `local` variables.

## Combining with an effect class

An entry can set both `effect_class` and `script_file`. The class's `OnStart` and `OnEnd` each run before the script's, and if the script refuses to start, the class's `OnEnd` undoes its changes.

## Example

Whoever gets a kill is forced to taunt. Save it as `scripts/vscripts/chaos/effects/taunt_on_kill.nut` and add the entry from [Config entry](https://github.com/Mikusch/ChaosModTF2/wiki/Creating-new-effects-in-VScript#config-entry):

```squirrel
function OnGameEvent_player_death(params)
{
	if (params.death_flags & TF_DEATHFLAG_DEADRINGER)
		return

	if (params.attacker == params.userid)
		return

	local attacker = GetPlayerFromUserID(params.attacker)
	if (attacker == null)
		return

	attacker.Taunt(TAUNT_BASE_WEAPON, 0)
}
```

Then add a phrase for `#Chaos_Effect_TauntOnKill`, as described in [Names and translations](https://github.com/Mikusch/ChaosModTF2/wiki/Effect-Configuration#names-and-translations).

- Chaos registers the event handler when the effect starts and drops it with the scope when the effect ends. Nothing else changes, so the script needs no other callbacks.
- The Dead Ringer check skips fake deaths, so a spy's feign isn't given away.
- Suicides are skipped, and `attacker` is `null` for kills by the world. `Taunt` already ignores players who can't taunt right now, for example because they are dead or already taunting.

## Testing

Your script is loaded again on every start, so after editing it, forcing the effect again with `sm_chaos_forceeffect <id>` is enough. After editing `effects.cfg`, `chaos.nut`, `const.nut` or `util.nut`, run `sm plugins reload chaos`.

See [Admin commands](https://github.com/Mikusch/ChaosModTF2/wiki/Server-Setup#admin-commands) for the commands and [Debugging](https://github.com/Mikusch/ChaosModTF2/wiki/Server-Setup#debugging) for where script errors show up.
