


# Generella designriktlinjer: Beteenden och funktioner 

F?ljande kapitel beskriver de beteenden och funktioner f?r applikationer som utvecklas f?r och inom Portalramverket.

## H?gkomst 
Det ?r f?rdelaktigt om applikationen har h?gkomst f?r var och vad anv?ndaren gjort tidigare. Det objekt som anv?ndaren tittat p? senast b?r visas, n?r hon ?terg?r till den delen av applikationen. Exempelvis n?r anv?ndaren bl?ddrar bort fr?n e-post-applikationen och ?terkommer senare, s? b?r det aktiva meddelandet vid l?mnandet vara aktivt n?r hon ?terkommer. Observera att detta ?r en riktlinje som m?ste v?rderas fr?n fall till fall, det ?r inte ett m?nster som alltid ?r bra att f?lja.

## Tillbaka 
D? anv?ndaren vill g? tillbaka i applikationen skall hon kunna anv?nda sig av tillbaka-knappen i webbl?saren. 
Vid de tillf?llen d? det ?r det enda s?ttet att ta sig tillbaka p?, ?r det f?rdelaktigt att f?rtydliga detta via en ikon och l?nk som visar att anv?ndaren kan ta sig tillbaka ett steg. Nedan finns en bild p? de tv? s?ttet att navigera tillbaka.

<br>http://lh5.ggpht.com/_mHREyZKezxI/Sp-fWsrjv6I/AAAAAAAAAa0/YWY2SeBZkOc/s800/Picture%2087.jpg
<br>_Figur 19: Knappar f?r att backa ett steg_

## Kopiera och klistra in 
F?r samtliga fritextf?lt beh?ver det g? att anv?nda kopiera (CTRL+C) och klistra in (CTRL+V). Detta f?r att underl?tta f?r anv?ndaren n?r hon fyller i information. Exempelvis beh?ver hon kunna kopiera och klistra in information mellan tv? f?lt i applikationen, men ?ven kunna klistra in kopierad text i applikationen.

## Tool-tip 
I Portalen finns det en tool-tip funktion d?r anv?ndaren, genom att f?ra muspekaren ?ver objektet, exempelvis kan bli informerad om vad objektet betyder och vad hon kan g?ra med det. Om, n?r och hur tool-tip funktionen skall implementeras ?r ?nnu inte beslutat.

<br>http://lh4.ggpht.com/_mHREyZKezxI/Sp-fWhHWQ-I/AAAAAAAAAa4/IF89HIWQkcc/Picture%2088.jpg
<br>_Figur 20: Tool-tip funktion_

## S?k 
F?ljande avsnitt presenterar de beteenden och funktioner som g?ller f?r s?k. Det finns tv? olika typer av s?k, en generell och ett funktionsspecifikt s?k. 

### Funktionsspecifikt s?k 
Det funktionsspecifika s?ket s?ker endast bland den information som finns presenteras i just denna applikation.

<br>http://lh5.ggpht.com/_mHREyZKezxI/Sp-fW-Jqx8I/AAAAAAAAAa8/0LSwMWN03Kc/s800/Picture%2089.jpg
<br>_Figur 21: Exempel p? funktionsspecifikt s?k under "Mina kontakter"_

### Generellt s?k 
Den generella s?kfunktionen s?ker p? i stort sett all information som finns att tillg? i applikationen och ?ven i vissa fall fr?n andra k?llor.

<br>http://lh3.ggpht.com/_mHREyZKezxI/Sp-fXcBqQfI/AAAAAAAAAbA/nv7YOsiv758/s800/Picture%2090.jpg
<br>_Figur 22: Generell s?k_

### S?komr?den 
Eftersom ett generellt s?k kan best? av information som kommer fr?n ett flertal olika k?llor och applikationer, skall s?komr?den anv?ndas f?r att underl?tta f?r anv?ndaren d? hon vill hitta n?got. S?kresultatet presenteras sedan utifr?n de olika s?komr?dena. Anv?ndaren kan klicka runt bland omr?dena f?r att hitta just den information som hon letar efter. 
De olika s?komr?dena kan med f?rdel presenteras genomg?ende i en hierarkisk struktur till v?nster i gr?nssnittet. Det omr?de som anv?ndaren har valt skall markeras p? ett tydligt s?tt. Vidare b?r antalet tr?ffar presenteras inom en parates efter vare s?komr?de. 
Notera att en och samma tr?ff kan finnas i mer ?n ett s?komr?de.
Det har utf?rts en del utredningar f?r att hitta s?komr?den som anv?ndare av Portalen ?r i behov av. Det ?r ?nnu inte fastst?llt vilka s?komr?dena ?r, nedan presenteras ett f?rslag p? vilka omr?dena skulle kunna vara:
 * Dokument
 * Person
 * Kommande aktiviteter
 * Webbsida
  * Interna 
  * Externa
 * Nyheter
  * Interna
  * Externa
  * Pressmeddelanden
 * Organisation
 * Diskussionsgrupp

