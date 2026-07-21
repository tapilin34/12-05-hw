# Задание 1. Напишите запрос к учебной базе данных, который вернёт процентное отношение общего размера всех индексов к общему размеру всех таблиц.

SELECT
  ROUND(
    (SUM(INDEX_LENGTH) / NULLIF(SUM(DATA_LENGTH + INDEX_LENGTH),0)) * 100,
    2
  ) AS indexes_percent_of_total
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'sakila';

# Задание 2. Выполните explain analyze следующего запроса
-> Table scan on <temporary>  (cost=2.5..2.5 rows=0) (actual time=5870..5870 rows=391 loops=1)
    -> Temporary table with deduplication  (cost=0..0 rows=0) (actual time=5870..5870 rows=391 loops=1)
        -> Window aggregate with buffering: sum(payment.amount) OVER (PARTITION BY c.customer_id,f.title )   (actual time=2437..5652 rows=642000 loops=1)
            -> Sort: c.customer_id, f.title  (actual time=2437..2506 rows=642000 loops=1)
                -> Stream results  (cost=22e+6 rows=16.1e+6) (actual time=0.605..1792 rows=642000 loops=1)
                    -> Nested loop inner join  (cost=22e+6 rows=16.1e+6) (actual time=0.597..1526 rows=642000 loops=1)
                        -> Nested loop inner join  (cost=20.4e+6 rows=16.1e+6) (actual time=0.592..1338 rows=642000 loops=1)
                            -> Nested loop inner join  (cost=18.8e+6 rows=16.1e+6) (actual time=0.585..1113 rows=642000 loops=1)
                                -> Inner hash join (no condition)  (cost=1.61e+6 rows=16.1e+6) (actual time=0.569..46.5 rows=634000 loops=1)
                                    -> Filter: (cast(p.payment_date as date) = '2005-07-30')  (cost=1.68 rows=16086) (actual time=0.216..7.43 rows=634 loops=1)
                                        -> Table scan on p  (cost=1.68 rows=16086) (actual time=0.206..4.6 rows=16044 loops=1)
                                    -> Hash
                                        -> Covering index scan on f using idx_title  (cost=112 rows=1000) (actual time=0.0422..0.269 rows=1000 loops=1)
                                -> Covering index lookup on r using rental_date (rental_date=p.payment_date)  (cost=0.969 rows=1) (actual time=0.00105..0.00153 rows=1.01 loops=634000)
                            -> Single-row index lookup on c using PRIMARY (customer_id=r.customer_id)  (cost=250e-6 rows=1) (actual time=191e-6..211e-6 rows=1 loops=642000)
                        -> Single-row covering index lookup on i using PRIMARY (inventory_id=r.inventory_id)  (cost=250e-6 rows=1) (actual time=132e-6..155e-6 rows=1 loops=642000)
Узкие места:
- Table scan on <temporary>  (cost=2.5..2.5 rows=0) (actual time=5870..5870 rows=391 loops=1)
- Window aggregate with buffering: sum(payment.amount) OVER (PARTITION BY c.customer_id,f.title )   (actual time=2437..5652 rows=642000 loops=1)
- Sort: c.customer_id, f.title  (actual time=2437..2506 rows=642000 loops=1)
- Stream results  (cost=22e+6 rows=16.1e+6) (actual time=0.605..1792 rows=642000 loops=1)
- Stream results  (cost=22e+6 rows=16.1e+6) (actual time=0.605..1792 rows=642000 loops=1)
- Nested loop inner join  (cost=22e+6 rows=16.1e+6) (actual time=0.597..1526 rows=642000 loops=1)
- Nested loop inner join  (cost=18.8e+6 rows=16.1e+6) (actual time=0.585..1113 rows=642000 loops=1)
- Inner hash join (no condition)  (cost=1.61e+6 rows=16.1e+6) (actual time=0.569..46.5 rows=634000 loops=1)
- Приведение в фильтре: cast(p.payment_date as date) = '2005-07-30' — мешает использованию индекса по payment_date и вызывает full scan таблицы p.
- Многочисленные индексные lookups (loops=642000 / loops=634000) на r, c, i — большое количество random I/O из-за nested-loop, вместо одного последовательного скана/хеша.
- Отсутствующее условие соединения film ↔ inventory (в выводе видно Inner hash join (no condition)) — это приводит к кросс-продукту и резкому увеличению объёма промежуточных данных.
- DISTINCT / deduplication сама по себе может материализовать временную таблицу и сильно стоить (вы уже указали Table scan on <temporary>, но важно подчеркнуть влияние DISTINCT на план).
- Возможные неактуальные/отсутствующие статистики (если не делали ANALYZE), из‑за чего оптимизатор выбрал плохие планы (nested loops вместо hash/merge).
- Отсутствие подходящих составных индексов по колонкам соединения/фильтру (например rental(rental_date, inventory_id, customer_id), payment(payment_date, rental_id) и т.п.) — причина большого числа lookups.

Исправленный запрос:
SELECT concat(c.last_name, ' ', c.first_name) AS customer_name, agg.total_amount
FROM (
SELECT r.customer_id, f.title, SUM(p.amount) AS total_amount
FROM payment p
JOIN rental r ON p.rental_id = r.rental_id
JOIN inventory i ON r.inventory_id = i.inventory_id
JOIN film f ON i.film_id = f.film_id
WHERE p.payment_date >= '2005-07-30'::timestamp
AND p.payment_date < '2005-07-31'::timestamp
GROUP BY r.customer_id, f.title
) AS agg
JOIN customer c ON c.customer_id = agg.customer_id;

# Задание 3. Самостоятельно изучите, какие типы индексов используются в PostgreSQL. Перечислите те индексы, которые используются в PostgreSQL, а в MySQL — нет.
В PostgreSQL есть несколько типов индексов, которые отсутствуют в MySQL (или отсутствуют как полноценные встроенные типы). Вот перечень с кратким пояснением:

GiST (Generalized Search Tree)
Инфраструктура для реализации разных стратегий индексирования (геометрия, диапазоны, полнотекст, кастомные типы).

SP-GiST (Space-Partitioned GiST)
Оптимизирован для не сбалансированных диск-ориентированных структур (quadtree, k-d tree, trie/radix).

GIN (Generalized Inverted Index)
«Обратный» индекс, эффективен для массивов, JSONB, полнотекстового поиска, множественных значений.
В MySQL нет GIN-индексов (хотя есть FULLTEXT, но это другой механизм).

BRIN (Block Range INdex)
Индекс по диапазонам блоков, очень компактный; эффективен для больших таблиц с естественной сортировкой (лог-таблицы, временные ряды).

Bloom (расширение, не в ядре, но часто используется)
Фильтр Блума в виде индексного расширения для быстрого отсечения «точно нет» по множеству значений.

Примечание
B-tree и Hash есть и в PostgreSQL, и в MySQL (в MySQL: B-tree — основной для InnoDB; Hash — в MEMORY и скрытый hash для adaptive hash index).
FULLTEXT есть в обеих СУБД, но реализация разная; в PostgreSQL чаще используют GIN/GiST для текстового поиска.
Partial index, expression index, covering index — это не отдельные «типы индексов», а возможности/режимы использования индексов; в MySQL поддержка таких возможностей ограничена по сравнению с Postgres.
