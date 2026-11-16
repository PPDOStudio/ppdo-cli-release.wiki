# Registering plug-ins from attributes

ppdo-cli registers Dataverse plug-ins from attributes on the plug-in classes. You declare each step, image, Custom API and workflow activity in the code, next to the plug-in it runs, and one command makes a development environment match. It replaces spkl, and it also reads spkl's `CrmPluginRegistration` attributes, so a spkl project works without code changes.

> Available from the release after 1.0.0-beta.1.

| Command | Does | Talks to Dataverse? |
|---|---|---|
| `dv plugin inspect` | Reads and checks the attributes of a built plug-in DLL | No |
| `dv plugin register` | Makes a development environment match the attributes | Yes (write) |
| `dv plugin migrate` | Prints the new attributes for classes that use spkl attributes | Yes (read) |

ppdo-cli reads the DLL's metadata itself. It does not load the DLL, so it needs no .NET and runs on Windows, macOS and Linux.

## Development environments only

`dv plugin register` is for development environments. It puts your plug-in changes into an unmanaged solution, so `dv solution sync` takes them to source control. Test and production get the plug-ins through the solution, with `dv solution pack` and `dv solution import` (see [Solutions in source control](Solutions-in-Source-Control) and [Moving solutions between environments](Moving-Solutions-Between-Environments)).

Put test and production in a `read-only` group. Then `register` cannot write there (see [Safety modes](Safety-Modes)).

## Set up the attributes

The attribute classes are one file, `PluginRegistration.cs`. It ships with the `ppdo-cli-plugins` skill (see [AI agents and skills](AI-Agents-and-Skills)): an agent copies it into your plug-in project, or you can copy it yourself from the skill folder. You can change its namespace, but not the names or the numbers in it: ppdo-cli checks them when it reads the DLL.

The classes are `internal`, so your plug-in gets no new dependency.

## Declare the registrations

```csharp
[PluginStep(Messages.Update, "account",
    Mode = Mode.Asynchronous,
    Columns = new[] { "name", "telephone1" },
    PreImage = new[] { "name" },
    PostImage = new[] { "name", "telephone1" },
    Id = "6f1c2a4e-0b7d-4c1e-9a52-3d8e7f6b1a90")]
[PluginStep(Messages.Create, "account", Stage = Stage.PreOperation, Id = "b2d94e17-5c3a-4f86-8e0b-71a9c4d2e5f3")]
public sealed class AccountPlugin : IPlugin { }

[CustomApi("contoso_CalculateRisk", DisplayName = "Calculate risk", Id = "0c5e8a31-9f24-4b7d-a6e1-58d3b2c9f704")]
[CustomApiInput("Threshold", ApiType.Integer, Optional = true, Id = "e7a41b98-2d6c-4e53-b0f8-9c1a7d35e216")]
[CustomApiOutput("Score", ApiType.Decimal, Id = "3b9f0d6a-71e4-4c28-8a5d-e4f26b1c0937")]
public sealed class CalculateRisk : IPlugin { }

[WorkflowActivity("Send reminder", Group = "Contoso")]
public sealed class SendReminder : CodeActivity { }
```

- Only the message and the table are constructor arguments. Everything else is a named property with a default: `PostOperation`, synchronous, order 1, all columns.
- Columns are lists, not comma-separated text. `"*"` in an image is all columns.
- Give each step, Custom API, request parameter and response property an `Id`: a new GUID for that row. With the id in the code, every development environment and every solution export has the same id. A row without an `Id` gets a new GUID when it is created, and ppdo-cli warns you.
- A value you don't set for `Description`, `Configuration`, `SecureConfig` or `RunAs` is left as it is in the environment, so a registration never removes a value someone set by hand.
- `SecureConfig` and `RunAs` are aliases. The values come from `.ppdo-cli.json` (below), so a secret is never in the DLL.

Check the build:

```
ppdo-cli dv plugin inspect bin/Release/net462/Contoso.Plugins.dll
```

It prints each class with its registrations, and the errors and warnings. It needs no environment.

## Register

