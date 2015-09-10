


# Generella designriktlinjer: Portlet 

En portlet skall ses som en best?ndsdel av en webbsida. Webbsidan kan inneh?lla ett flertal portlets samtidigt. Portlets placeras som ett rutn?t p? webbsidan, genom att applicera de portlets som logiskt h?r ihop tillsammans. Detta enligt n?rhetsprinciper, vilken du kan l?sa om i [bilaga 2: att utforma](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBilaga2AttUtforma ). En portlet inneh?ller information som logiskt h?r ihop, men kan h?mtas fr?n olika typer av applikationer eller webbsidor.
En portlet kan inneh?lla information fr?n n?gon applikation som finns l?ngre in i Portalens informationsstruktur, s?som en lista ?ver anv?ndarens senast inkomna e-postmeddelanden. En portlet kan ocks? inneh?lla information som h?mtas fr?n externa applikationer och webbsidor, vilket fallet ?r f?r Evenemangskalendern d?r en lista med evenemang presenteras p? startsidan.

## Kvalifikationer 
En portlet skall anv?ndas f?r att visa information som logiskt h?r ihop. Den information som fyller en portlet kan komma fr?n nyheter och dokument samt information fr?n frist?ende och integrerade applikationer. Portlets visar endast information som motsvarar anv?ndarens profil. 
En portlet ger ibland tillg?ng till funktioner. Exempelvis kan anv?ndaren klicka p? en post i en portlet ?ppna en modal dialog med detaljinformation eller en frist?ende applikation. 

## Placering i Portalen 
N?r en ny portlet skapas f?r Portalen g?ller det att den placeras p? en logisk plats i Portalen. Detta f?r att underl?tta f?r anv?ndaren d? hon integrerar med Portalen. L?s mer om Portalens olika inneh?llsdelar f?r att avg?ra var din portlet hemma, se avsnitt Struktur under [Portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerPortalramverket ).
## Storlek och utseende 

<br>http://lh6.ggpht.com/_mHREyZKezxI/Sp-fUoD4-QI/AAAAAAAAAaU/r7MVvSCyk9w/s800/Picture%2079.jpg
<br>_Figur 11: Exempel p? portlet i Portalen_

Storleken f?r en portlet kan variera beroende p? vad den beh?ver inneh?lla samt var den finns. Dock b?r en portlet inte bli mindre ?n 250 pixlar bred.

<br>http://lh4.ggpht.com/_mHREyZKezxI/Sp-fU7sNO5I/AAAAAAAAAaY/C_4bJw7NBhA/s800/Picture%2080.jpg
<br>_Figur 12: Utseende p? portlet_

I en portlet finns alltid en titel som beskriver vad den inneh?ller, exempelvis "E-post" och "Verksamhetsnytt". 
En portlet b?r aldrig inneh?lla element som rullister eller knappar, medan ikoner och l?nkar g?r utm?rkt. 

## Inneh?ll & navigation 
Hur anv?ndaren kan navigera med och i en portlet beror p? vad portleten inneh?ller. En portlet kan inneh?lla olika typer av information, se nedanst?ende exempel.

### Information fr?n extern applikation 
Det finns portlets som inneh?ller information fr?n externa applikationer. Exempel p? detta ?r en portlet f?r Evenemangskalendern som visar en lista med aktiviteter.
Rubriken i portleten ?r d? en l?nk till den externa applikationen, om det ?r s? att anv?ndaren skall kunna ?ppna applikationen. N?r anv?ndaren klickar p? l?nken ?ppnas den externa applikationen upp i en ny webbl?sare. 

<br>http://lh3.ggpht.com/_mHREyZKezxI/Sp-fVCgrB0I/AAAAAAAAAac/D4kp7P4ju7I/s800/Picture%2081.jpg
<br>_Figur 13: Exempel d? anv?ndaren ?ppnar en extern applikation fr?n en portlet_

### Information fr?n applikationer i Portalen 
Ibland kan det vara n?dv?ndigt att presentera information p? Portalens startsida fr?n applikationer som befinner sig l?ngre ner i Portalens struktur. 
F?r de portlets som inneh?ller information fr?n applikationer som "bor" i portalen skall rubriken f?r portleten vara en l?nk. L?nken tar anv?ndaren vidare till k?llan. 

<br>http://lh6.ggpht.com/_mHREyZKezxI/Sp-fVdC1P7I/AAAAAAAAAag/dZhBWEQ6cvQ/s800/Picture%2082.jpg
<br>_Figur 14: Exempel d? anv?ndaren tar sig till en annan del av Portalen via en portlet_

### Frist?ende portlet 
Det finns de fall d? en portlet inneh?ller information som varken kommer fr?n en extern applikation eller fr?n en applikation som "bor" n?gonstans i Portalen. D? anv?ndaren vill l?sa mer om samma sak och d? inneh?llet ?r s? pass omfattande att det inte f?r plats i en portlet, beh?vs en navigering. Det finns ett par s?tt att utforma navigeringen:
 * N?r inneh?llet ?r utformat som en lista och d? listans poster ?r s? m?nga att de inte f?r plats i en portlet, skall en paginering anv?ndas. Anv?ndaren kan anv?nda dessa f?r att bl?ddra bland posterna genom att klicka p? "N?sta" eller g? tillbaka via "F?reg?ende".

<br>http://lh5.ggpht.com/_mHREyZKezxI/Sp-fVq6_w2I/AAAAAAAAAak/IJs3AalMOPk/s800/Picture%2083.jpg
<br>_Figur 15: Horisontell navigering i portlet med "F?reg?ende" och "N?sta"_

 * I de fall d? portleten inneh?ller information som skall g? att ut?ka och detaljera, skall minimering och maximering av en portlet anv?ndas, se bild nedan.

<br>http://lh4.ggpht.com/_mHREyZKezxI/Sp-fVtFu-qI/AAAAAAAAAao/usimthHi290/s800/Picture%2084.jpg
<br>_Figur 16: Utseende f?r att maximera och minimera en portlet_


<br><br>
*Inneh?llsf?rteckning* (?terfinns l?ngst ner p? varje sida)
 1.  [Introduktion till interaktionsdesign f?r portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/DesignriktlinjerAnvandargranssnitt )
 1.  [Generella designriktlinjer: Portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerPortalramverket?ts#1251969346&updatedGenerellaDesignriktlinjerPortalramverket )
 1.  [Generella designriktlinjer: Integrerad applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerIntegreradApplikation?ts#1251969401&updatedGenerellaDesignriktlinjerIntegreradApplikation )
 1.  [Generella designriktlinjer: Modal dialog](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerModalDialog?ts#1251969439&updatedGenerellaDesignriktlinjerModalDialog )
 1.  Generella designriktlinjer: Portlet
 1.  [Generella designriktlinjer: Frist?ende applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerFristandeApplikation?ts#1251969550&updatedGenerellaDesignriktlinjerFristandeApplikation )
 1.  [Generella designriktlinjer: Beteenden och funktioner](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBeteendeoFunktioner?ts#1251969604&updatedGenerellaDesignriktlinjerBeteendeoFunktioner )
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