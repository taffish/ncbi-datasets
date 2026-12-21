ncbi-datasets 18.43.0-r1
Query metadata with datasets. Use dataformat for TSV, Excel and catalogs.

Common tasks:
  taf-ncbi-datasets datasets summary genome accession GCF_000001405.40 --as-json-lines > human.jsonl
  taf-ncbi-datasets datasets summary genome accession GCF_000001405.40 --pretty
  taf-ncbi-datasets dataformat tsv genome --inputfile human.jsonl --fields accession,organism-name --force > human.tsv
  taf-ncbi-datasets dataformat tsv genome --package ncbi_dataset.zip --fields accession,organism-name
  taf-ncbi-datasets dataformat excel genome --package ncbi_dataset.zip --outputfile report.xlsx
  taf-ncbi-datasets dataformat tsv sequence --inputfile sequence_report.jsonl --template summary
  taf-ncbi-datasets dataformat tsv sequence --list-templates
  taf-ncbi-datasets datasets summary taxonomy taxon 9606 --as-json-lines > taxonomy.jsonl
  taf-ncbi-datasets datasets download taxonomy taxon 9606 --include names --filename names.zip
  taf-ncbi-datasets dataformat tsv taxonomy --inputfile taxonomy.jsonl --fields tax-id,tax-name,rank --force

Inputs and outputs:
  Missing or empty ZIP: dataformat catalog can exit 1 and print <nil>. Discard it.
  Discard stdout on errors. Validate catalog JSON and compare entries to the ZIP.
  Keep originals. Use fresh output paths. Upstream can exit 0 with bad output.
  Avoid dataformat excel sequence. It can overwrite a workbook with a blank sheet.
  dataformat excel genome can report success for a directory or missing parent.
  Use a new .xlsx in a writable directory. Open it and check the cells.
  Without --template, dataformat tsv sequence can return only blank lines.
  For inspection use summary or summary-no-query. Both can add a trailing
  empty field. Count it and reject rows that differ in width from the header.
  Check Provider against sequence.sourceDatabase or sequence.source_database.
  The old databaseProvider key alone leaves Provider blank.
  With tax-summary, missing taxonomy.classification can put a boolean under
  Species taxid. Use explicit taxonomy --fields and check IDs against the input.
  Avoid --pretty with JSON Lines or large reports. It indents and buffers data.
  Use a positive --limit for rows. Zero with --as-json-lines can return no data.
  For spaces use literal inner quotes: --inputfile "'input with spaces.jsonl'".
  For wildcard taxonomy fields use --fields "'tax-*'"; see dataformat tsv taxonomy --help.
  Work in a writable directory. Current-directory files are bound by the wrapper;
  bind other paths explicitly. Downloads can truncate or delete an existing ZIP.

Command mode:
  Include datasets before its subcommands: datasets summary/download/rehydrate.
  Bare "taf-ncbi-datasets summary ..." can try to execute a command named summary.
  Use "taf-ncbi-datasets -- --help" for default-command options, and
  "taf-ncbi-datasets dataformat ..." for the companion formatter.

Network/backend selection:
  Use NCBI HTTPS for summary, download and rehydrate. Format local data offline.
  Docker:
    TAFFISH_CONTAINER_BACKEND=docker taf-ncbi-datasets datasets summary genome accession GCF_000001405.40
  Podman:
    TAFFISH_CONTAINER_BACKEND=podman taf-ncbi-datasets datasets summary genome accession GCF_000001405.40
  Apptainer (native Linux):
    TAFFISH_CONTAINER_BACKEND=apptainer taf-ncbi-datasets datasets summary genome accession GCF_000001405.40
  On macOS use Docker/Podman, or run the Apptainer wrapper on a Linux host.
  If Podman pasta fails, try TAFFISH_PODMAN_RUN_ARGS='--network slirp4netns'
  where available. Use normal Apptainer networking for online tasks.

Read-only shared inputs outside the working directory:
  An administrator may provide a completed package under /srv/ncbi-inputs.
  Keep outputs in your own working directory; do not rehydrate a read-only input.
  Docker:
    TAFFISH_CONTAINER_BACKEND=docker TAFFISH_DOCKER_RUN_ARGS='-v /srv/ncbi-inputs:/inputs:ro' taf-ncbi-datasets dataformat tsv genome --package /inputs/ncbi_dataset.zip
  Podman:
    TAFFISH_CONTAINER_BACKEND=podman TAFFISH_PODMAN_RUN_ARGS='-v /srv/ncbi-inputs:/inputs:ro' taf-ncbi-datasets dataformat tsv genome --package /inputs/ncbi_dataset.zip
  Apptainer:
    TAFFISH_CONTAINER_BACKEND=apptainer TAFFISH_APPTAINER_RUN_ARGS='--bind /srv/ncbi-inputs:/inputs:ro' taf-ncbi-datasets dataformat tsv genome --package /inputs/ncbi_dataset.zip

Optional API key:
  Export NCBI_API_KEY privately. Forward it only for a request that needs it.
  Docker:    TAFFISH_DOCKER_RUN_ARGS='-e NCBI_API_KEY'
  Podman:    TAFFISH_PODMAN_RUN_ARGS='-e NCBI_API_KEY'
  Apptainer: APPTAINERENV_NCBI_API_KEY="$NCBI_API_KEY"
  Prefix one command with the assignment. Include any required bind flags.
  Never forward keys for help or saved logs. The datasets help can show the key.

Immediate notes:
  No database installation is needed. Keep query, date and checksums.
  Unpack dehydrated ZIPs in a fresh writable DIR. Check space and HTTPS.
  Use datasets rehydrate --directory DIR. Check digests even for skipped files.
  Check the client with dataformat --version (or dataformat version).
  In-part names, where present, are in names_report.jsonl, not a TSV field.

More help:
  taf-ncbi-datasets datasets download --help
  taf-ncbi-datasets dataformat --help
  https://www.ncbi.nlm.nih.gov/datasets/docs/v2/command-line-tools/
  https://github.com/taffish/ncbi-datasets

Wrapper options:
  taf-ncbi-datasets --help       Show this TAFFISH help.
  taf-ncbi-datasets --version    Show TAFFISH wrapper version.
  taf-ncbi-datasets --compile    Print the generated wrapper shell.
  taf-ncbi-datasets -- --version Show upstream datasets version.
