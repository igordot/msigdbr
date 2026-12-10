# msigdbr 26.2.0

* Uses MSigDB v2026.2.
* Restores missing or unreadable cache files and retries failed downloads.

# msigdbr 26.1.1

* Handles partial downloads of gene set data more reliably.
* `msigdbr()` returns the full set of available ortholog mappings regardless of request order (#62).

# msigdbr 26.1.0

* Uses MSigDB v2026.1.
* Splits the gene set data by collection for faster access.

# msigdbr 25.1.1

* Updates tests and examples to meet CRAN requirements.

# msigdbr 25.1.0

* Uses MSigDB v2025.1.

# msigdbr 24.1.0

* Downloads the data automatically, removing the non-CRAN data package dependency.
* Uses MSigDB v2024.1.
* Ties the package version to the MSigDB release.

# msigdbr 10.0.2

* Updated tests.

# msigdbr 10.0.1

* Updated documentation.

# msigdbr 10.0.0

* Removed the MSigDB data (now a separate package).
* Updated the package versioning scheme so it is not tied to the MSigDB release.
* Added support for mouse versions of MSigDB (`msigdbr()` gains a `db_species` argument).
* Updated the annotation fields in the returned gene sets.
* Updated the `msigdbr()` arguments `gs_cat` and `gs_subcat` to `gs_collection` and `gs_subcollection`.

# msigdbr 7.5.1

* Based on MSigDB v7.5.1 release.

# msigdbr 7.4.1

* Based on MSigDB v7.4 release.
* Added Ensembl gene IDs to the returned gene sets.

# msigdbr 7.2.1

* Based on MSigDB v7.2 release.
* Added more annotation fields to the returned gene sets.
* Added `msigdbr_species()` as an alternative to `msigdbr_show_species()`.
* Added `msigdbr_collections()`.

# msigdbr 7.1.1

* Based on MSigDB v7.1 release.
* Increased ortholog prediction stringency.

# msigdbr 7.0.1

* Based on MSigDB v7.0 release.
* Fixed output when selecting multiple collections.

# msigdbr 6.2.1

* Based on MSigDB v6.2 release.

# msigdbr 6.1.1

* Based on MSigDB v6.1 release.
* Initial CRAN submission.
