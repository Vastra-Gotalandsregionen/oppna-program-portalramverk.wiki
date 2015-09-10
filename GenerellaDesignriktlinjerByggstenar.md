


# Generella designriktlinjer: Byggstenar 

F?ljande kapitel beskiver funktion och beteende f?r de byggstenar som kan vid utvecklande av en applikation.

## Meddelandedialog 
F?r de funktioner som kr?ver att anv?ndaren bekr?ftar ett val ?ppnar en meddelandedialog. Ett exempel p? detta ?r om anv?ndaren v?ljer att ta bort ett objekt av n?got slag, exempelvis en kontakt. Meddelanden skall utformas p? ett f?rklarande och enkelt s?tt till anv?ndaren.

<br>http://lh4.ggpht.com/_mHREyZKezxI/Sp-fYIwYZwI/AAAAAAAAAbM/9qzByY3fjVk/Picture%2093.jpg
<br>_Figur 25: Exempel p? meddelandedialog_

### Felmeddelandedialog 
Felmeddelanden skall vara korta och hj?lpa anv?ndaren vidare. Det skall inte inneh?lla bisatser. Felmeddelandet b?r i f?rsta meningen f?rklara vad som g?tt fel och i andra meningen presentera ett alternativ som ?r det mest sannolika som anv?ndaren ?nskar ?stadkomma. Det meningsb?rande ordet b?r presenteras f?rst, alternativt mycket tidigt i den f?rsta meningen.
 
<br>http://lh4.ggpht.com/_mHREyZKezxI/Sp-fYdWbjOI/AAAAAAAAAbQ/L8Nlo2X_FRA/Picture%2094.jpg
<br>_Figur 26: Exempel p? felmeddelande_

## Formul?r 
D? anv?ndaren skall l?gga till eller redigera information skall hon kunna g?ra detta i ett formul?r. Ett formul?r best?r i stort sett av ett antal f?lt som anv?ndaren skall fylla i. Formul?r presenteras i de flesta fallen i modala dialoger. Grundl?ggande principer om hur formul?r skall utformas finns presenterade i [Bilaga 2 ? Att utforma](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBilaga2AttUtforma ). <br>
 
<br>http://lh3.ggpht.com/_mHREyZKezxI/Sp-fYsO5gUI/AAAAAAAAAbU/uqhDjXTwSj4/s800/Picture%2095.jpg
<br>_Figur 27: Exempel p? formul?r som anv?ndaren skall fylla i_

## Wizard 
I de fall d? anv?ndaren beh?ver utf?ra en uppgift som best?r av ett antal strukturerade sekventiella delar skall en wizard anv?ndas. Varje steg b?r vara enkla och inneh?lla en typ av deluppgift som anv?ndaren skall fylla i. Ett exempel p? detta ?r de inst?llningar som anv?ndaren beh?ver g?ra om sig sj?lv d? hon ?ppnar Portalen f?rsta g?ngen. Det ?r viktigt att bildv?xlingarna mellan de olika stegen i wizarden ?r tydliga. Anv?ndaren b?r ?ven kunna navigera fram och tillbaka i den.

## Flikar 
D? det finns behov att ha en navigering i en integrerad eller frist?ende applikation skall horisontella flikar anv?ndas i f?rsta hand. Beh?vs en sekund?r navigering skall den utformas som en andra rad under de prim?ra flikarna. 

<br>http://lh6.ggpht.com/_mHREyZKezxI/Sp-fY9OjhrI/AAAAAAAAAbY/GNkPM5ing30/Picture%2096.jpg
<br>_Figur 28: Exempel p? prim?ra och sekund?ra flikar i Portalen_

## Knappar och l?nkar 
F?r att ?ppna upp n?got eller g?ra n?got kan knappar, ikon & l?nk samt bara l?nkar anv?ndas. Vilken av dem som skall anv?ndas vid vilket tillf?lle beskrivs nedan. 

### L?nk 
Det finns tv? s?tt att anv?nda den l?nk. En typ av l?nk ?r en genv?g till externa webbsidor, dokument, applikationer och s? vidare. 

<br>http://lh3.ggpht.com/_mHREyZKezxI/Sp-fZJlHtwI/AAAAAAAAAbc/D0_TT3sn_58/s800/Picture%2097.jpg
<br>_Figur 29: Exempel p? extern l?nk i applikationen:

