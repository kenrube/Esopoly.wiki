[**Brainfuck**](http://esolangs.org/wiki/Brainfuck), пожалуй, самый известный представитель из семейства эзотерики, в первую очередь, благодаря своему минималистичному синтаксису. Имея в активе всего 8 инструкций, Brainfuck является Тьюринг-полным, что позволяет в перспективе написать на нем любую программу. Но, могу вас уверить, увязнете в [яме Тьюринга](https://en.wikipedia.org/wiki/Turing_tarpit) вы намного быстрее, чем напишите хоть что-то полезное :)

К счастью, наша задача совсем проста: вывести на печать фразу `Brainfuck program`. Как и прежде, синтаксис языка я описывать не буду, - для этого достаточно заглянуть в любую статью по языку.

Алогритм чрезвычайно прост. В любой ячейке формируем требуемое нам значение (ASCII-код символа, как обычно) и выводим его на печать командой `.`. В принципе, всю задачу можно решить последовательностью `+` и `-`, но это слишком топорное и длинное решение. Воспользуемся возможностями языка для умножения чисел.

Схема проста (предполагаем, что мы находимся в ячейке 0 и вся память пуста):
```Brainfuck
>            перейти в ячейку 1
+...+        присвоить этой ячейке (счетчику) некоторое значение {первый множитель}
[            повторять, пока значение текущей ячейки больше 0
  <          вернуться в ячейку 0
    +...+    прирастить значение в ячейке на некоторое значение {второй множитель}
  >          снова перейти в первую ячейку
  -          уменьшить значение счетчика на 1
]            вернуться к началу цикла
<            вернуться в ячейку 0
```
Или более компактно
```Brainfuck
>+...+[<+...+>-]<
```
Разумеется, память не обязана быть пустой, да и ничто не мешает нам находиться в любой другой ячейке памяти. Если, скажем, в первоначальной ячейке было какое-то значение, оно с каждым декрементом счетчика будет увеличиваться на значение второго множителя. Точно так же работает и уменьшение.

Следуя этой схеме, составим нашу программу вывода фразы:
```Brainfuck
>>++++++[<+++++++++++>-]<.     print 'B' (0 + 6 * 11 = 66)
>++++++[<++++++++>-]<.         print 'r' (66 + 6 * 8 = 114)
>++++[<---->-]<-.              print 'a' (114 - 4 * 4 - 1 = 97)
++++++++.                      print 'i'
+++++.                         print 'n'
--------.                      print 'f'
>+++[<+++++>-]<.               print 'u'
>++++[<---->-]<--.             print 'c'
++++++++.                      print 'k'
>>++++++++[<++++>-]<.          print ' '
[-]<+++++.                     print 'p'
++.                            print 'r'
---.                           print 'o'
--------.                      print 'g'
+++++++++++.                   print 'r'
>++++[<---->-]<-.              print 'a'
++++++++++++.                  print 'm'
```
После добавления в общий исходный код других языков и их согласования между собой этот исходник стал выглядеть чуть-чуть иначе, обеспечивая, впрочем, тот же вывод:
```Brainfuck
><>.-+                         head
>>++++++[<+++++++++++>-]<.     print 'B'
>++++++[<++++++++>-]<.         print 'r'
>++++[<---->-]<-.              print 'a'
++++++++.                      print 'i'
+++++.                         print 'n'
--------.                      print 'f'
>+++[<+++++>-]<.               print 'u'
>++++[<---->-]<--.             print 'c'
++++++++.                      print 'k'
>>++++++++[<++++>-]<.          print ' '
[-]<+++++.                     print 'p'
++.                            print 'r'
---.                           print 'o'
--------.                      print 'g'
+++++++++++.                   print 'r'
>++++[<---->-]<-.              print 'a'
+++++<>+++++++.                print 'm'
<><><>><<><><>><>              tail
<><><<><>><><>><<              --//--
><><><><<<>><>><>              --//--
<>><<><<><>><><><              --//--
><><><><><>><<><<              --//--
>><><>><<><><>><<              --//--
><><<>><><><><><><><           --//--
```
`head` я впредь буду обозначать ту часть исходного кода на конкретном языке, которая входит в состав первоначального исходника программы на Malbolge. 

`tail` - команды, уже не выполняющие полезной работы, но присутствующие в итоговом исходном коде по той причине, что они нужны для каких-то других языков. В данном случае, например, они используются еще и программой на [EXCON](https://github.com/kenrube/Esopoly/wiki/EXCON). Плюс Malbolge, разумеется.

Посмотреть на процесс и результат выполнения этой программы можно в [Brainfuck Visualizer](https://fatiherikli.github.io/brainfuck-visualizer/).

Дальше перед нами стоит задача объединить 2 исходника, которые у нас уже есть.

Как вы помните, любая программа на любом языке в составе нашего полиглота должна быть корректной с точки зрения Malbolge. Это значит, что любая команда из исходника на Brainfuck должна располагаться на таком месте, чтобы при нормализации исходного кода она превратилась в валидную команду из синтаксиса Malbolge.

У этого языка, кстати, есть интересная особенность: в состав его программ могут входить только печатные символы (33-126 в ASCII), поэтому, если после вычисления кода символа для ненормализованного представления символ оказался за пределами промежутка, код будет автоматически приведен обратно в эти границы. Например, 127 преобразуется в 33, а 32 - в 126. И так далее. А это значит, что для каждой команды Malbolge ее ненормализованное представление повторяется с шагом в 94 символа.

Выглядит это так:
```
('&%$#"!~}|{zyxwvutsrqponmlkjihgfedcba`_^]\[ZYXWVUTSRQPONMLKJIHGFEDCBA@?>=<;:9876543210/.-,+*)   j
ba`_^]\[ZYXWVUTSRQPONMLKJIHGFEDCBA@?>=<;:9876543210/.-,+*)('&%$#"!~}|{zyxwvutsrqponmlkjihgfedc   i
'&%$#"!~}|{zyxwvutsrqponmlkjihgfedcba`_^]\[ZYXWVUTSRQPONMLKJIHGFEDCBA@?>=<;:9876543210/.-,+*)(   *
>=<;:9876543210/.-,+*)('&%$#"!~}|{zyxwvutsrqponmlkjihgfedcba`_^]\[ZYXWVUTSRQPONMLKJIHGFEDCBA@?   p
cba`_^]\[ZYXWVUTSRQPONMLKJIHGFEDCBA@?>=<;:9876543210/.-,+*)('&%$#"!~}|{zyxwvutsrqponmlkjihgfed   <
utsrqponmlkjihgfedcba`_^]\[ZYXWVUTSRQPONMLKJIHGFEDCBA@?>=<;:9876543210/.-,+*)('&%$#"!~}|{zyxwv   /
QPONMLKJIHGFEDCBA@?>=<;:9876543210/.-,+*)('&%$#"!~}|{zyxwvutsrqponmlkjihgfedcba`_^]\[ZYXWVUTSR   v
DCBA@?>=<;:9876543210/.-,+*)('&%$#"!~}|{zyxwvutsrqponmlkjihgfedcba`_^]\[ZYXWVUTSRQPONMLKJIHGFE   o
```
Можете убедиться, приведя любую из этих строк в в нормализованный вид в [дебаггере](http://www.matthias-ernst.eu/malbolge/debugger.html).

Поскольку наша Malbolge-программа завершила свою работу с выводом последнего символа, команды, которые будут находиться за пределами ее исходного кода, могут быть любыми из `j`,`i`,`*`,`p`,`<`,`/`,`v`,`o`. Они никак не повлияют на работоспособность первоначальной программы. Это дает нам возможность выбирать ближайшее местоположение для очередной команды из Brainfuck-исходника из всех 8 вариантов.

Теперь у нас есть все, что нужно для объединения. Для удобства выравниваем исходник по 94 символа в ширину и заменяем все неиспользуемые пока команды `nop`-инструкцией.
```
DCBA@?\nZ;|38x0SA3tsN`Lo98*G"'&%$#Sc>`v<zLxwI5tWrDpoAm?Oj)Laf8dc\aZ~X|?U=Y;v9ONS54JnHG/jJCBGF(
>b%;_"876Z{321U5.-Qr*N('K%$H(hEf${Abaw=^zs9Zp6Wm3kj0Qglk+vooooooooooooo>>o+ooooooooooooooo++oo
ooooooooooooooooooo+ooooo+oooooooooooo+oos[oooosooooooooo<oosooooooooooooo+ooooooooooooooo++oo
ooooooooooooooooooo+ooooo+oooooooooooo+oooooooooooooooo++ooooooooooooooooo+ooooooooooooooo++oo
>oooooooooooooooo-oooooo]ooooooooooooo<ooooooooooooo.oo>+ooooooooooooooooo+ooooooooooooooo++oo
oosAoooooooooo0SAoo+0oooo+[oooooo0Aoaa<ooooooooooo00Aoo++ooasooooooo1ooooS+oosaSoooo10oooo++oo
oaaAooooooooo10oAos+ooooo+oooooo1oSooo+oosooooooo100Aoo>oooosooooaoo10oo-oooooaooo]o100ooooAoo
oa<oooooooooo1oS.os>ooooo+oooooo1oSoao+oosooooooo11oAoo++ooasoooo[oo1oooo<ooossooooo110o--oAoo
oosAoooooooooo0oA-o10oo-ooooooooo0Ao>aooosooooosoo0SA-oooooosoo]oaoo10ooo<ooooaooooo11oo-ooAoo
oasoooooooooo1oS.os+aoooo+oooooo1oSoaa+oosoooooso110ooo++ooosooooooo1AoooS+oooaooooo100ooo++oo
oaaAoooooooooo0o.oo+0oooo+ooooooo0Aoao+oosoooooso110ooo++ooosooooaoo10o.-Sooooaoooooo00o--oAoo
oaaooooooooooo0SS-so0oo-ooooooooo0Ao-oooosooooooo10oA--ooooaoooooaoo10o.>o+oooaSooooo00ooo++So
oosAooo[<ooooo0SAoo+0oooo+ooooooo0Aoaa+oosoooooso10SAoo++ooosooooaoo10o>-oooooaooo]oo00ooooAoo
oa<Aooooooooo10o.oo>aoooo+oooooo10Sooo+oosooooosoo00Aoo++ooosoooo[ooo0ooo<ooooaoooooo00o--oAoo
oosoooooooooo10SS-o10oo-ooooooooo0Ao>oooosooooooo100A-oooooaooo]oaoo10ooo<ooooaooooo11oo--oAoo
oaaAooooooooo1oo.oo+aoooo+oooooo1oAoaa+oosoooooso11SAoo++ooosooooaoo1Aoooo+oooaooooo100ooo++oo
oaaAooooooooo10S.os>0oooooooooooo0So>a+oosooooooo11oAoo++ooaoooooaoo1Aoooo+oooaooooo11oooo++oo
oaaAooooooooo10oAoo+aoooo+[ooooo10Sooo<oosooooosoo00Aoo++ooosooooaooo0oooo+oooaoooooo00ooo+Aoo
>aaAooooooooo1oSS-s10ooo]ooooooo1oAooo<oosooooooo100.ooooooaooooo[oo10oo-oooooaooo]o100ooooAoo
oa<ooooooooooo0SSos+aoooo+oooooo10Sooa+ooooooooooo00Aoo++ooosoooooooo0o.oS+oosaSooooo00ooo+Aoo
oaaAoooooooooo0S.-s1ooo-oooooooo10So-aooosooooooo11o.--ooooaoooooaoo1Aoo-oooooaSoooo100o--oooo
oosoooooooooo10SA-s10oo-oooooooo1oAo-aooosoooooso100.oo++ooosooooaoo10oooS+oooaooooo100ooo++oo
oaaAoooooooooo0oAoo+0oooo+ooooooo0Aoaa+oosooooosoo00ooo++ooosooooaooo0oooS+oooaoooooo00.oooAoo
>osooooooooooo0SSoo+0oooo+oooooo10Aooo+oosooooooo100Aoo+oooaooooo[ooo0ooo<ooooaoooooo00o--oAoo
oosooooooooooo0SS-oo0oo-ooooooooo0Ao>oooosoooooooo00A-oooooaooo]oaooo0ooo<ooooaSooooo00o-ooooo
oosooooooooooo0S.oo+0oooo+ooooooo0Aooo+oosoooooooo00Aoo++ooaoooooaooo0oooo+oooaoooooo00ooo++oo
oaaooooooooooo0SSos+0oooo+ooooooo0Aooo+oosoooooooo00Aoo+oooasoooooooo0o.oSoooooSoooo10oooooAoo
oosAooooooooo10oAoo1aooooooooooo1oAoaaooosoooooso11SAooooooosooooaoo1Aooooooooaooooo11oooooAoo
oosoooooooooo1oSSoo1aooooooooooo1oSoaaooosoooooso100oooooooosooooaoo10oooSooooaooooo100ooooAoo
oaaoooooooooo10SSos1aooooooooooo1oSoaaooooooooooo110Aooooooasoooooooo0oooSoooooSoooo100ooooAoo
oosAoooooooooo0oAoo1aooooooooooo10Aoaaoooooooooooo00Aooooooasoooooooo0oooSoooooSooooo00ooooAoo
oosAoooooooooo0oAoso0oooooooooooo0Soooooosoooooooo00Aooooooosooooaooo0ooooooooaSooooo0oooooooo
oosoooooooooo10SAoso0oooooooooooo0Aoaaoooooooooooo00Aooooooosoooooooo0oooSoooooSoooo110ooooAoo
oosAooooooooo1ooAos10oooooooooooo0Soooooosoooooooo00Aooooooosooooaooo0ooooooooaooooo10oooooAoo
oasoooooooooo10SSoo1aooooooooooo1oSoaaooosoooooso11SAooooooosooooaoo1oooooooooaooooo11oooooooo
ooooooooooooo1ooooo1oooooooooooo1oooooooooooooooo110ooooooooooooooooo0oooooooooooooo10oooooooo
ooooooooooooo10ooooo0oooooooooooo0ooooooooooooooo10ooooooooooooooooo1ooooooooooooooo11oooooooo
ooooooooooooo1oooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo
oooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo
```