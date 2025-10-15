# 🚦 Hive Partitioned Tables: End‑to‑End, Hands‑On Tutorial (Docker + Ubuntu + HDFS)

Learn partitioned tables by *doing*: we’ll create sample CSVs, stage them into HDFS, build **partitioned Parquet** external tables, and run queries with partition pruning. Everything here is copy‑paste friendly.

---

## 0) Scenario & Schemas

We’ll model a tiny university dataset:

* **teachers**(teacher_id, teacher_name, email, dept_id)
* **departments**(dept_id, dept_name, building)
* **courses**(course_id, course_name, credit, dept_id, teacher_id)
* **student_results**(student_id, subject_code, marks, grade) **partitioned by** (exam_year, exam_session)

> Why partition `student_results` by `(exam_year, exam_session)`? Analytics almost always filter by year/term, so partition pruning saves a lot of IO.

---

## 1) Start / Recreate the Container (with a Host Volume)

> A bind‑mount makes moving files in/out simpler than `docker cp`.

```bash
# Stop & remove old container if it exists (safe to skip if new)
docker rm -f myHadoop 2>/dev/null || true

# Create a host folder for our data and put CSVs there later
mkdir -p ~/hive_tutorial_data

# Run Hadoop+Hive with a volume mount
docker run -p 9870:9870 -p 8088:8088 -it \
  --name myHadoop \
  -v ~/hive_tutorial_data:/data \
  macio232/hadoop-pseudo-distributed-mode
```

Inside the container shell that appears, create some HDFS dirs we’ll need:

```bash
hdfs dfs -mkdir -p /univ/raw/teachers
hdfs dfs -mkdir -p /univ/raw/departments
hdfs dfs -mkdir -p /univ/raw/courses
hdfs dfs -mkdir -p /univ/raw/student_results

hdfs dfs -mkdir -p /univ/warehouse/teachers_pq
hdfs dfs -mkdir -p /univ/warehouse/departments_pq
hdfs dfs -mkdir -p /univ/warehouse/courses_pq
hdfs dfs -mkdir -p /univ/warehouse/student_results_pq
```

---

## 2) Create Sample CSVs (on Host)

Create these four CSVs on **Ubuntu host** in `~/hive_tutorial_data/`.

### 2.1 `teachers.csv`

```csv
teacher_id,teacher_name,email,dept_id
101,Anika Rahman,anika@univ.edu,CS
102,Imran Hossain,imran@univ.edu,CS
103,Nabila Karim,nabila@univ.edu,EEE
104,Farhan Ahmed,farhan@univ.edu,BBA
```

### 2.2 `departments.csv`

```csv
dept_id,dept_name,building
CS,Computer Science,Block-A
EEE,Electrical & Electronic Engineering,Block-B
BBA,Business Administration,Block-C
```

### 2.3 `courses.csv`

```csv
course_id,course_name,credit,dept_id,teacher_id
CSE101,Programming 1,3,CS,101
CSE201,Data Structures,3,CS,102
EEE110,Circuits,3,EEE,103
BBA210,Marketing,3,BBA,104
```

### 2.4 `student_results.csv`

```csv
student_id,subject_code,marks,grade,exam_year,exam_session
1,CSE101,88,A,2024,Spring
2,CSE101,76,B,2024,Spring
3,CSE201,67,B,2024,Fall
4,EEE110,59,C,2023,Fall
5,BBA210,91,A,2025,Spring
6,CSE201,72,B,2025,Spring
```

> Save all four files into `~/hive_tutorial_data/` so they appear inside the container at `/data/` thanks to the bind‑mount.

---

## 3) (Optional) Normalize Newlines if Coming from Windows

Inside the container:

```bash
apt-get update && apt-get install -y dos2unix
cd /data && dos2unix *.csv
```

---

## 4) Create Hive DBs and **Staging CSV External Tables**

We’ll stage CSVs first, then write Parquet into partitioned destinations (best practice).

Open Hive inside the container:

```bash
hive
```

### 4.1 Databases

```sql
CREATE DATABASE IF NOT EXISTS univ;       -- main metadata
CREATE DATABASE IF NOT EXISTS univ_stage; -- staging CSVs
```

### 4.2 Staging tables (CSV readers)