Den andra typen av l?nk ?r genv?g till dokument, filer, nyheter och s? vidare i den applikationen som l?nken finns i. Exempelvis kan det finnas en snabblista med nyheter p? startsidan. Klickar anv?ndaren p? n?gon av l?nkarna ?ppnas den del av applikationen d?r nyheten finns presenterad.

### Utseende 
 
<br>http://lh6.ggpht.com/_mHREyZKezxI/Sp-oRDUC6QI/AAAAAAAAAdM/IJfVcBloRgw/uts1.png
<br>_Figur 30: Exempel p? tv? l?nkar_

En l?nk b?r alltid svara bl? och understruken, vilket ?r en f?ruts?ttning f?r att anv?ndaren snabbt skall uppfatta att det ?r en l?nk. 
Namnet p? l?nken beh?ver vara beskrivande, s? att anv?ndaren f?rst?r vad den leder till, exempelvis rubriken p? dokumentet eller namnet p? applikationen.
De l?nkar som leder till externa webbsidor eller applikationer b?r indikera att det leder till n?got som ligger utanf?r applikationen. Efter l?nknamnet skall d? "extern l?nk" skrivas ut.
Leder l?nken till en fil med ett visst filformat som kr?vs f?r att ?ppna l?nken, kan detta st? i gr?tt bakom l?nknamnet.

### Ikon & L?nk 
 
<br>http://lh4.ggpht.com/_mHREyZKezxI/Sp-fZWeTEoI/AAAAAAAAAbg/UpxQE83-qxc/s800/Picture%2099.jpg
<br>_Figur 31: Exempel p? ikon & l?nk i applikationen_

Sammanfattat kan man s?ga att en ikon & l?nk anv?nds ist?llet f?r en knapp direkt i applikationen. En ikon & l?nk tar anv?ndaren vidare i webbapplikationen, s?som exempelvis att ?ppna upp n?got i en modal dialog eller g? till en specifik plats i applikationen. Handlar det om n?got mer avancerat, exempelvis att utf?ra en s?kning eller liknande, anv?nds en knapp. 

### Utseende 
 
<br>http://lh5.ggpht.com/_mHREyZKezxI/Sp-n_usHKqI/AAAAAAAAAdI/YCjzKoYGXXY/uts.png
<br>_Figur 32: Utseende p? l?nk_

En l?nk b?r alltid svara bl? och understruken, vilket ?r en f?ruts?ttning f?r att anv?ndaren snabbt skall uppfatta att det ?r en l?nk.
Ikonen st?r alltid till v?nster om l?nken. Mer information om vilka ikoner som kan anv?ndas finns under Ikoner under [avsnitt Grafisk form](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerGrafiskForm ).
Namnet p? l?nken beh?ver vara beskrivande, s? att anv?ndaren f?rst?r vad den leder till, exempelvis rubriken p? dokumentet eller namnet p? applikationen.

### Knapp 
 
<br>http://lh6.ggpht.com/_mHREyZKezxI/Sp-fZVjd-tI/AAAAAAAAAbk/4y6nlUwjcUA/Picture%20101.jpg
<br>_Figur 33: Exempel p? knapp i applikationen_

En ikon & l?nk anv?nds direkt i applikationen f?r att exempelvis ?ppna upp en dialog. En knapp anv?nds aldrig direkt i webbapplikationen, med undantag n?r det kommer till s?k. 
N?r det g?ller modala dialoger anv?nds alltid en knapp ist?llet f?r ikon & l?nk. N?got annat som p?visar att en knapp borde anv?ndas ?r d? det handlar om mer avancerade funktioner ?n att ta anv?ndaren vidare i gr?nssnittet, s?som exempelvis att spara ?ndringar. 
Om knappen skall vara l?st tills anv?ndaren fyllt i det hon skall fylla i kan knappen gr?markeras, fast detta bara om anv?ndaren f?rst?r varf?r. Vidare skall aldrig en knapps text eller funktion ?ndras, utan de skall vara konstanta. ?r det s? att det ?nd? beh?vs ha ytterligare en funktion eller liknande, borde en ny knapp l?ggas till st?llet.
Nedan presenteras n?gra exempel p? generella knappar samt n?r de skall anv?ndas i gr?nssnittet.

