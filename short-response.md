# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:**
This table violates multiple normalization rules. First, it violates first normal form because the **genres** column contains multiple values in one field instead of being atomic. It also has a lot of repeated data, like patron name and email, which depend on **patron_id**, and book title and author which depend on **book_id**, so this breaks second and third normal form. To fix this, I would split the data into separate tables: a **patrons** table for patron info, a **books** table for book info, and an **authors** table. I would also create a checkouts table to track which patron checked out which book. For genres, I would make a separate **genres** table and possibly a bridge table to connect books and genres since a book can have multiple genres.

---

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**
A one-to-many relationship is when one record can be connected to many others, like one patron checking out many books. In a database, this is represented by putting a foreign key in the "many" table, like **patron_id** in the **checkouts** table. A many-to-many relationship is when both sides can have multiple connections, like books and authors since one book can have multiple authors and one author can write multiple books.This is represented using an association (or bridge) table that stores both foreign keys, like **book_id** and **author_id**. This table connects the two sides without duplicating data.

---

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**
Referential integrity means that relationships between tables stay valid, so a foreign key must always match an existing primary key in another table. PostgreSQL enforces this by using foreign key constraints, so you can’t insert or keep data that references something that doesn’t exist. Because of this, you have to create parent tables first before child tables that depend on them. When dropping tables, you have to do the opposite and drop the child tables first, otherwise the database will throw an error. This order is important to keep the database consistent and prevent broken relationships.

---

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**
An association table needs a **UNIQUE (col1, col2)** constraint to prevent duplicate relationships from being stored. For example, it stops the same book and author pair from being inserted more than once. This is important because otherwise the database could have repeated connections that don’t add any real value and could mess up queries. Making each column individually **UNIQUE** wouldn’t work because it would block valid data, like an author being linked to multiple books or a book having multiple authors. The combined unique constraint only prevents duplicate pairs, not valid relationships.

---
