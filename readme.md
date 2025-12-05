## Task 1

### Command
```sql
SELECT * FROM infectious_cases
```

![alt text](img/p1_image.png)

## Task 2

### Command
```sql
SELECT COUNT(*) FROM infectious_cases
```

![alt text](img/p2.1_image.png)
![alt text](img/p2.2_image.png)
![alt text](img/p2.3_image.png)
![alt text](img/p2.4_image.png)
![alt text](img/p2.5_image.png)
![alt text](img/p2.6_image.png)
![alt text](img/p2.7_image.png)
![alt text](img/p2.8_image.png)

## Task 3

### Command
```sql
SELECT 
    Entity,
    Code,
    AVG(CAST(Number_rabies AS FLOAT)) AS avg_rabies,
    MIN(CAST(Number_rabies AS FLOAT)) AS min_rabies,
    MAX(CAST(Number_rabies AS FLOAT)) AS max_rabies,
    SUM(CAST(Number_rabies AS FLOAT)) AS sum_rabies
FROM infectious_cases
WHERE Number_rabies <> ''
GROUP BY Entity, Code
ORDER BY avg_rabies DESC
LIMIT 10;

```

![alt text](img/p3_image.png)

## Task 4

### Command
```sql
SELECT
    Year,
    STR_TO_DATE(CONCAT(Year, '-01-01'), '%Y-%m-%d') AS first_january,
    CURDATE() AS today_date,
    TIMESTAMPDIFF(
        YEAR, 
        STR_TO_DATE(CONCAT(Year, '-01-01'), '%Y-%m-%d'), 
        CURDATE()
    ) AS years_difference
FROM infectious_cases;
```

![alt text](img/p4_image.png)

## Task 5

### Command
```sql
DROP FUNCTION IF EXISTS years_difference_from_year;

DELIMITER $$

CREATE FUNCTION years_difference_from_year(input_year INT)
RETURNS INT
DETERMINISTIC
BEGIN
    DECLARE result INT;
    SET result = TIMESTAMPDIFF(
        YEAR,
        STR_TO_DATE(CONCAT(input_year, '-01-01'), '%Y-%m-%d'),
        CURDATE()
    );

    RETURN result;
END$$

DELIMITER ;

SELECT
    Year,
    years_difference_from_year(Year) AS years_difference
FROM infectious_cases
LIMIT 10;

```

![alt text](img/p5_image.png)