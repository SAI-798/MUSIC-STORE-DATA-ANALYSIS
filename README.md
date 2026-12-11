# Music Store Data Analysis 🎧

![Music Store Data Analysis](music-store-banner.png)

An SQL-based exploratory data analysis project using a relational music-store database. The project explores sales performance, customer behavior, popular genres, artist performance, and purchasing trends to support data-driven business decisions.

## Table of Contents

- [Introduction](#introduction)
- [Dataset](#dataset)
- [Business Questions and SQL Solutions](#business-questions-and-sql-solutions)
  - [Question Set 1: Easy](#question-set-1-easy)
  - [Question Set 2: Moderate](#question-set-2-moderate)
  - [Question Set 3: Advanced](#question-set-3-advanced)
- [Key SQL Concepts](#key-sql-concepts)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Contributing](#contributing)

## Introduction

The **Music Store Data Analysis** project uses SQL to explore a music store's transactional and catalog data. It answers practical business questions and demonstrates how relational data can be queried to:

- Identify high-value customers and top-performing cities.
- Understand invoice and revenue patterns across countries.
- Explore customer preferences for music genres.
- Find popular artists and tracks.
- Compare customer spending across countries and artists.

The analysis is organized into easy, moderate, and advanced question sets.

## Dataset

The database contains 11 related tables:

| Table | Description |
| --- | --- |
| `Artist` | Artist information |
| `Album` | Albums and their associated artists |
| `Track` | Individual music tracks and catalog details |
| `Genre` | Music genres |
| `MediaType` | Track media formats |
| `Playlist` | Playlist details |
| `PlaylistTrack` | Many-to-many relationship between playlists and tracks |
| `Customer` | Customer details and country information |
| `Employee` | Employee details and reporting structure |
| `Invoice` | Invoice header and billing information |
| `InvoiceLine` | Individual tracks purchased on each invoice |

### Database Schema

The banner above includes a simplified, illustrative view of how the 11 tables relate. For a complete ER diagram, generate one from your database (for example, with MySQL Workbench: *Database → Reverse Engineer*) and add it here.

## Business Questions and SQL Solutions

The queries below use MySQL syntax. Table and column names should be adjusted if your imported dataset uses different naming conventions.

### Question Set 1: Easy

#### Q1. Who is the most senior employee based on job title?

> Note: this query assumes the `Employee` table has a `Levels` column, as in the dataset used for this project. The standard Chinook schema does not include it.

```sql
SELECT *
FROM Employee
ORDER BY Levels DESC
LIMIT 1;
```

#### Q2. Which countries have the most invoices?

```sql
SELECT
    BillingCountry,
    COUNT(*) AS TotalInvoices
FROM Invoice
GROUP BY BillingCountry
ORDER BY TotalInvoices DESC;
```

#### Q3. What are the top three invoice totals?

```sql
SELECT Total
FROM Invoice
ORDER BY Total DESC
LIMIT 3;
```

#### Q4. Which city has the highest invoice revenue?

Find the city with the greatest sum of invoice totals. This can help identify a suitable location for a promotional music festival.

```sql
SELECT
    BillingCity,
    SUM(Total) AS InvoiceRevenue
FROM Invoice
GROUP BY BillingCity
ORDER BY InvoiceRevenue DESC
LIMIT 1;
```

#### Q5. Who is the best customer?

The best customer is defined as the customer who has spent the most money.

```sql
SELECT
    c.CustomerId,
    c.FirstName,
    c.LastName,
    SUM(i.Total) AS TotalAmountSpent
FROM Customer AS c
JOIN Invoice AS i
    ON c.CustomerId = i.CustomerId
GROUP BY
    c.CustomerId,
    c.FirstName,
    c.LastName
ORDER BY TotalAmountSpent DESC
LIMIT 1;
```

### Question Set 2: Moderate

#### Q1. Who listens to Rock music?

Return the email, first name, last name, and genre of customers who purchased Rock tracks. Sort the results alphabetically by email.

```sql
SELECT DISTINCT
    c.Email,
    c.FirstName,
    c.LastName,
    g.Name AS Genre
FROM Customer AS c
JOIN Invoice AS i
    ON c.CustomerId = i.CustomerId
JOIN InvoiceLine AS il
    ON i.InvoiceId = il.InvoiceId
JOIN Track AS t
    ON il.TrackId = t.TrackId
JOIN Genre AS g
    ON t.GenreId = g.GenreId
WHERE g.Name = 'Rock'
ORDER BY c.Email;
```

#### Q2. Which artists have written the most Rock tracks?

Return the top 10 Rock artists by number of tracks in the dataset.

```sql
SELECT
    ar.Name AS ArtistName,
    COUNT(t.TrackId) AS NumberOfTracks
FROM Track AS t
JOIN Album AS al
    ON t.AlbumId = al.AlbumId
JOIN Artist AS ar
    ON al.ArtistId = ar.ArtistId
JOIN Genre AS g
    ON t.GenreId = g.GenreId
WHERE g.Name = 'Rock'
GROUP BY ar.ArtistId, ar.Name
ORDER BY NumberOfTracks DESC
LIMIT 10;
```

#### Q3. Which tracks are longer than the average track length?

Return each track's name and duration in milliseconds, with the longest tracks first.

```sql
SELECT
    Name,
    Milliseconds
FROM Track
WHERE Milliseconds > (
    SELECT AVG(Milliseconds)
    FROM Track
)
ORDER BY Milliseconds DESC;
```

### Question Set 3: Advanced

#### Q1. How much has each customer spent on the best-selling artist?

This query first identifies the artist with the highest total sales, then calculates how much each customer spent on that artist.

```sql
WITH BestSellingArtist AS (
    SELECT
        ar.ArtistId,
        ar.Name,
        SUM(il.UnitPrice * il.Quantity) AS TotalSales
    FROM InvoiceLine AS il
    JOIN Track AS t
        ON il.TrackId = t.TrackId
    JOIN Album AS al
        ON t.AlbumId = al.AlbumId
    JOIN Artist AS ar
        ON al.ArtistId = ar.ArtistId
    GROUP BY ar.ArtistId, ar.Name
    ORDER BY TotalSales DESC
    LIMIT 1
)
SELECT
    c.CustomerId,
    c.FirstName,
    c.LastName,
    bsa.Name AS ArtistName,
    SUM(il.UnitPrice * il.Quantity) AS AmountSpent
FROM Customer AS c
JOIN Invoice AS i
    ON c.CustomerId = i.CustomerId
JOIN InvoiceLine AS il
    ON i.InvoiceId = il.InvoiceId
JOIN Track AS t
    ON il.TrackId = t.TrackId
JOIN Album AS al
    ON t.AlbumId = al.AlbumId
JOIN BestSellingArtist AS bsa
    ON al.ArtistId = bsa.ArtistId
GROUP BY
    c.CustomerId,
    c.FirstName,
    c.LastName,
    bsa.Name
ORDER BY AmountSpent DESC;
```

#### Q2. What is the most popular genre in each country?

Popularity is measured by the total quantity of tracks purchased. `RANK()` is used so that all genres tied for first place in a country are returned.

```sql
WITH GenrePurchases AS (
    SELECT
        c.Country,
        g.GenreId,
        g.Name AS GenreName,
        SUM(il.Quantity) AS TotalPurchases
    FROM Customer AS c
    JOIN Invoice AS i
        ON c.CustomerId = i.CustomerId
    JOIN InvoiceLine AS il
        ON i.InvoiceId = il.InvoiceId
    JOIN Track AS t
        ON il.TrackId = t.TrackId
    JOIN Genre AS g
        ON t.GenreId = g.GenreId
    GROUP BY
        c.Country,
        g.GenreId,
        g.Name
),
RankedGenres AS (
    SELECT
        Country,
        GenreName,
        TotalPurchases,
        RANK() OVER (
            PARTITION BY Country
            ORDER BY TotalPurchases DESC
        ) AS GenreRank
    FROM GenrePurchases
)
SELECT
    Country,
    GenreName AS TopGenre,
    TotalPurchases
FROM RankedGenres
WHERE GenreRank = 1
ORDER BY Country;
```

#### Q3. Who is the highest-spending customer in each country?

Return each country's top customer and their total spending. `RANK()` ensures that all customers tied for the highest spend are included.

```sql
WITH CustomerSpending AS (
    SELECT
        c.Country,
        c.CustomerId,
        c.FirstName,
        c.LastName,
        SUM(i.Total) AS AmountSpent
    FROM Customer AS c
    JOIN Invoice AS i
        ON c.CustomerId = i.CustomerId
    GROUP BY
        c.Country,
        c.CustomerId,
        c.FirstName,
        c.LastName
),
RankedCustomers AS (
    SELECT
        Country,
        CustomerId,
        FirstName,
        LastName,
        AmountSpent,
        RANK() OVER (
            PARTITION BY Country
            ORDER BY AmountSpent DESC
        ) AS SpendingRank
    FROM CustomerSpending
)
SELECT
    Country,
    CustomerId,
    FirstName,
    LastName,
    AmountSpent
FROM RankedCustomers
WHERE SpendingRank = 1
ORDER BY Country;
```

## Key SQL Concepts

This project demonstrates:

- **Joins:** combining related records across multiple tables.
- **Aggregations:** `COUNT()`, `SUM()`, and `AVG()` for summarizing data.
- **Grouping and sorting:** `GROUP BY` and `ORDER BY`.
- **Subqueries:** using a query inside another query.
- **Common Table Expressions (CTEs):** organizing complex queries with `WITH`.
- **Window functions:** using `RANK()` to identify top results while preserving ties.
- **Filtering:** applying conditions with `WHERE`.

## Project Structure

```text
Music-Store-Data-Analysis/
│
├── data/                  # Dataset files
├── queries/               # SQL query files
├── music-store-banner.png # README banner image
└── README.md              # Project documentation
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/kishlayjeet/Music-Store-Data-Analysis.git
cd Music-Store-Data-Analysis
```

### 2. Set up the database

- Create a database in MySQL.
- Import the dataset and create the 11 tables.
- Confirm that the table and column names match those used in the SQL queries.

### 3. Run the queries

Open the SQL files in the `queries/` directory in your preferred MySQL client, such as MySQL Workbench, and execute them against the imported database.

## Contributing

Contributions are welcome! If you have ideas for improving the analysis, find an issue, or want to add new business questions:

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a pull request describing your contribution.

---

If you find this project useful, feel free to ⭐ the repository!
## 📁 Repo Architecture

```text
├── DATA/                       # Raw CSVs & Dataset files
├── MUSIC_STORE.sql             # The whole SQL script (Schema + Analytics)
├── music data schema.pdf       # Database ERD/Schema visual
├── README.md                   # You are here!
└── music-store-banner.png           
```

## 👨‍💻 Author

**Sai Lakshmi Rajulapati**  
B.Tech in CSE (Data Science)

<a href="https://www.linkedin.com/in/sai-lakshmi-rajulapati/" target="_blank">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linkedin/linkedin-original.svg" width="32" height="32" alt="LinkedIn" />
</a>
&nbsp;&nbsp;
<a href="https://github.com/SAI-798" target="_blank">
  <img src="https://img.icons8.com/fluency/48/github.png" width="32" height="32" alt="GitHub" />
</a>
&nbsp;&nbsp;
<a href="mailto:sailakshmirajulapati@gmail.com" target="_blank">
  <img src="https://img.icons8.com/color/48/gmail-new.png" width="32" height="32" alt="Gmail" />
</a>
&nbsp;&nbsp;
<a href="tel:+917981465413">
  <img src="https://img.icons8.com/color/48/phone.png" width="32" height="32" alt="Contact" />
</a>
