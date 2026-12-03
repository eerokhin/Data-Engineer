### PySpark — GroupBy и Aggregation

<details>
<summary>Задача</summary>

**Условие**

Есть DataFrame с заказами:

```python
data = [
    (1, 101, 500),
    (2, 102, 1200),
    (3, 101, 800),
    (4, 103, 300),
    (5, 102, 700),
    (6, 103, 400),
    (7, 103, 500)
]

columns = ["order_id", "customer_id", "amount"]

df = spark.createDataFrame(data, columns)
```

Напиши PySpark-код, который для каждого клиента рассчитает:

1. customer_id — идентификатор клиента.
2. total_amount — общую сумму заказов.
3. orders_count — количество заказов.

Ожидаемый результат:

```
+-----------+------------+------------+
|customer_id|total_amount|orders_count|
+-----------+------------+------------+
|        101|        1300|           2|
|        102|        1900|           2|
|        103|        1200|           3|
+-----------+------------+------------+
```

Условия:
- Используй DataFrame API.
- Используй groupBy() и agg().
- Не используй Spark SQL.

**Решение**

```python
import pyspark.sql.functions as F
res = (
    df
    .groupBy("customer_id")
    .agg(
        F.sum("amount").alias("total_amount"),
        F.count("order_id").alias("orders_count")
    )
)
res.show()
```

</details>


### PySpark — window spec

<details>
<summary>Задача</summary>

**Условие**

Есть DataFrame с историей изменений сотрудников:

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

data = [
    (1, "Иван", "Moscow", "2026-11-18 10:00:00"),
    (1, "Иван", "SPB", "2026-11-19 12:00:00"),
    (2, "Петр", "Kazan", "2026-11-18 09:00:00"),
    (2, "Петр", "Moscow", "2026-11-19 15:00:00"),
    (3, "Анна", "Moscow", "2026-11-18 11:00:00"),
    (3, "Анна", "Moscow", "2026-11-19 08:00:00"),
]

columns = ["employee_id", "name", "city", "updated_at"]
df = spark.createDataFrame(data, columns)
```

Для каждого сотрудника необходимо оставить только последнюю запись по updated_at.

Ожидаемый результат:

```text
employee_id	name	city	updated_at
1	Иван	SPB	2026-11-19 12:00:00
2	Петр	Moscow	2026-11-19 15:00:00
3	Анна	Moscow	2026-11-19 08:00:00
```

**Решение**

```python
window_spec = (Window.partitionBy("employee_id").orderBy(F.col("updated_at").desc()))
df_res = df.withColumn("row_num", F.row_number().over(window_spec)).where(F.col("row_num") == 1).select('employee_id', 'name', 'city', 'updated_at')
df_res.show(10)
```
</details>

### Анализ продаж сотрудников с учётом истории должностей (Tele2)

<details>
<summary>Задача</summary>

**Условие**

Имеются две таблицы в базе данных: `Sales` и `Employee`.

**Таблица `Sales`** содержит информацию о продажах сотрудников:

| Employee_id | Sale_date | Good_id | Revenue |
|---|---|---|---:|
| 1001 | 10.05.2020 | 5 | 487.50 |
| 1001 | 21.05.2020 | 6 | 745.56 |
| 1002 | 11.05.2020 | 5 | 254.30 |
| 1001 | 21.05.2024 | 6 | 745.56 |
| 1002 | 11.05.2020 | 6 | 471.40 |

**Таблица `Employee`** содержит информацию о сотрудниках и периодах работы в определённых должностях:

| Employee_id | FIO | Position | Start_date | End_date |
|---|---|---|---|---|
| 1001 | Иванова Ольга Александровна | Продавец-консультант | 01.01.2020 | 15.05.2020 |
| 1001 | Иванова Ольга Александровна | Старший продавец-консультант | 16.05.2020 | 20.05.2020 |
| 1001 | Иванова Ольга Александровна | Продавец-консультант | 21.05.2020 | 31.12.2999 |
| 1002 | Петров Иван Сергеевич | Продавец-консультант | 01.01.2020 | 31.12.2999 |

Необходимо выбрать ФИО всех сотрудников в должности продавца-консультанта, продавших за май `2020`-го года товаров на сумму не менее 1000. руб. 

**Решение**

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.types import *

# Создание SparkSession
spark = SparkSession.builder \
    .appName("Sales Analysis") \
    .getOrCreate()

# =========================
# Таблица Sales
# =========================

sales_data = [
    (1001, "10.05.2020", 5, 487.50),
    (1001, "21.05.2020", 6, 745.56),
    (1002, "11.05.2020", 5, 254.30),
    (1001, "21.05.2024", 6, 745.56),
    (1002, "11.05.2020", 6, 471.40)
]

sales_schema = StructType([
    StructField("Employee_id", IntegerType(), True),
    StructField("Sale_date", StringType(), True),
    StructField("Good_id", IntegerType(), True),
    StructField("Revenue", DoubleType(), True)
])

df_sales = spark.createDataFrame(sales_data, sales_schema)

df_sales = df_sales.withColumn(
    "Sale_date",
    F.to_date("Sale_date", "dd.MM.yyyy")
)

# =========================
# Таблица Employee
# =========================

employee_data = [
    (1001, "Иванова Ольга Александровна", "Продавец-консультант", "01.01.2020", "15.05.2020"),
    (1001, "Иванова Ольга Александровна", "Старший продавец-консультант", "16.05.2020", "20.05.2020"),
    (1001, "Иванова Ольга Александровна", "Продавец-консультант", "21.05.2020", "31.12.2999"),
    (1002, "Петров Иван Сергеевич", "Продавец-консультант", "01.01.2020", "31.12.2999")
]

employee_schema = StructType([
    StructField("Employee_id", IntegerType(), True),
    StructField("FIO", StringType(), True),
    StructField("Position", StringType(), True),
    StructField("Start_date", StringType(), True),
    StructField("End_date", StringType(), True)
])

df_employee = spark.createDataFrame(employee_data, employee_schema)

df_employee = (
    df_employee
    .withColumn("Start_date", F.to_date("Start_date", "dd.MM.yyyy"))
    .withColumn("End_date", F.to_date("End_date", "dd.MM.yyyy"))
)

# =========================
# РЕШЕНИЕ
# =========================

# Необходимо выбрать ФИО сотрудников в должности
# "Продавец-консультант", продавших за май 2020 года
# товаров на сумму не менее 1000 рублей.

df_res = (
    df_sales.alias("s")
    .join(
        df_employee.alias("e"),
        (F.col("s.Employee_id") == F.col("e.Employee_id")) &
        (F.col("s.Sale_date") >= F.col("e.Start_date")) &
        (F.col("s.Sale_date") <= F.col("e.End_date")),
        "inner"
    )
    .filter(
        (F.col("s.Sale_date") >= F.to_date(F.lit("2020-05-01"))) & # lit добавили столбец с константным значением
        (F.col("s.Sale_date") < F.to_date(F.lit("2020-06-01"))) & # lit добавили столбец с константным значением
        (F.col("e.Position") == "Продавец-консультант")
    )
    .groupBy(
        F.col("e.Employee_id"),
        F.col("e.FIO")
    )
    .agg(
        F.sum("s.Revenue").alias("total_revenue")
    )
    .filter(F.col("total_revenue") >= 1000)
    .select("FIO")
)

df_res.show(truncate=False)
```

</details>
