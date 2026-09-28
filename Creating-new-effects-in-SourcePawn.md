SourcePawn effects are compiled into the plugin and can use anything SourceMod offers. They need more setup than [VScript effects](https://github.com/Mikusch/ChaosModTF2/wiki/Creating-new-effects-in-VScript), but only they can change how Chaos itself runs.

Before you write any code, check whether an existing class or script already covers your idea with different `data`. See [Adding effects without code](https://github.com/Mikusch/ChaosModTF2/wiki/Effect-Configuration#adding-effects-without-code).

The example on this page tints every player with a color from the config.

## Config entry

Every effect starts as an entry in [effects.cfg](https://github.com/Mikusch/ChaosModTF2/blob/master/addons/sourcemod/configs/chaos/effects.cfg). The section name is the effect's unique ID, and `effect_class` is the prefix of your callback functions.

```
	"feeling_blue"
	{
		"name"			"#Chaos_Effect_FeelingBlue"
		"duration"		"60"
		"effect_class"	"TintPlayers"
		"data"
		{
			"color"		"64 64 255 255"
		}
	}
```

Callbacks are looked up by class, not by ID, so one class can back several entries that only differ in their `data`. See [Effect Configuration](https://github.com/Mikusch/ChaosModTF2/wiki/Effect-Configuration) for the other keys and for adding the `name` phrase.

## Writing the effect

Create a file in [scripting/chaos/effects](https://github.com/Mikusch/ChaosModTF2/tree/master/addons/sourcemod/scripting/chaos/effects) named after the class in snake case, like `tint_players.sp`. Meta effects go in the `meta` subfolder and need `"meta" "1"` in their entry. See [Meta effects](https://github.com/Mikusch/ChaosModTF2/wiki/Effect-Configuration#meta-effects).

Each callback is a `public` function named `<effect_class>_<Callback>`, for example `TintPlayers_OnStart`. Names are case-sensitive and the compiler doesn't check callback signatures, so copy them exactly from [Callbacks](https://github.com/Mikusch/ChaosModTF2/wiki/Creating-new-effects-in-SourcePawn#callbacks). All callbacks are optional. If none of them can be found, the entry is skipped with an error, but a single misspelled callback is silently ignored.

Declare helper functions and file-level variables `static`, because all effect files are compiled together as part of `chaos.sp` and their names can clash otherwise. Values that belong to one entry go in `effect.state`, not in globals. See [The ChaosEffect struct](https://github.com/Mikusch/ChaosModTF2/wiki/Creating-new-effects-in-SourcePawn#the-chaoseffect-struct).

```sourcepawn
#pragma semicolon 1
#pragma newdecls required

public void TintPlayers_GetClaims(ChaosEffect effect, ArrayList claims)
{
	claims.PushString("player:render_color");
}

public bool TintPlayers_OnStart(ChaosEffect effect)
{
	KeyValues kv = effect.OpenData();
	if (!kv)
		return false;

	int color[4];
	kv.GetColor4("color", color);
	effect.state.SetArray("color", color, sizeof(color));

	for (int client = 1; client <= MaxClients; client++)
	{
		if (!IsClientInGame(client))
			continue;

		SetEntityRenderColor(client, color[0], color[1], color[2], color[3]);
	}

	return true;
}

public void TintPlayers_OnPlayerSpawn(ChaosEffect effect, int client)
{
	int color[4];
	if (!effect.state.GetArray("color", color, sizeof(color)))
		return;

	SetEntityRenderColor(client, color[0], color[1], color[2], color[3]);
}

public void TintPlayers_OnEnd(ChaosEffect effect)
{
	for (int client = 1; client <= MaxClients; client++)
	{
		if (!IsClientInGame(client))
			continue;

		SetEntityRenderColor(client);
	}
}
```

* `GetClaims` gives every entry of the class the same claim, so a second entry with another color can't run alongside this one and reset its tint when it ends.
* `OnStart` refuses to start if the entry has no `data`. It keeps the color in `effect.state` and tints everyone on the server.
* `OnPlayerSpawn` reads the color back from `state` to tint players who spawn later, such as players who just joined.
* `OnEnd` resets everyone to the default color.

## Including the effect

Add an `#include` for your file to [chaos.sp](https://github.com/Mikusch/ChaosModTF2/blob/master/addons/sourcemod/scripting/chaos.sp), in the meta effects or regular effects section, sorted alphabetically by file name. There's nothing else to register.

```sourcepawn
#include "chaos/effects/tint_players.sp"
```

## Building and testing

Compile `chaos.sp`, not your effect file. You need the include files of the dependencies listed in the [README](https://github.com/Mikusch/ChaosModTF2#requirements). Make sure it compiles without warnings. The [CI build](https://github.com/Mikusch/ChaosModTF2/blob/master/.github/workflows/main.yml) shows the exact compiler flags.

Run `sm plugins reload chaos` to load your code and reread `effects.cfg`, then start your effect with `sm_chaos_forceeffect <id>`. See [Admin commands](https://github.com/Mikusch/ChaosModTF2/wiki/Server-Setup#admin-commands) and [Debugging](https://github.com/Mikusch/ChaosModTF2/wiki/Server-Setup#debugging).

## The ChaosEffect struct

Every callback receives a `ChaosEffect` as its first parameter, defined in [data.sp](https://github.com/Mikusch/ChaosModTF2/blob/master/addons/sourcemod/scripting/chaos/data.sp). The members you'll use most:

* `id` is the entry's section name and `name` is its `name` key.
* `duration` is the configured duration, `0.0` for one-shots. `current_duration` is the length of the current activation after meta effects changed it, and is already set in `OnStart`.
* `OpenData()` returns the entry's `data` section as `KeyValues`, rewound to the top. It returns `null` if the entry has no `data` section, so always check.
* `state` is a `StringMap` for values your callbacks share while the effect runs.

Treat the struct as read-only. Every callback gets its own copy, so assigning to a field changes nothing outside your callback. The handles inside it point to the real objects, so what you put into `state` sticks. Never `delete` any of them.

Keep every value that belongs to one entry in `state`, such as a setting you read from `data` or a value you roll in `OnStart`, and read it back in callbacks that receive the effect. Don't put these values in `static` globals. `state` belongs to the entry and is cleared for you, while a static is shared by every entry of your class and keeps its last value after the effect ends. Statics are only for things that are the same for every entry, like ConVars you cache in `Initialize`.

`state` is cleared after a timed effect ends and on every map start, but not before `OnStart`, so set every key you rely on in `OnStart`.

## Callbacks

Unless its description below says otherwise, a callback only runs while a timed effect is active, so one-shot effects never get it.

### Lifecycle

```sourcepawn
public bool MyEffect_Initialize(ChaosEffect effect)
public void MyEffect_GetClaims(ChaosEffect effect, ArrayList claims)
public void MyEffect_OnMapStart(ChaosEffect effect)
public bool MyEffect_OnStart(ChaosEffect effect)
public void MyEffect_OnStartPost(ChaosEffect effect)
public float MyEffect_Update(ChaosEffect effect)
public void MyEffect_OnEnd(ChaosEffect effect)
```

* **Initialize** runs once per effect class when the plugin loads, not once per entry. It receives the first entry that uses the class, so don't read per-entry `data` here. Use it for setup the whole class shares, like caching ConVars or creating detours. Return `false` or throw an error to disable every entry of the class.
* **GetClaims** runs once per entry when the plugin loads, after `Initialize`. Push claim strings into `claims` to add them to the entry's `claims` key. It receives the entry, so claims can depend on its `data`. See [Claims and conflicts](https://github.com/Mikusch/ChaosModTF2/wiki/Effect-Configuration#claims-and-conflicts).
* **OnMapStart** runs on every map start for every loaded entry, active or not, including disabled ones. Use it to add files to the downloads table.
* **OnStart** runs when the effect is about to start, one-shots included. Precache what the effect uses here, so its assets only load once it runs. Return `false` or throw an error to refuse, for example when the map doesn't support it. A refused start doesn't call `OnEnd`, so undo anything you already changed.
* **OnStartPost** runs after the effect has started, one-shots included. A timed effect is active by now. It can't refuse the start.
* **Update** runs repeatedly while the effect is active, also outside of active rounds. Return the delay in seconds until the next call. `0.0` uses `sm_chaos_effect_update_interval` and a negative value runs it again next frame.
* **OnEnd** runs when a timed effect stops, because its time ran out or because something ended it early, like an admin, a conflicting forced effect, a map change, the plugin unloading or being disabled, or the same effect being forced again. Undo everything the effect changed. `state` is still readable here. It also runs right after `OnStart`, even for a one-shot, if the entry's `script_file` refuses to start.

### Game events

```sourcepawn
public void MyEffect_OnClientPutInServer(ChaosEffect effect, int client)
public void MyEffect_OnPlayerSpawn(ChaosEffect effect, int client)
public void MyEffect_OnPlayerSpawnPost(ChaosEffect effect, int client)
public void MyEffect_OnPostInventoryApplication(ChaosEffect effect, int client)
public void MyEffect_OnRoundStart(ChaosEffect effect)
public void MyEffect_OnEntityCreated(ChaosEffect effect, int entity, const char[] classname)
public void MyEffect_OnEntityDestroyed(ChaosEffect effect, int entity)
public Action MyEffect_OnPlayerRunCmd(ChaosEffect effect, int client, int &buttons, int &impulse, float vel[3], float angles[3], int &weapon, int &subtype, int &cmdnum, int &tickcount, int &seed, int mouse[2])
public void MyEffect_OnConditionAdded(ChaosEffect effect, int client, TFCond condition)
public void MyEffect_OnConditionRemoved(ChaosEffect effect, int client, TFCond condition)
```

These are mostly used to re-apply what `OnStart` did to players who join, respawn or lose it.

| Callback | Runs when |
|---|---|
| `OnClientPutInServer` | A client joins the server |
| `OnPlayerSpawn` | The `player_spawn` event fires |
| `OnPlayerSpawnPost` | One frame after `player_spawn`, if the player is still connected |
| `OnPostInventoryApplication` | The `post_inventory_application` event fires after a player's loadout is applied |
| `OnRoundStart` | The `teamplay_round_start` event fires. Active effects carry over into the new round. |
| `OnEntityCreated`, `OnEntityDestroyed` | An entity is created or destroyed |
| `OnPlayerRunCmd` | A client's user command is processed |
| `OnConditionAdded`, `OnConditionRemoved` | A player gains or loses a TF2 condition |

`OnPlayerRunCmd` works like the SourceMod forward. Changes to the by-reference parameters and arrays apply to the command, and effects that started later see them. Return `Plugin_Changed` if you changed something, `Plugin_Handled` to block the command, or `Plugin_Continue` otherwise. The plugin uses the highest `Action` of all active effects.

### Modifiers

```sourcepawn
public void MyEffect_ModifyTimerSpeed(ChaosEffect effect, float &speed)
public void MyEffect_ModifyEffectDuration(ChaosEffect effect, float &duration)
public bool MyEffect_ModifyEffectName(ChaosEffect effect, char[] name, int maxlength)
```

These let an effect change how Chaos itself behaves. The [meta effects](https://github.com/Mikusch/ChaosModTF2/tree/master/addons/sourcemod/scripting/chaos/effects/meta) use them.

* **ModifyTimerSpeed** runs every frame while the effect timer is running. `speed` is the time added to the regular effect timer this frame. Scale it to make new effects come faster or slower.
* **ModifyEffectDuration** runs when another timed effect is about to start while this one is active, before that effect's `OnStart`. The resulting `duration` becomes the starting effect's `current_duration`, and `0.0` or less falls back to its configured duration.
* **ModifyEffectName** runs whenever this effect's name is displayed, including every HUD refresh and while a one-shot is still listed, so keep it cheap. Copy a new name into `name` and return `true` to show it, or return `false` to show the configured name. If the new name is a phrase, it's translated for each client.

## Hooks, helpers and other effects

Prefer the callbacks above over your own SDKHooks, sound hooks, detours or timers, because those don't receive the effect and can't read its `state`. If you really need one, look the effect up with `bool GetActiveEffectByClass(const char[] szEffectClass, ChaosEffect effect)` from [chaos.sp](https://github.com/Mikusch/ChaosModTF2/blob/master/addons/sourcemod/scripting/chaos.sp). It fills `effect` with an active entry of that class and returns `false` if none is active.

[modify_pitch.sp](https://github.com/Mikusch/ChaosModTF2/blob/master/addons/sourcemod/scripting/chaos/effects/modify_pitch.sp) shows the pattern. It adds its sound hooks in `OnStart`, removes them in `OnEnd`, and its hooks read the pitch from `state` through `GetActiveEffectByClass`.

The lookup only ever finds one entry, so give every entry of the class the same claim in `GetClaims`, as both examples do, to stop two of them from running at once.

To start other effects, or to end all active ones, follow the [meta effects](https://github.com/Mikusch/ChaosModTF2/tree/master/addons/sourcemod/scripting/chaos/effects/meta) and do it from `OnStart`, `Update` or a timer. Some other callbacks are called from loops that don't expect the list of active effects to change.

Before writing your own helpers, check [util.sp](https://github.com/Mikusch/ChaosModTF2/blob/master/addons/sourcemod/scripting/chaos/util.sp). For detours and SDK calls, see [dhooks.sp](https://github.com/Mikusch/ChaosModTF2/blob/master/addons/sourcemod/scripting/chaos/dhooks.sp), [sdkcalls.sp](https://github.com/Mikusch/ChaosModTF2/blob/master/addons/sourcemod/scripting/chaos/sdkcalls.sp) and [gamedata/chaos.txt](https://github.com/Mikusch/ChaosModTF2/blob/master/addons/sourcemod/gamedata/chaos.txt).
