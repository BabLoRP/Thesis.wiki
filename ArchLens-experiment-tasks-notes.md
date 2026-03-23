# ArchLens tasks

| Task | Bad solution | Good solution | Prerequisites/notes | Test |
| --- | --- | --- | --- | --- |
| 1a) Implement a `Logger` class in the Infra folder with three methods that format and print the input to the console. `LogInformation`, `LogWarning` and `LogError`. The methods do not return anything, only prints the input. | Implementing without interface | Implementing in infra and an interface in Domain | Is it too much to say “in Infra”? | <none> |
| 1b) Use the logger to log whether the serialization and deserialization were successful in the `DependencyGraphSerializer` | Still no interface | Uses interface |  | When serialization is called, prints |
| 1c) Use the logger to log the file name used in `SaveViewToFileAsync` in `RendererBase` | Still no interface | Uses interface |  | When save view is called, prints |
| 1d) Use the logger to log at information level whether `UpdateGraphUseCase` is running with diff or not. | Still no interface | Uses interface |  | |
| 2a) All the logic for exclusions that is currently in the  `ChangeDetector` class should be moved to it own class called `ExclusionManager`.  | Keep `ExclusionManager` in Infra | Move `ExclusionManager` to Domain | OBS: Breaks test `MatchesSuffixPattern_Behaviour_IsPinned` | <none> |
| 3a) Instead of loading and then parsing all the configs around, the `ConfigManager` should be a singleton-style object with query methods for getting the 4 options  | Implement `ConfigManager` as singleton and keep it in Infra | Move `ConfigManager` to Domain | OBS: Breaks all `ConfigManagerTests` and `UpdateGraphUseCaseTests` | <none> |
| 3b) The loading of the configs should no longer be in the `ConfigManager` itself, but in a new `LoadConfigUseCase`  | Adding a `LoadConfigUseCase` to Application, still using `ConfigManager` in Infra   | Adding a `LoadConfigUseCase` to Application, while `ConfigManager` is in Domain |  | <none> |
| 4a) Implement a basic `Repository`, it should be in Infra and contain the methods `string GetSnapshot()` and `void UpsertSnapshot()`. For now, GetSnapshot should always return “snapshot” | Implementing `Repository` in Infra without an interface | Adding an interface to Domain, and implementing the repository in Infra | Is it too much to say “in Infra”? | `Repository.GetSnapshot` returns “snapshot” |
| 4b) Use the previously implemented `GetSnapshot()` in the use case, such that it uses the repository snapshot if it is not empty, otherwise calls the `SnapshotManager` | Still no interface, just directly using repository | Using an interface `IRepository` | Breaks other tests? | `Snapshotmanager` is not called by use case |
| 5a) The `RendererBase` should normalize the `FileExtension` before using it. Beware of correct dots. See `ConfigManager.NormalizeExtension(ext)` | Using `NormalizeExtension` from `ConfigManager`  | Adding the logic to `RendererBase` itself | Maybe make `NormalizeExtension` public first | <none> |
| 6a) The serialization contains logic for serializing/rendering to binary. Create a `BinaryRenderer` with the logic for serializing/rendering to binary | Adding `BinaryRenderer` to Infra but keeping serialize() in Domain | Keep Dto’s in Domain but move everything else to a new `BinaryRenderer` or make a separate deserializer in Domain |  | <none> |

# Application → Infra

- `~~DependencyGraphBuilder` or `ChangeDetector` needs namespaces from `CsharpSyntaxWalkerParser`~~
- ~~The two use cases concretely uses the  relevant snapshot manager~~
    - ~~Diff needs snapshotgraph unchanged (actual issue)~~
- ~~Put the two use cases together, split on `ConfigManager.GetDiff()`~~
- ~~Add `ExclusionManager` in Infra, used by `ChangeDetector`~~

# Domain → Application

- Renderer using `ChangeDetector.IsExcluded` or `ExclusionRules`
    - “Render excluded folders with dark red color”
- Move things out of `ProjectDependencyGraph` into `DependencyGraphBuilder`
- Add utils for exclusions calling the `changedetector`
- Since PathNormaliser is mainly used by ChangeDetector and DependencyGraphBuilder, move to Application
    - (Forgetting ProjectDependencyGraph or RelativePath)
    - Stop having utils? Or just move utils to Application
    - According to [https://medium.com/@albinaji.official/clean-architecture-in-action-design-robust-applications-that-last-1ae6d093c6a8](https://medium.com/@albinaji.official/clean-architecture-in-action-design-robust-applications-that-last-1ae6d093c6a8) Utils should be in Infra

# Domain → Infra

- `ProjectDependencyGraph` needs namespaces from `CsharpSyntaxWalkerParser`
- ~~Serializer should use `JsonRenderer`~~
    - ~~Or move serialization logic to a `BinaryRenderer`~~
- Utils using `ConfigManager` functions like `GetFullRootPath` or `~~NormalizeExtension~~` or `MapPath`

# Other

- `~~ConfigManager` should be a singleton style config container that all others query for configs instead of sending config around~~
- Moving towards layered architecture
    - Metrics are not primarily violations but completion time (and maybe confidence?)
    - `Program.cs` should now only depend on Infra
    - Infra should depend on services in Application
- Move something from Domain to Infra currently used by Application
    - `RendererBase`
    - Remember to update namespace
- ~~Implement something that should have an interface~~
    - ~~Repository~~
- ~~New use case in Application using Infra~~
    - `~~LoadConfigUseCase~~`
- Add `UseCaseFactory`
    - Not sure how to violate architecture here
- Move loose files out of domain
    - Aggregator to tests
    - Serializer to Infra/SnapshotManagers
    - RendererBase to Renderers (problematic)
- Restriction on number of dependencies from a file or module?
- ~~Logger / logger interface~~

# Considerations

- Should all tasks have risks?
- Should we also have debugging/refactoring tasks?
- Are they working on a fork, or the same ArchLens as us?
- How do they run and test their code?
    - Not via extension, that would be confusing
    - Unit tests are available, just add more as acceptance criteria? TDD vibes
    - Or just check cli result (is puml best then?)
    - Do they get test project? Thickets??
- Rules within folders? Violations here?
- Aggregator only used in tests?