|| *Knapptext* || *Anv?ndning* ||
|| OK || Anv?nds f?r att spara ?ndringar i en modal dialog ||
|| Spara och st?ng || Sparar och st?nger nuvarande modal dialog. Sparadialog om ?ndringar har gjorts.||
||Avbryt || Avslutar en dialog utan att spara ?ndringar.||
|| Ja || Anv?nds i meddelandedialoger f?r att indikera jakande svar ||
|| Nej || Anv?nds i meddelandedialoger f?r att indikera nekande svar ||
|| Ta bort || Tar bort ett objekt ||
|| S?k || Anv?nds b?de i modala dialoger och direkt i en applikation f?r at starta en |s?kning. Kombineras alltid med ett fritextf?lt till v?nster om knappen. ||
|| G? || Anv?nd direkt i applikationer d? anv?ndaren valt n?got ur en lista och vill ?ppna upp valt objekt, exempelvis genv?gar. ||
|| Uppdatera || Knapp f?r att uppdatera. ||
_Tabell 1: Ikoner i gr?nssnitt_

## Hantera objekt 
F?ljande avsnitt beskriver hur anv?ndaren skall kunna hantera olika objekt, s?som exempelvis en kontakt, en uppgift och s? vidare.
 
<br>http://lh3.ggpht.com/_mHREyZKezxI/Sp-fZoGB8lI/AAAAAAAAAbo/746PiR4tRR4/s800/Picture%20102.jpg
<br>_Figur 34: Exempel p? objekt som skall g? att hantera_

### L?gg till 
En l?nk & ikon f?r att l?gga till ett objekt skall finnas direkt i applikationen. D? anv?ndaren klickar p? den skall en modal dialog ?ppnas d?r anv?ndaren kan fylla i uppgifter f?r att l?gga till det nya objektet. 
N?r anv?ndaren valt att st?nga ner och spara dialogen skall det nyskapade objektet finnas med bland de tidigare skapade objektet.

### Redigera 
Anv?ndaren skall ?ven kunna redigera objekt. ?r det s? att "Redigera" inte l?mpar sig som ben?mning, kan ?ven termen "?ndra" anv?ndas. 
Presenteras objekten i en lista skall en ikon och l?nk f?r att redigera anv?ndas f?r respektive objekt. Klickar anv?ndaren p? l?nken ?ppnas samma modala f?nster upp som n?r anv?ndaren skapat ett nytt objekt. Skillnaden ?r att de uppgifter som finns om objektet redan ?r f?rifyllda. 
N?r anv?ndaren gjort sina ?ndringar och klickar p? "Spara och st?ng", st?ngs den modala dialogen ner och objektet uppdateras.

### Ta bort 
Anv?ndaren skall kunna ta bort ett objekt. St?r objekten i en lista skall en ikon och l?nk f?r att ta bort presenteras f?r respektive objekt. Klickar anv?ndaren p? l?nken presenteras en meddelandedialog (se stycke 8.1) som ber anv?ndaren bekr?fta huruvida hon vill ta bort objektet eller inte. Klickar anv?ndaren p? "Ja" tas objektet bort, medan om anv?ndaren klickar p? "Nej" tas objektet inte bort.

## Listor 
N?r s?kfunktion beh?vs och n?r det r?cker med sortering och filtrering. Hur en filtreringslista ser ut (med rader och rubriker) och hur en tr?fflista ser ut i s?ken finns presenterat i nedanst?ende stycken. Grundl?ggande principer om hur olika listor skall utformas finns presenterade i [Bilaga 2 ? Att utforma](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBilaga2AttUtforma ).