```sql
USE univ_stage;

CREATE EXTERNAL TABLE IF NOT EXISTS teachers_csv (
  teacher_id   INT,
  teacher_name STRING,
  email        STRING,
  dept_id      STRING
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE
LOCATION '/univ/raw/teachers'
TBLPROPERTIES ("skip.header.line.count"="1");

CREATE EXTERNAL TABLE IF NOT EXISTS departments_csv (
  dept_id   STRING,
  dept_name STRING,
  building  STRING
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE
LOCATION '/univ/raw/departments'
TBLPROPERTIES ("skip.header.line.count"="1");

CREATE EXTERNAL TABLE IF NOT EXISTS courses_csv (
  course_id   STRING,
  course_name STRING,
  credit      INT,
  dept_id     STRING,
  teacher_id  INT
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE
LOCATION '/univ/raw/courses'
TBLPROPERTIES ("skip.header.line.count"="1");

CREATE EXTERNAL TABLE IF NOT EXISTS student_results_csv (
  student_id   INT,
  subject_code STRING,
  marks        INT,
  grade        STRING,
  exam_year    INT,
  exam_session STRING
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE
LOCATION '/univ/raw/student_results'
TBLPROPERTIES ("skip.header.line.count"="1");

```

### 4.3 Load CSV files from `/data` into those staging locations

```sql
LOAD DATA LOCAL INPATH '/data/teachers.csv'        INTO TABLE univ_stage.teachers_csv;
LOAD DATA LOCAL INPATH '/data/departments.csv'     INTO TABLE univ_stage.departments_csv;
LOAD DATA LOCAL INPATH '/data/courses.csv'         INTO TABLE univ_stage.courses_csv;
LOAD DATA LOCAL INPATH '/data/student_results.csv' INTO TABLE univ_stage.student_results_csv;
```

> Tip: `LOCAL` means read from the container’s local FS. Because of the volume mount, `/data/*.csv` exists there.

---

## 5) Create **Final External Tables in Parquet** (Partitioned)

```sql
USE univ;

-- Non‑partitioned dimension tables (Parquet)
CREATE EXTERNAL TABLE IF NOT EXISTS teachers_pq (
  teacher_id   INT,
  teacher_name STRING,
  email        STRING,
  dept_id      STRING
)
STORED AS PARQUET
LOCATION '/univ/warehouse/teachers_pq';

CREATE EXTERNAL TABLE IF NOT EXISTS departments_pq (
  dept_id   STRING,
  dept_name STRING,
  building  STRING
)
STORED AS PARQUET
LOCATION '/univ/warehouse/departments_pq';

CREATE EXTERNAL TABLE IF NOT EXISTS courses_pq (
  course_id   STRING,
  course_name STRING,
  credit      INT,
  dept_id     STRING,
  teacher_id  INT
)
STORED AS PARQUET
LOCATION '/univ/warehouse/courses_pq';

-- FACT table: partitioned by (exam_year, exam_session)
CREATE EXTERNAL TABLE IF NOT EXISTS student_results_pq (
  student_id   INT,
  subject_code STRING,
  marks        INT,
  grade        STRING
)
PARTITIONED BY (
  exam_year    INT,
  exam_session STRING
)
STORED AS PARQUET
LOCATION '/univ/warehouse/student_results_pq';
```

---

## 6) Insert Data (Dynamic Partitioning)

Enable dynamic partitioning; then populate all Parquet tables from CSV staging tables.

```sql
SET hive.exec.dynamic.partition = true;
SET hive.exec.dynamic.partition.mode = nonstrict;

-- Dimensions
INSERT OVERWRITE TABLE univ.teachers_pq
SELECT * FROM univ_stage.teachers_csv;

INSERT OVERWRITE TABLE univ.departments_pq
SELECT * FROM univ_stage.departments_csv;

INSERT OVERWRITE TABLE univ.courses_pq
SELECT * FROM univ_stage.courses_csv;

-- Fact (auto‑creates partition folders per year/session)
INSERT OVERWRITE TABLE univ.student_results_pq
PARTITION (exam_year, exam_session)
SELECT student_id, subject_code, marks, grade, exam_year, exam_session
FROM univ_stage.student_results_csv;
```

**HDFS after insert** (illustrative):

```
/univ/warehouse/student_results_pq/
  exam_year=2023/exam_session=Fall/
  exam_year=2024/exam_session=Fall/
  exam_year=2024/exam_session=Spring/
  exam_year=2025/exam_session=Spring/
```

---

## 7) Query with Partition Pruning

