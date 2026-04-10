При використанні INNER JOIN повертаються лише ті рядки, для яких існують відповідні значення в обох таблицях. Якщо відповідності немає хоча б в одній таблиці, такий рядок не потрапляє в результат.

LEFT JOIN повертає всі рядки з лівої таблиці, навіть якщо в правій таблиці немає відповідних записів. У таких випадках для полів правої таблиці відображаються значення NULL.

Таким чином, при використанні LEFT JOIN кількість рядків може бути більшою або рівною порівняно з INNER JOIN, оскільки додаються рядки без відповідностей. Це дозволяє побачити повні дані з основної таблиці навіть за відсутності зв’язків.

DROP DATABASE IF EXISTS LibraryManagement;
CREATE DATABASE LibraryManagement;
USE LibraryManagement;

CREATE TABLE authors (
    author_id INT AUTO_INCREMENT PRIMARY KEY,
    author_name VARCHAR(100)
);

CREATE TABLE genres (
    genre_id INT AUTO_INCREMENT PRIMARY KEY,
    genre_name VARCHAR(100)
);

CREATE TABLE books (
    book_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(100),
    publication_year YEAR,
    author_id INT,
    genre_id INT,
    FOREIGN KEY (author_id) REFERENCES authors(author_id),
    FOREIGN KEY (genre_id) REFERENCES genres(genre_id)
);

CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100),
    email VARCHAR(100)
);

CREATE TABLE borrowed_books (
    borrow_id INT AUTO_INCREMENT PRIMARY KEY,
    book_id INT,
    user_id INT,
    borrow_date DATE,
    return_date DATE,
    FOREIGN KEY (book_id) REFERENCES books(book_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

INSERT INTO authors (author_name)
VALUES ('Тарас Шевченко'), ('Іван Франко');

INSERT INTO genres (genre_name)
VALUES ('Поезія'), ('Роман');

INSERT INTO books (title, publication_year, author_id, genre_id)
VALUES ('Кобзар', 2000, 1, 1), ('Захар Беркут', 2005, 2, 2);

INSERT INTO users (username, email)
VALUES ('anna', 'anna@email.com'), ('ivan', 'ivan@email.com');

INSERT INTO borrowed_books (book_id, user_id, borrow_date, return_date)
VALUES (1, 1, '2023-01-01', '2023-01-10'),
       (2, 2, '2023-02-01', '2023-02-15');

SELECT * FROM books;

SELECT 
    books.title,
    authors.author_name,
    genres.genre_name,
    users.username,
    borrowed_books.borrow_date
FROM borrowed_books
INNER JOIN books ON borrowed_books.book_id = books.book_id
INNER JOIN authors ON books.author_id = authors.author_id
INNER JOIN genres ON books.genre_id = genres.genre_id
INNER JOIN users ON borrowed_books.user_id = users.user_id;

SELECT 
    genres.genre_name,
    COUNT(*) AS total,
    AVG(borrowed_books.book_id) AS avg_books
FROM borrowed_books
INNER JOIN books ON borrowed_books.book_id = books.book_id
INNER JOIN genres ON books.genre_id = genres.genre_id
GROUP BY genres.genre_name;

SELECT 
    genres.genre_name,
    COUNT(*) AS total,
    AVG(borrowed_books.book_id) AS avg_books
FROM borrowed_books
INNER JOIN books ON borrowed_books.book_id = books.book_id
INNER JOIN genres ON books.genre_id = genres.genre_id
GROUP BY genres.genre_name
HAVING avg_books > 0;

SELECT * FROM books
ORDER BY title DESC;

SELECT * FROM books
LIMIT 4 OFFSET 1;

SELECT 
    books.title,
    authors.author_name,
    genres.genre_name,
    users.username
FROM borrowed_books
LEFT JOIN books ON borrowed_books.book_id = books.book_id
LEFT JOIN authors ON books.author_id = authors.author_id
LEFT JOIN genres ON books.genre_id = genres.genre_id
LEFT JOIN users ON borrowed_books.user_id = users.user_id;

USE shopdb;

SELECT *
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers sh ON o.shipper_id = sh.id
INNER JOIN suppliers s ON p.supplier_id = s.id;

SELECT COUNT(*)
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers sh ON o.shipper_id = sh.id
INNER JOIN suppliers s ON p.supplier_id = s.id;

SELECT *
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers sh ON o.shipper_id = sh.id
INNER JOIN suppliers s ON p.supplier_id = s.id
WHERE o.employee_id > 3 AND o.employee_id <= 10;

SELECT 
    cat.name,
    COUNT(*) AS total,
    AVG(od.quantity) AS avg_quantity
FROM order_details od
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
GROUP BY cat.name;

SELECT 
    cat.name,
    COUNT(*) AS total,
    AVG(od.quantity) AS avg_quantity
FROM order_details od
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
GROUP BY cat.name
HAVING avg_quantity > 21;

SELECT 
    cat.name,
    COUNT(*) AS total
FROM order_details od
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
GROUP BY cat.name
ORDER BY total DESC;

SELECT *
FROM order_details
LIMIT 4 OFFSET 1;

SELECT *
FROM order_details od
LEFT JOIN orders o ON od.order_id = o.id
LEFT JOIN customers c ON o.customer_id = c.id
LEFT JOIN products p ON od.product_id = p.id
LEFT JOIN categories cat ON p.category_id = cat.id
LEFT JOIN employees e ON o.employee_id = e.employee_id
LEFT JOIN shippers sh ON o.shipper_id = sh.id
LEFT JOIN suppliers s ON p.supplier_id = s.id;
