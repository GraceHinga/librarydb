# Library Database Project

## 📌 Overview

This project is a simplified **Library Management relational database** built using **MySQL**.  
It demonstrates database design principles, schema creation, and relationships (one-to-many and many-to-many) through a library use case.

The database includes:

- **Members** (library users who borrow books)
- **Books** (books available in the library)
- **Authors** (writers of the books)
- **BookAuthors** (join table for many-to-many relationship between books and authors)
- **Borrowings** (records of book loans made by members)

---

## 🎯 Objectives

- Design and implement a relational database schema.
- Use **constraints**: `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`.
- Demonstrate **relationships**: one-to-many and many-to-many.
- Populate tables with **sample data**.
- Run demonstration **queries**.

---

## 📂 Project Structure
```
librarydb/
│── librarydb.sql      # SQL script (schema + sample data + demo queries)
│── README.md          # Project documentation
│── librarydb_eer.png  # Database schema (EER diagram from MySQL Workbench)

```
---

## 🛠️ How to Run

1. Open **MySQL Workbench** or your preferred MySQL client.  
2. Run the script:

   ```sql
   SOURCE librarydb.sql;
   ```

3. Use the database:

   ```sql
   USE LibraryDB;
   ```

4. Explore with queries provided at the end of the SQL file.

---

## 📊 EER Diagram

Below is the Entity-Relationship (EER) diagram generated from the schema:

![EER Diagram](librarydb_eer.png)

---

## 🗂️ Sample Queries

Some queries included in `librarydb.sql`:

* Show all members:

  ```sql
  SELECT * FROM Members;
  ```

* Show all books with their authors:

  ```sql
  SELECT b.title, CONCAT(a.first_name, ' ', a.last_name) AS author
  FROM Books b
  JOIN BookAuthors ba ON b.book_id = ba.book_id
  JOIN Authors a ON ba.author_id = a.author_id;
  ```

* Show all borrowings with member and book details:

  ```sql
  SELECT br.borrow_id, m.first_name AS member, b.title, br.borrow_date, br.return_date
  FROM Borrowings br
  JOIN Members m ON br.member_id = m.member_id
  JOIN Books b ON br.book_id = b.book_id;
  ```

* Show number of times each book has been borrowed:

  ```sql
  SELECT b.title, COUNT(br.borrow_id) AS borrow_count
  FROM Books b
  LEFT JOIN Borrowings br ON b.book_id = br.book_id
  GROUP BY b.book_id;
  ```

---

## 👩🏽‍💻 Author

* **Grace Hinga**

---

✅ Deliverables completed:

* `.sql` file with schema, constraints, and relationships
* Sample data insertions
* Demonstration queries
* EER diagram
