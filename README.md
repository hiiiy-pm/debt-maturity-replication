# Debt maturity replication

Replication data and code for *Bounding the role of maturity shortening in debt schedule revisions*.

## Download and verify

Download [FRL_Replication_20261213.zip](https://github.com/hiiiy-pm/debt-maturity-replication/releases/download/v1.0.0/FRL_Replication_20261213.zip) from [release v1.0.0](https://github.com/hiiiy-pm/debt-maturity-replication/releases/tag/v1.0.0). The automatically generated source-code archives contain only the repository files. The replication archive contains the data, Python scripts, drawing sources and a result-by-result guide.

The SHA-256 digest of the replication archive is

    d912b5208a438c25d3a34589415999d6b2d65046ab289dc5f99338524ab9fe22

Extract the archive with its directory structure intact. From the extracted **Replication** folder, use Python 3.12 and run

    python -m pip install -r requirements.txt
    python -B SourceData/collect_sources.py
    python -B run_study.py --figures

The verification step checks 905 SEC originals and 1,109 case-level source citations. The four figures require pdfLaTeX, the standalone class, TikZ and standard fonts. To run only the numerical analyses, omit the final --figures option. See the enclosed README.md for the mapping between scripts and reported results.

## Sources and attribution

Filing identifiers, public URLs and checksums are in SourceData/source_index.csv. The appendix citation list is included so that verification works without the manuscript. If any filings need to be downloaded, set SEC_USER_AGENT to your own identification and contact email as explained in the enclosed guide.

The [Florida-UCLA-LoPucki Bankruptcy Research Database](https://lopucki.law.ufl.edu/conditions_of_use.php) supplies the court outcomes and 13 case-linkage fields. Acknowledge this database in material containing or based on its data. Source materials remain subject to the rights and conditions of their respective providers.
