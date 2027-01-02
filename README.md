# NCBI Datasets

NCBI Datasets retrieves biological data packages from NCBI and formats their metadata as reports or tables.

NCBI Datasets is developed by the [NCBI Datasets project](https://www.ncbi.nlm.nih.gov/datasets/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `ncbi-datasets` · `18.44.1-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/ncbi-datasets/18.44.1-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/ncbi-datasets) and [GHCR](https://github.com/taffish/ncbi-datasets/pkgs/container/ncbi-datasets).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**NCBI Datasets 18.44.1** provides two commands. Put the selected name after the TAFFISH launcher.

- `datasets` queries NCBI and downloads data packages over the network. A failed validation can delete the destination ZIP.
- `dataformat` converts reports to TSV or Excel. Some exports can clear cells or produce empty results even on success.

Use new output paths and verify the saved files.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install ncbi-datasets 18.44.1-r1
```

## Quick Start

Use a genome summary in `human.jsonl`, with one NCBI JSON object per line, and a new output path for `human.tsv`.

```sh
taf-ncbi-datasets-v18.44.1-r1 dataformat tsv genome --inputfile human.jsonl --fields accession,organism-name > human.tsv
```

Check that `human.tsv` contains the expected accession and organism name, not just column headings.

## Usage

<details>
<summary>Install and Use</summary>

Install from TAFFISH Hub.
The pinned install command is `taf install ncbi-datasets 18.44.1-r1`.
Maintainers can run `taf check` and `taf build` in the source checkout.
Installed users run the wrapper directly.

Keep the original reports. Use a new writable directory for each export.
Even a zero exit code can accompany an empty table or an overwritten input.

#### Check the arguments before a query or download

Give `datasets summary` and `datasets download` only real identifiers or
names as search terms. Keep options separate. The client recognizes options
even after an ID. Pasting `-h`, `--help` or `--version` into a list can end the
request with help or version text. A stray `--` ends normal option parsing,
so a later `--preview` may lose its effect. Where preview is supported,
put it before the terms. For `dataformat help`, supply a real topic such as
`tsv`. The word `--help` asks for help on the help command itself.

**Verify the final ZIP path.** In a taxonomy names request, the words
`9606 --filename disposable.zip` selected `disposable.zip` even when all
three came from the list of search terms. This replaced an existing file.
The default name is `ncbi_dataset.zip`. The client can truncate the selected
file and delete it if ZIP validation fails. Pass `--filename` separately,
check the working directory and resolved path, and use a fresh filename in
an empty directory. Inspect the downloaded members before use.

For `datasets` commands that accept identifier files, `--inputfile -` reads
standard input and may wait for it, even if a file named `-` exists.
Use `--inputfile ./-` for that file. Use a bare dash only for an intended pipe.

**Protect JSON Lines.** Before parsing options, `datasets` scans every
argument for the exact words `--pretty`, `--pretty=true` and `--pretty=1`,
including option values and words after `--`. Any match enables buffering
and can split a single `datasets summary --as-json-lines` record across
many lines. Avoid those words as values. For a file named `--pretty`, use
`--inputfile ./--pretty` or an absolute path visible inside the container.
Check that each output line parses as one JSON object before conversion.

#### Common commands

```sh
taf-ncbi-datasets -- --help
taf-ncbi-datasets -- --version
taf-ncbi-datasets datasets summary genome accession GCF_000001405.40 --as-json-lines > human.jsonl
taf-ncbi-datasets dataformat tsv genome --inputfile human.jsonl --fields accession,organism-name > human.tsv
taf-ncbi-datasets dataformat excel genome --inputfile human.jsonl --fields accession,organism-name --outputfile human.xlsx
taf-ncbi-datasets dataformat tsv sequence --list-templates
taf-ncbi-datasets datasets summary taxonomy taxon 9606 --as-json-lines > taxonomy.jsonl
taf-ncbi-datasets dataformat tsv taxonomy --inputfile taxonomy.jsonl --fields tax-id,tax-name,rank
```

#### Biocollection reports

**Avoid `dataformat excel biocollection` in 18.44.1.** In a synthetic JSONL
file with one collection under `institution.bioCollections`, two conversions
failed silently, both with and without `--force`.

- With no template or fields, `dataformat tsv biocollection` returned just
  two newlines and exited 0.
- With no fields, `dataformat excel biocollection` reported a save and
  exited 0. A new worksheet had no rows or cells. Reusing a workbook with
  four populated cells replaced it with an empty one.

Both formats rejected the `--fields` names from their own help
(`collection-id,code,name,type,size,url`) and the wildcard `*` with exit 1.
Excel offers no `--template` option. Keep the source file and use the TSV
summary template on a copy.

```sh
taf-ncbi-datasets dataformat tsv biocollection --inputfile biocollection.jsonl --template summary
```

Compare the collection IDs, column values and row count with the JSONL.
The example produced a six-column header and one row with ID `123`,
institution `Museum`, collection `Demo` and code `XYZ`. Collection type
and country were empty. Check those trailing fields before importing.

#### Workbook paths

`dataformat excel genome` requires `--outputfile`. Omitting the option
gave exit 1. A name without a final lowercase `.xlsx` triggered a warning,
then the program appended `.xlsx` and wrote the file. In synthetic tests,
an explicit empty value produced the hidden file `.xlsx`. A dash wrote
`-.xlsx`, `Test.XLSX` became `Test.XLSX.xlsx` and `report.xlsx.old` became
`report.xlsx.old.xlsx`.

**Check the actual destination before exporting.** Requesting `test`
replaced an existing `test.xlsx`. When valid JSONL in `data.xlsx` was
both the input and the output, the workbook replaced that input. Both
commands exited 0 without `--force`. Keep originals read-only and choose
a new, explicit lowercase `.xlsx` path separate from every input.
With a read-only output mount, a missing parent directory or a directory
at the target path, the same command can claim success and exit 0 with
no workbook. Check that the expected file exists in the writable directory.
Open it and compare the cells with the source.

#### Organelle reports

`--force` skips the type-check prompt. In a synthetic organelle report,
`description` held the invalid enum value `Demo`.
`dataformat tsv organelle` and `dataformat excel organelle` rejected it
with exit 1.
With `--force`, both exited 0 and left Description blank. Run without
`--force`, correct invalid values against the source schema and check
the exported values. In a separate valid record, selecting
`--fields genbank-accession` returned `SYN.2` from `genbank.accession`
in both formats. A successful conversion alone cannot validate the input.

**Inspect stdout even after exit 0.** In synthetic JSONL tests, omitting
any one of the `genbank`, `refseq` or `organism` objects made
`dataformat tsv organelle --template summary` print its header followed by
`Template error` on stdout. There was no usable data row. Stderr was empty.

The two ways to display a count also gave different results on synthetic
records with all three objects. With `geneCounts.total` set to 2 and no
`geneCount`, the explicit `gene-total` field returned 2 while the template's
Gene count column showed 0. Adding `geneCount` with a value of 7 left
`gene-total` at 2 and changed Gene count to 7. With neither value supplied,
`gene-total` was blank and Gene count was 0. These tests do not establish
that the two counts have the same meaning.

For `geneCounts.total`, use explicit fields on a copy of the JSONL.

```sh
taf-ncbi-datasets dataformat tsv organelle --inputfile organelle.jsonl --fields genbank-accession,refseq-accession,organism-tax-id,gene-total
```

Compare each ID and total with the corresponding input record. Missing
fields can be blank. Verify that each row has four columns, counting empty
fields, and that the row count matches the input. Discard any output with
`Template error` or a width different from the header. Check the original
record before interpreting a zero.

#### Sequence report compatibility

Check the input schema before formatting a saved sequence report. In
[v18.43.0](https://github.com/ncbi/datasets/compare/v18.42.0...v18.43.0)
the sequence metadata key changed from `database_provider` to `source_database`.
Use `sequence.sourceDatabase` in lower camel case or
`sequence.source_database` in the original schema spelling. The TSV Provider
column can be empty even after a successful conversion if only the old key
is present. When both names occur, the current key supplies the value.
Check a known row against its source before relying on a table. For an older
report, keep the original and use its matching client or obtain a current
report. The wrapper leaves the input unchanged.

**Upstream data loss risk in 18.44.1.** With a nonempty synthetic
sequence metadata report supplied by file, `dataformat tsv sequence`
without a template returned only blank lines. `dataformat excel sequence`
saved a zero-row worksheet, even replacing a populated disposable workbook.
Both commands exited successfully with no warning. The same tests on a
synthetic ZIP issued an input warning. The two direct-file failures also
occurred with v18.44.0. Keep the original report and never use an existing
destination. Omitting `--force` does not protect a workbook. To inspect
sequence TSV, select `--template summary` or `--template summary-no-query`
and check the row count and Provider column.
The sequence Excel command accepts neither `--template` nor `--fields`.
Avoid that command in this build. The package adds no implicit template.

Check every TSV row against the header **including trailing empty fields**.
The sequence templates returned an extra empty field after Bioproject in
synthetic file, ZIP and stdin tests. With `summary` the header had 10 labels and the
data row had 11 fields. With `summary-no-query` the widths were 9 and 10.
The named columns, including Provider for a current input, could be read
by position. A strict rectangular TSV reader can reject either table.
Keep the original bytes and reject mismatched widths before importing.
In the sequence TSV test, `--elide-header` hid the header and left the extra
field in place. Retain the header when checking widths.

For human-readable query output add `--pretty` to a `datasets summary` command.
For large queries or JSON Lines intended for `dataformat`, avoid pretty
printing and [check all arguments](#check-the-arguments-before-a-query-or-download).
The client buffers and reformats the response. The wrapper passes it through.

For a record limit use a positive integer or `all`. In a single assembly
test, `--limit none` (case insensitive) and `--limit 0` each returned a
count. With `--as-json-lines`, `none` was rejected while `0` exited
successfully without any output. Avoid count-only limits in line mode.
Use one identifier per input line with `--inputfile` or `--inputfile -`.
The reader trims whitespace and skips blank lines. Do not mix positional
identifiers with the file option. A single positional value can be split on
commas. Multiple words take a different parsing path, so use one identifier
per word. Omitting `--assembly-version` preserves an explicitly supplied
version suffix. Providing even `current` can remove it.

To request taxonomy names, run `taf-ncbi-datasets datasets download taxonomy taxon 9606 --include names --filename names.zip`. Inspect the `names_report.jsonl` in the completed package. The names descriptor can include `inPartNames` where NCBI supplies them; do not assume every taxon has any. This is not a new TSV `--fields` selector. Search suggestions and record contents remain properties of the live NCBI service.

For a package's default report use `--package ncbi_dataset.zip`. To convert
a particular genome report from a ZIP, extract that JSONL into a new directory,
verify its full archive path and contents, then pass the file with
`--inputfile` alone. Compare the IDs and row count with the source report.

**A short name can select the wrong report.** In a synthetic ZIP containing
two genome reports, both `dataformat tsv genome` and `dataformat excel genome`
with `--package` and `--inputfile ncbi_dataset/data/data_report.jsonl`
reported `no matching files` and exited 1 although that member existed.
Using `--inputfile data_report.jsonl` with the same ZIP exited 0 and silently
returned the one record from `ncbi_dataset/data/assembly_data_report.jsonl`.
The requested report contained two different IDs. Both formats returned
those two IDs when given that file separately.

With the current TAFFISH shell argument expansion, paths containing spaces need
literal inner quotes, for example `--inputfile "'input with spaces.jsonl'"`.
Using a simple filename avoids this core-level quoting limitation.
For wildcard taxonomy fields preserve inner quotes too: `--fields "'tax-*'"`.
For `dataformat tsv taxonomy`, prefer explicit `--fields` over
`--template tax-summary` and verify alignment. A human taxon 9606
metadata row matched all 27 `tax-summary` labels. Removing
`taxonomy.classification` from a disposable copy yielded only 26 fields.
The final boolean then occupied the position labelled Species taxid.
A synthetic row reproduced the shift. Restoring the classification
or listing the needed fields explicitly restored the expected width in
these tests. Always check identifiers against the source.
Use `dataformat tsv taxonomy --help` for the installed release's field list;
the online command reference can lag a newly published binary.
Use fresh paths for downloads and workbooks. A download can truncate an
existing ZIP. `dataformat` can replace a workbook even without `--force`.

</details>

### Command Mode

`summary`, `download` and `rehydrate` are subcommands, not executables. Include
`datasets` explicitly. `taf-ncbi-datasets -- summary ...` does not reliably bypass
automatic command mode. `--` is appropriate for option-leading arguments like
`--help`. The entrypoint remains a two-line container tag plus `datasets ::*ARGV*::`.

### Backend Usage and Capability Matrix

Select `TAFFISH_CONTAINER_BACKEND=docker`, `podman` or `apptainer`. All use the
same CLI arguments. Apptainer requires native Linux; on macOS use Docker/Podman
Linux VMs or a Linux server. Site policy may restrict networking or binds.

| Capability | Docker | Podman | Apptainer |
| --- | --- | --- | --- |
| NCBI HTTPS | Default engine network | Default engine network | Host/site network |
| Offline formatting | `TAFFISH_DOCKER_RUN_ARGS='--network none'` | `TAFFISH_PODMAN_RUN_ARGS='--network none'` | `TAFFISH_APPTAINER_RUN_ARGS='--net --network none'` where permitted |
| Read-only input | `TAFFISH_DOCKER_RUN_ARGS='-v /srv/ncbi-inputs:/inputs:ro'` | `TAFFISH_PODMAN_RUN_ARGS='-v /srv/ncbi-inputs:/inputs:ro'` | `TAFFISH_APPTAINER_RUN_ARGS='--bind /srv/ncbi-inputs:/inputs:ro'` |
| Optional exported API key | `TAFFISH_DOCKER_RUN_ARGS='-e NCBI_API_KEY'` | `TAFFISH_PODMAN_RUN_ARGS='-e NCBI_API_KEY'` | `APPTAINERENV_NCBI_API_KEY` |

**Keep API keys out of help output and logs.** When `NCBI_API_KEY` is
forwarded, upstream `datasets` help can display the value as the default
for `--api-key`. Do not forward a key when viewing help, recording output or
sharing a transcript. Use a one-command assignment for a private request.
For Apptainer, prefix that request with
`APPTAINERENV_NCBI_API_KEY="$NCBI_API_KEY"`. Clear any persistent forwarding
settings in your own shell before asking for help.

For a local read, combine the network and input options without a key.

```sh
TAFFISH_CONTAINER_BACKEND=podman TAFFISH_PODMAN_RUN_ARGS='--network none -v /srv/ncbi-inputs:/inputs:ro' taf-ncbi-datasets dataformat tsv genome --package /inputs/ncbi_dataset.zip > report.tsv
```

Help includes all three shortest bind forms. Inputs remain read-only and the
current directory is the writable output location. No `VOLUME`, writable SIF
overlay, runtime `chmod` or root privileges are required. API-key tests use a
dummy value; no real credential is required or recorded.

### TAFFISH help

```sh
taf-ncbi-datasets-v18.44.1-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/ncbi-datasets/18.44.1-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

| Input | Purpose | Output |
| --- | --- | --- |
| Explicit identifiers or query lists | Live NCBI requests | JSON/JSONL or selected zip package |
| Complete NCBI package | Local metadata/catalog extraction | TSV, XLSX, catalog |
| NCBI JSON Lines report | Local field/template conversion | TSV or XLSX |

**Check the catalog exit status before parsing stdout.** With a missing or
zero-byte ZIP, `dataformat catalog --package` exited with status 1, wrote a
diagnostic to stderr and printed the literal text `<nil>` to stdout. That
text is invalid JSON. Discard stdout on any failure. On success, parse the
JSON and check the expected entries before using the inventory.

**Check the member name independently.** In a ZIP with just one
`dataset_catalog.json`, `dataformat catalog --package` returned that
catalog and exited 0 even when `--inputfile` named a nonexistent member.
This test cannot tell which catalog would be selected in a ZIP with
several catalogs. List the archive members, verify the intended path,
then compare the parsed output with the JSON extracted separately from
that path. Check the listed files against the archive before using it.

#### Rehydrating a package safely

Packages normally include metadata and an inventory below `ncbi_dataset/data/`.
Dehydrated packages omit payload files. Keep the original ZIP and protect
both the plain and `.gz` destinations. **Unpack into a new writable directory
for every attempt**, including retries of `datasets rehydrate --directory DIR`.

1. Run `datasets rehydrate --directory DIR --list` to see all listed paths,
   including existing files. Compare with `fetch.txt` before filtering.
   With `--list --match`, an invalid regular expression such as `[` and a
   valid expression with no matches can both exit 0 with empty stdout.
   Check stderr and compare with the unfiltered list. If the client reports
   a pattern error, stop and correct the expression.
2. Keep suspect output separate. In local tests with a synthetic package,
   an invalid gzip header or a truncated response caused an error but left
   an empty or partial file at its final path. A short transfer with `--gzip`
   also left a partial `.gz`. After the server began serving good data,
   retrying in place skipped these files, reported completion and exited 0
   without downloading them again.
3. With `--gzip`, a damaged gzip body matching the declared HTTP length
   was saved as `.gz` with exit 0. The suffix also depended on the response.
   When only `sample.txt` existed and `sample.txt.gz` was absent, a
   `text/plain` response overwrote the existing `sample.txt`.
4. Before using results, check every expected path, size and checksum
   against a trusted inventory, including files skipped by the client.
   Fully decompress compressed files and verify their contents. Keep the
   query, retrieval date, checksums and logs with the results.

### Resources and Shared Inputs

Resource classification: **project-specific query results/input artifacts**, not
a CLI-installed database/model or selectable family required for inference. The
smallest reusable artifact is a selected completed package or saved JSONL report,
with its query, retrieval date, inventory and checksum. The client does not
discover or require a site-wide reference root. `dataformat` does not implicitly
download a database/model when processing local input.

A database installer, automatic resource discovery, `DB_PATH`/`MODEL_PATH`
override and auto-mount are N/A for this runtime dependency contract. This is not
based on catalog evolution or merely having an upstream downloader: the files
are explicit project inputs/outputs. Any downstream app using them as a managed
reference must define its own fixed resource contract.

The upstream downloader validates package structure and normally member
checksums, but writes the selected output directly. It can truncate an
existing destination before a request finishes and delete a damaged ZIP after
validation fails. Work with fresh filenames. It is not an atomic shared
installer, and supplies no TAFFISH lock/ready manifest or site idempotence promise.
Interrupted downloads/rehydration must not be promoted as complete. Do not skip
member validation for a package that will be shared as complete.

An administrator can acquire and validate a selected package once, retain its
inventory/query/date/checksum, and expose a versioned snapshot below
`/srv/ncbi-inputs/`. Give intended users read/traverse access but not write access.
Users bind it read-only and write results in their own directories. Personal
archives work the same way. Rehydrate only a separate writable copy. The app does
not silently select/update/mirror an entire collection. Tiny shared-input tests
prove permissions and mounts, not production installation or scientific validity.

Software permission does not determine rights in downloaded records. Follow
[NCBI's data policies](https://www.ncbi.nlm.nih.gov/home/about/policies/) and
record-specific attribution/usage conditions before sharing or redistribution.
No downloaded biological data or API key is embedded in the image.

## Technical Details

Release: [v18.44.1-r1](https://github.com/taffish/ncbi-datasets/tree/v18.44.1-r1) · [Package manifest](https://github.com/taffish/ncbi-datasets/blob/98808e8a611e5807178956da9cb6263f594088f6/taffish.toml) · Image: `ghcr.io/taffish/ncbi-datasets:18.44.1-r1`

<details>
<summary>Package overview</summary>

`ncbi-datasets` packages the official [NCBI Datasets CLI](https://github.com/ncbi/datasets)
for TAFFISH. It fixes the client binaries, not the contents of NCBI's live services.

Package identity:

- command: `taf-ncbi-datasets`; kind: `tool`
- version: `18.44.1-r1`; image: `ghcr.io/taffish/ncbi-datasets:18.44.1-r1`
- default command: `datasets`; companion: `dataformat`
- native platforms: `linux/amd64`, `linux/arm64`
- packaging license: Apache-2.0; NCBI code: Public Domain / United States Government Work

</details>

<details>
<summary>What This App Packages</summary>

The two unmodified official Linux binaries query/download selected NCBI data
packages, rehydrate dehydrated packages, and format local metadata as TSV or
XLSX. `dataformat catalog` also inspects package inventories.
[Upstream v18.44.1](https://github.com/ncbi/datasets/releases/tag/v18.44.1)
reports internal maintenance. The public Git commit is the same as in
v18.44.0. The two release archives and all four Linux binaries have new
digests. The hashes below identify the exact downloads.
This package distributes those executables without modification. Both
`dataformat version` and `dataformat --version` identify this release as `18.44.1`.
Existing taxonomy names reports can include in-part names when supplied by NCBI;
the available names depend on the live record.

</details>

<details>
<summary>Scope and Container Contents</summary>

The app exposes the official CLI command surface, sequence-report templates,
catalog extraction and optional API-key support. Static Go binaries run in a
BusyBox musl image with CA certificates, NCBI's notice, provenance, known
third-party notices/source archives and synthetic smoke fixtures. No Conda,
Python, compiler, database or model is bundled in the final runtime.

Official archives contain only `datasets` and `dataformat`. Official installation
instructions and public build targets do not supply a local GUI, optional GUI
extra or desktop companion. NCBI's hosted web portal is a separate external
service, not a bundled local GUI. XLSX is a file output, not a spreadsheet app.
No GPU, service port or display setup is required.

</details>

<details>
<summary>Reproducibility and Build Design</summary>

- tag: `v18.44.1`; commit: `baf3d95adfed556bd866898cf5ad4e4ba34b01a8`
- amd64 archive SHA256: `a77e7f1f40e889a268af7578aaeab5f39b6a0bbd2afe7c6d086ed317a55fe0dc`
- arm64 archive SHA256: `5b282c472e4a946b374f87a88173ed892fec7c7bab87e315a80c3e2e1a4a1a3a`
- BusyBox `1.37.0-musl` final base and Debian builder are digest-pinned in Dockerfile
- context: app root, `docker build -f docker/Dockerfile .`, matching canonical Action

Per-platform provenance: `/opt/ncbi-datasets/share/doc/ncbi-datasets/source.txt`.
Official binaries stay unmodified. Build-only tools and downloads do not enter
the final image. Native build self-checks cover stable executable identity and the integrity of the fixed distribution materials. The full help, formatting, network and read-only tests run after the build. Cross-build layers do not execute target binaries. Provenance records the official ZIP digest for each architecture.

`datasets --version` returns `datasets version: 18.44.1`. Both official `dataformat` version forms return `18.44.1`; the wrapper neither rewrites nor manufactures these strings.

</details>

<details>
<summary>Testing and Candidate Boundary</summary>

Independent offline smoke covers commands, versions/provenance, ordinary help,
synthetic genome/sequence/taxonomy metadata to TSV, XLSX zip integrity/contents, and
malformed-input failure. Each command uses fresh `/tmp` scratch and no remote
query or biological sequence. Full build/backend/wrapper receipts are maintained
in Hub maintainer evidence outside the immutable app snapshot. Production
downloads, rate-limit behavior and scientific correctness are not proved here.

The notice review now covers the 20 observed external `dataformat` providers,
the pinned public `datasets` dependency declarations, Go runtime/vendor notices,
and base-runtime distribution materials. Source-path and DWARF evidence is bound
to the four official binary hashes. Original library notices, historical
copyright variants, file-level attributions and applicable source archives are
retained. In particular, gRPC NOTICE, XLSX's embedded attributions, pre-rename
grpc-gateway notices, and the available MPL module sources are included.

This is a **notice-obligation review, not a complete binary SBOM**. Official Go
build-info module tables are empty. `dataformat` notice-source references are
explicitly separate from its unknown linked versions; they must not be used to
claim exact dependency versions or determine vulnerability status. The observed
libraries' permissive notice requirements can be addressed without requiring
NCBI to publish all private application source or reply to a request first.
Any subsequently identified component or concrete unmet obligation requires
renewed review. Upstream removed `bou.ke/monkey` from its public dependency
declarations in v18.42.0. The build continues to exclude that code.

This package’s release notes record the measured image sizes, offline and real-wrapper checks. Small online metadata requests exercise connectivity at validation time; they do not certify future service availability, production data, or the scientific accuracy of individual NCBI records. View downloads as user-selected artifacts and retain their provenance.

About 73 MiB of retained notice/source material includes original Go and library
archives. These are intentional distribution materials, not disposable download
caches. Builder Python, compilers and temporary download directories are absent
from runtime. Fixed URLs and hashes identify expected bytes but cannot guarantee
future availability; the builder's Debian APT repository is live. Dockerfile
comments describe investigation and safe recovery/update boundaries.

</details>

## Troubleshooting

- Subcommand missing: name `datasets` explicitly after the wrapper.
- Input missing: use a current-directory file or an explicit parent-directory bind.
- Read-only filesystem: write outputs in a writable working directory; do not
  rehydrate shared input or modify image installation paths.
- Invalid package: inspect transfer logs and use a newly completed, verified
  package; dehydrated archives are not complete downloads.
- Network/rate-limit error: follow site and NCBI service guidance. An API key
  does not guarantee access; do not expose it in logs or shared files.
- Rootless Podman networking can fail to open a namespace with pasta.
  Where installed and permitted, try
  `TAFFISH_PODMAN_RUN_ARGS='--network slirp4netns'` for an online query.
  Keep any necessary volume arguments. This selects a different network
  for that invocation only.
- Apptainer online queries: use normal wrapper networking. Diagnostic
  `--no-mount bind-paths` can suppress host DNS configuration; it is appropriate
  for isolated offline checks, not a required runtime option for this app.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: Public Domain / United States Government Work.

Packaging is Apache-2.0. NCBI's Public Domain notice text is retained at
`/opt/ncbi-datasets/share/licenses/ncbi-datasets/LICENSE.md`. The reviewed notice
bundle is under `/opt/ncbi-datasets/share/licenses/third-party/`; its lock records
source URLs, versions, SHA256 and upstream go.sum, and its inventory records
retained file paths/hashes. `sources/` contains the original public module ZIPs;
users may extract the relevant MPL-2.0 source and use it under that license.
The bundle's source versions are **not claims about dataformat's linked versions**.
`dataformat/` holds readable current/historical notices and copyright fragments;
`reference-sources/` retains their unmodified source references. `go-runtime/`
includes Go 1.23.4 sources and notices. `base/sources/` and `base/recipes/` retain
BusyBox 1.37.0 sources and the official base build scripts/configuration/patches;
musl, getconf, Buildroot and UTC timezone notices are included as applicable.
`notice-review.md` explains the release-specific reasoning and source boundaries.
`coverage.txt` records the audited notice review and `binary_sbom_complete=false`.
`/opt/ncbi-datasets/share/testdata/check-notices.sh` validates retained-file
integrity, including a separately pinned checksum-list hash and rejection of
missing, extra or symlinked files. It is not a legal certification. The copied
CA-certificate package notice is retained separately. External Go libraries,
source-reference materials and the base runtime keep their own terms.

O'Leary NA et al. *Exploring and retrieving sequence and metadata for species
across the tree of life with NCBI Datasets*. Scientific Data. 2024;11:732.
[doi:10.1038/s41597-024-03571-y](https://doi.org/10.1038/s41597-024-03571-y).

Further help: [CLI manual](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/command-line-tools/),
[package reference](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/reference-docs/data-packages/),
[API keys](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/api/api-keys/).

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
