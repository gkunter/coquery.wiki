# To do for 1.0 release

* Clear up corpus builder API, e.g.:
    - XML code should be moved to a descendant of the BaseCorpusBuilder class
    - Decide which methods and attributes should be protected, and which should be public
    - Simplify and unify naming (e.g. ``create_table_description()``, ``get_or_insert()``)
    - Simplify GUI interaction, in particular the progress bars
* Full documentation
* Feature completeness for n-gram lookup tables

# Features for future releases
* ~~Bring back live updates for the visualizers~~
* Ability to add, change, and resize lookup tables from the corpus manager
* Add statistics: ~~Chi-Square test~~, Decision Tree
* Add support for more corpora, e.g. ~~GloWbE~~, ICE-GB, ~~Switchboard~~, CELEX-Dutch, CELEX-German, LOB, FLOB, FROWN, ICLE, [CMDC](https://people.mpi-sws.org/~cristian/Cornell_Movie-Dialogs_Corpus.html)
* Add generic TEI support (see issue #211)
* Add support for all NLTK and [corpus-downloader](https://pypi.python.org/pypi/corpus-downloader/0.1.11) corpora?
* ~~Add dialog to assign custom labels to values in a column~~
* Store the program state so that users can continue with the previous query results when starting the program again
* Add a system that allows users to share queries. For example, the program could use ZIP or another compressing algorithm to reduce the SQL query to a much shorter string. This string could be shared. To decode, simply unzip the string and translate the query to the appropriate GUI settings. Or something like that.
* ~~Fix Contingency aggregation~~ (mostly fixed)
* Implement nested sets to represent [[Hierarchical structures]]. A Python module that may be helpful is [Fangorn](https://bitbucket.org/saaj/fangorn).
* ~~[[Audio support]] for spoken corpora.~~
* ~~[[Corpus export]]~~
* ~~[[Key words]]~~
* Add a Context settings dialog that controls e.g. whether all words in the context must be produced by the same speaker.