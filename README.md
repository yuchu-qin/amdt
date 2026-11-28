## Instructions for Reproducing the Experiments
### Environments
**Implementation examples**: Eclipse Temurin JDK with Hotspot 25.0.2+10 (×64); CQL IDE 2026.03.31.  
**Database-based method**: PostgreSQL 16.15; Python 3.13.5 (64-bit).  
**Ontology-based method**: Python 3.13.5 (64-bit); RDFLib 7.6.0.  
**The proposed method**: Eclipse Temurin JDK with Hotspot 25.0.2+10 (×64); CQL IDE 2026.03.31; Python 3.13.5 (64-bit).  
**Demonstration experiments**: Eclipse Temurin JDK with Hotspot 25.0.2+10 (×64); CQL IDE 2026.03.31; Python 3.13.5 (64-bit).  
**Notes**: Each experiment was successfully executed using the corresponding software environments listed above. Compatibility with alternative versions has not been verified. All experiments were executed on the same computer equipped with an Intel(R) Core(TM) Ultra 9 185H (2.30 GHz) processor and 64 GB of RAM, running Windows 11 Pro. The reproduction instructions provided below assume that the Data and scripts directory has been extracted to the root of the `E:` drive.

### Reproduction of Implementation Examples
All materials required to reproduce the two implementation examples are available in `E:\Data and scripts\Capabilities\Implementation`. This folder contains two files: a CQL script for implementing Example 1 and a CQL script for implementing Example 2. The experimental procedure consists of the following two steps:

**Step 1**: Launch CQL IDE and then open `example1.cql` from `E:\Data and scripts\Capabilities\Implementation`.

**Step 2**: Execute `example1.cql` in CQL IDE. Upon successful execution, the corresponding results and available operations will be displayed in a result window. Select the relevant operations in the result window to inspect their outputs and examine the results of the implemented data integration operations.  
For `example2.cql`, the experimental procedure is the same.

### Generation of Synthetic Datasets


### Reproduction of Database-Based Method
All materials required to reproduce the database-based method are available in `E:\Data and scripts\Comparison\Database-based method`. This directory contains three SQL scripts (`schema.sql`, `example1.sql`, and `example2.sql`), three Python scripts (`run_benchmark.py`, `verify_sql.py`, and `verify_identity.py`), and a `Datasets` folder. The SQL scripts define the database schema and implement the two examples. The Python scripts are used to execute the benchmark experiments, verify the correctness of the SQL query results against the corresponding ground-truth datasets, and validate entity identity resolution, respectively. The Datasets folder contains the original synthetic source CSV files and their corresponding ground-truth data. Experimental results are automatically saved in a `Results` folder generated during execution. The experimental procedure consists of the following four steps:

**Step 1**: Open Windows PowerShell and execute the following command:
```powershell
Set-Location "E:\Data and scripts\Comparison\Database-based method"
```
**Step 2**: Execute the following command to enter PostgreSQL password:
```powershell
$env:PG_DSN = "host=127.0.0.1 port=5433 dbname=postgres user=postgres"
$securePassword = Read-Host "Enter your PostgreSQL password" -AsSecureString
$env:PGPASSWORD = [System.Net.NetworkCredential]::new("",$securePassword).Password
```
**Step 3**: Execute the following command to check the database connection:
```powershell
python -c "import psycopg,os; c=psycopg.connect(os.environ['PG_DSN'],connect_timeout=5); print('PostgreSQL connection: SUCCESS'); c.close()"
```  
If PostgreSQL connection: SUCCESS is returned, the database connection has been established successfully, and the experiment can proceed.

