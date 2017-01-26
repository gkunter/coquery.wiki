```
SELECT COQ_WORD_1.Word AS coq_word_label_1, 
       COQ_WORD_2.Word AS coq_word_label_2,
       COQ_CORPUS_1.ID AS coquery_invisible_corpus_id, 
       COQ_CORPUS_1.Source_id AS coquery_invisible_origin_id
FROM
    (SELECT Word, Word_id FROM Lexicon WHERE Word LIKE 'dis%') AS COQ_WORD_1
    INNER JOIN Corpus AS COQ_CORPUS_1 ON COQ_WORD_1.Word_id = COQ_CORPUS_1.Word_id
    INNER JOIN (SELECT Word, Word_id FROM Lexicon) AS COQ_WORD_2 ON COQ_WORD_2.Word = 'my'
    INNER JOIN Corpus AS COQ_CORPUS_2 ON COQ_WORD_2.Word_id = COQ_CORPUS_2.Word_id AND COQ_CORPUS_2.ID = COQ_CORPUS_1.ID + 1
144 rows in set (8 min 46,43 sec)
266504 rows in set (8 min 46,34 sec)


SELECT coq_corpus_id_1 AS coquery_invisible_corpus_id, 
       coq_word_label_1, 
       coq_corpus_source_id_1 AS coquery_invisible_origin_id 

FROM 
(SELECT 
       coq_corpus_word_id_1, coq_corpus_id_1, coq_word_label_1, coq_word_id_1, coq_corpus_source_id_1 
        FROM 
                (SELECT 
        Word_id AS coq_corpus_word_id_1, ID AS coq_corpus_id_1, Source_id AS coq_corpus_source_id_1 
        FROM 
                Corpus 
        WHERE 
                Word_id IN (SELECT Word_id FROM Lexicon Where Word LIKE 'dis%')) AS COQ_CORPUS_TABLE 
                    
INNER JOIN 
        (SELECT 
        Word_id AS coq_word_id_1, Word AS coq_word_label_1 
        FROM 
                Lexicon )
                    AS COQ_WORD_TABLE
                    ON coq_corpus_word_id_1 = coq_word_id_1
                    ) AS e1
266504 rows in set (8 min 25,33 sec)
```