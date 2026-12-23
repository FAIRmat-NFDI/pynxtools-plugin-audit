# Unifying the pynxtools plugins around `MultiFormatReader`: implementation plan

This plan builds on [FINDINGS.md](FINDINGS.md). IDs such as **C3**, **B5** or **§5.4** refer to that document.

## Goals

1. **One central element.** Every plugin reader is a `MultiFormatReader` (MFR) subclass. Plugins contribute *parsers* and *configs*, not pipelines.
2. **No hard-coding.** Extensions, versions, entry names, config paths, NeXus paths and parser lists are declared as data on parser classes, in config files or through entry points, never in `read()`.
3. **Fewer mistakes.** Configs are validated against the NXDL, nothing is dropped silently, and parse errors surface instead of being swallowed.
4. **Methodical format checking.** Every input file goes through the same probe → identify → version-check → ambiguity-check → parse sequence, with a diagnosable rejection reason for each parser.
5. **Lower resource use.** Each file is probed once, nothing is loaded fully just to detect it, hashing happens at most once and is optional, there are no template deep copies, and HDF5 is loaded lazily.

## Guiding principles

- **Additive first, then migrate, then delete.** New core APIs land in pynxtools as optional features. Plugins migrate one at a time. Duplicated plugin code is removed only after its plugin is migrated and its regression tests are green.
- **Output must not change unintentionally.** Each migration step has to reproduce the reference NeXus files of the pre-redesign baseline (Phase 0), except where a change is an explicit bug fix that is documented in the plugin changelog.
- **Keep the good ideas** listed in FINDINGS §7. Most of the new core is a promotion of code that already exists in pynxtools-xps.
- **Plugins stay independent.** After every step, each plugin must still work as its own standalone package, without NOMAD: it installs and runs `pynx convert` with only pynxtools as a dependency, keeps its public import paths (moved code is re-exported), and keeps its format-specific parsers and configs. Shared code moves only into pynxtools core and must not import `nomad`.

## Phase overview

| Phase | Content | Repos | Depends on |
|---|---|---|---|
| 0 | Safety net: pre-redesign baseline of outputs and resources (done) | all | — |
| 1 | Quick bug fixes (no architecture change) (done, see the Result column) | all | 0 |
| 2 | Core: parser framework (`FileProbe`, `FileParser`, versioning, registry) (done, released in pynxtools 0.17.0) | pynxtools | 0 |
| 3 | Core: MFR v2 (dispatch, config precedence, ELN, finalize, entries, kwargs) (done, see the Phase 3 status) | pynxtools | 2 |
| 4 | Core: config language unification and validation (done, see the Phase 4 status) | pynxtools | 3 |
| 5 | Plugin migrations (ordered by effort) | plugins | 3 (and 4 for apm, em, microstructure, spm) |
| 6 | Resource optimisation | pynxtools + plugins | 2–5 |
| 7 | Governance: conformance tests, template, docs, pins | all | 5 |

---

## Phase 0: Safety net (done: the pre-redesign baseline)
**Issue:** the refactor touches every reader. Without a baseline, regressions in NeXus content or in resource use would go unnoticed.
**Status:** covered by the pre-redesign baseline in [`pynxtools_baseline_scripts/`](pynxtools_baseline_scripts/) (guide: [`BASELINE_GUIDE.md`](pynxtools_baseline_scripts/BASELINE_GUIDE.md)). It records enough about the current behaviour of pynxtools and its plugins to detect unintended changes, so no further Phase 0 work is required before Phase 1. The items under "Known limits" are optional and are taken up only if maintainers ask for them.

### Step 0.1: Reference outputs (done)
- `run_baseline.sh` runs the pytest suite of pynxtools and of every plugin in a `nomad-distro-dev` checkout, records every `convert()` call (mostly the `ReaderTest` examples), and replays each conversion in a fresh process. The produced `.nxs` files, all terminal output, the test results and an annotator dump of every output are kept per run.
- The em and microstructure conversion tests are skipped upstream, so [`extra_conversions.tsv`](pynxtools_baseline_scripts/extra_conversions.tsv) adds em's `tests/data/default` example, three InGaN EDS `.edaxh5` files and a microstructure `*.mtex.h5` example.
- The pinned commit of every package is in [`baseline_commits_links.md`](pynxtools_baseline_scripts/baseline_commits_links.md). Three runs from 2026-10-26 are committed under `baseline_results/`, each with 65 recorded conversions (61 `OK`, and 4 `CONVERT_FAILED` from pynxtools core tests that pass invalid inputs on purpose).

### Step 0.2: Resource numbers (done)
- Every replayed conversion has its wall time, CPU time and peak RAM in `summary_conversions.csv`, and each test suite has the same in `summary_tests.csv`.
- `monitor_resources.py` logs CPU, RAM, threads and disk I/O of every process during the run (`00_monitor/`). The three committed runs give the run-to-run noise used to set the comparison tolerances.

### Step 0.3: Comparing after each change (done)
After a migration step, rebuild the environment the same way, run the same scripts on the same machine, and compare:

```bash
../.venv/bin/python compare_baselines.py baseline_results/baseline_<before> baseline_results/baseline_<after> --out <report>
```

`compare_baselines.py` reports test outcome changes, conversion status changes, NeXus content differences (h5py, with float tolerances, volatile items such as timestamps ignored), new or removed WARNING/ERROR messages, and wall time, CPU or peak RAM changes above `--time-tol` / `--rss-tol`. Its exit code is `1` when functional regressions are found (also for resource regressions with `--fail-on-resources`). In this plan, "the baseline comparison is clean" means exit code `0`, or every reported difference is an intentional bug fix listed in the plugin changelog.

### Known limits (optional follow-ups)
These are not required steps. Each can be added later if maintainers ask for it.
- **Coverage gaps.** pynxtools-xas and pynxtools-xrd have one test file each (§5.6), so not every parser and vendor is covered. pynxtools-apm is excluded from the baseline (it is not a distro submodule). There are no large-file inputs (for example a large Velox EMD, SXM, XPS SLE or APM `.apt`).
- **No user `-c` config or upper-case extension tests**, so B3, B5, B11 and B13 are not caught by the baseline. Add such a test together with the corresponding Phase 1 fix.
- **Not in each plugin's CI.** The baseline is run by hand in a `nomad-distro-dev` checkout. There are no golden references in each plugin's `tests/data/**/ref/` and no `tests/benchmarks/` pytest-benchmark fixture in pynxtools.
- **No `open()` counts.** Resource numbers are time, CPU and peak RAM only.
- **No cross-plugin CI matrix** that installs pynxtools from a PR branch together with each plugin's `main`. Until there is one, run the baseline (which covers all plugins together) before merging core changes such as the entry-skeleton change in Step 3.8.

---

## Phase 1: Quick bug fixes (done)

These can ship immediately, independent of the architecture work. Each one is a small PR with a regression test.

