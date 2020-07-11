
DROP TABLE Songs;
DROP TABLE Artists;

CREATE TABLE Artists (
    ID NUMBER(15) PRIMARY KEY NOT NULL,
    name VARCHAR(255) NOT NULL
);

CREATE TABLE Songs (
    ID NUMBER(15) PRIMARY KEY NOT NULL,
    name VARCHAR(255) NOT NULL,
    artist_id NUMBER(15) REFERENCES Artists(ID) NOT NULL
);

INSERT INTO Artists VALUES (1, 'Frank Sinatra');
INSERT INTO Artists VALUES (2, 'George Harrison');

INSERT INTO Songs VALUES (1, 'My Way', 1);
INSERT INTO Songs VALUES (2, 'Fly Me To the Moon', 1);
INSERT INTO Songs VALUES (3, 'Yellow Submarine', 2);

SELECT s.name, a.name 
FROM Songs s 
INNER JOIN Artists a ON s.artist_id = a.id;









// Full stack
// HTML + Sass + ES6 (JavaScript) + React + GraphQL
// php + SQL/MySQL + Slim -> Laravel
// Linux Mint (OS)