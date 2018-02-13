### Sostegni laterali
Per modellare i sostegni laterali della libreria ho creato dei box e lavorato sui loop andando a inserire dei buchi.
Ci sono due pezzi, uno più corto, l'altro lungo più del doppio. Ho usato lo stesso procedimento per entrambi.
Pezzo corto:
Creo un box 54x6x2 cm (width segs 7, height segs 3). Cercando di restare fedele all'immagine, inserisco i loop per i 2 fori che serviranno per inserire la mensola. Lavoro sui vertici creando un ottagono (che diventerà un cerchio grazie a turbosmooth).
![](https://github.com/AngelicaChiarcos/labmod17_ex2/blob/master/img/tutorial/1.png)
Avendo inserito i loop nel momento in cui ho creato il box, ho già i loop posizionati per procedere alla modellazione dei 3 buchi sulla faccia superiore, che servono a unire il pezzo corto a quello lungo. 
![](https://github.com/AngelicaChiarcos/labmod17_ex2/blob/master/img/tutorial/2.png)
Sul lato sinistro, in basso, ci sono due fori da inserire: servono per il pezzo piatto di giunzione. Il foro è poco più piccolo di quelli che servono per le mensole.
![](https://github.com/AngelicaChiarcos/labmod17_ex2/blob/master/img/tutorial/3.png)
2 possibilità:
1. Foro per vite: Ho creato la piccola scanalatura dei fori facendo Face Extrude (+scale). Ho quindi scalato la faccia ottagonale verso l'interno.
![](https://github.com/AngelicaChiarcos/labmod17_ex2/blob/master/img/tutorial/4.png)
2. Foro bucato da lato a lato: Creo una piccola scanalatura, cancello le facce poligonali, seleziono i bordi (border) e li unisco tramite Bridge.
![](https://github.com/AngelicaChiarcos/labmod17_ex2/blob/master/img/tutorial/5.png)
Prima di applicare turbosmooth, applico Crease sui bordi interessati (evito così di deformare l'oggetto, dato che gli spigoli sono netti e i fori sono tondi).
![](https://github.com/AngelicaChiarcos/labmod17_ex2/blob/master/img/tutorial/6.png)
### Ripiani
Creo un box 18x58x2. I fori si trovano sullo spessore, lavoro con lo stesso metodo. Inserisco loop e creo 2 facce ottagonali distanti circa 12 cm tra loro. Face extrude->extrude->crease->turbosmooth
![](https://github.com/AngelicaChiarcos/labmod17_ex2/blob/master/img/tutorial/7.png)
### Giunzione
Pezzo piatto che collega i sostegni laterali: è un box di dimensioni 6x12x2. Presenta due fori, che vanno a combaciare con i due creati a destra o a sinistra nei pezzi modellati in precedenza. Mantengo quindi la stessa distanza che avevo già definito tra i due buchi.

### Viti
Trovate nel repository comune, quelle che somigliavano alle mie necessità le ho modificate lavorando sui loop.