Always look at the plan first:

```
ppdo-cli dv plugin register bin/Release/net462/Contoso.Plugins.dll --solution ContosoCore --dry-run --env dev
```

The output lists each row with its action (`create`, `update`, `move`, `ok`, `add to solution`, ...) and the `warnings`. If it can't be applied as it stands, `blocked` says why. Then run it without `--dry-run`:

```
ppdo-cli dv plugin register bin/Release/net462/Contoso.Plugins.dll --solution ContosoCore --env dev
ppdo-cli dv solution sync solutions/ContosoCore --env dev
```

- `--solution` adds the assembly, the steps and the Custom APIs with their parameters and properties to that unmanaged solution. Without it, they are only in the default solution and a solution export doesn't include them.
- `--assembly`, `--steps` and `--apis` do only those parts. After changing step attributes only, `--steps` doesn't upload the DLL again. No part option means all three.
- The changes go in two all-or-nothing batches: first the assembly, plug-in types and Custom APIs, then the steps, images and solution adds. If the second batch fails, run the same command again to finish.

## When register stops

`register` exits with code 6 and changes nothing when:

| What it found | What you can do |
|---|---|
| A step, image or plug-in type is registered but not in the code | `--prune` deletes them (needs `full`); `--keep-undeclared` leaves the steps and images |
| A Custom API column that can't change after creation has changed (binding, bound table, is-function, steps allowed, workflow-enabled; a parameter's type, table or optional) | `--force` deletes and creates it (needs `full`) |

ppdo-cli never deletes a Custom API, a request parameter or a response property without `--force`. It moves a Custom API to another plug-in class with no flag. It never changes managed or hidden rows.

**Renaming a plug-in class.** Keep the `Id` of each step. The old class is still registered, so `register` stops; run it with `--prune`. Each step is deleted with the old class and made again with the same id on the new class, and a Custom API on the old class moves to the new one.

A DLL in which no class has a registration attribute stops `register`, so a wrong build can't remove the registrations. Classes that an `exclude` pattern names are left as they are.

## Project settings

A `plugins` section in `.ppdo-cli.json` lets one command register every assembly of the project:

```json
{
  "dataverse": "dev",
  "plugins": {
    "assemblies": [
      { "path": "src/Plugins/bin/Release/net462/Contoso.Plugins.dll", "solution": "ContosoCore", "exclude": ["Contoso.Plugins.Old*"] }
    ],
    "runAs": { "integration": { "dev": "svc-integration@contoso.com" } },
    "secureConfig": { "apiKey": "CONTOSO_API_KEY" }
  }
}
```

```
ppdo-cli dv plugin register --dry-run
ppdo-cli dv plugin register
```

- `runAs`: for each alias, the user (id or domain name) in each environment.
- `secureConfig`: for each alias, the environment variable that holds the value.
- `--solution` on the command line wins over the file; `--no-solution` turns it off for one run.
- ppdo-cli uses the nearest `.ppdo-cli.json` that has a `plugins` section, so a file in a subfolder that only pins environments doesn't hide it.

## Moving from spkl

`dv plugin register` reads spkl attributes as they are: give it the DLL and `--solution`. `spkl.json` is not read. Two things differ from spkl: a registered step that is not in the code stops the command (spkl deleted it), and a missing Custom API or message filter is an error (spkl only warned).

To move a class to the new attributes, copy `PluginRegistration.cs` into the project, then:

```
ppdo-cli dv plugin migrate bin/Release/net462/Contoso.Plugins.dll --env dev
```

For each spkl class it prints the new attributes, with the `Id` of each step in the environment, so nothing is created again. Replace the `CrmPluginRegistration` attributes with that text. `not_converted` lists what the new attributes can't express (an image of type Both, two images of one type, Offline); those classes keep their spkl attributes, and one assembly can have both kinds.

## Related

- [Dataverse: flows, plug-ins and configuration](Dataverse-Automation-Commands#dv-plugin) for every option
- [AI agents and skills](AI-Agents-and-Skills) for the `ppdo-cli-plugins` skill
