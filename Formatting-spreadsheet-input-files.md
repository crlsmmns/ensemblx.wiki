#### 1. The input data must be tidy. There must be one observation per row one variable per column. All data on a sheet must be in a single "table" with one header row.
#### 2. Each row must contain a Gene Stable ID under a column called "Gene ID".
#### 3. The data can contain any other variables as long as these variables are in separately-labeled, unique columns within the sheet. This extra data will be returned untouched in the output.
#### 4. The data can be subdivided into groups across a multiple-sheet spreadsheet.
#### 5. If requesting any data from the Ensembl REST API, each sheet can contain a maximum of 1,000 Gene Stable IDs to reference. (This is because each sheet is treated as a single request and Ensembl limits each request to this number of entries.)

(NOTE: Minimal working examples for `*.xlsx`, `*.xls` and `*.ods` spreadsheets can be found in the [test_set](https://github.com/crlsmmns/ensemblx/tree/main/test_sets) directory of the main repository. These files contain random barley genes from Ensembl Plants.)