**Step 4**: Execute the following loop to run Examples 1 and 2 with 200, 400, 600, 800, and 1000 parts, repeating each run five times:
```powershell
foreach ($n in 200,400,600,800,1000) {
     python .\run_benchmark.py --example example1 --parts $n --runs 5 --export
     python .\verify_sql.py example1 ".\Results\example1_$n.csv" --oracle-dir ".\Datasets\$n\ground_truth"
     python .\run_benchmark.py --example example2 --parts $n --runs 5 --export
     python .\verify_identity.py --parts $n
     python .\verify_sql.py traceability ".\Results\traceability_$n.csv" --oracle-dir ".\Datasets\$n\ground_truth"
     python .\verify_sql.py conformance ".\Results\conformance_$n.csv" --oracle-dir ".\Datasets\$n\ground_truth"
}
```
The commands in the above loop are explained as follows:
- The 1st command executes Example 1 five times for the current dataset scale. The benchmark script records the execution time for each run and exports the query results to a CSV file. The output file is named example1_$n.csv and stored in the Results directory.
- The 2nd command compares the exported Example 1 query results against the corresponding ground-truth data to evaluate correctness. The script reports the expected and actual numbers of result rows, exact matches, false positives, false negatives, precision, recall, and F1-score.
- The 3rd command executes Example 2 five times for the current dataset scale and exports the results required for subsequent verification. The benchmark covers the traceability and conformance queries.
- The 4th command verifies the identity mappings established between corresponding entities in the design, manufacturing, and quality-related data models. The results indicate whether the identified entity correspondences agree with the predefined identity ground truth.
- The 5th command compares the traceability query results against the corresponding ground-truth data and calculates precision, recall, and F1-score.
- The 6th command compares the conformance query results against the corresponding ground-truth data and calculates precision, recall, and F1-score.

Upon successful completion, the verification scripts should report PASS for all four verification tasks at each dataset scale. For exact matches, the expected and actual row counts should be identical, with zero false-positive and false-negative rows, resulting in precision, recall, and F1-score values of 1.0. The generated benchmark results, including the execution times of individual processing stages, are recorded in `Results\timings.csv`. The `end_to_end` time is used as the overall execution time for each run. For each example and dataset size, the mean execution time is calculated as the arithmetic mean of the five recorded `end_to_end` values. 

### Reproduction of Ontology-Based Method
All materials required to reproduce the ontology-based method are available in `E:\Data and scripts\Comparison\Ontology-based method`. This directory contains four folders: The `Datasets` folder contains the original synthetic source CSV files and their corresponding ground-truth data. The `ontology` folder contains the developed ontologies for Examples 1 and 2, encoded in OWL and serialized in Turtle (TTL) format. The `queries` folder contains the SPARQL query files used to execute Examples 1 and 2. The `scripts` folder contains five Python scripts that implement the experimental workflow: `run_benchmark.py` executes the benchmark experiments and records their execution times; `csv_to_rdf.py` converts the source CSV data into RDF representations; `verify_all.py` orchestrates the verification procedures; `verify_oracle.py` compares the generated query results against the corresponding ground-truth data; and `verify_identity.py` validates the entity identity mappings against the ground-truth identity pairs. Experimental results are automatically saved in a `Results` folder generated during execution. The experimental procedure consists of the following two steps:

**Step 1**: Open Windows PowerShell and execute the following command:
```powershell
Set-Location "E:\Data and scripts\Comparison\Ontology-based method"
```
**Step 2**: Execute the following loop to run Examples 1 and 2 with 200, 400, 600, 800, and 1000 parts, repeating each run five times:
```powershell
foreach ($n in 200,400,600,800,1000) {
     python .\scripts\run_benchmark.py --example example1 --parts $n --runs 5 --export
     python .\scripts\run_benchmark.py --example example2 --parts $n --runs 5 --export
     python .\scripts\verify_all.py --parts $n
}
```
The commands in the above loop are explained as follows:
- The 1st command executes Example 1 five times for the current dataset scale. The script records the execution time of each run and exports the query results to a CSV file for subsequent correctness verification.
- The 2nd command executes Example 2 five times for the current dataset scale. The benchmark covers the traceability and conformance queries, and exports their results to CSV files. The execution times are also recorded for performance analysis.
- The 3rd command performs all four correctness verification tasks for the current dataset scale: migration for Example 1; traceability, conformance, and identity mapping for Example 2. The verification results are compared against the corresponding ground-truth datasets.

Upon successful completion, the verification scripts should report PASS for all four verification tasks at each dataset scale. For exact matches, the expected and actual row counts should be identical, with zero false-positive and false-negative rows, resulting in precision, recall, and F1-score values of 1.0. The generated benchmark results, including the execution times of individual processing stages, are recorded in `Results\timings.csv`. The `end_to_end` time is used as the overall execution time for each run. For each example and dataset size, the mean execution time is calculated as the arithmetic mean of the five recorded `end_to_end` values.