```sql
-- Count per partition
SELECT exam_year, exam_session, COUNT(*) AS n
FROM univ.student_results_pq
GROUP BY exam_year, exam_session
ORDER BY exam_year, exam_session;

-- Pruned read (only hits 2024/Spring files)
SELECT student_id, subject_code, marks, grade
FROM univ.student_results_pq
WHERE exam_year = 2024 AND exam_session = 'Spring';

-- Join with dimensions
SELECT s.student_id, s.subject_code, s.marks, t.teacher_name, c.course_name
FROM univ.student_results_pq s
JOIN univ.courses_pq c  ON s.subject_code = c.course_id
JOIN univ.teachers_pq t ON c.teacher_id   = t.teacher_id
WHERE s.exam_year=2025 AND s.exam_session='Spring';
```

**Explain to verify pruning:**

```sql
EXPLAIN SELECT * FROM univ.student_results_pq
WHERE exam_year=2024 AND exam_session='Spring';
```

---

## 8) Managing Partitions

```sql
-- List partitions
SHOW PARTITIONS univ.student_results_pq;

-- Add metadata partition (if you created folder externally)
ALTER TABLE univ.student_results_pq
ADD IF NOT EXISTS PARTITION (exam_year=2026, exam_session='Summer');

-- Discover partitions created outside Hive (e.g., by Spark)
MSCK REPAIR TABLE univ.student_results_pq;

-- Drop a partition and its data
ALTER TABLE univ.student_results_pq
DROP IF EXISTS PARTITION (exam_year=2023, exam_session='Fall');
```

---

## 9) Static Partition Inserts (When You Know the Target)

```sql
INSERT INTO TABLE univ.student_results_pq
PARTITION (exam_year=2025, exam_session='Spring')
VALUES (7,'CSE201',81,'A'),
       (8,'CSE201',63,'C');
```

---

## 10) Health Checks & Debugging

```sql
DESCRIBE FORMATTED univ.student_results_pq;   -- check SerDe, Location, Partitions
SHOW PARTITIONS univ.student_results_pq;      -- list known partitions

-- If counts look off, re‑insert or repair
MSCK REPAIR TABLE univ.student_results_pq;
```

Outside Hive:

```bash
hdfs dfs -ls /univ/warehouse/student_results_pq
hdfs dfs -ls /univ/warehouse/student_results_pq/exam_year=2024/exam_session=Spring
```

---

## 11) Performance & Design Tips

* **Partition keys**: choose low/moderate cardinality (e.g., year/term). Avoid `student_id` as a partition.
* **File sizes**: aim for 128–512MB Parquet files to avoid many small files.
* **Compression**: Parquet defaults are good; you can also set `SET parquet.compression=SNAPPY;` per session.
* **Over‑partitioning** hurts**:** too many tiny directories = slow queries & NameNode load.
* **Bucketing** (advanced): For evenly joining large tables (e.g., results × courses), consider bucketing on `subject_code`.
* **ACID/compaction**: If using Hive transactional tables, configure ACID + compaction; otherwise keep external Parquet & manage with Spark.

---

## 12) Reset / Cleanup (Optional)

```sql
DROP TABLE IF EXISTS univ.student_results_pq;
DROP TABLE IF EXISTS univ.courses_pq;
DROP TABLE IF EXISTS univ.teachers_pq;
DROP TABLE IF EXISTS univ.departments_pq;

DROP TABLE IF EXISTS univ_stage.student_results_csv;
DROP TABLE IF EXISTS univ_stage.courses_csv;
DROP TABLE IF EXISTS univ_stage.teachers_csv;
DROP TABLE IF EXISTS univ_stage.departments_csv;

DROP DATABASE IF EXISTS univ CASCADE;
DROP DATABASE IF EXISTS univ_stage CASCADE;
```

---

## 13) Quick Checklist ✅

* [ ] CSVs exist in `/data` (via volume)
* [ ] Staging CSV tables created (`univ_stage`)
* [ ] `LOAD DATA LOCAL INPATH` executed
* [ ] Final Parquet tables created (`univ`)
* [ ] Dynamic partitioning enabled
* [ ] `INSERT OVERWRITE ... PARTITION (...) SELECT ...` done
* [ ] `SHOW PARTITIONS` lists the right ones
* [ ] Queries use partition filters (`exam_year`, `exam_session`)
* [ ] `EXPLAIN` shows partition pruning

You now have a complete mental model **and** a runnable pipeline for Hive partitioned tables. Experiment by adding new rows/years/sessions to see how HDFS folders and query times change!
