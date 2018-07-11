## Holdings Search
```sql
CREATE TEMP TABLE temp_isbns (
id SERIAL,
isbns VARCHAR(30)
);

INSERT INTO temp_isbns (isbns) VALUES
('9781619590892'),
('054481195X'),
('0197265979'),
('082222271X'),
('9781495069154'),
('9780745336695'),
('9780969856368'),
('0573663092'),
('1138828696'),
('3319272144');

SELECT
i.field_data as isbn, max(cast(h.field_data as int)) as holdings, i.cid as record
FROM
MARC_FIELDS as i, MARC_FIELDS AS h
LEFT OUTER JOIN
temp_isbns as t ON i.field_data = t.isbns
WHERE
h.field like '948'
AND t.isbns = i.field_data
GROUP BY i.field_data
ORDER BY i.cid
```