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
VALUES 
('Кобзар', 2000, 1, 1),
('Захар Беркут', 2005, 2, 2);

INSERT INTO users (username, email)
VALUES 
('anna', 'anna@email.com'),
('ivan', 'ivan@email.com');

INSERT INTO borrowed_books (book_id, user_id, borrow_date, return_date)
VALUES 
(1, 1, '2023-01-01', '2023-01-10'),
(2, 2, '2023-02-01', '2023-02-15');
