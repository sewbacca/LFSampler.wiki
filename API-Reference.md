# Index
|                 Item |              Summary |
| -------------------- | -------------------- |
| [lfsampler](#lfsampler) |                      |
| [lfsampler.anyAvailable](#lfsampleranyavailable) | Checks whether an profiler is available |
| [lfsampler.currentProfiler](#lfsamplercurrentprofiler) | Retrieves current selected profiler |
| [lfsampler.discard](#lfsamplerdiscard) | Discards current results. If they are not discarded, any subsequent sessions, will accumulate |
| [lfsampler.getResults](#lfsamplergetresults) | Returns current results (copy) |
| [lfsampler.isAvailable](#lfsamplerisavailableprofilertype) | Returns whether or not specified profiler is available |
| [lfsampler.isRunning](#lfsamplerisrunning) | Return whether or not the profiler is running |
| [lfsampler.popResults](#lfsamplerpopresults) | Returns results and then discards them. Use this if you want to have seperate session results. |
| [lfsampler.setProfiler](#lfsamplersetprofilerprofilertype-n) | Sets profiler to use |
| [lfsampler.start](#lfsamplerstart) |   Starts the session |
| [lfsampler.stop](#lfsamplerstop) |    Stops the session |
| [lfsampler.AccumulatedProbe](#lfsampleraccumulatedprobe) |                      |
| [lfsampler.AccumulatedProbe.callCount](#lfsampleraccumulatedprobecallcount) |                      |
| [lfsampler.AccumulatedProbe.sampleCount](#lfsampleraccumulatedprobesamplecount) |                      |
| [lfsampler.AccumulatedProbe.stacktrace](#lfsampleraccumulatedprobestacktrace) | A stacktrace is just a list of locations |
| [lfsampler.AccumulatedResults](#lfsampleraccumulatedresults) | Containing unique stacktraces, accumulated over all samples |
| [lfsampler.Location](#lfsamplerlocation) | Represents a stackframe location |
| [lfsampler.Location.file](#lfsamplerlocationfile) |                      |
| [lfsampler.Location.func](#lfsamplerlocationfunc) |                      |
| [lfsampler.Location.line](#lfsamplerlocationline) |                      |
| [lfsampler.Probe](#lfsamplerprobe) | A probe, containing info about samples inside a specific stacktrace |
| [lfsampler.Probe.sampleCount](#lfsamplerprobesamplecount) |                      |
| [lfsampler.Probe.stacktrace](#lfsamplerprobestacktrace) | A stacktrace is just a list of locations |
| [lfsampler.ProfilerResults](#lfsamplerprofilerresults) |                      |
| [lfsampler.ProfilerResults:accumulate](#lfsamplerprofilerresultsaccumulatehash) | Accumulates all stacktraces collapsed by given hash function |
| [lfsampler.ProfilerResults.actualRate](#lfsamplerprofilerresultsactualrate) | Rate in millisecond per sample |
| [lfsampler.ProfilerResults.duration](#lfsamplerprofilerresultsduration) | Accumulated duration |
| [lfsampler.ProfilerResults:new](#lfsamplerprofilerresultsnew) |                      |
| [lfsampler.ProfilerResults.probes](#lfsamplerprofilerresultsprobes) |                      |
| [lfsampler.ProfilerResults:squash](#lfsamplerprofilerresultssquashhash) | Same as accumulate, but keeps order. |
| [lfsampler.ProfilerResults.totalSamples](#lfsamplerprofilerresultstotalsamples) |   Total sample count |
| [lfsampler.ProfilerType](#lfsamplerprofilertype) |               ```lua |
| [lfsampler.SquashedOrderedResults](#lfsamplersquashedorderedresults) | Same as lfsampler.AccumulatedResults, but keeps the order, so the stacktraces may not be unique |
| [lfsampler.Stacktrace](#lfsamplerstacktrace) | A stacktrace is just a list of locations |
| [lfsampler.formatters](#lfsamplerformatters) | A collection of functions to interpret lfsampler.ProfilerResults |
| [lfsampler.formatters.annotateSource](#lfsamplerformattersannotatesourceresults-searchdirs) | Returns completly annotated source code foreach module |
| [lfsampler.formatters.flamegraph](#lfsamplerformattersflamegraphresults-type-granularityformatter) | Formats results according to [FlameGraph](https://github.com/brendangregg/FlameGraph/blob/master/flamegraph.pl) |
| [lfsampler.formatters.formatReport](#lfsamplerformattersformatreportresults) | Formats given results into an easly printable report. |
| [lfsampler.formatters.granularityFunc](#lfsamplerformattersgranularityfuncstacktrace) | Hash function for stacktrace by function name |
| [lfsampler.formatters.granularityLine](#lfsamplerformattersgranularitylinestacktrace) | Hash function for stacktrace by file and function name and line |
| [lfsampler.formatters.sortBySampleCount](#lfsamplerformatterssortbysamplecounta-b) | Comparates two { sampleCount: integer } by > |
# `lfsampler`
## `lfsampler.anyAvailable()`
Checks whether an profiler is available
### Returns
- `boolean`
## `lfsampler.currentProfiler()`
Retrieves current selected profiler
### Returns
- `"debug"|"dummy"|"jit"`
## `lfsampler.discard()`
Discards current results. If they are not discarded, any subsequent sessions, will accumulate
## `lfsampler.getResults()`
Returns current results (copy)
### Returns
- [lfsampler.ProfilerResults](#lfsamplerprofilerresults)
## `lfsampler.isAvailable(profiler_type)`
Returns whether or not specified profiler is available
### Args:
- `profiler_type` - `any`
### Returns
- `boolean`
## `lfsampler.isRunning()`
Return whether or not the profiler is running
### Returns
- `boolean`
## `lfsampler.popResults()`
Returns results and then discards them. Use this if you want to have seperate session results.
### Returns
- [lfsampler.ProfilerResults](#lfsamplerprofilerresults)
## `lfsampler.setProfiler(profiler_type, n)`
Sets profiler to use
### Args:
- `profiler_type` - `"debug"|"dummy"|"jit"`
  - jit uses jit.profile, debug uses the debug api, and dummy does absolutly nothing
- `n` - `integer`
  - debug: The instruction rate at which samples are collected, jit: Sample rate in milliseconds. Is OS-Dependant
## `lfsampler.start()`
Starts the session
## `lfsampler.stop()`
Stops the session

[Back to index](#index)

# `lfsampler.AccumulatedProbe`
## `lfsampler.AccumulatedProbe.callCount`
- type: `integer`
## `lfsampler.AccumulatedProbe.sampleCount`
- type: `integer`
## `lfsampler.AccumulatedProbe.stacktrace`
A stacktrace is just a list of locations
- type: [lfsampler.Location](#lfsamplerlocation)`[]`

[Back to index](#index)

# `lfsampler.AccumulatedResults`

[Back to index](#index)

# `lfsampler.Location`
## `lfsampler.Location.file`
- type: `string`
## `lfsampler.Location.func`
- type: `string`
## `lfsampler.Location.line`
- type: `number`

[Back to index](#index)

# `lfsampler.Probe`
## `lfsampler.Probe.sampleCount`
- type: `integer`
## `lfsampler.Probe.stacktrace`
A stacktrace is just a list of locations
- type: [lfsampler.Location](#lfsamplerlocation)`[]`

[Back to index](#index)

# `lfsampler.ProfilerResults`
## `lfsampler.ProfilerResults:accumulate(hash)`
Accumulates all stacktraces collapsed by given hash function
### Args:
- `hash` - `fun(stacktrace: `[lfsampler.Location](#lfsamplerlocation)`[]):any`
### Returns
- [lfsampler.AccumulatedResults](#lfsampleraccumulatedresults)
## `lfsampler.ProfilerResults.actualRate`
Rate in millisecond per sample
- type: `number`
## `lfsampler.ProfilerResults.duration`
Accumulated duration
- type: `integer`
## `lfsampler.ProfilerResults:new()`
### Returns
- [lfsampler.ProfilerResults](#lfsamplerprofilerresults)
## `lfsampler.ProfilerResults.probes`
- type: [lfsampler.Probe](#lfsamplerprobe)`[]`
## `lfsampler.ProfilerResults:squash(hash)`
Same as accumulate, but keeps order.
### Args:
- `hash` - `fun(stacktrace: `[lfsampler.Location](#lfsamplerlocation)`[])`
### Returns
- [lfsampler.SquashedOrderedResults](#lfsamplersquashedorderedresults)
## `lfsampler.ProfilerResults.totalSamples`
Total sample count
- type: `integer`

[Back to index](#index)

# `lfsampler.ProfilerType`
- Alias: `"debug"|"dummy"|"jit"`

[Back to index](#index)

# `lfsampler.SquashedOrderedResults`

[Back to index](#index)

# `lfsampler.Stacktrace`
- Alias: [lfsampler.Location](#lfsamplerlocation)`[]`

[Back to index](#index)

# `lfsampler.formatters`
## `lfsampler.formatters.annotateSource(results, searchDirs)`
Returns completly annotated source code foreach module
### Args:
- `results` - [lfsampler.ProfilerResults](#lfsamplerprofilerresults)
- `searchDirs` - `string?`
  - Semicolon seperated list of extra search paths (beside package.path)
### Returns
- `table<string, string>`
  - { [path]: annotations }
## `lfsampler.formatters.flamegraph(results, type, granularityFormatter)`
Formats results according to [FlameGraph](https://github.com/brendangregg/FlameGraph/blob/master/flamegraph.pl)
 Format: `<file>(:<line>)?-<func>;... <samples>\n...`
### Args:
- `results` - [lfsampler.ProfilerResults](#lfsamplerprofilerresults)
- `type` - `"chart"|"graph"`
- `granularityFormatter` - `fun(stacktrace: `[lfsampler.Location](#lfsamplerlocation)`[])`
  - e.g. formatters.granularityLine
### Returns
- `string`
## `lfsampler.formatters.formatReport(results)`
Formats given results into an easly printable report.
### Args:
- `results` - [lfsampler.ProfilerResults](#lfsamplerprofilerresults)
### Returns
- `string`
## `lfsampler.formatters.granularityFunc(stacktrace)`
Hash function for stacktrace by function name
### Args:
- `stacktrace` - [lfsampler.Location](#lfsamplerlocation)`[]`
  - A stacktrace is just a list of locations
### Returns
- `string`
## `lfsampler.formatters.granularityLine(stacktrace)`
Hash function for stacktrace by file and function name and line
### Args:
- `stacktrace` - [lfsampler.Location](#lfsamplerlocation)`[]`
  - A stacktrace is just a list of locations
### Returns
- `string`
## `lfsampler.formatters.sortBySampleCount(a, b)`
Comparates two { sampleCount: integer } by >
### Args:
- `a` - `any`
- `b` - `any`
### Returns
- `boolean`

[Back to index](#index)

