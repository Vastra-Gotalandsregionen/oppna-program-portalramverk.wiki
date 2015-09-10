


# Generella designriktlinjer: Modal dialog 

## Kvalifikationer 
En modal dialog skall inte anv?ndas som ram f?r att skapa en hel applikation, utan det handlar snarare om delar av en applikation. En modal dialog skall anv?ndas vid f?ljande tillf?llen:
 * D? mer detaljerad information presenteras om n?got som finns i ett externt system. Ett exempel p? detta ?r listan med "Mina uppgifter" d?r ett antal poster presenteras. Posterna kan h?rstamma fr?n frist?ende applikationer och vill anv?ndaren l?sa mer om en s?dan post ?ppnas den detaljerade informationen i en modal dialog. Dialogen kan ge m?jlighet att ?ppna den fulla applikationen, men beh?ver inte ge den m?jligheten. 
 * N?r man vill uppm?rksamma anv?ndaren att hon kommer att p?verka en delm?ngd information i applikationen, s?som exempelvis att l?gga till eller redigera information. Den modala dialogen skall d? utformas som ett formul?r, se formul?r i [avsnitt Byggstenar](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerByggstenar ).
?r det s? att informationen som skall f? plats i en modal dialog inte f?r plats i en dialog utan flera behovs, ?r det en indikation p? att det snarare skall utformas som en integrerad applikation. 

## Placering i Portalen 
En modal dialog l?gger sig ovanp? gr?nssnittet f?r Portalen. Den modala dialogen skall i vanliga fall centreras p? utrymmet. Samtliga funktioner som inte har med den modala dialogen skall bli gr?ade. Anv?ndaren skall kunna flytta p? dialogen f?r att kunna l?sa information som ?r dold.

## Storlek och utseende 

<br>http://lh5.ggpht.com/_mHREyZKezxI/Sp-fUfssNVI/AAAAAAAAAaM/_EpCWBzMSgk/s800/Picture%2077.jpg
<br>_Figur 9: Modal dialog i en applikation_

Den modala dialogens storlek varierar beroende p? hur mycket information som beh?ver presenteras. Dock ?r den maximala bredden p? en modal dialog 680 pixlar. F?r inte det t?nkta inneh?ller plats b?r dialogen v?xta p? h?jden, snarare ?n bredden. Dock b?r inte en dialog vara h?gre ?n 550 pixlar, det vill s?ga inte vara s? pass h?g att den t?cker de globala funktionerna. 

<br>http://lh6.ggpht.com/_mHREyZKezxI/Sp-fUQopvWI/AAAAAAAAAaQ/6R9NxTrtqT4/s800/Picture%2078.jpg
<br>_Figur 10: Utseende p? modala dialoger_

En modal dialog inneh?ller alltid f?ljande:
 * Titel ? Text som beskriver vad den modala dialogen syftar till eller namnet p? applikationen.
 * St?ng ? Uppe i h?gra h?rnet finns ett kryss, som anv?ndaren kan bruka f?r att st?nga ner den modala dialogen.
 * Inneh?ll ? Presentation av information, som i vissa fall kan vara redigerbar. 
 * Knappar ? Samtliga knappar skall placeras h?gerjusterade, l?ngst i den modala dialogen
 * Det ?r alltid m?jligt att ?ven st?nga dialogen med en av nedanst?ende funktionsknappar. En dialog kan, men beh?ver inte ha b?da dessa. 
  * St?ng ? D? information presenteras kan anv?ndaren st?nga ner den modala dialogen genom att klicka p? knappen "St?ng". Eftersom dialogen endast presenteras information och anv?ndaren inte kan redigera informationen beh?vs ingen funktion f?r att spara. Knappen placeras alltid l?ngst ner till h?ger i dialogen.
  * Avbryt ? D? anv?ndaren v?ljer att l?gga till eller redigera n?got kan hon avbryta detta med "Avbryt". De ?ndringar som anv?ndaren har gjort sparas inte. ?r det s? det kan leda till att anv?ndaren beg?r ett misstag som ?r sv?rt att reparera beh?vs en bekr?ftelse fr?n anv?ndaren att hon verkligen vill st?nga ner utan att spara ?ndringarna (f?r mer information se stycke 8.1). Knappen placeras alltid l?ngst ner till h?ger i dialogen.

## Navigation 
Det skall inte beh?vas n?gon navigering i en modal dialog. ?r det s? att det som presenteras i en modal dialog ?r i behov av navigering b?r inneh?llet delas upp p? flera dialoger ist?llet eller eventuellt som en wizard se avsnit Wizard under [Byggstenar](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerByggstenar ). En annan l?sning kan ocks? vara att den utformas som en integrerad applikation se [avsnitt Integerad applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerIntegreradApplikation ).
Eftersom en modal dialog till?ts v?xa p? h?jden f?r att f? plats med all information s? beh?vs ingen rullist i dialogen. ?r den modala dialogen s? h?g att den inte f?r plats p? sk?rmytan, anv?nds rullisten som finns i Portalen eller i den applikation som initierat dialogen.   


<br><br>
*Inneh?llsf?rteckning* (?terfinns l?ngst ner p? varje sida)
 1.  [Introduktion till interaktionsdesign f?r portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/DesignriktlinjerAnvandargranssnitt )
 1.  [Generella designriktlinjer: Portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerPortalramverket?ts#1251969346&updatedGenerellaDesignriktlinjerPortalramverket )
 1.  [Generella designriktlinjer: Integrerad applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerIntegreradApplikation?ts#1251969401&updatedGenerellaDesignriktlinjerIntegreradApplikation )
 1.  Generella designriktlinjer: Modal dialog
 1.  [Generella designriktlinjer: Portlet](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerPortlet?ts#1251969476&updatedGenerellaDesignriktlinjerPortlet )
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