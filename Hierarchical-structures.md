Using nested sets may allow representing hierarchies (e.g. trees)in the databases
#################################################################################

Example:
[S [NP *the man*] [VP *buys* [NP *A* [AdjP *new*] *car*] ]

Table structure
===============

Table Corpus::
    
    ---- ---- ------
    ID   Word NodeId
    ---- ---- ------
    1    the  1005
    2    man  1006
    3    buys 1007
    4    a    1008
    5    new  1009
    6    car  1010
    7    .
    ---- ---- ------

Table Nodes::

    ------ ------ ----- ---- -----
    NodeId TreeId Label Left Right
    ------ ------ ----- ---- -----
    1001   1      S     1    22
    1002   1      VP    8    21
    1003   1      NP    2    7
    1004   1      NP    11   20
    1005   1      A     3    4
    1006   1      N     5    6
    1007   1      V     9    10
    1008   1      A     12   13
    1009   1      Adj   15   16
    1010   1      N     18   19
    1011   1      AP    14   17
    ------ ------ ----- ---- -----

Queries
=======

Desiderata:

    +--------------------+----------------------------------------------+-------------------------+
    | Query              | Description                                  | Output                  |
    +--------------------+----------------------------------------------+-------------------------+
    | ``NP()``           | Query any noun phrase                        | ``the  man``            |
    +--------------------+----------------------------------------------+-------------------------+
    |                    |                                              | ``a    new   car``      |
    +--------------------+----------------------------------------------+-------------------------+
    | ``NP(* *)``        | Query two-word NPs                           | ``the  man``            |
    +--------------------+----------------------------------------------+-------------------------+
    | ``NP(the *)``      | NPs that consist of *the* and any other word | ``the   man``           |
    +--------------------+----------------------------------------------+-------------------------+
    | ``NP(a AdjP() *)`` | *a* followed by any AdjP followed by any word| ``a    new   car``      |
    +--------------------+----------------------------------------------+-------------------------+
    | ``NP(* AdjP() *)`` | any word + AdjP + any word                   | ``a    new   car``      |
    +--------------------+----------------------------------------------+-------------------------+

Basically, this introduces a new query item type, Phrases. Phrases could take the parenthesis syntax as in the table above to distinguish them from other query items. Crucially, Phrase items can be nested: their arguments can be any other query item type, including other Phrases(!).

As yet, it is completely unclear how a hierarchical structure may be combined with the existing query logic. 

Some sample SQL snippets (untested)
===================================

Find parents of a token, e.g. *man*
-----------------------------------

Get node information for token::
  
    SELECT Left AS L, Right AS R FROM Nodes WHERE NodeId = 1005;

    +---+---+
    | L | R |
    +---+---+
    | 5 | 6 |
    +---+---+

Get parents (the row with the highest value of L should be the intermediate parent)::

    SELECT *  FROM Nodes WHERE Left < L AND Right > R;

    +--------+-------+------+-------+
    | NodeId | Label | Left | Right |
    +--------+-------+------+-------+
    |1001    | S     | 1    | 22    |
    |1003    | NP    | 2    | 7     |
    +--------+-------+------+-------+

Find all NPs
------------

Get NP information::

    SELECT Left AS L, Right AS R FROM Nodes WHERE Label = "NP";

    +----+----+
    | L  | R  |
    +----+----+
    | 2  | 7  |
    | 11 | 20 |
    +----+----+
    
All nodes between L and R belong to that NP, and could be queried like so::

    SELECT Word, Label
    FROM   Corpus 
           INNER JOIN 
               (SELECT NodeId, Label
               FROM    Nodes 
               WHERE   Left > L and Right < R)
               AS      N
           ON  N.NodeId = Corpus.NodeId;

Some links
==========
* `Analyzing Sentence Structure (Extras) <http://www.nltk.org/book/ch08-extras.html>`_ (NLTK)
* `GraphViz <http://graphviz.readthedocs.org/en/latest/manual.html>`_ for plotting
* `Nested Sets <https://de.wikipedia.org/wiki/Nested_Sets>`_ (de.wikipedia.org), `Nested Sets <https://en.wikipedia.org/wiki/Nested_set_model>`_ (en.wikipedia.org)
* `Verschachtelte Bäume mit MySQL <http://www.klempert.de/nested_sets>`_ (arcticle, German)