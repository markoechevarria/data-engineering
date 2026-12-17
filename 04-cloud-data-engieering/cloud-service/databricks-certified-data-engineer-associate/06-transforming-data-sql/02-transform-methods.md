# Transform Methods 

1. Remove records with NULL
```
SELECT * FROM <object> WHERE <column> IS NOT NULL;
```
2. Remove exact duplicate records
```
SELECT DISTINCT * 
FROM <object> 
WHERE <column> IS NOT NULL;

SELECT MAX(<column>) 
FROM <object> 
WHERE <column> IS NOT NULL 
GROUP BY <column> 
ORDER BY <column>;
```
3. Remove duplicate records based on timestamp
```
WITH cte_max AS ( 
    SELECT id, 
    MAX(timestamp) AS max_timestamp 
    FROM <object> 
    GROUP BY id
) 
SELECT t.* 
FROM <object> t 
JOIN cte_max m ON t.id = m.id 
    AND t.timestamp = m.max_timestamp
```
4. Cast the column values to the correct data type
```
WITH cte_max AS
(
    SELECT id, MAX(timestamp) AS max_timestamp
    FROM <object>
    GROUP BY id 
)
SELECT 
    CAST(t.timestamp AS TIMESTAMP) AS created_timestamp, t.id
FROM <object> t
JOIN cte_max m ON t.id = m.id
    AND t.timestamp = m.max_timestamp;
```
4. Write Data to a Delta table
```
CREATE TABLE <catalog>.<schema>.<table_name>
AS
WITH cte_max AS
(
  SELECT id, MAX(timestamp) AS max_timestamp
  FROM <object>
  GROUP BY id
)
SELECT 
  CAST(t.timestamp AS TIMESTAMP) AS created_timestamp, t.id
FROM <object> t
JOIN cte_max m ON t.id = m.id
   AND t.timestamp = m.max_timestamp;
```
