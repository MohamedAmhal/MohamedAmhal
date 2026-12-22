[← Mohamed Amhal](./README.md)

![Data flow](./assets/view2.png)

## Which city gets the sale?

A customer orders on **May 12** in Angers, moves to Paris on **June 1**, then orders again on **June 8**. A July report groups sales by city at purchase time.

<details>
<summary>Paris gets both orders</summary>

That would happen if we overwrote the city and joined both orders to the latest customer record. The revenue total would look right, but the geographic breakdown would be wrong.

</details>

<details>
<summary>Each city gets one order</summary>

Yes. A Type 2 slowly changing dimension keeps both versions. The old row ends exactly when the new one begins.

```sql
SELECT c.city, SUM(o.amount) AS revenue
FROM orders o
JOIN customer_history c
  ON o.customer_id = c.customer_id
 AND o.ordered_at >= c.valid_from
 AND (o.ordered_at < c.valid_to OR c.valid_to IS NULL)
GROUP BY c.city;
```

</details>

At Metaverse, I worked with change data capture and historical dimensions. One check I’d run here is to verify that each order matches exactly one version of the customer.

---

<a href="./AI.md"><img width="32%" src="./assets/tab1.png" alt="AI"></a> <a href="./Data.md"><img width="32%" src="./assets/tab2.png" alt="Data"></a> <a href="./QA.md"><img width="32%" src="./assets/tab3.png" alt="QA"></a>
