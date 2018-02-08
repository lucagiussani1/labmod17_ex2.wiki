# MODELLAZIONE PORTARIPIANI
# INIZIO
### partire da un box che sarà la parte inferiore dell' oggetto creare uno swift loop poco distante da uno deo lati corti, selezionare la faccia 
ed estrudere 
![](https://github.com/lucagiussani1/labmod17_ex2/blob/master/img/tutorial/2.PNG)

# SIMMETRIA
### dato che l'oggetto è speculare, per dimezzare il tempo  di lavoro eseguire una simmetria con il modificatore symmetry
per impostare l'asse di simmetria selezionare il sottomodificatore mirror e ruotarlo con il comando ruota lungo l'asse opportuno
![](https://github.com/lucagiussani1/labmod17_ex2/blob/master/img/tutorial/3.PNG)

# MIGLIORAMENTO FORMA
### Per simulare la rotondità della parte superiore dell' oggetto selezionare l'edges superiore e spostarlo verso il basso fare la stessa cosa con l' ultimo edge della parte inferiore dell' oggetto inclinandolo verso il basso
![](https://github.com/lucagiussani1/labmod17_ex2/blob/master/img/tutorial/4.PNG)

# CREAZIONE DEI FORI
### Creare un cilindro con 8 lati cancellando tutte le facce tranne quella di fondo 
Con gli snap (face o vertex) posizionare la faccia a 8 lati in mezzo ai 6 loop prima creati 
Con il comando attach unire la faccia ad 8 lati al manico
Cancellare le 4 facce create dall'intersezione dei loop in modo che si abbiano 8 edges esterni e 8 edges dell'ottagono precedentemente posizionato 
![](https://github.com/lucagiussani1/labmod17_ex2/blob/master/img/tutorial/5.PNG)
Unire l'ottagono con il resto dell'oggetto con bridge, agendo sui bordi corrispondenti tra l'ottagono e il portaripiani
creare un bordo inerno all' ottagono con insert e cancellare la faccia iterna ripetere lo steesso procedimento andando a bucare anche la parte opposta del portaripiano
quando si avranno due buchi corrispondenti in entrambi i lati unire gli edges corrispondenti 
questo procedimento è lo stesso per tutti i fori ma per quanto riguarda il buco in mezzo più grande la forma deve essere adattata a quella dell' oggetto (più allungata) agendo sui vertici e sui bordi tramite modificatore edit poly 
![](https://github.com/lucagiussani1/labmod17_ex2/blob/master/img/tutorial/6.PNG)

# COMPLETAMENTO MODELLO
### Utilizzare il comando swift loop per aggiungere loop di supporto dove vogliamo diminuire l' effetto del turbosmooth
(in altrenativa si può utilizzare il comando crease, selezionando gli edges opportuni e aumentando il valore del crease a 1,0) aggiungere infine il modificatore turbosmooth
![](https://github.com/lucagiussani1/labmod17_ex2/blob/master/img/tutorial/7.PNG)


