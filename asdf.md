Язык регистронезависимый, что позволяет задействовать по 2 символа на 1 инструкцию.
```
sssas - инвертирование бита
aa    - вывод бита в IO
```
```asdf
DASAsSDAafdaSFfAassadsaD                                               head
|asAAsaA|SssAsaA|     aa|sSSAsAa|     aA|     aa|     aA|SSsaSaa|      print 'a' (01100001)
|ssSasaa|SSsASAA|     aa|     Aa|sSsaSaa|     AA|sSsAsaa|     Aa|      print 's' (01110011)
|SsSasAa|sssAsAA|     Aa|ssSAsaa|     Aa|sSsaSaa|sssASaa|     aA|      print 'd' (01100100)
|     Aa|sssaSaA|     aa|SSsAsAa|     aa|SSsASAA|     aa|ssSAsaa|      print 'f' (01100110)
|     Aa|     Aa|SssAsaA|sSSAsAa|     aa|     Aa|     aA|     aA|      print ' ' (00100000)
|     aa|ssSAsaA|     aa|     aA|SsSasAa|     aA|     aa|     aA|      print 'p' (01110000)
|     Aa|SssAsaa|     Aa|     aA|SSsAsaa|     Aa|SSsaSaA|sSsaSAa|      print 'r' (01110010)
|     aA|SsSasaa|     Aa|SsSAsAa|sssaSaa|     aA|     AA|     aa|      print 'o' (01101111)
|sssaSaA|sSSAsAa|     aA|sSSAsAa|     aa|SsSAsAa|     aa|     aa|      print 'g' (01100111)
|SSsAsAa|sSSAsAA|     aA|     aa|ssSAsaA|     aA|sSSaSaa|sssaSaA|      print 'r' (01110010)
|     aa|SSsaSaa|     Aa|sSSAsAA|     aA|     aa|     Aa|sSSAsAA|      print 'a' (01100001)
|sSsAsaa|SsSAsAa|     aA|sSSAsAA|sSsAsaa|     Aa|sSSaSaa|ssSAsaa|      print 'm' (01101101)
```