

# Example INTERSECT queries

Compare the following example with the first UNION example. The only difference between the two examples is the set operator that is used, but the results are very different. Only one of the rows is the same: 

```
235494 |    23875 |    8771
```

 This is the only row in the limited result of 5 rows that was found in both tables.

```
select listid, sellerid, eventid from listing
intersect
select listid, sellerid, eventid from sales

listid | sellerid | eventid
--------+----------+---------
235494 |    23875 |    8771
235482 |     1067 |    2667
235479 |     1589 |    7303
235476 |    15550 |     793
235475 |    22306 |    7848
```

The following query finds the users who had an impression in the `west` region in March and also made a purchase in March. The INTERSECT operator returns only the user IDs that appear in both result sets.

```sql
SELECT user_id
FROM impressions
WHERE DATE_PART('month', event_date) = 3
    AND region = 'west'
INTERSECT
SELECT user_id
FROM purchases
WHERE DATE_PART('month', purchase_date) = 3;

user_id
--------
u-100
u-103
```