## RG91-3d-tetris

###  u protekloj nedelje uradjeno:
   * **Animacija figura:**            
   1. Rotacija figura po x, y i z osi zadata tasterima A, S, D

       * definisala strukturu
       * inicijalizovala stanja
       * kreirala funkciju za rotiranje
       * pozivam funkciju rotiraj u `on_keyboard` funkciji
  2. Translacija figure po x i y osi (strelice na tastaturi)
   * zbog specijelnih karaktera uvela sam  `glutSpecialFunc(on_arrow);`
	     funkciju za obradu dogadjaja

  3. Popravka nasumicnog izbora figure, koja je pravila problem prilikom uvodjenja animacije 
![sl02](https://github.com/MATF-RG18/RG91-3d-tetris/blob/master/screenshots/Screenshot%20from%202018-11-30%2018-04-26.png)

![sl2](https://github.com/MATF-RG18/RG91-3d-tetris/blob/master/screenshots/Screenshot%20from%202018-11-30%2018-07-00.png)
***
###  plan za narednu nedelju:
1. Ogranicavanje kretanja (pri pomeranju nagore, nadole, ulevo i udesno) na mrezu
2. Animacija figure po z osi (padanje)
