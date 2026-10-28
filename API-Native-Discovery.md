# Discovery and Reflection

`betamoon.native` searches Minecraft and installed-mod class/member metadata and locates attached source files.
Results are detached Lua tables: retaining or editing a result does not change native objects or later queries.

## Scan status

`betamoon.native:status()` returns `{status, generation, pendingGeneration?, lastFailure?, coverage?, warnings?, execution?, hooks?, work?}`.
Status is `not_started`, `scanning`, `ready`, `failed`, or `closed`. A failed scan reports `lastFailure` and leaves
the previous generation readable. Discovery starts after normal mod loading and also
works in menus. Queries read the current published results immediately; they do not wait for a scan.
While a refresh runs, the previous generation remains readable. Before the first result is ready,
`coverage.ready` is false and queries return an empty page with an `index_pending` warning.

```lua
function modInit()
    local shown = false
    betamoon.events:on("game_tick", function()
        if shown or betamoon.native:status().status ~= "ready" then return end
        shown = true

        local page = betamoon.native:query({
            kind = "classes",
            prefix = "net.minecraft.src.World",
            limit = 20
        })
        for _, entry in ipairs(page.items) do
            betamoon.log:info(entry.name)
        end
    end)
end
```

`status().work` reports `runningScans`, `queuedScans` and optional `lastScanNanos` (the elapsed worker time
of the last successfully published scan). Refresh uses one worker and at most one queued replacement.
Cancelling the last refresh ticket removes queued work; the previous published catalog remains readable.

## Queries

