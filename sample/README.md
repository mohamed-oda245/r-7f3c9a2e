# The six-order run

Two files that reproduce the numbers quoted in the post: six store orders against four bank lines, one order matched in amount, three short, one that never arrived, one refund, five rows in the gap table. 1,180.50 should have arrived, 823.50 did, 357.00 apart.

Load `store-orders.csv` as the store file and `bank-statement.csv` as the bank statement, then pick the columns in each: `إجمالي الطلب` and `رقم الطلب` for the store, `المبلغ` and `المرجع` for the bank. The page should print:

```
6 طلب: 1 مطابق بالمبلغ · 3 مبلغ ناقص · 1 ما وصل البنك · 1 مرتجع في المتجر · 5 صف في الجدول
```

Made-up numbers for a made-up store, not a client's data. If the page prints anything else after a change, the change broke something.
