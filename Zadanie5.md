 1.  kto by chcial oglądać puste linie, aby AWK takich lini nie przepuścił to program ma tylko 4 (slownie 4 znaczki )

`awk '/^$/' new_file` # pokaże puste linie 

`awk NF new_file` # usunie puste linie

`awk '!/^$/' new_file` # usunie puste linie


2. Poprzednio wykasowalismy wszystkie puste linie, jednak czasem linie puste moga sie przydac aby oddzielic jeden blok od drugiego, jednak zwykle do tego celu wystarcza jedna linia separujaca. Ponizszy przykladowy programik pozostawia tylko po jednej pustej lini pomiedzy blokami

`awk 'BEGIN {P=NF}; {if ($0 != P) {print $0; P=$0}}' new_file`


 3. Jesli chcemy policzyc ilosc lini danego pliku, to w AWK'u jest to tylko jedna linijka, gdy sie skorzysta z wbudowanych zmiennych, lub dwie gdy sie pisze wszystko samemu

`awk 'END{ print NR }' new_file` # jeżeli bez END to pokaże każdy numer linii


 4. Często w zyciu codzeinnym wystepuje potrzeba zliczenia ilosci obiektow
 AWK nadaje sie jak nie mozna lepiej do zliczania ilosci wystapien slow 
 w podanym pliku

`awk '{ print NF }' new_file | awk '{ SUM += $1} END { print SUM }'`

`awk '/[[:alpha:]]/ {print NF}' new_file | awk '{ SUM += $1} END { print SUM }'`

4. Podczas startu systemu sa uruchamiane pewne programy w zaleznosci od poziomu startu. Zadanie polega na stwierdzeniu na jakim poziomie  startuje system i ile uruchamia programow

_W przestarzałych linuxach używałam komand chkconfig który zwraca nazwy serwisów i kolumny poziomu startu oraz "xinetd based services" z wartoście on/off  _
`chkconfig --list`

awk6
 AWK moze sie przydac nie tylko do przetwarzania tekstu, umie on rowniez dosc dobrze liczyc. Jest w stanie np. stwierdzic czy podany rok jest przechodni czy nie