`native:status().execution`, when available, contains the native session state, cached selector count,
failure counts by reason, and `ownership` totals: `active`, `pendingDisposals`, `disposed` and
`disposalFailures`, plus `oldestPendingMillis` for queued disposal age. These are detached diagnostics without object values; they do not grant an execution scope.
Its `interfaces` record contains `implementations`, `attachments`, `pendingRemovals` and `failures` for
owned interface dispatch and registration cleanup.
`execution.failureDetails` contains up to 64 detached, deduplicated records plus `maximumRecords`,
`maximumRecordBytes` (64 KiB), `maximumBytes` (256 KiB), `encodedBytes` and `omitted`.
The byte limits also apply when fewer than 64 records exist. `omitted` counts records that could not fit.
Repeated failures group by reason, bounded bridge message, cause class and bounded scalar selector/context
metadata. Each group retains its first detached evidence and updates `count`; later cause messages may differ.
`omitted` includes repeated occurrences of groups that cannot fit. Large or full journals avoid rebuilding
omitted evidence repeatedly.
Each record includes its reason, message and occurrence count; available context includes the requested selector,
resolved owner/descriptor, mapping/namespace, phase/policy and origin/loader evidence. No receiver or throwable is retained.
Records can also contain `guidance = {code, message}` and `nativeCauses`. Guidance describes an eligible next
step; it grants no additional permissions. `nativeCauses` contains `source = "stored_throwable_fields"`,
`chain`, `cycle`, `truncated` and `unavailable`. Each chain entry contains `type`, optional `message` and
`messageTruncated`. At most eight causes and 2 KiB of UTF-8 per message are copied. Stored exception fields
are used without executing overridden getters or formatters; computed messages/causes from such overrides
are not included. If stored fields are inaccessible, the evidence contains the exception type and
`unavailable = true`. This copied evidence does not replace or consume the original native exception.
Detailed failure output and editor import are explained in [Debug tools](Debugging-and-Reports) and
[VS Code setup](VS-Code-and-LuaLS#add-your-instances-native-catalog).

`betamoon.native:query(filter?)` returns `{items, nextCursor?, generation, coverage, warnings}`.

| Filter | Values and behavior |
| --- | --- |
| `kind` | `classes` (default), `members`, `origins`, `loaders`, `files`, `sources`, `hooks`. |
| `name` | Exact name, or exact entry path for file/source queries. |
| `prefix` | Literal name/path prefix. |
| `glob` | Name/path pattern with `*` for any sequence and `?` for one character. |
| `package` | Class/member package prefix, such as `net.minecraft.src`. |
| `originId`, `loaderId` | IDs obtained from discovery results. |
| `declaringType` | Exact readable declaring class name for members. Returns declared members of that class. |
| `memberKind` | `FIELD`, `METHOD`, `CONSTRUCTOR`, `CLASS_INITIALIZER`. |
| `descriptor` | Exact JVM descriptor; for example `(III)I` identifies three integer parameters and an integer result. |
| `access` | `public`, `protected`, `private`, `package`. |
| `names` | `auto` (default) matches readable and runtime names; `mapped` matches mapped entries; `runtime` matches literal runtime names. |
| `side` | `client` or `server`; filters the available inventory. |
| `loaded`, `bound`, `sourceAvailable` | Boolean state filters. Unknown loaded state matches neither true nor false. |
| `includeSynthetic` | Include synthetic classes/members and bridge methods; default false. |
| `owner` | Exact package owner for hook records, including shared sites. |
| `status` | Exact hook state or diagnostic reason. |
| `limit` | 1–200 results per page; default 50. |
| `cursor` | Continue a previous page with the same filters and page size. |

Unknown filters and invalid values raise errors. Combined filters all apply. Readable Minecraft names use dots,
such as `net.minecraft.src.World`; ordinary mod class names can be queried literally. Duplicate class names
from different origins remain separate results.

```lua
local filter = {
    kind = "members",
    declaringType = "net.minecraft.src.World",
    access = "private",
    limit = 50
}
repeat
    local page = betamoon.native:query(filter)
    for _, member in ipairs(page.items) do
        betamoon.log:info(member.name .. " " .. member.descriptor)
    end
    filter.cursor = page.nextCursor
until filter.cursor == nil
```

A cursor belongs to its generation and filters. After publication of a newer generation, an old cursor raises
`stale_cursor`; restart the query without it. Bounded searching can return an empty page with a continuation.
The end of the indexed results does not establish that every dynamically supplied class has been found.

## Result records

Fields depend on the query kind:

| Records | Principal fields |
| --- | --- |
| Classes | `id`, `name`, `runtimeName`, optional `canonicalName`, `nameDomain`, `namespace`, `kind`, `access`, `modifiers`, `originId`, `loaderIds`, `definingLoaderIds`, `runtimeVisible`, optional `loaded`, `bound`, `stateAsOfGeneration`, `memberCount`, optional `superName`, `interfaces`, optional `signature`, `sourceFile`, `sourceAvailable`, `sourceMatches`. |
| Members | `id`, `name`, `descriptor`, `runtimeName`, `runtimeDescriptor`, `declaringType`, `declaringOwner`, `kind`, `access`, `modifiers`, `originId`, loader/state fields, optional `signature`, `exceptions`, `parameterNames`, `publicCandidate`, `invocability`, `effectConfidence`, optional `compiledConstant`. |
| Origins | `id`, `name`, `path`, `loaderIds`, `modEntries`, `evidence`, `status`; indexed origins also have `fingerprint`, `fingerprintKind`, `runtimeVisible`, `cacheHit`, `classCount`; failed origins have `reason`. |
| Loaders | `id`, `name`, optional `parentId`, `enumerable`. |
| Files | `id`, `originId`, `path`, `size`, `loaderIds`, optional `directory`, `sha256`. |
| Hooks | `id`, `kind`, `name`, `status`; kind-specific owner/owners, target, source, phase, policy, hashes, ordering and counters. See [Scripted Hooks API](API-Hooks#status-and-diagnostics). |
| Sources | `id`, `rootId`, `path`, `sha256`, `available`, `confidence`, optional `originSha256`; known-file records can also contain `parseStatus`, `declaredTypes`. |

Class `kind` is `class`, `interface`, `enum`, or `annotation`. JVM internal owner, superclass and interface
names use `/`. `modifiers` retains the numeric flags. A compiled constant is `{kind, value}` with textual
`value`, preserving long integers exactly. This is declaration metadata, not a read of a live object's field.

`loaded` describes the last captured observation, and nil means unknown. Finding a class file or loader path
does not prove the class can be used successfully. Class records report `structureEvidence="class_file"` and
`runtimeStructureVerified=false`. Member records report `invocability="not_bound"` and
`effectConfidence="unknown"`. The `hooks` inventory reports scripted declarations, sites, subscriptions and
bounded diagnostics. `coverage.hooks` is `available` or `agent_unavailable`.
`native:status().hooks` returns `{status, revision, items}` without requiring a catalog scan. Hook subscription
changes invalidate hook cursors independently of discovery generations.

`coverage` includes `ready`, `knownOriginsComplete`, `runtimeUniverseComplete`, `loadedCensusComplete`,
`loadedStateAsOfGeneration`, origin/cache counts, `estimatedMetadataBytes`, `indexLimited`, and
`warningsMayBeTruncated`. Check coverage and warnings when an expected entry is absent.
`estimatedMetadataBytes` estimates class metadata rather than the entire index or process heap.
Independent record/byte limits can make indexing partial; exact permitted binding remains available when
the search inventory is incomplete.

## Describe a class

`betamoon.native:describe(name, options?)` returns one indexed class description, or `nil, reason, detail`.
`options.originId` selects an origin. Duplicate matches without that selector raise `ambiguous_origin`.
Common absent-result reasons are `index_pending` and `class_not_found`.
Incomplete or unrestricted catalog lookups can return `index_incomplete`; absence is only conclusive within
an indexed selected origin. Type/member descriptions are read-only and include reusable type references.
See [Native Interop API](API-Native-Access) for structural reflection, exact member selectors and scoped calls.

```lua
local info, reason = betamoon.native:describe("net.minecraft.src.World")
if info then
    betamoon.log:info(info.name .. ": " .. info.memberCount .. " declared members")
end
```

## Inspect a hook site

Use the existing hook query to inspect declarations, installed sites, subscriptions and refusal records.
A declaration's `targets` array links its hook ID to exact runtime site keys:

```lua
local page = betamoon.native:query({kind = "hooks", owner = "my_mod", limit = 200})
for _, record in ipairs(page.items) do
    if record.kind == "HOOK_DECLARATION" and record.name == "movement_filter" then
        for _, target in ipairs(record.targets) do
            local sites = betamoon.native:query({kind = "hooks", name = target})
            for _, site in ipairs(sites.items) do
                if site.kind == "HOOK_SITE" then
                    betamoon.log:info(site.target .. ": " .. site.status)
                end
            end
        end
    end
end
```

Follow `nextCursor` when a query is paginated. `runtimeNamespace` describes the captured inventory;
`namespaceCandidates` lists startup resolutions and does not itself prove installation.
Site records expose `runtimeOwner`, `runtimeMember`, `runtimeDescriptor`, `matchCounts.methods` and
`matchCounts.normalReturns`. A missing count means it was not observed, rather than zero matches.
`installedEnvelopeVersion` is present only for installed sites; `installedCapabilities` is empty for unavailable
sites. Capabilities describe the installed site, while each callback's permissions still depend on its declaration
and enclosing entry. `provenance` describes the observed input boundary and structure analysis; it does not
claim visibility into later transformers. Refusals contain `guidance` where available.
Queries return metadata without binding, initializing or executing the target class.

## Attached source

`betamoon.native:source(nameOrTypeReference, options?)` accepts class/origin selection and returns
`{available, matches, generation}`, or `nil, reason, detail`. Each match includes its source ID, attachment
root, relative path, hash, availability and association confidence. Original source text requires an attachment;
compiled mods generally do not contain it. Exact member lines are unavailable.

Configure local source directories or source JAR/ZIP files in the instance's `betamoon/config/native-access.json`:

```json
{
  "schemaVersion": 1,
  "sourceAttachments": [
    {"id": "minecraft-sources", "path": "sources/minecraft"},
    {"id": "example-mod-sources", "path": "sources/example-mod-sources.jar"}
  ]
}
```

Paths are absolute or relative to the Minecraft instance. Up to 16 uniquely named attachments are supported.
An attachment can optionally set `originSha256` to a selected origin's `fingerprint`; mismatches are labeled
`source_mismatch`. Without that association, package/file matches are marked unverified. Source files must
match the package directory and the class's declared source filename. Attachments remain local and read-only.
The optional boolean `includeJdk` enables indexing of known JDK origins; it defaults to false and does not
promise an exhaustive JDK inventory. Request a refresh after changing attachments.

`betamoon.native:readSource(sourceId, options?)` returns `{sourceId, startLine, lines, nextLine?, lineEndings,
sha256}`, or `nil, reason, detail`. `startLine` defaults to 1; `limit` defaults to 200 and must be 1–200. Pages
are bounded to 64 KiB, and attached files are bounded in size. Returned text is UTF-8 with line endings
normalized to LF. Changed source content reports `source_mismatch`; unavailable IDs report `source_unavailable`.

```lua
local source = betamoon.native:source("net.minecraft.src.World")
if source then
    for _, match in ipairs(source.matches) do
        if match.available and match.confidence ~= "source_mismatch" then
            local page = betamoon.native:readSource(match.id, {startLine = 1, limit = 40})
            if page then
                betamoon.log:info(table.concat(page.lines, "\n"))
            end
            break
        end
    end
end
```

Source reads and refresh requests require the client thread and an initialization/update context that permits
I/O. They are unavailable in read-only callbacks and UI bindings. Cached metadata queries remain available there.

## Refresh requests

`betamoon.native:refresh()` returns an owned scan ticket. `ticket:status()` returns
`{status, generation, reason?}`, where status is `pending`, `complete`, `failed`, or `cancelled`.
`ticket:cancel()` releases that request. Multiple scripts can share a scan; cancelling or unloading one script
does not cancel another script's active request. Handles from an unloaded owner report `stale_owner`.

Publication advances `generation`. Discovery refreshes metadata about files; it does not replace classes
already defined by the running game. For native report controls, see [Debug tools and reports](Debugging-and-Reports).
