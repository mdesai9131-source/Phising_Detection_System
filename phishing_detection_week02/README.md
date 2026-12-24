
# Phishing Detection System - Week 02

## Objective

Deduplicate URL records, normalize hostnames,
identify repeated domains and possible campaigns,
and create grouped dataset partitions.

## Input Dataset

Week 01 master_manifest.csv

## Implementation

1. Offline URL parsing
2. URL syntax validation
3. Hostname normalization
4. Registered domain extraction
5. Duplicate URL detection
6. Duplicate domain analysis
7. Content hash-based campaign identification
8. Conflicting label handling
9. Domain and campaign grouping
10. Grouped dataset partitioning
11. Partition overlap verification
12. Malformed URL parser testing

## Technologies

- Python
- Pandas
- NumPy
- urllib.parse
- tldextract
- hashlib
- scikit-learn

## Security

No suspicious URLs are visited.
All dataset processing is performed locally.
Domain extraction uses a bundled suffix list.

## Limitations

Campaign detection uses exact normalized text hashes.
Campaign relationships are not independently confirmed.
Grouped splits do not guarantee exact row ratios
or balanced label distributions.

## Output

Processed datasets are available in processed/.
Verification reports are available in reports/.

## Execution

Open Task2.ipynb and execute all cells sequentially.