<br>http://lh3.ggpht.com/_mHREyZKezxI/Sp-fXRiazfI/AAAAAAAAAbE/W2j63CCAWMo/Picture%2091.jpg
<br>_Figur 23: Presentation av s?komr?de_

Ovanst?ende ?r som tidigare n?mnts ett f?rslag p? vilka s?komr?dena skulle kunna vara. En tanke ?r att anv?ndaren kanske skulle vilja kunna bland sina e-postmeddelanden.  
### Tolkning av s?kord 
Exakt hur s?korden tolkas ?r ?nnu inte helt klart, utan en mer korrekt beskrivning skall g?ras.

### Detaljerat s?k 
F?ljande stycke beskriver hur den detaljerade s?kfunktionen skall fungera. Den detaljerade s?kfunktionen inneh?ller ett antal statiska kategorier som anv?ndaren kan anv?nda sig av f?r att sn?va av sin s?kning.  Vilka kategorierna ?r beror p? vilket s?komr?de anv?ndaren har valt. 

<br>http://lh3.ggpht.com/_mHREyZKezxI/Sp-fX6bgU-I/AAAAAAAAAbI/jjjnhZdPnos/s800/Picture%2092.jpg
<br>_Figur 24: Detaljerad s?k_


<br><br>
*Inneh?llsf?rteckning* (?terfinns l?ngst ner p? varje sida)
 1.  [Introduktion till interaktionsdesign f?r portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/DesignriktlinjerAnvandargranssnitt )
 1.  [Generella designriktlinjer: Portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerPortalramverket?ts#1251969346&updatedGenerellaDesignriktlinjerPortalramverket )
 1.  [Generella designriktlinjer: Integrerad applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerIntegreradApplikation?ts#1251969401&updatedGenerellaDesignriktlinjerIntegreradApplikation )
 1.  [Generella designriktlinjer: Modal dialog](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerModalDialog?ts#1251969439&updatedGenerellaDesignriktlinjerModalDialog )
 1.  [Generella designriktlinjer: Portlet](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerPortlet?ts#1251969476&updatedGenerellaDesignriktlinjerPortlet )
 1.  [Generella designriktlinjer: Frist?ende applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerFristandeApplikation?ts#1251969550&updatedGenerellaDesignriktlinjerFristandeApplikation )
 1.  Generella designriktlinjer: Beteenden och funktioner
 1.  [Generella designriktlinjer: Byggstenar](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerByggstenar?ts#1251969727&updatedGenerellaDesignriktlinjerByggstenar )
 1.  [Generella designriktlinjer: Visuell ?terkoppling](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerVisuellAterkoppling?ts#1251969771&updatedGenerellaDesignriktlinjerVisuellAterkoppling )
 1.  [Generella designriktlinjer: Grafisk form](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerGrafiskForm?ts#1251969808&updatedGenerellaDesignriktlinjerGrafiskForm )
 1.  [Till?mpade designriktlinjer, B?ttre koll p? jobbet](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/TillampadeDesignriktlinjerBattreKollPaJobbet?ts#1251969900&updatedTillampadeDesignriktlinjerBattreKollPaJobbet )
 1.  [Till?mpade designriktlinjer, B?ttre koll p? jobbet: F?rv?ntade effekter och m?lgrupper](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignForvantadeEffekter )
 1.  [Till?mpade designriktlinjer, B?ttre koll p? jobbet: Principdesign](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignPrincipdesign )
 1.  [Till?mpade designriktlinjer, B?ttre koll p? jobbet: Inneh?ll](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignInnehall )
 1.  [Till?mpade designriktlinjer, B?ttre koll p? jobbet: Beteenden och funktioner](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignBeteendeFunktioner )
 1.  [Till?mpade designriktlinjer, B?ttre koll p? jobbet: Detaljdesign](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignDetaljdesign )
 1.  [Till?mpade designriktlinjer, B?ttre koll p? jobbet: ?nnu inte utrett (ej uppdaterad)](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/AnnuInteUtrett?ts#1251892328&updatedAnnuInteUtrett )
 1.  [Till?mpade designriktlinjer, B?ttre koll p? jobbet - Kunskapsst?d: Detaljdesign](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/Kunskapsstod )
 1.  [Bilaga 1: Informationsstyrning](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBilaga1Informationsstyrning )
 1.  [Bilaga 2: Att utforma](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBilaga2AttUtforma )
 1.  [Bilaga 3: Exempelprojekt evenemangskalendern](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBilaga3ExempelProjektEvenemangskalendern )