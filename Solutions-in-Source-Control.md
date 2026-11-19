# Solutions in source control

ppdo-cli keeps Dataverse solutions in git without pac. Four commands replace `pac solution clone`, `sync`, `unpack` and `pack`, and they write the same files, byte for byte, so a repo can move between pac and ppdo-cli.

| Command | Does | Talks to Dataverse? |
|---|---|---|
| `dv solution clone` | Exports a solution into a new project folder | Yes (read) |
| `dv solution sync` | Re-exports a solution into an existing folder, writing only what changed | Yes (read) |
| `dv solution unpack` | Unpacks a solution zip into a folder | No |
| `dv solution pack` | Packs a folder into a solution zip | No |

## Start: clone a solution

```
ppdo-cli dv solution clone MySolution --folder solutions/MySolution --env dev
```

This creates:

```
solutions/MySolution/
  MySolution.cdsproj
  .gitignore
  src/            the unpacked solution
```

By default it exports both the unmanaged and the managed solution (`--package-type both`), as pac does. `--no-project` writes just the unpacked solution, with no `.cdsproj`. For very large solutions, `--async` uses export jobs, and `--max-wait <minutes>` sets how long to wait (60 by default).

## Keep it up to date: sync

After you change the solution in the environment:

```
ppdo-cli dv solution sync solutions/MySolution --env dev
```

`sync` writes only the files that changed, and deletes the files of components that are no longer in the solution (`--keep-stale` keeps them). It works on a folder made by `clone`, `unpack` or pac.

To check whether the repo matches the environment without writing anything:

```
ppdo-cli dv solution sync solutions/MySolution --env dev --check
```

`--check` prints what would change and exits with code 6 if anything would. Use it in a pipeline to catch changes that were made in the environment but not committed.

Each command prints file counts (`added`, `changed`, `deleted`, `stale`, `unchanged`) and up to 100 paths of each.

## Build a zip: pack

```
ppdo-cli dv solution pack solutions/MySolution --save out/MySolution.zip
```

- Packing the same folder twice gives the same bytes.
- A folder unpacked as `both` packs unmanaged unless you pass `--package-type managed` or `both`. `both` writes `MySolution.zip` and `MySolution_managed.zip`.
- Like pac, `pack` stops (exit code 2) when a component in the folder isn't a root component in `Other/Solution.xml`, because the import would fail. Add the component to the solution in the environment, and sync again.

### Projects with PCF controls and plug-ins

A `.cdsproj` folder packs the way `dotnet build` does. `pack` first builds the project's PCF (`.pcfproj`) and plug-in (`.csproj`) references, then packs their output with `src`:

- `--configuration <name>` picks the build configuration (`Debug` by default). `--no-build` uses the last build.
- Each plug-in `.dll` replaces the registered assembly with the same full name. Name, version and key must match; to add a new assembly, register it in the environment and sync first.
- `--remap-plugins` updates the assembly records when a `.dll`'s version or key changed.
- This needs the .NET SDK, and Node for PCF controls.

## Unpack a zip

When you already have a zip, for example from a release:

```
ppdo-cli dv solution unpack MySolution.zip --folder solutions/MySolution
```

The package type is read from the zip. `--package-type both` unpacks `MySolution.zip` and the `MySolution_managed.zip` beside it (or `--managed-zip <file>`). `--check` works as for `sync`.

## Mapping files

`--map <map.xml>` uses a SolutionPackager mapping file, to keep some files (for example web resources or plug-in builds) somewhere else in the repo. `pack` reads mapped files from where the map points. `unpack`, `clone` and `sync` don't write mapped files, and never delete them as stale. A `.cdsproj`'s `SolutionPackageMapFilePath` is used by default.

## A typical flow

1. Make changes in your dev environment.
2. `ppdo-cli dv solution sync solutions/MySolution --env dev`
3. Review and commit the changed files.
4. In the pipeline: `ppdo-cli dv solution pack solutions/MySolution --save out/MySolution.zip --package-type managed`, then import it (see [Moving solutions between environments](Moving-Solutions-Between-Environments) and [Running in pipelines](Running-in-Pipelines)).

All options: [Dataverse: solutions](Dataverse-Solution-Commands).

To keep the configuration data of the solution in git too, see [Configuration data in source control](Configuration-Data-in-Source-Control).
