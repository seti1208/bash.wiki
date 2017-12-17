 1.  kto by chcial oglądać puste linie, aby AWK takich lini nie przepuścił to program ma tylko 4 (slownie 4 znaczki )

`awk '/^$/' new_file` # pokaże puste linie 

`awk NF new_file` # usunie puste linie

`awk '!/^$/' new_file` # usunie puste linie


awk2 
Poprzednio wykasowalismy wszystkie puste linie, jednak czasem linie puste moga sie przydac aby oddzielic jeden blok od drugiego, jednak zwykle do tego celu wystarcza jedna linia separujaca. Ponizszy przykladowy programik pozostawia tylko po jednej pustej lini pomiedzy blokami

`awk 'BEGIN {P=""}; {if ( != P) {print ; P=}}' new_file`

`awk 'BEGIN {P=NF}; {if ( != P) {print ; P=}}' new_file`

awk3
# Jesli chcemy policzyc ilosc lini danego pliku, to w AWK'u jest to
# tylko jedna linijka, gdy sie skorzysta z wbudowanych zmiennych, lub
# dwie gdy sie pisze wszystko samemu

awk4
# Czesto w zyciu codzeinnym wystepuje potrzeba zliczenia ilosci obiektow
# AWK nadaje sie jak nie mozna lepiej do zliczania ilosci wystapien slow 
# w podanym pliku

awk5
# Podczas startu systemu sa uruchamiane pewne programy w zaleznosci
# od poziomu startu. Zadanie polega na stwierdzeniu na jakim poziomie 
# startuje system i ile uruchamia programow

awk6
# AWK moze sie przydac nie tylko do przetwarzania tekstu, umie on rowniez
# dosc dobrze liczyc. Jest w stanie np. stwierdzic czy podany rok jest 
# przechodni czy nie