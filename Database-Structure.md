products
---
######   `| product_id | barcode | name | description | price |`
---

products_taxes
---
######   ` | product_id | percent | `
---

products_quantities
---
######   ` | product_id | location_id | quantity |`
---

receivings
---
######   ` | receiving_id | supplier_id | employee_id | receiving_time | invoice_number |`
---

receivings_products
---
######   ` | receiving_id | product_id | quantity |`
---

sales
---
######   ` | sales_id | invoice_number | sale_time | costumer_id | employee_id |`
---

sales_products
---
######   ` | sales_id | product_id | quantity |`
---

sales_taxes
---
######   ` | sales_id | product_id | percent |`
---