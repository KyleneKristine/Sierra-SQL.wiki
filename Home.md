SIERRA-SQL
======
A collection of SQL queries I have found useful for Sierra Direct. :+1:

<br>

![Coding Cat](https://camo.githubusercontent.com/a8eac700157bdf9da9a404855c5d91a68c59b360/68747470733a2f2f63646e2d696d616765732d312e6d656469756d2e636f6d2f6669742f742f323430302f313030382f302a6e2d32625738325a366d36553262696a2e6a706567) 
<br>
<br>

## Bib Record Range
Returns the current beginning and ending BIB Numbers.
#### Code
```sql
SELECT MIN(bib_view.record_num) as StartingBib, MAX(bib_view.record_num) as EndingBib
FROM sierra_view.bib_view;
```

#### Result
startingbib integer | endingbib integer
--------------------|------------------
1000001|8181155
<br> 

## More Than One Field
Returns BIB Numbers that have more than one field in the record.
###### Control Fields
```sql
SELECT record_metadata.record_type_code || record_metadata.record_num || 'a' as BibNumber
FROM sierra_view.record_metadata, sierra_view.control_field
WHERE control_field.control_num = '7' --6, 7, or 8 which equal 006, 007, or 008 respectively.
AND control_field.record_id = record_metadata.id
GROUP BY BibNumber HAVING COUNT(*) > 1;
```

###### Variable Fields
```sql
SELECT record_metadata.record_type_code || record_metadata.record_num || 'a' as BibNumber
FROM sierra_view.record_metadata, sierra_view.varfield
WHERE varfield.marc_tag = '245' --enter marc tag
AND varfield.record_id = record_metadata.id
GROUP BY BibNumber HAVING COUNT(*) > 1;
```
<br>

## Electronic Records without a Proxy
Returns BIB Numbers of electonic records that do not have the Brown Proxy url in the 856 field.
```sql
SELECT record_metadata.record_type_code || record_metadata.record_num || 'a' as BibNumber
FROM sierra_view.record_metadata, sierra_view.varfield, sierra_view.leader_field
WHERE varfield.marc_tag = '856' 
AND NOT varfield.field_content like '%https://login.revproxy.brown.edu/login?url=%'
AND leader_field.record_type_code = 'm'
AND varfield.record_id = record_metadata.id
AND leader_field.record_id = record_metadata.id;
```
<br>

## Transactions by Date
Returns Item Numbers of items that circulated during specified time frame.
```sql
SELECT record_metadata.record_type_code || record_metadata.record_num || 'a' as ItemNumber, 
  circ_trans.transaction_gmt as TransTime
FROM sierra_view.record_metadata, sierra_view.circ_trans
WHERE circ_trans.item_record_id = record_metadata.id
AND circ_trans.transaction_gmt BETWEEN '2018/04/09' AND '2018/04/22' --enter date range
GROUP BY ItemNumber, TransTime;
```
###### By Patron Code
```sql
SELECT record_metadata.record_type_code || record_metadata.record_num || 'a' as ItemNumber, 
  circ_trans.ptype_code as Ptype, circ_trans.transaction_gmt as TransTime
FROM sierra_view.record_metadata, sierra_view.circ_trans
WHERE circ_trans.item_record_id = record_metadata.id
AND circ_trans.ptype_code = '21' -- enter ptype
AND circ_trans.transaction_gmt BETWEEN '2018/04/09' AND '2018/04/22' --enter date range
GROUP BY Ptype, ItemNumber, TransTime
ORDER BY Ptype;
```
<br>

## Records with No Titles
Returns BIB numbers of BIB records that have and empty or no 245.
```sql
SELECT bib_view.record_type_code || bib_view.record_num || 'a' as BibNumber
FROM sierra_view.bib_view
WHERE bib_view.title is NULL;
```
<br>

## Deleted Records
Returns Record Numbers that have been deleted and their deletion date
```sql
SELECT record_metadata.record_type_code || record_metadata.record_num || 'a' as RecordNumber,
	record_metadata.deletion_date_gmt as DeletionDate
FROM sierra_view.record_metadata
WHERE record_metadata.deletion_date_gmt is not NULL
AND record_metadata.record_type_code = 'b'; --enter record code
```
<br>

## Number of Records Deleted
Returns the number of records deleted on a specific day
```sql
SELECT record_metadata.deletion_date_gmt as DeletionDate, 
  COUNT(record_metadata.deletion_date_gmt) as DeletedCount
FROM sierra_view.record_metadata
WHERE record_metadata.deletion_date_gmt BETWEEN '2018/01/01' AND '2018/05/01' --enter date range
GROUP BY DeletionDate
ORDER BY DeletionDate;
```
<br>

## Distinct Tag Counts
Query pulls unique tags used in the 71020 field and counts the number of records using the tag
```sql
SELECT distinct(varfield.field_content) as FContent, COUNT(varfield.field_content)
FROM sierra_view.varfield
WHERE varfield.marc_tag = '710' --enter marc tag
AND varfield.marc_ind1 = '2' --enter first indicator
AND varfield.marc_ind2 = '0' --enter second indicator
AND varfield.field_content like '%5RPB%' --use to search specific subfields, enter between %s
GROUP BY FContent
ORDER BY FContent ASC;
```
<br>

## Review List Word Count
Query counts the number of records that contain a word.
```sql
SELECT count(distinct(varfield_view.record_id)) as FContent
FROM sierra_view.varfield_view, sierra_view.bool_set
WHERE bool_set.bool_info_id = '257' --enter Review File Number
AND varfield_view.field_content like '%data%' --enter word between %s
AND bool_set.record_metadata_id = varfield_view.record_id;
```
<br>

## Broken BIB Locations
Query looks for BIBs with incorrect codes in the location field.
```sql
SELECT bib_view.record_type_code || bib_view.record_num || 'a' as BibNumber
FROM sierra_view.bib_view, sierra_view.bib_record_location
WHERE NOT bib_record_location.location_code like '%001%' --removes correct bib location codes
AND NOT bib_record_location.location_code like '%multi%' --Not sure how to get around this. If there is more than one bib location it only appears as multi
AND NOT bib_record_location.location_code like '%nnnnn%' --removes in-process
AND NOT bib_record_location.location_code like '%fffff%' --removes on the fly
AND NOT bib_record_location.location_code like '%xxxxx%' --removes reserves
AND bib_record_location.bib_record_id = bib_view.id
AND bib_view.record_type_code = 'b';
```
