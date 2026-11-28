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
- **Step 3**: Execute the following command to check the database connection:
```powershell
python -c "import psycopg,os; c=psycopg.connect(os.environ['PG_DSN'],connect_timeout=5); print('PostgreSQL connection: SUCCESS'); c.close()"
```  
If PostgreSQL connection: SUCCESS is returned, the database connection has been established successfully, and the experiment can proceed.
- **Step 4**:


### Reproduction of Ontology-Based Method



### Reproduction of the Proposed Method


### Reproduction of Experiment 1


### Reproduction of Experiment 2


### Reproduction of Experiment 3