### Reproduction of the Proposed Method
All materials required to reproduce the proposed method are available in `E:\Data and scripts\Comparison\The proposed method`. This directory contains three folders and four files: The `Datasets` folder contains the original synthetic source CSV files and their corresponding ground-truth data. The `cql_f1score` folder contains ten CQL scripts (two scripts for each experimental scale) configured to export query results as CSV files for correctness verification and F1-score calculation. The `cql_time` folder contains ten corresponding CQL scripts (two scripts for each experimental scale) without CSV export operations, which are used to measure execution time. `example1.cql` and `example2.cql` are the original CQL scripts used in the implementation experiments, serving as templates for generating the scripts at different dataset scales. `make_cql_benchmark.py` is a Python script that automatically generates the CQL scripts for the five experimental scales based on the original CQL templates and the corresponding datasets. This automation avoids the need to manually construct and insert large numbers of CQL instances. `verify_cql.py` is a Python script that compares the exported CQL query results against the corresponding ground-truth datasets and calculates precision, recall, and F1-score. The experimental procedure consists of the following eight steps:

**Step 1**: Open Windows PowerShell and execute the following command:
```powershell
Set-Location "E:\Data and scripts\Comparison\The proposed method"
```
**Step 2**: Execute the following command to run `make_cql_benchmark.py` to generate the CQL scripts for all five dataset scales:
```powershell
foreach ($n in 200,400,600,800,1000) {
    python .\make_cql_benchmark.py --dataset $n
}
```
Upon successful execution, ten CQL scripts will be automatically generated for Examples 1 and 2 (five for each) in a `generated_cql` folder. The generated scripts are organised into the `cql_f1score` and `cql_time folders`, with separate scripts for Example 1 and Example 2 at each scale. The original CQL templates and synthetic datasets are used as inputs to ensure consistency across the generated experiments.

**Step 3**: Launch CQL IDE and then open `example1_200.cql` and `example2_200.cql` from `E:\Data and scripts\Comparison\The proposed method\cql_f1score`. To export the execution results of each script, add `export_csv_instance` commands at its end.

**Step 4**: Execute example1_200.cql and example2_200.cql in CQL IDE. Upon successful execution, a new folder named 200 will be generated under `E:\Data and scripts\Comparison\The proposed method\Results`. This folder contains three subfolders: `Example1` stores the query results for Example 1. `Traceability` stores the traceability query results for Example 2. `Conformance` stores the conformance query results for Example 2.

**Step 5**: Return to Windows PowerShell and execute the following command to verify the results of Example 1 against the corresponding ground truth:
```powershell
python .\verify_cql.py example1 "E:\Data and scripts\Comparison\The proposed method\Results\200\Example1\Q.csv" --oracle-dir ".\Datasets\200\ground_truth"
```
**Step 6**: Execute the following commands to verify the two query results generated for Example 2:
```powershell
python .\verify_cql.py traceability "E:\Data and scripts\Comparison\The proposed method\Results\200\Traceability\Q.csv" --oracle-dir ".\Datasets\200\ground_truth"
python .\verify_cql.py conformance "E:\Data and scripts\Comparison\The proposed method\Results\200\Conformance\Q.csv" --oracle-dir ".\Datasets\200\ground_truth"
```
The above six steps are repeated for the 400-, 600-, 800-, and 1,000-part datasets. For each scale, the corresponding CQL scripts are executed, and the dataset identifier in the verification commands is updated accordingly (e.g., 400, 600, 800, or 1000). Upon successful completion, the verification scripts should report PASS for all four verification tasks at each dataset scale. For exact matches, the expected and actual row counts should be identical, with zero false-positive and false-negative rows, resulting in precision, recall, and F1-score values of 1.0.

**Step 7**: Return to CQL IDE and then open `example1_200.cql` and `example2_200.cql` from `E:\Data and scripts\Comparison\The proposed method\cql_time`.

**Step 8**: Execute `example1_200.cql` and `example2_200.cql` in CQL IDE. Upon successful execution, the computation wall-clock time will be displayed in the result window. Upon completion, record the computation wall-clock time displayed in the result window. The `Performance` tab provides the execution times of individual operations, allowing the performance of different stages to be examined separately. To improve the reliability of the measurements, repeat the execution of each script five times and record the wall-clock time for every run. The mean execution time is calculated as the arithmetic average of the five measurements. Repeat the same procedure for the 400-, 600-, 800-, and 1,000-part datasets, using the corresponding scripts in the `cql_time` folder.

### Reproduction of Experiment 1


### Reproduction of Experiment 2


### Reproduction of Experiment 3