**Status (2026-11-17):** done within scope. Every fix started with an issue, had its test written first, and was compared against the Phase 0 baseline before the PR. The Result column links the PRs; the decisions taken along the way are summarised in FINDINGS §6 ("Phase 1 outcome"). Two extras came up: B37 (spm omicron `end_time` in days, step 1.29) and a pinned pytest below 9.2 in core ([pynxtools #868](https://github.com/FAIRmat-NFDI/pynxtools/pull/868)).

| Step | Bug | Fix | Result |
|---|---|---|---|
| 1.1 | B1 `is_boolean` unanchored | Anchor it: `re.fullmatch(r"(?i)true\|false\|on\|off\|yes\|no", expr.strip())`. Make `to_bool` case-insensitive. In `try_convert`, never return `None` for a non-empty literal. | fixed: [core #862](https://github.com/FAIRmat-NFDI/pynxtools/pull/862) |
| 1.2 | B8 prefix removal | `key == group or key.startswith(group + "/")` in `has_missing_main`. | fixed: [core #866](https://github.com/FAIRmat-NFDI/pynxtools/pull/866) |
| 1.3 | B13 case | Lower-case the extension in `get_processing_order` and in `processing_order` itself. | fixed: [core #870](https://github.com/FAIRmat-NFDI/pynxtools/pull/870) |
| 1.4 | B3 kwargs | Add `**kwargs` to `BaseReader.read` and to the apm, em, microstructure and spm `read()` signatures (interim fix until Phase 5). | core, spm, em fixed ([core #872](https://github.com/FAIRmat-NFDI/pynxtools/pull/872), [spm #119](https://github.com/FAIRmat-NFDI/pynxtools-spm/pull/119), [em #183](https://github.com/FAIRmat-NFDI/pynxtools-em/pull/183)); apm, microstructure out of scope |
| 1.5 | B2 apm unbound | Initialise `nx_apm_cfg = None` before the `if`. | skipped: apm out of scope for now |
| 1.6 | B7 apm `.hdf5` | Remove `.hdf5` from one list, or classify it by content (see Step 5.9). | skipped: apm out of scope for now |
| 1.7 | B6 em `.mtex.h5` break | Match each file to its **longest** matching suffix once (`max(..., key=len)`) instead of breaking the suffix loop. | fixed: [em #184](https://github.com/FAIRmat-NFDI/pynxtools-em/pull/184) |
| 1.8 | B4, B11 xrd | Delete `_clean_mapping` and `_mapping_to_config`, fix the four link targets in `xrd.config.json` to absolute `/ENTRY[entry]/...` paths, and drop the `read()` override (pass kwargs through). | B4: postponed (xrd config work); B11: postponed (xrd config work) |
| 1.9 | B5, B9 raman | In `_set_parser_data`, set the config only if none is set (`replace=False` semantics). For theoretical spectra, `return {}` without touching `config_file`. | B5: fixed: [raman #68](https://github.com/FAIRmat-NFDI/pynxtools-raman/pull/68); B9: fixed: [raman #69](https://github.com/FAIRmat-NFDI/pynxtools-raman/pull/69) |
| 1.10 | B10 spm | Catch only the parser's declared exceptions, log each rejection reason, and re-raise if no parser succeeds. | fixed: [spm #120](https://github.com/FAIRmat-NFDI/pynxtools-spm/pull/120) |
| 1.11 | B14 igor | Split notes on line breaks only: `note.splitlines()` and `line.split("=", 1)`. | fixed: [igor #22](https://github.com/FAIRmat-NFDI/pynxtools-igor/pull/22) |
| 1.12 | B15, B16 ellips | Remove the duplicate key and initialise `self.data = {}`. | B15: fixed: [ellips #49](https://github.com/FAIRmat-NFDI/pynxtools-ellips/pull/49); B16: fixed: [ellips #50](https://github.com/FAIRmat-NFDI/pynxtools-ellips/pull/50) |
| 1.13 | B17 spm | Fix the indentation and raise if more than one data file is given. | fixed: [spm #121](https://github.com/FAIRmat-NFDI/pynxtools-spm/pull/121) |
| 1.14 | B12 xas | Detect entry-name collisions and either merge (as XPS `_combine_datasets` does) or suffix the name. | fixed: [xas #11](https://github.com/FAIRmat-NFDI/pynxtools-xas/pull/11) |
| 1.15 | B20 core pickle | Drop `.pickle` from the json_map extensions, or accept it only behind an explicit opt-in kwarg that the NOMAD dataconverter never sets. | fixed: [core #864](https://github.com/FAIRmat-NFDI/pynxtools/pull/864) |
| 1.16 | B21 xps, xrd rounding | Compute the minimal step without rounding (compare with `np.isclose`), build the VAMAS axis as `start + i * step` unrounded, and stop rounding `y_cps`. Add a test file with a step below 0.005. | fixed: [xps #203](https://github.com/FAIRmat-NFDI/pynxtools-xps/pull/203), [xps #204](https://github.com/FAIRmat-NFDI/pynxtools-xps/pull/204), [xps #205](https://github.com/FAIRmat-NFDI/pynxtools-xps/pull/205), [xrd #39](https://github.com/FAIRmat-NFDI/pynxtools-xrd/pull/39) (final rule differs from this plan, see FINDINGS §6) |
| 1.17 | B22 xps VAMAS binding energy | Compare the abscissa label case-insensitively and flip the energy axis together with every `y` array (or don't flip and record the energy type). Add a VAMAS test file with a binding-energy axis. | fix in review: [xps #216](https://github.com/FAIRmat-NFDI/pynxtools-xps/pull/216) |
| 1.18 | B23 xrd | Map `kbeta/@units` to `@attrs:metadata/source/kBeta@units`. | fixed: [xrd #38](https://github.com/FAIRmat-NFDI/pynxtools-xrd/pull/38) |
| 1.19 | B24 em | Read phase indices and imaging mode from the Oxford file, or leave the fields out when they are unknown; remove the example-specific constants. | dropped (decided not to implement) |
| 1.20 | B25, B29 time zones | Never use the converting machine's zone. If the file has no zone, take it from the ELN or a kwarg, otherwise keep the timestamp naive and log a warning. Leave `start_time` out instead of writing `0001-01-01`. | B25: fixed: [xps #218](https://github.com/FAIRmat-NFDI/pynxtools-xps/pull/218), [spm #130](https://github.com/FAIRmat-NFDI/pynxtools-spm/pull/130); B29: fixed: [xps #220](https://github.com/FAIRmat-NFDI/pynxtools-xps/pull/220), [raman #71](https://github.com/FAIRmat-NFDI/pynxtools-raman/pull/71) (final rule differs from this plan, see FINDINGS §6) |
| 1.21 | B26 xps SLE | Write the transmission function only when the file has one, and warn or raise when its length differs from the energy axis. | fixed: [xps #222](https://github.com/FAIRmat-NFDI/pynxtools-xps/pull/222) (final rule differs from this plan, see FINDINGS §6) |
| 1.22 | B27, B28 spm | Log a warning when the sensitivity unit cannot be parsed (catch pint errors only). Replace the prose `@units` in `bruker_spm_afm.json` with real lookups or `@default:` values. | B27: fixed: [spm #126](https://github.com/FAIRmat-NFDI/pynxtools-spm/pull/126); B28: fixed: [spm #128](https://github.com/FAIRmat-NFDI/pynxtools-spm/pull/128) |
| 1.23 | B30 xps VAMAS mapping | Raise a clear "unsupported scan mode" error for `MAPPING` until it is implemented. | fixed: [xps #207](https://github.com/FAIRmat-NFDI/pynxtools-xps/pull/207) |
| 1.24 | B31 igor | Use `Path(file).stem` for the entry name and check for collisions (same fix as 1.14). | fixed: [igor #23](https://github.com/FAIRmat-NFDI/pynxtools-igor/pull/23) |
| 1.25 | B32 em | Write `percent` as the unit; `normalization = weight_percent` already says it is a mass fraction. | fixed: [em #185](https://github.com/FAIRmat-NFDI/pynxtools-em/pull/185) |
| 1.26 | B33 xps | Fix the trailing comma in `template.json`, or delete the file and the dead `config_file` class default. | fixed: [xps #210](https://github.com/FAIRmat-NFDI/pynxtools-xps/pull/210) |
| 1.27 | B34 readers-xrd | Leave the `Start`/`Step` header lines out when the values are unknown. | fixed: [readers-xrd #29](https://github.com/FAIRmat-NFDI/readers-xrd/pull/29) |
| 1.28 | B35, B36 | Remove the duplicate keys. Parse uploaded XML with `defusedxml` or an lxml parser with `resolve_entities=False, no_network=True`. | B35: [xps #212](https://github.com/FAIRmat-NFDI/pynxtools-xps/pull/212); B36: [xps #214](https://github.com/FAIRmat-NFDI/pynxtools-xps/pull/214), [em #189](https://github.com/FAIRmat-NFDI/pynxtools-em/pull/189) (xmltodict>=0.13 instead of defusedxml), readers-xrd needs no change |
| 1.29 | B37 spm omicron `end_time` | `datetime.timedelta(seconds=float(data))`. | fixed: [spm #137](https://github.com/FAIRmat-NFDI/pynxtools-spm/pull/137) |

---

## Phase 2: Core parser framework (in pynxtools) (done)

**Issue:** format checking is implemented five ways (§5.2), the best implementation is copied four times (§5.1), and files are opened N+1 times.
**Target:** a new module `pynxtools/dataconverter/readers/parsers/` (public API) that promotes the xps `_Parser` design.

**Status (2026-12-08):** done and released in pynxtools 0.17.0. Every step was checked against the baseline: no plugin output changed.

| Step | Issue | PR |
|---|---|---|
| 2.1 `versioning.py` | [#879](https://github.com/FAIRmat-NFDI/pynxtools/issues/879) | [#880](https://github.com/FAIRmat-NFDI/pynxtools/pull/880) |
| 2.2 `FileProbe` | [#881](https://github.com/FAIRmat-NFDI/pynxtools/issues/881) | [#883](https://github.com/FAIRmat-NFDI/pynxtools/pull/883) |
| 2.3 `FileParser` | [#887](https://github.com/FAIRmat-NFDI/pynxtools/issues/887) | [#888](https://github.com/FAIRmat-NFDI/pynxtools/pull/888) |
| 2.4 `ParsedData` | [#884](https://github.com/FAIRmat-NFDI/pynxtools/issues/884) | [#885](https://github.com/FAIRmat-NFDI/pynxtools/pull/885) |
| 2.5 `ParserRegistry` | [#889](https://github.com/FAIRmat-NFDI/pynxtools/issues/889) | [#892](https://github.com/FAIRmat-NFDI/pynxtools/pull/892) |

- The term "file parser" stays (no rename to "extractor"), decided in [#882](https://github.com/FAIRmat-NFDI/pynxtools/issues/882).
- xps, xas and raman now import the version helpers from core; their own `versioning.py` is a deprecated alias (DeprecationWarning) until it is removed in a later release: [xps #226](https://github.com/FAIRmat-NFDI/pynxtools-xps/pull/226), [xas #13](https://github.com/FAIRmat-NFDI/pynxtools-xas/pull/13), [raman #73](https://github.com/FAIRmat-NFDI/pynxtools-raman/pull/73).
- Moving the xps parsers onto the core `FileParser` is Step 5.1, not Phase 2.
- Python 3.10 was dropped in core ([#896](https://github.com/FAIRmat-NFDI/pynxtools/pull/896)) and in the plugins, because NOMAD needs Python 3.11 or newer.
- Follow-up: [#893](https://github.com/FAIRmat-NFDI/pynxtools/issues/893) (supported-format tables from the registry, Step 7.5).

### Step 2.1: `versioning.py` to core (done)
Move `VersionTuple`, `VersionRange`, `normalize_version`, `is_version_supported` and `_version_ranges_overlap` from pynxtools-xps into `pynxtools.dataconverter.readers.parsers.versioning`, with public names `format_version` and `version_ranges_overlap`. The xas copy behaves the same as the xps one and raman's is a subset (comparison of 2026-11-17), so take the xps copy, which is the only tested one. Port its tests, add tests for `version_ranges_overlap` (none exist), and fix two edge cases found in the comparison: mixed text/number tuples raise `TypeError` (`"2019R2"` vs `"2019.1"`), and `"4"` does not count as `"4.0"`.
**Done when:** xps, xas and raman can import it, their local copies are thin re-exports until Phase 5, and each of the three still installs and converts without NOMAD.

### Step 2.2: `FileProbe`: inspect each file once (done)
**Issue:** every parser re-opens and re-reads the same header, and em loads whole files just to detect them (§5.5).
**How:** create a cheap, cached, read-only view of a file:

```python
@dataclass(frozen=True)
class FileProbe:
    path: Path
    suffixes: tuple[str, ...]          # lower-cased, full chain: (".mtex", ".h5")
    size: int
    head: bytes                        # first N bytes (default 64 KiB), read once

    @cached_property
    def text_head(self) -> str | None: ...        # decoded head if it looks like text
    @cached_property
    def is_hdf5(self) -> bool: ...                # b"\x89HDF\r\n\x1a\n" at offset 0/512/1024/…
    @cached_property
    def hdf5_root_keys(self) -> frozenset[str]: ...   # opened once, groups/attrs only, no data
    @cached_property
    def tiff_tags(self) -> Mapping[int, Any]: ...     # tags only (PIL lazy / tifffile)
    @cached_property
    def is_zip(self) -> bool: ...

    def has_suffix(self, suffix: str) -> bool:        # compound-suffix aware: ".mtex.h5", "range_.h5"
        ...
```

Probes are created once per input file by the reader and passed to every parser's `matches_file(probe)`.
**Done when:** unit tests cover HDF5, TIFF, zip, text and binary probes, and a single probe of a 5 GB file reads at most a few MB.

### Step 2.3: `FileParser` base class (done)
Promote the xps `_Parser` and make it probe-based:

```python
class FileParser(ABC):
    # --- declarative identity (no hard-coding in readers) ---
    supported_file_extensions: ClassVar[tuple[str, ...]] = ()   # compound suffixes allowed
    supported_versions: ClassVar[tuple[VersionRange, ...]] = ()
    supported_vendor: ClassVar[str | None] = None
    role: ClassVar[Literal["primary", "metadata", "sidecar"]] = "primary"
    compatible_primary: ClassVar[tuple[type["FileParser"], ...]] = ()  # for metadata/sidecar
    default_config: ClassVar[str | Mapping[str, str] | None] = None   # resource path(s) or per-suffix
    supported_nxdls: ClassVar[tuple[str, ...]] = ()                     # optional narrowing

    # --- identification (cheap, never raises) ---
    @classmethod
    def detect_version(cls, probe: FileProbe) -> VersionTuple | None: return None
    @classmethod
    @abstractmethod
    def matches_file(cls, probe: FileProbe) -> bool: ...
    @classmethod
    def match(cls, probe: FileProbe) -> MatchResult: ...   # ok | reason; wraps the three checks

    # --- parsing ---
    def parse(self, probe: FileProbe, **options) -> None: ...   # does NOT re-check
    @abstractmethod
    def _parse(self, path: Path, **options) -> None: ...
    @property
    def data(self) -> ParsedData: ...
    def post_process(self, context: "ReaderContext") -> None: ...   # ELN-dependent derivations
```

Key differences from today's copies:
- Identification is `classmethod` + probe, so no instance or file open is needed per check.
- `match()` returns a reason instead of raising, which merges `is_mainfile` and `match_failure_reason`.
- `parse()` trusts the dispatcher, so the second `_is_mainfile` disappears.
- `**options` are **explicitly declared** parser options (see Step 3.5), never the converter's kwargs.

**Done when:** the xps parsers pass their tests subclassed from `FileParser` (through a compatibility shim).

### Step 2.4: `ParsedData`: a common intermediate representation (done)
**Issue:** `ParsedSpectrum` exists in two incompatible forms, and readers hand-write `get_attr` and `get_data` lookups (§4.2, §4.3).
**How:**

```python
@dataclass
class ParsedData:
    entry_name: str
    data: dict[str, Any]          # arrays / xarray objects addressable by "@data:<path>"
    metadata: dict[str, Any]      # flat, "/"-separated, addressable by "@attrs:<path>"
    dims: dict[str, list[str]]    # for "*" expansion
    unused: set[str] = field(default_factory=set)  # tracks metadata never consumed by the config
    source: Path | None = None
```

Plugins may subclass it (xps keeps an xarray-backed `ParsedSpectrum(ParsedData)`), but the generic MFR lookups (Step 3.4) work on the base fields.

### Step 2.5: `ParserRegistry` and discovery (done)
**Issue:** parser lists are hard-coded in readers (§5.3).
**How:**
- `ParserRegistry(parsers: Iterable[type[FileParser]])`, with `identify(probe) -> type[FileParser]`. It raises a typed `AmbiguousFormatError` if more than one matches, and an `UnsupportedFileError` that carries every parser's reason if none matches.
- Pre-filter by extension, using an index from suffix to parsers, so only candidate parsers run `matches_file`.
- Optional discovery through an entry-point group `pynxtools.parsers.<reader>`, so a third party can add a vendor parser without touching the plugin.

**Done when:** a registry-level test checks that **no two parsers of a plugin claim the same example file** (an automatic ambiguity audit).

---

## Phase 3: `MultiFormatReader` v2 (in pynxtools) (done)

All changes are backwards compatible: existing `self.extensions` dicts keep working.

**Status (2026-12-10):** all steps are merged. Each PR had no unintended output change in the baseline. Not done, and moved to later phases: 3.7 checksums and filling time (Step 6.3), 3.9 `overwrite_keys` docs and the xps "multiple extensions" heuristic (Step 5.1).

| Step | Issue | PR | State |
|---|---|---|---|
| 3.1 dispatch through the registry | [#912](https://github.com/FAIRmat-NFDI/pynxtools/issues/912) | [#913](https://github.com/FAIRmat-NFDI/pynxtools/pull/913) | merged |
| 3.1 metadata files join their main files | [#914](https://github.com/FAIRmat-NFDI/pynxtools/issues/914) | [#915](https://github.com/FAIRmat-NFDI/pynxtools/pull/915) | merged |
| 3.2 config file chosen in one place | [#916](https://github.com/FAIRmat-NFDI/pynxtools/issues/916) | [#918](https://github.com/FAIRmat-NFDI/pynxtools/pull/918) | merged |
| 3.3 ELN files | [#919](https://github.com/FAIRmat-NFDI/pynxtools/issues/919), [#921](https://github.com/FAIRmat-NFDI/pynxtools/issues/921) | [#920](https://github.com/FAIRmat-NFDI/pynxtools/pull/920), [#922](https://github.com/FAIRmat-NFDI/pynxtools/pull/922) | merged |
| 3.4 default lookups | [#923](https://github.com/FAIRmat-NFDI/pynxtools/issues/923) | [#924](https://github.com/FAIRmat-NFDI/pynxtools/pull/924) | merged |
| 3.5 parser options | [#926](https://github.com/FAIRmat-NFDI/pynxtools/issues/926) | [#927](https://github.com/FAIRmat-NFDI/pynxtools/pull/927) | merged |
| 3.10 housekeeping | [#929](https://github.com/FAIRmat-NFDI/pynxtools/issues/929) | [#930](https://github.com/FAIRmat-NFDI/pynxtools/pull/930) | merged |
| 3.6 `finalize()` and `/@default` | [#936](https://github.com/FAIRmat-NFDI/pynxtools/issues/936) | [#937](https://github.com/FAIRmat-NFDI/pynxtools/pull/937) | merged |
| 3.7 provenance | [#939](https://github.com/FAIRmat-NFDI/pynxtools/issues/939) | [#940](https://github.com/FAIRmat-NFDI/pynxtools/pull/940) | merged |
| 3.8 entry names | [#942](https://github.com/FAIRmat-NFDI/pynxtools/issues/942) | [#943](https://github.com/FAIRmat-NFDI/pynxtools/pull/943) | merged |
| 3.9 `verbose` option | [#938](https://github.com/FAIRmat-NFDI/pynxtools/issues/938) | [#944](https://github.com/FAIRmat-NFDI/pynxtools/pull/944) | merged |
| don't load xarray on import (found in the Phase 3 baseline) | [#946](https://github.com/FAIRmat-NFDI/pynxtools/issues/946) | [#947](https://github.com/FAIRmat-NFDI/pynxtools/pull/947) | merged |

**Phase 3 baseline (10 Dec 2026):** the full baseline after Phase 3 (all packages except apm, on the #947 branch) is `baseline_20261210_123530_phase3_done`, the reference for Phase 4. Compared with the Phase 2 reference, every difference was intended: the new `conversion` group in all MFR plugins (3.7), a root `/@default` in xas and igor (3.6), no more broken-link warnings in the pynxtools examples (3.8), and xps link changes from #826. The same run found that importing the MFR loaded xarray (0.5 s and 35 MB more per igor, raman and xrd conversion); #947 fixes this.

Open follow-ups: [#945](https://github.com/FAIRmat-NFDI/pynxtools/issues/945) (warn when `@default` names a group that doesn't exist), [#917](https://github.com/FAIRmat-NFDI/pynxtools/issues/917) (let the user choose the parser when several accept a file) and [#935](https://github.com/FAIRmat-NFDI/pynxtools/issues/935) (should a `.json` input still count as a config file). ELN parser options ([#928](https://github.com/FAIRmat-NFDI/pynxtools/issues/928)) were dropped, see Step 3.5.

**Release:** there is no release after Phase 3 alone. Phase 4 builds on develop and only touches core, so one pynxtools release will contain Phases 3 and 4. The plugins then update their reference files once and Phase 5 starts. Plugins that use the MFR will see new lines in their reference logs: the new `/@default` (xas, igor, from 3.6) and the provenance group (all, from 3.7).

### Step 3.1: Registry-based dispatch next to extension dispatch (done)
**Issue:** C1 and C3. Extension-only dispatch, no compound suffixes.
**How:**
- New class attribute `file_parsers: ClassVar[list[type[FileParser]]] = []`. For every input file, MFR builds a `FileProbe` and then:
  1. uses the handler in `self.extensions` if the **longest matching suffix** has one (ELN yaml, config json, and legacy handlers);
  2. otherwise asks the registry built from `self.file_parsers` and instantiates and runs the identified parser.
- Unknown or unsupported files: by default, `UnsupportedFileError` (with reasons) instead of a warning. A `skip_unsupported=True` kwarg (CLI `--skip-unsupported`) restores "warn and skip"; the first name `strict` was changed in the #913 review because it clashes with validation strictness. A missing file is always an error (C4).
- **Name (#912):** `file_parsers`, not `parsers`. The xps and xas readers already have their own `parsers` lists (not `FileParser` classes), and a shared name broke them in the baseline. It also uses the term agreed in #882 ("file parser").
- Primary parsers run first, then metadata and sidecar parsers, which attach to compatible primaries regardless of input order (the xps `_pending_metadata` logic moves into core). This replaces `processing_order` for most plugins.

**Done when:** the xps `handle_data_file` and `_collect_supported_extensions` are deleted and xps tests are green.

### Step 3.2: Config-file precedence in one place (done)
**Issue:** five `set_config_file` re-implementations; user configs silently overwritten (B5, B11).
**How:** MFR resolves the config once, after dispatch, with a fixed precedence:
1. `config_file` kwarg (`-c`), or a `.json` input file (two user configs raise an error);
2. the config the reader links to the main files' parser in `parser_configs` (see below);
3. the reader's class-level `default_config`.

Configs are loaded with `importlib.resources`, never with `Path(__file__)` string building. The chosen config path is logged and recorded in the provenance (Step 3.7).
**Done in core (#918):** `MultiFormatReader.parser_configs` (a dict from parser class to a `Traversable`) and `MultiFormatReader.default_config`, chosen in `choose_config_file()`. The lookup goes through `config_for_parser(parser)`, which a reader can override; by default the closest parent class in `parser_configs` wins. A metadata parser cannot have a config (`TypeError` when the reader class is defined). Two main files whose parsers have different defaults raise an error. If no default exists anywhere, the reader keeps its old config logic, so plugins work unchanged until they migrate.
**Gap (deferred):** a per-suffix mapping (one parser, a different default config for each file type it reads) is not implemented. No plugin needs it today: each xps parser has one config. Add it during the plugin migration (Phase 5) if a plugin needs it.
**Review of #918 (3 Dec 2026):** the config is a reader property, and file parsers stay NeXus-agnostic. So the first version (a `default_config` on each `FileParser`) was replaced by `parser_configs` on the reader, as described above. Configs must also be technique-specific. spm is the real case: the same Nanonis `.sxm` parser serves STM and AFM, and the technique comes from the ELN (`experiment_technique`), so parser class alone can't pick the config (spm `reader.py` 133-136, 152-188; configs in `configs/nanonis/`). spm overrides that method in its migration (Step 5.7) to choose by parser + technique. Nothing spm-specific goes into core.
**Done when:** all `set_config_file` overrides are deleted, and a test that converts with a user `-c` config ("user config wins") passes in every plugin. The baseline has no such test (Phase 0, Known limits), so add it here where a plugin lacks one.

### Step 3.3: Unified ELN handling (done)
**Issue:** seven variants (§5.4); ELN bound to the wrong entry (C6).
**How:**
- `handle_eln_file` stores the raw YAML and flattens it with `parent_key="/ENTRY"` (entry-agnostic), using the class-level `CONVERT_DICT` and `REPLACE_NESTED` plus a new `ELN_IGNORE_KEYS`. Datetimes are converted to ISO strings.
- `get_eln_data(key, path)` looks up `path or key` in this order: entry-specific `/ENTRY[<name>]/...`, then generic `/ENTRY/...`. This is the xps and xas logic, made generic.
- Domain extras become hooks:
  - xps formula → `atom_types` goes into the reader's `post_process` (a separate `eln_post_process` hook was dropped in the #920 review);
  - ellips parser options: **not in core** (decided 7 Dec 2026, #928 closed). Only ellips reads parser settings from the ELN; it is handled in Step 5.5.
- ELN content enters the template **only through the config** (`@eln` tokens). Readers no longer return ELN dicts from handlers (ellips).
- Concept-name normalisation (raman's upper-case stripping) is replaced by NXDL-aware matching: resolve `@eln` without a path by looking up the *NXDL concept path* of `key`, using the existing `helpers.convert_data_converter_dict_to_nxdl_path`.

**Done in core (#920, #922):** ELN values apply to every entry, and a section `ENTRY[<name>]:` overrides one entry. Several ELN files are merged (different values for one key raise `ValueError`), dates become text, `ELN_IGNORE_KEYS` and `eln_raw` exist. A bare `@eln` also finds values by NeXus instance names (#922). raman's upper-case guess is not needed anymore.
**Done when:** no plugin overrides `handle_eln_file` or `get_eln_data`.

### Step 3.4: Generic `get_attr`, `get_data` and `get_data_dims` on `ParsedData` (done)
**Issue:** each plugin hand-writes lookups with different semantics: suffix match, float coercion, hard-coded token names. Issue: pynxtools #923.
**How:** the default implementations resolve against the entry being filled, `self.parsed[self.callbacks.entry_name]` (helper `current_entry()`):
- `@attrs:path`: exact key, then a suffix match on `/path` (xps `_search_metadata` semantics). Empty values (`""`, `"None"`, all-empty lists) count as missing. The key is marked as consumed in `ParsedData.unused`.
- `@data:path`: exact key in `ParsedData.data`. An `xarray.DataArray` is returned as its numpy array, because validation only checks and converts numpy arrays. Nested `a/b` traversal and xarray access in the path (`.values`, `.coords[...]`) are not part of this step; xps keeps its own `get_data` until Step 5.1.
- `get_data_dims(key, value)`: the reader passes the raw config value (e.g. `"@data:*.values"`), not an array name, so the names for `*` come from the entry's keys: `@data:` matches the data keys, `@attrs:` the metadata keys (with the same suffix rule as `@attrs`, so `@attrs:lens/*/voltage` also finds `instrument/lens/A/voltage`). `*` matches one key part (no `/`); repeated names are dropped. **Changed from the first plan:** `ParsedData.dims` is not used here; it is stored but nothing reads it yet (candidate use: axes in Step 5.1).
- `get_entry_names`: the names of the parsed entries, or `["entry"]` if nothing was parsed (pulled forward from Step 3.8).
- Readers without file parsers get the same results as before (`None`, `[]`, `["entry"]`); all plugins that need lookups still override them.
- Type coercion is **not** done in lookups. It moves into validation (Step 4.1).

### Step 3.5: Explicit parser options (done)
**Issue:** xps and xas pass every converter kwarg to the parsers, while ellips takes parser options from ELN keys.
**How:** `FileParser.options_schema` (a small dataclass or pydantic model). MFR fills it from, in order: the `--parser-option key=value` CLI kwarg, a `parser-options:` section in the params file, and defaults. (A `parser_options` section in the ELN was dropped on 7 Dec 2026: only ellips would use it, see Step 5.5; #928 closed.) Unknown options are an error.

**Old top-level options (decided 4 Dec 2026, #927 review):** old params files have parser options at the top level, e.g. xps `remove_align: True`. Until the migration is done, the MFR also takes a top-level keyword (params file or Python) as a parser option if one of its parsers knows it; `parser-options` wins if both are given. It logs a deprecation warning that points to `parser-options`. Each plugin updates its example params files and docs in its Phase 5 step. Cleanup: see the note after Step 5.10.

### Step 3.6: `finalize()` hook and standard post-steps (done)
**Issue:** C5. Four plugins override `read()` only to post-edit the template, and every override drops kwargs.
**How:** add `finalize(template) -> None`, called after `fill_from_config`. Standard post-steps move into MFR and are switchable by class attributes:
- ~~`unused_metadata_group: str | None`: writes `ParsedData.unused` to `/ENTRY[e]/COLLECTION[<group>]/...` (the raman feature, now available to all).~~ Dropped (4 Dec 2026), see below.
- Orphan `@units` removal and unit validation (from xps).
- Link `@target` attributes (from xps) and **link target existence checks** (C11).
- Default plot selection: `default_nxdata_strategy` (first NXdata, a configured name, or a callable) replaces seven implementations of `/@default` (§5.1).

**Changed from the first plan (design of 3 Dec 2026, see [#936](https://github.com/FAIRmat-NFDI/pynxtools/issues/936)):**
- Default plot, decided: core sets the root `/@default` to the first entry **only if nothing set it**. A plugin overrides `default_entry(entry_names)` for its own choice (xps: fit, then survey, then first). The entry-level `/ENTRY/@default` stays in each plugin's config. Only xas and igor output changes (they have no root `/@default` today; igor was missed at first, found 4 Dec 2026).
- Link existence checks (C11) and unit-category checks are **not needed here**: the validator already warns about missing or wrong `@target`, broken links and units that don't fit.
- Leftover `/ENTRY[entry]/` keys: moved to Step 3.8.
- Answered in review (4 Dec 2026): unknown units (not known to pint) only give a warning, never an error, as in the validator and the NOMAD parser; core adds no unit check of its own. Unused metadata is ignored in core: no `unused_metadata_group`, no INFO line (it would crowd the output). raman may keep its own feature in its `finalize`. A future `verbose` option could group such messages together with the "no value found for this config key" messages (`suppress_warning`), see Step 3.9.
- Bugs found: xas, xps and xrd call `super().read(..., suppress_warning=True)` and lose all other kwargs. `suppress_warning` becomes a class attribute.

**Done in core (#937, merged):** `finalize(template)` is the last step of `read()`. Plugins override it and call `super().finalize(template)` **last**, after their own changes (changed in the #937 review). Root `/@default` as decided above.

After this step, `read()` is **final**: plugins must not override it. This is enforced by a conformance test (Step 7.1).

### Step 3.7: Provenance and profiling (done, except profiling)
**Issue:** four layouts for "which program and version produced this" (§5.1).
**How:** MFR writes one standard block, configurable through the `provenance_path` class attribute, containing: plugin distribution name and version (from `importlib.metadata` using the module's distribution), pynxtools version, parser class and detected file version per input, the config file used, input file names, and optional checksums (Step 6.3) and filling time. apm, em, microstructure and ellips drop their own code.
**Done in core (#940, merged):** `finalize` writes `/ENTRY[<name>]/PROCESS[conversion]` (`NXprocess`) into every entry with values: `program` and `version` of the plugin, the pynxtools version and config file name under `PARAMETERS[parameters]`, and one `NOTE[input_file_<n>]` per input file (which parser read it, which file version it found). Nothing is added if the config already fills the group; `provenance_group_name = None` switches it off (renamed in the #940 review). The program name and version come from `BaseReader.program_info`, which `get_reader` sets from the entry point that provided the reader (#940 review), instead of searching the installed packages later. `/ENTRY/program_name` is not used, because plugins already use it for the measurement software. `ReaderTest` ignores the version values, which change with each release. **Moved to Step 6.3:** checksums and filling time (profiling).

### Step 3.8: Entry-name handling in the core (done)
**Issue:** a skeleton `/ENTRY[entry]/` is left behind when readers use real entry names (§2.3, xas workaround), and `entry`/`entry1` are hard-coded (§5.3).
**How:**
- `transfer_data_into_template` passes the NXDL template to the reader, and MFR **re-keys** NXDL default entries for each name from `get_entry_names()` before filling. It drops any `ENTRY[entry]` skeleton key that no entry claims.
- `get_entry_names()` defaults to `[p.entry_name for p in parsed]` or `["entry"]`, and must return a `list`.
- `setup_template()` may use `/ENTRY/` in keys. MFR expands it per entry, the same way it does for config keys, which removes hard-coded `/ENTRY[entry]` from ellips, spm and raman.

**Decided on 3 Dec 2026:**
- The leftover `/ENTRY[entry]/` keys are handled **here, not in the 3.6 `finalize()` hook**. They are NXDL link defaults (e.g. the NXxas link from `data/energy` to the energy values) that are filed under the placeholder name because the template is built before the entry names are known. Deleting them at the end, as xas does today (`pynxtools_xas/reader.py` lines 277-280), loses those links for the real entries. Re-keying them before filling gives each real entry its links.
- Expect small baseline diffs for xas: its entries may gain NXDL default links they don't have today. Check each one; they should be improvements.
- Plugin follow-up after this step: xas deletes its cleanup loop (lines 277-280) and its `read()` override.
- With `get_entry_names()` coming from the parsers, hard-coded root `/@default: "entry"` (raman, xrd, ellips, mpes) would point to a missing entry. 3.6 covers this: core sets `/@default` to the first entry if nothing set it.
- **Done in core (#943, merged):** links from the NXDL are no longer put into the template at all: `generate_template_from_nxdl` leaves them empty, because their targets are NeXus class paths (e.g. `/NXentry/energy`) that can never be written (changed in the #943 review; the first version deleted them in `read()`). Links from the config still work. Also: `setup_template` and `post_process` can use `/ENTRY/` keys, entry names are asked for after `post_process` (igor only knows them then), and unknown ELN entries give a warning. No plugin output changes.
- **Warn about ELN sections for unknown entries** (added 3 Dec 2026, from the #920 review). Since 3.3, ELN values apply to every entry, and a section `ENTRY[<name>]:` overrides one entry. If the name is mistyped, e.g. `ENTRY[entyr_2]:`, that section is silently never used and the entry quietly gets the value for all entries. Once `get_entry_names()` is known, log a warning for every `ENTRY[<name>]` in `self.eln_data` that is not one of the entry names, e.g. "The ELN file has values for entry entyr_2, but there is no such entry." Test it with a mistyped name and with a correct one (no warning).

### Step 3.9: Kwargs and warnings (done, except `overwrite_keys`)
- `BaseReader.read(..., **kwargs)` (Step 1.4 made permanent).
- Retire the `suppress_warning` kwarg. Missing config values are collected and reported **once** as a summary at INFO, plus at WARNING for keys marked required in the NXDL. Plugins no longer hard-code `True` (C10).
- Idea from the 3.6 review (4 Dec 2026): one `verbose` option for such INFO messages (missing config values, maybe unused metadata), so the normal converter output stays short. Decided on 7 Dec 2026: off by default; unused metadata stays on the parsed entry and is never stored in the NeXus file or NOMAD by default. Separate issue [#938](https://github.com/FAIRmat-NFDI/pynxtools/issues/938), not part of #936.
- **Done in core (#944, merged):** `verbose` option (`pynx convert --verbose`, `verbose: true` in the params file, `convert(..., verbose=True)`), off by default. Without it, config keys with no value give one summary line; with it, each key is listed, plus metadata no config key used. During conversion, all validation warnings and INFO messages are shown, except one: a value outside an open enumeration that is marked as custom only shows with `verbose` (changed in the #944 review; the first version hid most INFO messages). `pynx validate` shows everything. `suppress_warning` does nothing now and gives a `DeprecationWarning`. xas, xps and xrd drop unknown kwargs in their own `read()`, so `--verbose` reaches them only after their Phase 5 step. Phase 5 raman: its `COLLECTION[unused_rod_keys]` should probably become opt-in.
- `overwrite_keys` becomes an explicit kwarg with documented semantics. Remove the "multiple extensions" heuristic in xps. **Moved to Step 5.1** (not done in Phase 3).

### Step 3.10: Core housekeeping (done)
- Cache `get_reader` results (`functools.lru_cache`) and look up built-ins first, then entry points, without exception-driven control flow. **Changed from the first plan:** built-ins stay first, so a plugin cannot silently replace a built-in reader such as `multi`.
- Sort config keys **once** in `fill_from_config`, outside the entry loop (C7).
- ~~Deprecate `.pickle` input in `JsonMapReader`, or gate it behind an explicit `--allow-pickle`.~~ Done: pickle support was removed in pynxtools #864.

---

## Phase 4: One config language (done)

**Status (2026-12-22):** all steps are merged. No plugin output changed except where intended (see the Phase 4 baseline below). There is no release yet: one pynxtools release with Phases 3 and 4 follows after Christmas.

| Step | Issue | PR | State |
|---|---|---|---|
| 4.1a values with a unit converted to the unit in the config | [#948](https://github.com/FAIRmat-NFDI/pynxtools/issues/948) | [#951](https://github.com/FAIRmat-NFDI/pynxtools/pull/951) | merged |
| 4.1b formulas (`@formula:`), with `convert_units`, `parse_datetime` (also unix times), lists and units read from the data | [#521](https://github.com/FAIRmat-NFDI/pynxtools/issues/521) | [#953](https://github.com/FAIRmat-NFDI/pynxtools/pull/953) | merged |
| 4.1c validation converts values to the NeXus type where that is safe (only during conversion, never when checking an existing file) | [#955](https://github.com/FAIRmat-NFDI/pynxtools/issues/955) | [#956](https://github.com/FAIRmat-NFDI/pynxtools/pull/956) | merged |
| 4.2 `pynx convert validate-config` and `pynxtools.testing.config_check.assert_valid_config` | [#961](https://github.com/FAIRmat-NFDI/pynxtools/issues/961) | [#962](https://github.com/FAIRmat-NFDI/pynxtools/pull/962) | merged |
| 4.3a converter for spm nested configs (`convert_nested_config`) | [#963](https://github.com/FAIRmat-NFDI/pynxtools/issues/963) | [#964](https://github.com/FAIRmat-NFDI/pynxtools/pull/964) | merged |
| 4.3b converter for em functor configs (`convert_functor_configs`) | [#967](https://github.com/FAIRmat-NFDI/pynxtools/issues/967) | [#968](https://github.com/FAIRmat-NFDI/pynxtools/pull/968) | merged |
| bug found on the way: a text with `@` inside (e.g. an email) was read as a lookup | [#965](https://github.com/FAIRmat-NFDI/pynxtools/issues/965) | [#966](https://github.com/FAIRmat-NFDI/pynxtools/pull/966) | merged |

Both converters are marked as deprecated in their module docstring: they exist only to move spm and em to the MFR and are removed afterwards. Joining text lists (3 `operation_mode` keys in em) and time stamps that need more than `parse_datetime` stay in Python.

**Phase 4 baseline (23 Dec 2026):** `baseline_20261223_094346_phase4_done` (10 packages: pynxtools and all plugins except apm and microstructure; pynxtools develop `cfd56796`, definitions `7147b02d`) is the reference for Phase 5. Compared with `baseline_20261210_123530_phase3_done`, only two things changed: the link to the NeXus definitions in `definition/@URL` (definitions bump [#971](https://github.com/FAIRmat-NFDI/pynxtools/pull/971)), and raman `identifier_entry`, which is now stored as text as NXraman asks (4.1c). Its value is still `'1000679.0'`, because raman turns every value into a float; that is fixed in Step 5.4. The plugin test failures are the same as after Phase 3 (reference logs without the new `conversion` group). `compare_baselines.py` now treats `/<entry>/conversion/version` as volatile, because it changes with every plugin commit.

**Phase 5 before the release:** every plugin's pytest CI installs pynxtools from develop, so Phase 5 PRs can be built and tested before the release. Only the check against the released pynxtools fails until then; after the release each PR gets a last commit that raises the pin.


**Issue:** four mapping languages (§1.3). apm and em functor dicts and spm nested JSON exist because the MFR config lacks unit conversion, type casting, defaults and vector assembly.

**State on 8 Dec 2026:** seven plugins already use the MFR config (xps, mpes, igor, xas, raman, xrd, ellips). None of them converts units or casts types in its config. Only spm (nested `raw_path` JSON) and em (Python functor dicts) use other formats. So Phase 4 adds only what spm and em need, and every new feature is optional: existing MFR configs stay valid unchanged. Keep it small and avoid over-engineering.

**Order and release (decided 8 Dec 2026):** Phase 4 comes right after Phase 3. Then **one pynxtools release with Phases 3 and 4**, before the plugin-by-plugin migration (Phase 5). Plugins then update their reference logs once. (Automating releases from the `develop` branch is being looked into separately.)

**Mapping only:** the config maps values. Computed values (spm scan region, em derived values) stay in Python, in `post_process`.

### Step 4.1: Extend the MFR config grammar minimally
Keep the flat JSON (with the nested-JSON flattening already supported by `flatten_json`) and the `@attrs`/`@data`/`@eln`/`@link` tokens.

**Decided on 8 Dec 2026:**
- **Syntax: sibling keys.** Extra information about a field goes into its own key next to the field, as units already do today: `"…/reference_frequency/@units": "Hz"`. No object form such as `{"value": …, "unit": …}` (a dict in the config already means a nested NeXus group, and `value` is a real NeXus field name, e.g. `NXsensor/value`), and no options inside the token text (such as `"@attrs:x|unit=m"`).
- **Unit conversion: in core.** A value read with its unit is converted with pint to the unit given in the config. This builds on earlier unfinished work in core (`@formula`, `@convert_units`); the planned form is along the lines of `@formula.convert_units(m, nm)`. Settle the exact syntax from that earlier work. Until a plugin uses it, em and spm keep their own conversions in Python (`post_process`).
- **Types: in core, in the validation step (not in the config, not in the plugins).** The core validation already knows the type of every field from the NXDL. It converts values where that is safe (e.g. the text `"1E+9"` to a number for `NX_NUMBER`, the number `3000` to text for `NX_CHAR`) and warns only when that fails. Today it only converts text to bool and int to float. Plugins stop fixing types by hand (spm `manually_filter_data_type`, em `map_to_f8`/`map_to_str`). Parsers handle only odd cases themselves. There is no `dtype` option in the config.

| Need (from) | How |
|---|---|
| Literal default when nothing is found (spm `@default:`) | already possible with the list form `["@attrs:x", "fallback"]`, once B1 is fixed. Document it. |
| Unit conversion (em/apm `map_to_f8` + pint) | core conversion, see above |
| Types (em `map_to_f8`/`map_to_str`, spm `manually_filter_data_type`) | core validation converts to the NXDL type, see above |
| Vector from several sources (em stage position) | computed in the parser's `post_process`, no config syntax |
| Constant (`use` functor) | a plain literal, already supported |
| Timestamps with time zone (em `timestamp_functor`) | handled in the parser (`post_process`), no config syntax |

Implement the conversion as small, separately tested functions, so that `fill_from_config` stays simple.

**Split (10 Dec 2026):** 4.1a = values that carry a unit (a lookup that returns a `pint.Quantity` is converted to the unit in `field/@units`; plain numbers stay as they are). 4.1b = `@formula` with unit conversion, building on the old draft ([#524](https://github.com/FAIRmat-NFDI/pynxtools/pull/524), issue [#521](https://github.com/FAIRmat-NFDI/pynxtools/issues/521)), because formulas and unit conversion are wanted in core together (along the lines of `@formula.convert_units(m, nm)`). The draft evaluates config text with `eval()`, which is unsafe for configs that users upload, so 4.1b uses a small safe evaluator instead (only numbers, config lookups and a fixed list of functions). The exact syntax is agreed with the draft's author before coding. 4.1c = types in the validation.

### Step 4.2: Config validation
- New CLI command `pynx validate-config <config.json> --nxdl NXxyz [--reader xyz]` (its own command, not part of `pynx validate`).
- It checks every key against the tree built from the NeXus definitions, so it reports keys that are not allowed in the application definition. It also checks that every token prefix is known (catches `@attr:`, see C12) and that link targets exist in the config or the NXDL.
- No separate schema for the config format for now (e.g. pydantic); add one only if the checks above are not enough.
- A pytest helper in `pynxtools.testing` lets every plugin validate **all shipped configs** in CI.

### Step 4.3: Converters for the legacy mapping formats (in core)
- Add the converters to pynxtools core, so they live in one place and plugins outside FAIRmat can use them too:
  - one that turns spm nested configs (`raw_path`, `@default:`, `@default_link:`) into MFR config JSON;
  - one that turns em/apm functor dicts (`prefix_trg`, `map_to_*`, `use`) into MFR config JSON. These dicts are declarative, so the conversion is mechanical.
- Each converter has tests in core with small example configs.
- The converters are **run** in Phase 5, as part of each plugin's own migration (Steps 5.7 and 5.10; spm before em). The generated configs are reviewed by hand and committed to the plugin's `config/` directory. apm and microstructure are out of scope for now.

---

## Phase 5: Plugin migrations

The order goes from least to most effort. Each step ends with: a clean baseline comparison (Step 0.3), duplicated code removed, no `read()` override, and a plugin pin of `pynxtools>=<release with Phases 2-4>`.

**Rules for every Phase 5 PR (agreed 2026-12-08):** plugins keep working at all times. Each PR is small, changes no output (clean baseline against the reference), keeps the plugin CI green, and the plugin still works on its own (pip install of plugin + pynxtools, no `nomad-lab`) and inside NOMAD. apm and microstructure are not touched for now. Phase 5 starts after the pynxtools release with Phases 3 and 4.

### Step 5.1: pynxtools-xps (reference migration)
- Subclass the core `FileParser` and `ParsedData`. Delete the local `versioning.py`, the `_Parser` base, `handle_data_file`, `set_config_file`, `_search_metadata`, `get_eln_data` and `_collect_supported_extensions`. `VamasResultParser` becomes `role="metadata"`.
- Keep the domain logic: `_combine_datasets` and the atom types (from the ELN formula) in `post_process`, and survey-first default plotting as a `default_entry()` override plus a `finalize` override for `/ENTRY[x]/@default` (set the defaults before calling `super().finalize()`, so core does not loop; find entries with a fit by key lookup or from the parsed data instead of a regex over the whole template, see #937 review). Drop the final loop in `read()` (core validation and `remove_none_values` cover it).
- Move the parser classes into `file_parsers` and delete the old `parsers` list in `XPSReader` (it is not a list of `FileParser` classes; see Step 3.1).
- Give the parsers an `options_schema` (e.g. `remove_align`), and move `remove_align` under `parser-options:` in `examples/specs/sle/params.yaml`, `docs/tutorial/standalone.md` and `docs/reference/specs.md` (old top-level files still work, with a warning; see Step 3.5).
- **Why first:** the core framework is extracted from this code, so this migration validates that the abstraction fits.

### Step 5.2: pynxtools-xas
Same as xps. The numpy `ParsedSpectrum` becomes a `ParsedData` subclass, and `get_data` handlers are replaced by `@data:energy` paths. Delete the `read()` override, because Step 3.8 fixes the skeleton issue. Move the parsers into `file_parsers` and delete the old `parsers` list in `XASReader` (see Step 3.1).

### Step 5.3: pynxtools-xrd
- Wrap `fairmat_readers_xrd.read_file` in one `FileParser` per format (`.xrdml`, `.rasx`, `.brml`), with real `matches_file` checks: the XML root tag for xrdml and brml, the zip member list for rasx.
- Move `_extract_experiment_config` and `_normalize_units` into `post_process` (types are converted by validation, Step 4.1).
- Rename the config to `config/xrd_pan.json` and link it to the three parsers in `parser_configs` (list each parser with the same file, or give it to a shared parent parser class). Drop the reader `default_config`. See the note after Step 5.10.
- `fairmat_readers_xrd` no longer fills in header values the file does not have (B34, fixed in Phase 1 by [readers-xrd #29](https://github.com/FAIRmat-NFDI/readers-xrd/pull/29)); its XML parsing needs no change (B36). The units it fills in (`deg`, `kV`, `mA`, `angstrom`) are still to check.

### Step 5.4: pynxtools-raman
- Add `RodParser` and `WitecParser` to `file_parsers`. Delete the extension handlers, `set_config_file`, the `get_eln_data` heuristics (Step 3.3) and the `get_attr` float coercion (validation converts types, Step 4.1).
- `unused_attrs`: core has no `unused_metadata_group` (dropped in Step 3.6). raman keeps its `COLLECTION[unused_rod_keys]` in its own `finalize`, probably only when `verbose` is on (Step 3.9). Its hard-coded root `/@default: "entry"` goes (core sets it, Step 3.6).

### Step 5.5: pynxtools-ellips
- `WoollamParser` goes into the registry, and its config moves from the reader `default_config` to `parser_configs` (see the note after Step 5.10). Make `matches_file` identify the header, and **detect column layout from the header** where possible. Otherwise read it from declared parser options (Step 3.5), not from top-level ELN keys. Core has no ELN parser options (#928 closed, 7 Dec 2026): if ellips users still need to give the layout in the ELN (e.g. in NOMAD), ellips maps those ELN keys to its parser options in its own reader. This removes `processing_order` and `_CONFIG_KEYS` where the layout is detected.
- Delete `handle_eln_file` (no more direct ELN-to-template injection), `set_config_file`, hard-coded `/ENTRY[entry]` keys and the software block (Step 3.7).

### Step 5.6: pynxtools-igor
- Add `IbwParser` and `PxpParser` as `FileParser`s that share one axis, unit and metadata helper (removes the duplicated blocks).
- `.entry` description files are explicit parser options or a `role="metadata"` parser.
- Delete the ELN and config overrides.

### Step 5.7: pynxtools-spm
1. Switch to MFR. Wrap each `SPMBase` parser (Nanonis SXM/DAT, Omicron SM4, Bruker SPM/TXT/FLT) as a `FileParser`, with **header-based** `detect_version` and `supported_vendor`. The vendor and version are then read from the file, not from the ELN. ELN `software/vendor` and `software/model` become metadata that the parser checks for consistency, with a warning on mismatch.
2. Choose the technique (STM, STS, AFM) from the requested NXDL (`supported_nxdls` on parser and config) together with the file content, and **cross-check** it against the ELN `experiment_technique`.
3. Convert the nested configs to MFR config JSON (with the core converter from Step 4.3, plus a test that old and new configs give the same template) and replace `walk_though_config_nested_dict` with `fill_from_config`.
4. Move the formatter-specific derivations (scan region, pixel centres, bias sweep) into `post_process` of the parser, writing into `ParsedData`.
5. Delete `manually_filter_data_type` (validation converts types, Step 4.1) and both template copies.

**Agreed order (2026-12-08), four PRs:** (1) vendor and version from the file header, on the current reader; an ELN mismatch is only a warning, so old ELNs keep working; (2) nested configs to flat MFR configs with the core converter from Step 4.3, plus a test that old and new configs give the same template; (3) switch to the MFR: wrap the existing parsers as `FileParser`s and override `config_for_parser` to choose the STM or AFM config (Step 3.2); (4) delete the old code (`walk_though_config_nested_dict`, `manually_filter_data_type`, the template copies). Phases 3 and 4 cannot break spm before this: its reader is a plain `BaseReader`.

### Step 5.8: pynxtools-microstructure
- Switch to MFR with one parser: `MtexHdf5Parser` (`supported_file_extensions=(".mtex.h5",)`, detected from HDF5 root keys).
- Replace imports from pynxtools-em internals with the core default-plot strategy and a shared, *public* `nx_atom_types` helper (see Step 5.10).

### Step 5.9: pynxtools-apm
- Switch to MFR. Reconstruction formats (`.apt`, `.pos`, `.epos`, `.ato`, `.csv`, `.h5`, …) become `role="primary"` parsers. Ranging formats (`.rrng`, `.rng`, `.env`, `.fig.txt`, `range_.h5`) become `role="sidecar"` with `compatible_primary` set to the reconstruction parsers.
- **Classify `.h5` and `.hdf5` by content** (HDF5 root keys in the probe) instead of by name, which fixes B7 properly.
- The OASIS config and ELN yaml become ELN handling (Step 3.3) plus `parser_options`.
- Convert the functor configs to MFR config JSON with the core converter from Step 4.3.
- Replace `ApmUseCaseSelector` with the registry: role, multiplicity and ambiguity checks come from the core.
- Checksums go through Step 6.3.

### Step 5.10: pynxtools-em (largest effort, can run in parallel with others after Phase 4)
1. **Adapter first:** wrap each existing parser class in a `FileParser` adapter. The adapter moves its `check_if_*` logic into `matches_file(probe)`, using probe TIFF tags, HDF5 keys and magic bytes. It keeps the existing `parse(template)` code as a handler that returns a dict. Run the ambiguity audit (Step 2.5) to confirm that exactly one parser claims each example file.
2. Sidecar formats (Hitachi `.txt`, JEOL and Tescan `.hdr`, MRC `.mrc.mdoc`) become `role="sidecar"` parsers.
3. Remove the `examples/` imports from `reader.py`. The custom ELNs (`deu_berlin_koch`, `ebsd_database`, `custom_reference_frame`) become optional parsers registered through the entry-point group from Step 2.5.
4. Then **progressively** move each parser's template-writing code to `ParsedData` plus config JSON (converted from `configurations/*_cfg.py` with the core converter from Step 4.3; unit conversions use the core conversion from Step 4.1), one vendor per PR.
5. **Shared helpers:** extract the apm/em/microstructure common code (`mapping_functors_pint` until it is retired, `pint_custom_unit_registry`, `nx_atom_types`, `hfive_base`, `get_checksum`, `string_conversions`) into **one** place:
   - either `pynxtools.dataconverter.readers.utils.*`, if generic;
   - or a small shared package `pynxtools-microscopy-common`.

   Delete the forked copies (§5.1).

**Agreed approach (2026-12-08):** PR 1 puts adapters around all existing parsers, so the whole of em is on the MFR at once and the old template-writing code runs unchanged inside them. Then one vendor per PR moves to `ParsedData` plus config. **Watch out:** pynxtools-microstructure imports em internals (Step 5.8). When em moves or deletes a shared helper, it keeps the old import path as a thin re-export with a `DeprecationWarning` (as xps did for `versioning.py`). Before starting, list exactly which em modules microstructure imports.

### Step 5.11: pynxtools-mpes (smallest change, can go first)
mpes is already an MFR reader without a `read()` override (FINDINGS §4.11).
- Add one `FileParser` for the binned HDF5 (detected from its `binned`/`axes` groups) and keep the xarray object input.
- Ship the example config for this parser in `parser_configs` (Step 3.2), delete the `set_config_file` override (its log message contradicts what it does), and initialise `eln_data` as a dict.
- Read the data lazily (Step 6.2) instead of loading the whole binned array, and leave units out instead of writing `""`.

**Note on the reader `default_config` (decided 3 Dec 2026, #918 review):** after Phase 5, none of the FAIRmat plugins needs the reader `default_config` anymore: xps, xas and raman have a config per parser, xrd and ellips move to `parser_configs` (5.3, 5.5), mpes and igor have no default config, em/apm/microstructure use Python mappings, and spm overrides `config_for_parser` (5.7). Keep it anyway for now: it is the only way to give a default config to files that are not read by file parsers yet, and plugins outside FAIRmat may use it once it is released. If it is removed after Phase 5, deprecate it first (DeprecationWarning, one release), then remove it.

**Note on top-level parser options (decided 4 Dec 2026, #927 review):** after Phase 5, all FAIRmat plugins use `parser-options` (see Step 3.5). Remove the top-level way two releases after the migration is done; until then the deprecation warning stays.

---

## Phase 6: Resource optimisation

The baseline (FINDINGS §5.5) shows that none of these costs is visible with the shipped test files: every conversion runs in about 5 s or less and below 410 MB peak RSS, and roughly 100 MB of that is start-up. Each step below therefore has to be measured on large files.

### Step 6.1: Detection without loading data
- Velox: replace `emd.file_reader` in detection with an `h5py` check of `/Data` and `/Version` in the probe ([rsciio_velox.py:101](https://github.com/FAIRmat-NFDI/pynxtools-em/blob/340f1545aded60ba7e91133892acba6c3d255f45/src/pynxtools_em/parsers/rsciio_velox.py#L101)).
- TIFF: one tag read in the probe, shared by all TIFF parsers.
- Target: peak RSS during detection stays below 2× the probe size, and each input file is opened at most twice (probe and parse). The baseline (Step 0.2) has no large-file inputs and no `open()` counts, so measuring this target needs one of the optional follow-ups from Phase 0.

### Step 6.2: Lazy data in the template
- Allow handlers and parsers to place `h5py.Dataset`, `dask.array` or a `LazyArray(callable)` in `ParsedData.data`, and teach the `Writer` to stream them chunk-wise. The writer already supports chunked writes ([chunk.py](https://github.com/FAIRmat-NFDI/pynxtools/blob/59f03be0d6422c29c0e72447ffa431624db3e5f5/src/pynxtools/dataconverter/chunk.py)).
- JsonMapReader: `hdfdict.load(lazy=True)` and read attributes in the same pass (one open).

### Step 6.3: Hashing once, optionally
Compute checksums at most once per input file (streamed, 1 MiB blocks) in the core provenance step (Step 3.7), controlled by `--checksums {none,sha256}`. The NOMAD default is `sha256`; the CLI default is `none`. Delete the per-parser `get_sha256_of_file_content` calls and the apm `report_workflow` hashing.

### Step 6.4: No template copies
- Remove the spm `deepcopy` and `filled_template`, and the xps `final_template` rebuild. Make `Template.remove_none_values()` plus `finalize()` operate in place.
- Check that peak RSS of a conversion is at most about 1.3× the size of the largest array, and that the baseline comparison (Step 0.3) shows no peak RAM regression.

### Step 6.5: Core micro-optimisations
`get_reader` caching (Step 3.10), sorting config keys once (C7), and hoisting the nested helpers and regex in `resolve_special_keys` to module level (today `try_convert` and `parse_config_value` are redefined on every call).

---

## Phase 7: Governance and keeping it unified

### Step 7.1: Plugin conformance test suite
Ship `pynxtools.testing.conformance` with a parametrised pytest suite that every plugin runs. It asserts:
- the reader subclasses `MultiFormatReader` and does not override `read`;
- every parser in `reader.file_parsers` declares `supported_file_extensions` and implements `matches_file`;
- no two parsers claim the same example file (ambiguity audit);
- every reference output is valid against its application definition (today 49 of 58 baseline outputs are not, FINDINGS §5.5);
- every shipped config passes `validate-config`;
- `read()` accepts arbitrary kwargs, honours `-c`, and handles upper-case extensions;
- no top-level module imports another plugin's private modules.

Run `preliminary_audit_scans/run_all.sh` in CI as a report (not gating), so new hard-coded units, rounding, swallowed errors and time-zone assumptions (FINDINGS §5.7, §5.8) show up in review.

### Step 7.2: Plugin template
Update the pynxtools plugin cookiecutter so new plugins start from the Phase 3 structure: `parsers/`, `config/`, a reader of about 30 lines, and the conformance test enabled.

### Step 7.3: Consistent packaging
- Use one minimum `pynxtools` pin across all plugins, set to the release that contains Phases 2-4 (§5.6).
- Use one licence header style (REUSE SPDX, as pynxtools does), one ruff and mypy configuration, and the shared `"pynxtools"` logger hierarchy (`pynxtools.<plugin>`). Replace `print` with the logger.

### Step 7.4: Documentation
- Write a "How to write a pynxtools reader" guide around `FileParser`, `ParsedData`, config tokens and `finalize`.
- Write a config language reference (Step 4.1) with examples taken from real plugins.
- Write a migration guide (from BaseReader, from nested or functor configs).
- Give the plugin system its own docs space (review of #880): a `learn` page explaining the architecture (reader vs. parser, probe, registry, `ParsedData`) and a how-to section with one page per building block, similar to the plugin how-tos in nomad-docs. Consolidate the existing reader/parser how-tos there (e.g. `declare-file-format-versions.md`). Terminology is discussed in pynxtools#882.

### Step 7.5: Report supported formats from the registry
**Issue:** pynxtools#321 ("Report supported file formats of pynxtools and installed plugins"), raised again in the review of the 2.5 registry PR (#892, 2026-11-19). Supported-format tables are written by hand today (about.nomad-lab.eu experimental-support page, the iEntrance Oasis CSV with ~90 rows), and pynxtools-xps has its own `mkdocs.py` macro `supported_formats_table()` that only works for xps.
**How** (after the plugins are on `FileParser`, Phase 5):
- Optional descriptive attributes on `FileParser`: `format_name` and `instrument` (make / model / software) per parser, `technique` per reader or plugin. Plugin name and repository come from the package metadata.
- `ParserRegistry.supported_formats()`: one row per parser with those fields, plus extensions, versions (`format_version_ranges`), vendor and role (primary or metadata, and what it adds to).
- Exporters: a Markdown table for each plugin's docs (replaces the xps macro), a CSV in the iEntrance column layout (Plugin, Technique, Make / model / family, File types, Parsing Type, Notes, GitHub Repository), later an adapter for datatractor/yard and the NOMAD plugin registry.

**Done when:** each plugin's docs table and the CSV are generated from the installed plugins, not written by hand.

### Step 7.6: Shared example data and automatic conversion checks
**Goal:** one designated place that stores example data for all pynxtools plugins. Before a PR is merged or a release is made, the conversions for all plugins run automatically and show whether they all still work.
**How:** start from the baseline scripts and test data of Phase 0 (`pynxtools_baseline_scripts`), which already do this by hand: convert every example file of every plugin and compare the output with a reference. Open points: where the data lives (size limits of git; e.g. a separate data repository or Zenodo), and which CI runs it (core PRs, plugin PRs, release).

### Step 7.7: Testing with NOMAD (future)
**Goal, for later:** a standard way to test pynxtools together with NOMAD, so that changes that break NOMAD use (e.g. NORTH tools in an Oasis) are found before they are shipped.
**Limits:** much of this depends on the Oasis infrastructure and cannot be reproduced on a local machine. What works locally today: `nomad parse` on converted files (as in the Phase 2 checks) and each plugin's NOMAD-compat CI job.

---

## Target shape of a plugin reader (after Phase 5)

```python
class XPSReader(MultiFormatReader):
    supported_nxdls = ["NXmpes", "NXxps"]
    file_parsers = [PHIParser, ScientaHDF5Parser, ScientaIgorParser, ScientaTXTParser,
                    SPECSSLEParser, SPECSXMLParser, SPECSXYParser,
                    VamasExportParser, VamasParser, VamasResultParser]   # role declared on class
    parser_configs = {VamasParser: files("pynxtools_xps") / "config/config_vms.json", ...}
    CONVERT_DICT = {...}                     # ELN vocabulary only

    def post_process(self) -> None:          # domain logic only
        self.parsed = combine_datasets(self.parsed)
        add_atom_types_from_formulae(self.eln_data)

    def default_entry(self, entry_names: list[str]) -> str:
        return survey_first(entry_names)     # fit, then survey, then first

READER = XPSReader
```

No extension handling, ELN or config plumbing, `/ENTRY[entry]` literals, `read()` override, or version code remains in the plugin.

---

## Suggested sequencing and effort (rough)

| Milestone | Steps | Rough effort |
|---|---|---|
| M1: bug fixes (safety net done) | 1.1–1.28 | 2–3 weeks (parallel per plugin) |
| M2: core framework | 2.1–2.5, 3.1–3.10 | 4–6 weeks |
| M3: config language | 4.1–4.3 | 2–3 weeks |
| M4: MFR-native plugins | 5.1–5.6, 5.11 | 3–4 weeks |
| M5: spm, microstructure, apm | 5.7–5.9 | 4–6 weeks |
| M6: em | 5.10 | 6–8 weeks, incremental per vendor |
| M7: optimisation + governance | 6.x, 7.x | 2–3 weeks, partly in parallel |

**Timeline (2026-12-08):** there is no fixed end date. The earlier goal of finishing by end of February 2027 was dropped. Order from here: finish the Phase 3 reviews, then Phase 4, then one pynxtools release with Phases 3 and 4, then Phase 5 starting with xps (5.1). spm goes before em; em can run in parallel with the other plugins once Phase 4 is released.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Output changes break NOMAD searches or apps | the pre-redesign baseline and `compare_baselines.py` (Phase 0); intentional changes listed per release |
| The core API does not fit em/apm (multi-file, sidecars, two-pass workflows) | xps metadata parsers already prove the sidecar model; em goes through adapters first (5.10.1) before rewriting |
| The config grammar grows into a programming language | sibling keys and core unit conversion only (4.1); types come from the NXDL; anything more stays in `post_process` Python |
| Plugins pin old pynxtools for a long time | the compatibility shims (2.1, 2.3) keep the old local bases importable for one minor release with a `DeprecationWarning` |
| Strict "unsupported file" errors break existing NOMAD uploads that contain stray files | `strict=False` default in the NOMAD converter for one release, logging all rejection reasons |
