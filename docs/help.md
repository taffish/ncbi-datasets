ncbi-datasets 18.44.0-r1   Query with datasets. Format with dataformat.
Keep originals. Use new paths for downloads, redirected output and workbooks.

Common tasks:
  taf-ncbi-datasets datasets summary genome accession GCF_000001405.40 --as-json-lines > human.jsonl
  taf-ncbi-datasets datasets summary genome accession GCF_000001405.40 --pretty
  taf-ncbi-datasets dataformat tsv genome --inputfile human.jsonl --fields accession,organism-name > human.tsv
  taf-ncbi-datasets dataformat tsv genome --package ncbi_dataset.zip --fields accession,organism-name
  taf-ncbi-datasets dataformat excel genome --package ncbi_dataset.zip --outputfile report.xlsx
  taf-ncbi-datasets dataformat tsv sequence --inputfile sequence_report.jsonl --template summary
  taf-ncbi-datasets dataformat tsv sequence --list-templates
  taf-ncbi-datasets datasets summary taxonomy taxon 9606 --as-json-lines > taxonomy.jsonl
  taf-ncbi-datasets datasets download taxonomy taxon 9606 --include names --filename names.zip
  taf-ncbi-datasets dataformat tsv taxonomy --inputfile taxonomy.jsonl --fields tax-id,tax-name,rank
  taf-ncbi-datasets dataformat tsv biocollection --inputfile biocollection.jsonl --template summary
  taf-ncbi-datasets dataformat tsv organelle --inputfile organelle.jsonl --fields genbank-accession,refseq-accession,organism-tax-id,gene-total

Biocollection reports
  With one synthetic record and no fields or template, dataformat tsv biocollection
  gave two newlines. dataformat excel biocollection claimed a save but wrote no rows,
  even clearing four cells. Both exited 0 with or without --force. Both rejected
  --fields collection-id,code,name,type,size,url and wildcard * with exit 1.
  Avoid Excel (no templates). Use TSV summary on a copy. Check IDs, columns and row count.

Organelle reports (synthetic JSONL)
  dataformat tsv organelle and dataformat excel organelle rejected the invalid
  description enum Demo. With --force it became blank with exit 0. Omit --force
  and correct invalid values against the schema.
  For dataformat tsv organelle --template summary, missing genbank, refseq or
  organism caused Template error on stdout with exit 0 and empty stderr.
  With geneCounts.total=2, --fields gave gene-total 2 but summary showed Gene count 0.
  Adding geneCount=7 changed only Gene count to 7. Prefer explicit --fields as above.
  Reject errors or wrong row widths. Check IDs, blanks and counts against JSONL.

Packages and workbooks
  Downloads can truncate or delete an existing ZIP. For missing or empty ZIPs,
  dataformat catalog --package can exit 1 and print <nil>. Discard failed stdout.
  With one catalog, a wrong --inputfile still returned it with exit 0. Compare
  JSON with the extracted dataset_catalog.json. Multiple catalogs were untested.
  In a two-report ZIP, dataformat tsv genome and dataformat excel genome with
  --package and --inputfile rejected a valid full path. A short name silently
  picked the wrong report. Extract and verify the intended JSONL. Use --inputfile
  alone and check IDs and row count.
  dataformat excel genome requires --outputfile. If the name lacks a final
  lowercase .xlsx, it warns and appends .xlsx. An empty value wrote .xlsx,
  a dash wrote -.xlsx and Test.XLSX wrote Test.XLSX.xlsx. Requesting test
  replaced test.xlsx. Using data.xlsx for input and output erased the JSONL.
  Both exited 0 without --force. A read-only mount, missing parent or directory
  target can give a save message and exit 0 with no file. Use a separate new
  .xlsx in a writable folder. Check its path, open it and verify the cells.

Sequence, taxonomy and query checks
  Avoid dataformat excel sequence. It can blank a workbook even without --force.
  Without --template, dataformat tsv sequence can return only blank lines.
  For inspection use summary or summary-no-query. Both can add a trailing
  empty field. Count it and reject rows that differ in width from the header.
  Check Provider against sequence.sourceDatabase or sequence.source_database.
  The old databaseProvider key alone leaves Provider blank.
  With tax-summary, missing taxonomy.classification can put a boolean under
  Species taxid. Use explicit taxonomy --fields and check IDs against the input.
  Avoid --pretty with JSON Lines or large reports. It indents and buffers data.
  Use a positive --limit for rows. Zero with --as-json-lines can return no data.
  For spaces use literal inner quotes as in --inputfile "'input with spaces.jsonl'".
  For wildcards use --fields "'tax-*'". See dataformat tsv taxonomy --help.
  Look for in-part names in names_report.jsonl. TSV has no field for them.

datasets rehydrate --directory DIR
  Check space and HTTPS. Unpack the ZIP to a fresh writable DIR on every try.
  Protect plain and .gz paths. Bad gzip headers or truncated responses left
  empty or partial files at final paths. Retries skipped them after a fix and exited 0.
  --gzip can save a corrupt .gz and exit 0 if the declared HTTP length matches.
  With --gzip and no sample.txt.gz, a text/plain reply overwrote an existing sample.txt.
  Verify digests even for skipped files. Decompress fully and check contents.
  --list --match can exit 0 with empty stdout for an invalid regex or no matches.
  Compare with --list alone. Stop on stderr errors.

Network and shared inputs
  Use NCBI HTTPS for summary, download and rehydrate. Format local data offline.
  No database needed. Save query, date and checksums. On macOS use Docker or
  Podman. On native Linux use normal Apptainer networking for online tasks.
  If Podman pasta fails, try TAFFISH_PODMAN_RUN_ARGS='--network slirp4netns'
  where available. Keep the bound working directory writable. Bind other inputs.
  Never rehydrate a shared read-only package. Read completed packages as follows.
    TAFFISH_CONTAINER_BACKEND=docker TAFFISH_DOCKER_RUN_ARGS='-v /srv/ncbi-inputs:/inputs:ro' taf-ncbi-datasets dataformat tsv genome --package /inputs/ncbi_dataset.zip
    TAFFISH_CONTAINER_BACKEND=podman TAFFISH_PODMAN_RUN_ARGS='-v /srv/ncbi-inputs:/inputs:ro' taf-ncbi-datasets dataformat tsv genome --package /inputs/ncbi_dataset.zip
    TAFFISH_CONTAINER_BACKEND=apptainer TAFFISH_APPTAINER_RUN_ARGS='--bind /srv/ncbi-inputs:/inputs:ro' taf-ncbi-datasets dataformat tsv genome --package /inputs/ncbi_dataset.zip

Optional API key (export NCBI_API_KEY privately and prefix one command)
  Retain bind flags. Keep keys out of logs and help. The datasets help can show them.
  Docker:    TAFFISH_DOCKER_RUN_ARGS='-e NCBI_API_KEY'
  Podman:    TAFFISH_PODMAN_RUN_ARGS='-e NCBI_API_KEY'
  Apptainer: APPTAINERENV_NCBI_API_KEY="$NCBI_API_KEY"

Command mode and help
  Name datasets before summary, download or rehydrate. A bare summary can run
  a command named summary. Check versions with dataformat --version or dataformat version.
  For datasets use taf-ncbi-datasets -- --help or taf-ncbi-datasets -- --version.
  taf-ncbi-datasets datasets download --help
  taf-ncbi-datasets dataformat --help
  Wrapper options include --help, --version and --compile (print generated shell).
