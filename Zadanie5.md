### Kto by chcial oglądać puste linie, aby AWK takich lini nie przepuścił to program ma tylko 4 (slownie 4 znaczki )

`cat new_file | awk '!~/^$/ {print $0}'`