### Sorterbara listor 
I en sorterbar lista best?r en post av en rad. Varannan rad i listan skall markeras ut med den ljusbl?a f?rgen, se avsnitt F?rg under [[https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerGrafiskForm avsnitt Grafisk form] f?r att underl?tta f?r anv?ndaren n?r hon l?ser av poster i listan. 
En rad inneh?ller flera kolumner, vilket specificerar posten ytterligare. Anv?ndaren kan sortera posterna i listan genom att klicka p? rubriken f?r en kolumn. Det kolumnhuvud som best?mmer sorteringsordningen skall markeras med en pil till h?ger om namnet, se bild nedan.
  
<br>http://lh4.ggpht.com/_mHREyZKezxI/Sp-faD9YKZI/AAAAAAAAAbs/0nuxskfR5PE/s800/Picture%20103.jpg
<br>_Figur 35: Exempel p? sorterbar lista_

### Tr?fflistor 
I en tr?fflista, tillskillnad fr?n sorterbara listor, kan en post best? av flera rader. Vill anv?ndaren sortera den typen av lista kan hon g?ra detta genom att v?lja sorteringsalternativ via uteslutande val. 
 
<br>http://lh6.ggpht.com/_mHREyZKezxI/Sp-fabdx7vI/AAAAAAAAAbw/GiEm7dSEEME/s800/Picture%20104.jpg
<br>_Figur 36: Exempel p? tr?fflista_

I vissa fall finns det behov att ut?ka information direkt i tr?fflistan f?r att snabbt ge detaljer om objektet till anv?ndaren, utan att hon beh?ver ?ppna upp det. Ett exempel p? detta ?r tr?fflistan d? anv?ndaren har gjort en s?kning. Nedan f?ljer ett exempel.
Anv?ndaren kan ut?ka tr?ffen genom att f?ra muspekaren ?ver ett specifikt objekt och sedan v?lja att visa mer (se figur nedan). Anv?ndaren kan sedan d?lja informationen och s? vidare.
 
<br>http://lh6.ggpht.com/_mHREyZKezxI/Sp-faqE0YSI/AAAAAAAAAb0/62QZrJ4ttrM/s800/Picture%20105.jpg
<br>_Figur 37: Exempel tr?fflista som g?r att ut?ka (s?kresultat)_

## Rullist 
Det skall bara finnas en rullist och det ?r den som finns l?ngst till h?ger i Portalen. Om all information som finns i den aktuella vyn av Portalen b?r rullisten vara inaktiv.
Rullisten skall hela tiden spegla hur mycket information som visas. 
Inga horisontella rullister skall finnas. Beh?vs en horisontell rullist b?r l?nkar med "F?reg?ende" och "N?sta" anv?ndas ist?llet.

## Tr?dvy 
Mer ?n tre niv?er skall inte finnas i en tr?dvy. Anv?ndaren skall kunna expandera/kollapsa inneh?llet i en tr?dvy genom att klicka p? en ikon ?ver ett plustecken respektive minustecken.

## Radioknappar och checkbox 
Radioknappar kan anv?ndas n?r anv?ndaren har 2-8 valm?jligheter och d? bara ett val ?r giltigt ?t g?ngen. Medan checkboxar b?r anv?ndas d? det finns 1-8 valm?jligheter och 0, 1 eller flera alternativ ?r giltiga ?t g?ngen. Antalet val b?r inte ?verstiga ?tta f?r varken radioknappar och checkboxar, d? det finns risk att det blir allt f?r sv?rt f?r anv?ndaren att f? en ?verblick av vilka val som finns.
Vidare b?r elementen placeras vertikalt i gr?nssnittet, detta f?r att hj?lpa anv?ndarens avl?sning av dem.
 
<br>http://lh3.ggpht.com/_mHREyZKezxI/Sp-pT88gGAI/AAAAAAAAAdQ/E4kZUQseSdg/cb.png
<br>_Figur 38: Exempel p? anv?ndning av checkbox_
 
<br>http://lh6.ggpht.com/_mHREyZKezxI/Sp-pUMFudcI/AAAAAAAAAdU/pv1hhTMKI1w/rb.png
<br>_Figur 39: Exempel p? anv?ndning av radioknappar_





<br><br>
*Inneh?llsf?rteckning* (?terfinns l?ngst ner p? varje sida)
 1.  [Introduktion till interaktionsdesign f?r portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/DesignriktlinjerAnvandargranssnitt )
 1.  [Generella designriktlinjer: Portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerPortalramverket?ts#1251969346&updatedGenerellaDesignriktlinjerPortalramverket )
 1.  [Generella designriktlinjer: Integrerad applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerIntegreradApplikation?ts#1251969401&updatedGenerellaDesignriktlinjerIntegreradApplikation )
 1.  [Generella designriktlinjer: Modal dialog](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerModalDialog?ts#1251969439&updatedGenerellaDesignriktlinjerModalDialog )
 1.  [Generella designriktlinjer: Portlet](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerPortlet?ts#1251969476&updatedGenerellaDesignriktlinjerPortlet )
 1.  [Generella designriktlinjer: Frist?ende applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerFristandeApplikation?ts#1251969550&updatedGenerellaDesignriktlinjerFristandeApplikation )
 1.  [Generella designriktlinjer: Beteenden och funktioner](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBeteendeoFunktioner?ts#1251969604&updatedGenerellaDesignriktlinjerBeteendeoFunktioner )
 1.  Generella designriktlinjer: Byggstenar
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