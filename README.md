# ChienGodVS

ChienGodVS is a C++ project built BOF port from [GodPotato](https://github.com/BeichenDream/GodPotato).

## Source Note

```c
static char usage[] =
	"============================================================================================\n"
	"Use: GhienGod [token] [-cmd <command>] [-pipe <name>]\n"
	"Argument       Description\n"
	"(none)         Run \"cmd /c whoami\" as SYSTEM.\n"
	"token          Keep compatibility keyword (runs default command as SYSTEM).\n"
	"-cmd <cmd>     Run a command as SYSTEM in a spawned process.\n"
    
	"help,-h,--help,/?  Show this help.\n"
	"\n"
	"Examples:\n"
	"GhienGod\n"
	"GhienGod token\n"
	"GhienGod -cmd \"cmd /c whoami /priv\"\n"
	"GhienGod -cmd \"cmd /c whoami\" -pipe \"mycustompipe\"\n"
	"============================================================================================\n";
```


## Build

The solution can be built with MSBuild:

```powershell
msbuild .\ChienGod.slnx /p:Configuration=Debug /p:Platform=x64
msbuild .\ChienGod.slnx /p:Configuration=Release /p:Platform=x64
```

## Behavior

- The entry point is `main`, which forwards arguments to `go()`.
- The default command is `cmd /c whoami`.
- Command and pipe parsing is handled in `ChienGod.cpp`.

## TODO
- arg to provid `-clsid`
- add stack layer spoofing 