[**Whitespace**](http://esolangs.org/wiki/Whitespace) - полушуточный язык программирования, исходник на котором можно встроить в любой другой: используя только символы пробела, табуляции и перевода строки, он прячется у всех на виду :) Ознакомиться с синтаксисом языка можно на [официальной странице](http://compsoc.dur.ac.uk/whitespace/tutorial.html).

Алгоритм вывода фразы `Whitespace program` прост: заталкиваем (push) все символы, начиная с конца, в стек, затем по одному извлекаем их (pop) и выводим на печать. Удобства ради обозначим пробел как `-`, символ табуляции как `>`, а символ перевода строки как `v`.
 1. Вызываем `--`, что позволит нам затолкать идущее следом число (битовое представление символа) на вершину стека. `-` в числе означает `0`, `>` - `1`. Заканчивается число переводом строки `v`.
 2. После того, как все числа окажутся в стеке, для вывода каждого из них вызываем `>v--`. Согласно спецификации, эта последовательность инструкций извлекает и выводит на печать символ с вершины стека.
 3. После вывода всех символов вызываем `vvv`, что означает конец программы.

Пишем исходник в псевдокоде:
```
-- ->>->>->v       push 'm'(01101101) to stack
-- ->>---->v       push 'a'(01100001)
-- ->>>-->-v       push 'r'(01110010)
-- ->>-->>>v       push 'g'(01100111)
-- ->>->>>>v       push 'o'(01101111)
-- ->>>-->-v       push 'r'(01110010)
-- ->>>----v       push 'p'(01110000)
-- -->-----v       push ' '(00100000)
-- ->>-->->v       push 'e'(01100101)
-- ->>--->>v       push 'c'(01100011)
-- ->>---->v       push 'a'(01100001)
-- ->>>----v       push 'p'(01110000)
-- ->>>-->>v       push 's'(01110011)
-- ->>-->->v       push 'e'(01100101)
-- ->>>->--v       push 't'(01110100)
-- ->>->-->v       push 'i'(01101001)
-- ->>->---v       push 'h'(01101000)
-- ->->->>>v       push 'W'(01010111)
>v--               pop & print 'W'
>v--               pop & print 'h'
>v--               pop & print 'i'
>v--               pop & print 't'
>v--               pop & print 'e'
>v--               pop & print 's'
>v--               pop & print 'p'
>v--               pop & print 'a'
>v--               pop & print 'c'
>v--               pop & print 'e'
>v--               pop & print ' '
>v--               pop & print 'p'
>v--               pop & print 'r'
>v--               pop & print 'o'
>v--               pop & print 'g'
>v--               pop & print 'r'
>v--               pop & print 'a'
>v--               pop & print 'm'
vvv                finish
```
Или то же самое на настоящем **Whitespace** (вид после встраивания в общий исходник; отбросьте *head* и *tail*, если хотите увидеть только аналог псевдокода):
```Whitespace
head    
head    
   		 		 	
   		    	
   			  	 
   		  			
   		 				
   			  	 
   			    
    	     
   		  	 	
   		   		
   		    	
   			    
   			  		
   		  	 	
   			 	  
   		 	  	
   		 	   
   	 	 			
	
  	
  	
  	
  	
  	
  	
  	
  	
  	
  	
  	
  	
  	
  	
  	
  	
  	
  


tail
--//--                                                   
--//--                                                   
--//--  		  
--//--  		  
--//--  		  
--//--  		  
--//--  		  
--//--  		  
--//--  		  
--//--  		  
--//--  		  
--//--   		   
--//--   		   
--//--   		   
--//--       
--//--
--//--
--//--
--//--
--//--
--//--
--//--                                            
--//--                        
--//--                    
--//--                                
--//--                    
--//--                    
--//--                        
--//--                                    
--//--
--//--
--//--
--//--                                  
--//--                          
--//--                        
--//--                          
--//--                          
--//--                      
--//--                      
--//--                              
--//--
--//--
--//--
--//--
```
Опробовать можно в [онлайн-интерпретаторе](http://ws2js.luilak.net/interpreter.html)

Почему исходник столь сильно увеличился после встраивания? Я перебрал множество вариантов того, чтобы общий исходный код выглядел как можно более эстетично (рассчитывая, разумеется, на размер таба = 1), и в итоге пришел к тому, что неплохо в общей канве смотрится смайл `X-P`, воссозданный из исходного кода на Whitespace. `X` сформирован из кода заталкивания символов в стек, `-` - из кода извлечения и вывода. `P` добавился за компанию и, хоть и состоит тоже из смеси пробелов и табов, на самом деле не выполняет никаких действий в контексте Whitespace - наша программа уже закончила свое выполнение после 3 переводов строки подряд. Точно так же позже добавилась и надпись `Esoteric polyglot` - слишком много места оставалось без граффити :)

Ладно, встраиваем это все в общий исходник:
```
Doo  Aooooooo3oo0SA3osooooooooooooooSo>oo<oooooooooDooAooooooafodooaooooo  ooooo
ooo  SooooooooooooFo>oooooooooo321oo.-ooooooooooooofooAoaoo^osoooooo3oo0o  ooo+o
o:sooooa3o1oo>   		>o+dosaooooo11ooDo++oooasAooooooooo1ooAos 		 	+aoooo+oooooo1A
Sooo+^os[ooooso11   		oAoooo<oosooooaoo1Aoooo+oooaooooo10    	0ooo++oooasooooooo
ooo10SS32+0oooo+oooo   		o2o0Aooo+oosooooo3o10oAoo++oo	  	 aoooooaoo1Aoooo+oooao
oooo11oooo++oo>aaAooooo   		oooo1oSS-s1aooo]ooooooo  			1oSoaa<^osoooooso11S.oo>
+ooasooooaoo10oooo+oooaSoo   		oo11oooo++SooosAo 				oooooo32o0SAo2+0oooo+[oooo2
o0Aoaa<ooooooooo2200Aoo++ooas   		ooooooo1ooo	  	 oS+oosaSoooo10oooo++oooaaAoooo
oooo210oAos+ooooo+oooooo1oSooo+   		oosoooo	    oo2100Aoo>oooosooooaoo10oo-ooooo
aooo]2100ooooAoooa<oooooooo3o1oS.    	os>     ooooo+oooo3o1oSoao+oosooooooo11oAo
 o++ooasoooo[o21oooo<ooossoooo3110o  		  	 	--oAoooosAoooooooooo0oA-o10oo-oooooo
 ooo0Ao>aooosooooosoo0SA-oooooosoo]  		   		oa3o10ooo<ooooaoo^o211oo-ooAoooasooo
!ooo:o21oS.os+aoooo+oooooo1oSoaa+   		oos    	oooooso110ooo++ooosooooooo1AoooS+o
ooaooooo100ooo++oooaaAooooooooo   		o0o.oo+	    0oooo+ooooooo0Aoao+oosoooooso110
ooo++ooosooooaoo10o.-Sooooaoo   		oooo00o--oA	  		oooaaooooooooooo0SS-so0oo-oooo
ooooo0Ao-oooosooooooo10oA-   		-ooooaoooooaoo10o  	 	.>o+oooaSooooo00ooo++SooosA
ooo[<ooooo0SAoo+0oooo+o   		oooooo0Aoaa+oosoooooso1	 	  0SAoo++ooosooooaoo10o>-o
ooooaooo]o200ooooAoo   		oa<Aooooooo3o10o.oo>aoooo+ooo 	  	ooo10Sooo+oosooooos32
00Aoo++ooosoooo[o   		2o0ooo<ooooaoo^o2200o--oAoooosooooo 	   ooo3o10SS-o10oo-oo
oooo32o0Ao>ooo   	 osooooo3o100A-oooooaooo]oaoo10ooo<ooooaoo	 			^oo11oo--oAoooa
aAooooooooo1oo.32+aoooo+ooooo21oAoaa+oo	soooooso11SAoo++ooosooooao21Aoooo+oooaoo
o3o100ooo++oooaaAooooooo3o10S.os>0oooo  	oooooooo0So>a+oosoooooo211oAoo++ooaoooo
oao21Aoooo+oooaooooo11oooo++oooaaAoooo  	oooo210oAo2+aoooo+[oooo210Sooo<oosooooo
s2o00Aoo++ooosooooaooo0oooo+oooaoooooo  	00ooo+Aoo>aaAooooooooo1oSS-s10ooo]ooooo
3o1oAooo<^osoooooo!100.ooooooaooooo[oo  	10oo-oo:ooaoo^]o100ooooAoooa<oooooooo32
o0SSos+aoooo+oooooo10Sooa+ooooooooo220  	0Aoo++ooosoooooooo0o.oS+oosaSooooo00ooo
+AoooaaAoooooooooo0S.-s1ooo-ooooooo210  	So-aooosoooooo211o.--ooooaoooooao21Aoo-
oooooaSoooo100o--oooooosooooooooo210SA  	-s10oo-ooooooo21oAo-aooosoooooso100.oo+
+ooosooooaoo10oooS+oooaooo3o100ooo++oo  	oaaAooooooo32o0oAo2+0oooo+ooooo2o0Aoaa+
oosooooos2200ooo++ooosooooao2o0oooS+oo  	oaoooo2200.oooAoo>osooooooooooo0SSoo+0o
ooo+oooooo10Aooo+oosooooooo100Aoo+oooa  	ooooo[oo^0ooo<ooooaoooooo00o--oAoooosoo
ooooooooo0SS-oo0oo-ooooooooo0Ao>ooooso  	ooooooo00A-oooooaooo]oaooo0ooo<ooooaSoo
ooo00o-ooooooosooooooooooo0S.oo+0oooo+  	ooooooo0Aooo+oosoooooooo00Aoo++<oaooooo
aooo0o>oo+oooaoooooo00ooo++oooaaoooooo  	ooooo0SSos+0oooo+ooooooo0Aooo+oosoooooo
oo00Aoo+oooasoooooooo0o.oS<ooooSooo210  	oooooAoo>osAoooo<oooo10oAo21aoo^ooooo!o
o1oAoaaoo:sooooos211SAoo>ooooso^ooao21  	Aooo<ooooaoo^oo11oooooAoo>osooo>o<ooo21
oSSo21aoo^ooooooo21oSoaa<^osooooos3100  	ooo>o<oosooooaoo10o>oS<oooaooooo100oooo
Aoo>aaooo>o<oooo10SSos1aoo^ooooo!oo1oS  	oaaoo:oooooooo110Aoo>o<oaso^oooooo0oo>S
<ooooSo^oo100ooooAoooosAoo>o<ooooo0oA3 2 1aoo^ooooooo210Aoaao<oooooooo2200Aoo>o<
oasoooooooo0o>>S<ooooSo^oo!00ooooAoooosA:o>o<ooooo0oAoso0oooooooooooo0So>><<osoo
oooooo00Aoo>o<oosooooaooo0oo><ooooaSo^oo!0ooooooooooso:o>o<oooo10SAos>0<oooooooo
o2o0Aoaa<<^ooooooooo00Aoo>oooosoooooooo0o>oS<ooooSo^oo110ooooAoo>osAoo>o<ooo21oo
Aos10oo^ooooo!                                                   o2o0Sooooo:sooo
ooo2o00Aoo>o<o                                                   oso^ooaooo0o>><
<oooaooooo10oooooAoooasooo>o<ooo210SS3  	o1aoo^oooooooo1oSoaa<	  ^osoooooso11SAo
o>o<ooso^ooaoo1ooo>oooooaooooo11oooooo  	oooooooo!ooo:oo1ooooo	  1ooo^oooooooo1o
ooo><o^oooooooo110ooo>o<oooooooo32^0oo  	><ooooooo^o210ooooooo	  o>o<ooo>o<ooo21
0ooooo0oo^ooooooooo0ooo><^oooooooo210o  	ooooooooooooo!oo1oooo	  oo:ooooo^o211oo
oooooo>o<oo^>o<ooo21ooooo1ooo^ooooooo2  	oooo>><<oooooooo22ooo	  oo>o<oooo^oooo2
oooooo<oooooo^o22ooooooooo>ooooo!ooo:o  	2ooooo21oooooooooooo1	  oooo><^oooooooo
o1ooooo>o<ooooooooo21oo>><<oooooo^oo1o  	oooooooo>o<o^o>o<ooo2	  1ooooo1ooo^oooo
o!oo1ooooooo:ooooooo211ooooooooooo^ooo  	o21oo>><<ooooooooo1oo	  ooooooo>o<ooo>o
<ooo21ooooo1o<ooooooooo2oooo>oo^ooooooo  	o22ooooo>o<oooo^oo!	  o2ooooooo:ooooo^
o22ooooooooo>o<ooo>o<ooo2ooooo21ooo^oooo   	ooo21oooo><^ooo	   oooooo1ooooo>o<oo
ooooooo21ooo><ooooooo^oo1ooooooooo>o<o^o!o   	oooo21ooooo	   1ooooooooooo21ooooo
ooooooooooo11oooooooooooooooo21oooooooooooooo   	o11oo	   oooooooooooooooooo21oo
ooo1ooooooooooo2oooooooooooooooo22oooooooooooooo       ooo2ooooooooooooooo22oooo
ooooooooooooooooo2ooooo21ooooooooooo21oooooooooooooooo11oooooooooooooooo21oooooo
ooooooooo1ooooooooooooooooooooo21ooooo1ooooooooooo21oooooooooooooooo1ooooooooooo
oooooo21ooooooooooooooo1ooooooooooooooooooooo21ooooo1ooooooooooo21oooooooooooooo
oo1ooooooooooooooooo2ooooooooooooooo22ooooooooooooooooooooo2ooooo2oooooooooooo2o
ooooooooooooooo221ooooooooooooooooo1oooooooooooooo211ooooooooooooooooooooo1ooooo
1oooooooooooo1ooooooooooooooo211oooooooooooooooo21ooooooooooooooo1oooooooooooooo
oooo        ooo2    1ooooo    1ooo        oo        oo      oooo  2ooo    oooooo
oooo  ooo22ooo  oooo  oo  oooo  oooo2  ooooo  oooooooo  oo22  oo  oo  oooo  oooo
oooo  ooooo2oo  ooo21ooo  oooo  oooo2  1oooo  oooooooo  oooo  1o  oo  oooooooooo
oooo      21oooo    oooo  oooo  ooo1o  ooooo      oooo      oooo  oo  ooooo21ooo
oo1o  ooooooooooo1oo  oo  oooo  ooooo  oo211  oooooooo  oooo  oo  oo  21oooooooo
oooo  ooo1oooooooooo  oo  oooo  ooooo  21ooo  oo1ooooo  oooo  oo  21  oooooooooo
oooo  oo1ooooo  oooo  oo  oooo  oo2oo  ooooo  oooooooo  22oo  oo  oo  oooo  oooo
oooo        ooo2    ooooo2    ooooooo  ooooo        2o  oooo  oo  oooo    ooooo2
21ooooooooooooooooo1oooooooooooooo211ooooooooooooooooooooo1oooo21oooooooooooo1oo
oooooooooooooo1ooooooooooooooooo21ooooooooooooooo1ooooooooooooooooooooo21ooooo1o
oooooooooo21oooooooooooooooo1ooooooooooooooooo2ooooooooooooooo22oooooooooooooooo
ooo      oo2ooo    oo2o  oooooo  oooo  o2oo    oooo  oooooooo    oo22        1oo
ooo  oooo  oo  oooo  oo  1ooooo  oooo  oo  oooo  1o  oooooo  oooo  ooooo  ooooo2
1oo  ooo1  oo  oooo  oo  ooo21o  oooo  oo  oooooooo  o11ooo  oooo  ooooo  oooo21
ooo      oooo  oooo  oo  oo1oooo  oo  ooo  oooooooo  oooo21  oooo  o1ooo  oooooo
oo2  1ooooooo  oooo  oo  ooo1oooo    oooo  oo    oo  ooooo2  oooo  ooooo  oooooo
22o  oooooooo  oooo  oo  oooooo2oo  ooo2o  oooo  oo  ooooo2  oooo  ooooo  oooooo
o22  1ooooooo  oooo  oo  ooo21oooo  ooooo  oooo  oo  1ooooo  oooo  ooooo  oooooo
o21  ooooo1oooo    oooo      oooo1  ooooooo    oooo      oooo    o1ooooo  oooooo
oooooo21ooooooooooooooo1ooooooooooooooooooooo21ooooo1ooooooooooo21oooooooooooooo
oo1ooooooooooooooooo21ooooooooooooooo1ooooooooooooooooooooo21ooo3ooooooooooooooo
oooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo
```

Это уже похоже на конечный результат. И то верно, мы подобрались к [концу](https://github.com/kenrube/Esopoly/wiki/Завершение).