 1.  kto by chcial oglądać puste linie, aby AWK takich lini nie przepuścił to program ma tylko 4 (slownie 4 znaczki )

`awk '/^$/' new_file` # pokaże puste linie 

`awk '$0!~/^$/' new_file` # usunie puste linie