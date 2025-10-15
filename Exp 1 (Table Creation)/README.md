### 🗂️ Uploading CSV Files into Hadoop + Hive (Docker + Ubuntu)

This guide walks you through setting up Hadoop and Hive inside a Docker container, uploading CSV files from Ubuntu, and querying them using Hive external tables.

---

## 1️⃣ Start the Container

```bash
# First time
 docker pull macio232/hadoop-pseudo-distributed-mode
 docker run -p 9870:9870 -p 8088:8088 -it --name myHadoop macio232/hadoop-pseudo-distributed-mode

# Next time
 docker container start -i myHadoop
```

---

## 2️⃣ Create HDFS Directories

Run these inside the container:

```bash
hdfs dfs -mkdir -p /TeacherDetail/teacher
hdfs dfs -mkdir -p /TeacherDetail/course
hdfs dfs -mkdir -p /TeacherDetail/department
```

---

## 3️⃣ Copy CSV Files into the Container

Inside the container:

```bash
mkdir -p /test
```

From Ubuntu host:

```bash
docker cp ~/Desktop/Teacher.csv    myHadoop:/test/Teacher.csv
docker cp ~/Desktop/Course.csv     myHadoop:/test/Course.csv
docker cp ~/Desktop/Department.csv myHadoop:/test/Department.csv
```

*(Optional: convert Windows-style newlines)*

```bash
apt-get update && apt-get install -y dos2unix
dos2unix /test/*.csv
```

---

## 4️⃣ Define Hive External Tables

Open Hive shell inside the container:

```bash
hive
```

Then create database and tables:

```sql
CREATE DATABASE IF NOT EXISTS teacherinfo;
USE teacherinfo;

CREATE EXTERNAL TABLE IF NOT EXISTS teacher (
  teacher_id   INT,
  teacher_name STRING,
  email        STRING
)
COMMENT 'Teacher_Details'
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
STORED AS TEXTFILE
LOCATION '/TeacherDetail/teacher'
TBLPROPERTIES ("skip.header.line.count"="1");

CREATE EXTERNAL TABLE IF NOT EXISTS course (
  course_id   INT,
  course_name STRING,
  credit      INT,
  dept_id     INT,
  teacher_id  INT
)
COMMENT 'Course information'
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
STORED AS TEXTFILE
LOCATION '/TeacherDetail/course'
TBLPROPERTIES ("skip.header.line.count"="1");

CREATE EXTERNAL TABLE IF NOT EXISTS department (
  dep_id    INT,
  dept_name STRING,
  building  STRING
)
COMMENT 'Dept Details'
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
STORED AS TEXTFILE
LOCATION '/TeacherDetail/department'
TBLPROPERTIES ("skip.header.line.count"="1");
```

---

## 5️⃣ Load CSV Files into Hive Tables

```sql
LOAD DATA LOCAL INPATH '/test/Teacher.csv'    INTO TABLE teacherinfo.teacher;
LOAD DATA LOCAL INPATH '/test/Course.csv'     INTO TABLE teacherinfo.course;
LOAD DATA LOCAL INPATH '/test/Department.csv' INTO TABLE teacherinfo.department;
```

---

## 6️⃣ Verify Data

```sql
SELECT COUNT(*) FROM teacherinfo.teacher;
SELECT COUNT(*) FROM teacherinfo.course;
SELECT COUNT(*) FROM teacherinfo.department;

SELECT * FROM teacherinfo.teacher LIMIT 10;
```

---

## 🧰 Troubleshooting

| Issue                      | Fix                                                         |
| -------------------------- | ----------------------------------------------------------- |
| Path errors                | Use forward slashes (`/home/...`), not Windows-style `C:\`. |
| Header row appears as data | Add `TBLPROPERTIES ("skip.header.line.count"="1")`.         |
| Wrong delimiter            | Check and update `FIELDS TERMINATED BY`.                    |
| HDFS permissions           | `hdfs dfs -chmod -R 755 /TeacherDetail`                     |
| Data missing               | Verify via `hdfs dfs -ls /TeacherDetail/teacher`            |

---

## 🧩 Optional: Use a Volume Mount (Instead of docker cp)

If you prefer easy file sharing:

```bash
docker rm -f myHadoop
mkdir -p ~/hadoop_data
cp ~/Desktop/*.csv ~/hadoop_data/

docker run -p 9870:9870 -p 8088:8088 -it --name myHadoop \
  -v ~/hadoop_data:/data \
  macio232/hadoop-pseudo-distributed-mode
```

Then in Hive:

```sql
LOAD DATA LOCAL INPATH '/data/Teacher.csv'    INTO TABLE teacherinfo.teacher;
LOAD DATA LOCAL INPATH '/data/Course.csv'     INTO TABLE teacherinfo.course;
LOAD DATA LOCAL INPATH '/data/Department.csv' INTO TABLE teacherinfo.department;
```

---

✅ You now have a fully working Docker-based Hadoop + Hive setup on Ubuntu with CSV data successfully loaded and queryable.
