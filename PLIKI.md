Autor: Paweł Rawicki
# RODZAJE PLIKÓW
## GRAFICZNE
* posiadają rozszerzenia jpg i png
* służą do wizualizacji graficznej
* są okrągłe do piłki i monet oraz prostokątne do przeszkód, celu i ramki
## TEKSTOWE
używany format opisu XML

+ po stronie klienta
   * sterowanie: wywoływane jest kiedy klient jest offline, gdy jest online korzysta z pliku sterowanie z serwera
      * podany jest znacznik mówiący o rodzaju pliku
      * następnie podana jest liczba dostępnych leveli
      * później są podane plansze, które ma brać dla odpowiedniego levelu
      * i obrazek jakim ma być reprezentowana moneta w grze
```
<sterowanie>
<liczba_leveli>1</liczba_leveli>
<level0>plansza.txt</level0>
<level1>plansza3.txt</level1>
<level2>plansza.txt</level2>
<moneta>
<obraz>moneta.png</obraz>
<wartosc>1</wartosc>
</moneta>
</sterowanie>
```



   * opis planszy:
      * ramka definiuje wielkość planszy, tło
      * następnie podane są parametry piłki
         * życia mówią ile razy gracz może bezkarnie wjechać w przeszkodę, ważne jest to że życia wczytuje się tylko dla 1 levelu, z następnych nie mają już znaczenia 
         * `r` jest to średnica piłki, `x` i `y` położenie początkowe
         * oraz obrazek, który opisuje wygląd piłki
      * klocki opisują przeszkody po drodze
        * pierwszy klocek definiuje obrazek jaki znajduje się w ramce- tzn. ramka określa wymiary i tło po którym się poruszamy, a pierwszy klocek określa obwód ramki oraz pole wycięte od środka 
        * następne przeszkody opisują zwykłe klocki
        * ostatni klocek opisuje cel do którego dążymy
  
`````
<plansza>

<ramka>
 <size_x>500</size_x>
 <size_y>400</size_y>
 <tekst_x>0.01f</tekst_x>
 <background>cegly.jpg</background>
</ramka>

<pilka>
 <zycia>1</zycia>
 <x>0.2</x>
 <y>0.2</y>
 <r>0.1</r>
  <image>pilka3.png</image>
</pilka>



<klocek typ="ramka">
 <x1>0.01</x1>
 <y1>0.1</y1>
 <x2>0.96</x2>
 <y2>0.84</y2>
 <image>mapa1.jpg</image> 
</klocek>


<klocek>
 <x1>0.03</x1>
 <y1>0.3</y1>
 <x2>0.1</x2>
 <y2>0.1</y2>
 <image>cegly.jpg</image> 
</klocek>

<klocek>
 <x1>0.05</x1>
 <y1>0.6</y1>
 <x2>0.4</x2>
 <y2>0.3</y2>
 <image>cegly.jpg</image> 
</klocek>

<klocek>
 <x1>0.6</x1>
 <y1>0.6</y1>
 <x2>0.1</x2>
 <y2>0.1</y2>
 <image>cel.jpg</image> 
</klocek>
</plansza>
`````
+ po stronie serwera: analogiczny do zapisu po stronie klienta, tylko, że w jednej linii
     * sterowanie np:       
```<sterowanie><liczba_leveli>2</liczba_leveli><level0>plansza_serwer4.txt</level0><level1>plansza_serwer1.txt</level1><level2>plansza_serwer2.txt</level2><moneta><obraz>moneta.png</obraz><wartosc>1</wartosc></moneta></sterowanie>```


     * struktura:pierwszy znacznik odpowiada za rodzaj pliku, następne za dodatkowe informacje.
     * opis planszy:analogicznie jak w wersji offline, tylko że w 1 linijce
             
 # EDYCJA PLIKÓW
## OFFLINE
Jeżeli gracz chce grać offline to musi zmieniać wyłącznie pliki po stronie klijenta.
Mozę tworzyć nowe plansze według schematu podanego powyżej i je wywoływać jako odpowiedni level w _sterowanie_
## ONLINE
Należy zmieniać pliki po stronie serwera. Po stronie klienta są tylko 2 pliki odpowiadające za grę w trybie offline- _sterowanie_klijent_ i  _plansza_klijent_ . Są one ściągane z serwera, jest tylko 1 plansza, ponieważ w trybie online na bieżąco pobieramy nowe plansze i nie musimy przechowywać starych i nowych. Zmienianie po stronie serwera wygląda analogicznie do zmian jak jest się offline.
