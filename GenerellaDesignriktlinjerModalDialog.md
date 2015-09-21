


# Generella designriktlinjer: Modal dialog 

## Kvalifikationer 
En modal dialog skall inte användas som ram för att skapa en hel applikation, utan det handlar snarare om delar av en applikation. En modal dialog skall användas vid följande tillfällen:
 * Då mer detaljerad information presenteras om något som finns i ett externt system. Ett exempel på detta är listan med "Mina uppgifter" där ett antal poster presenteras. Posterna kan härstamma från fristående applikationer och vill användaren läsa mer om en sådan post öppnas den detaljerade informationen i en modal dialog. Dialogen kan ge möjlighet att öppna den fulla applikationen, men behöver inte ge den möjligheten. 
 * När man vill uppmärksamma användaren att hon kommer att påverka en delmängd information i applikationen, såsom exempelvis att lägga till eller redigera information. Den modala dialogen skall då utformas som ett formulär, se formulär i [avsnitt Byggstenar](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerByggstenar ).
Är det så att informationen som skall få plats i en modal dialog inte får plats i en dialog utan flera behovs, är det en indikation på att det snarare skall utformas som en integrerad applikation. 

## Placering i Portalen 
En modal dialog lägger sig ovanpå gränssnittet för Portalen. Den modala dialogen skall i vanliga fall centreras på utrymmet. Samtliga funktioner som inte har med den modala dialogen skall bli gråade. Användaren skall kunna flytta på dialogen för att kunna läsa information som är dold.

## Storlek och utseende 

<br>http://lh5.ggpht.com/_mHREyZKezxI/Sp-fUfssNVI/AAAAAAAAAaM/_EpCWBzMSgk/s800/Picture%2077.jpg
<br>_Figur 9: Modal dialog i en applikation_

Den modala dialogens storlek varierar beroende på hur mycket information som behöver presenteras. Dock är den maximala bredden på en modal dialog 680 pixlar. Får inte det tänkta innehåller plats bör dialogen växta på höjden, snarare än bredden. Dock bör inte en dialog vara högre än 550 pixlar, det vill säga inte vara så pass hög att den täcker de globala funktionerna. 

<br>http://lh6.ggpht.com/_mHREyZKezxI/Sp-fUQopvWI/AAAAAAAAAaQ/6R9NxTrtqT4/s800/Picture%2078.jpg
<br>_Figur 10: Utseende på modala dialoger_

En modal dialog innehåller alltid följande:
 * Titel – Text som beskriver vad den modala dialogen syftar till eller namnet på applikationen.
 * Stäng – Uppe i högra hörnet finns ett kryss, som användaren kan bruka för att stänga ner den modala dialogen.
 * Innehåll – Presentation av information, som i vissa fall kan vara redigerbar. 
 * Knappar – Samtliga knappar skall placeras högerjusterade, längst i den modala dialogen
 * Det är alltid möjligt att även stänga dialogen med en av nedanstående funktionsknappar. En dialog kan, men behöver inte ha båda dessa. 
  * Stäng – Då information presenteras kan användaren stänga ner den modala dialogen genom att klicka på knappen "Stäng". Eftersom dialogen endast presenteras information och användaren inte kan redigera informationen behövs ingen funktion för att spara. Knappen placeras alltid längst ner till höger i dialogen.
  * Avbryt – Då användaren väljer att lägga till eller redigera något kan hon avbryta detta med "Avbryt". De ändringar som användaren har gjort sparas inte. Är det så det kan leda till att användaren begår ett misstag som är svårt att reparera behövs en bekräftelse från användaren att hon verkligen vill stänga ner utan att spara ändringarna (för mer information se stycke 8.1). Knappen placeras alltid längst ner till höger i dialogen.

## Navigation 
Det skall inte behövas någon navigering i en modal dialog. Är det så att det som presenteras i en modal dialog är i behov av navigering bör innehållet delas upp på flera dialoger istället eller eventuellt som en wizard se avsnit Wizard under [Byggstenar](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerByggstenar ). En annan lösning kan också vara att den utformas som en integrerad applikation se [avsnitt Integerad applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerIntegreradApplikation ).
Eftersom en modal dialog tillåts växa på höjden för att få plats med all information så behövs ingen rullist i dialogen. Är den modala dialogen så hög att den inte får plats på skärmytan, används rullisten som finns i Portalen eller i den applikation som initierat dialogen.   


<br><br>
*Innehållsförteckning* (återfinns längst ner på varje sida)
 1.  [Introduktion till interaktionsdesign för portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/DesignriktlinjerAnvandargranssnitt )
 1.  [Generella designriktlinjer: Portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerPortalramverket?ts#1251969346&updatedGenerellaDesignriktlinjerPortalramverket )
 1.  [Generella designriktlinjer: Integrerad applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerIntegreradApplikation?ts#1251969401&updatedGenerellaDesignriktlinjerIntegreradApplikation )
 1.  Generella designriktlinjer: Modal dialog
 1.  [Generella designriktlinjer: Portlet](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerPortlet?ts#1251969476&updatedGenerellaDesignriktlinjerPortlet )
 1.  [Generella designriktlinjer: Fristående applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerFristandeApplikation?ts#1251969550&updatedGenerellaDesignriktlinjerFristandeApplikation )
 1.  [Generella designriktlinjer: Beteenden och funktioner](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBeteendeoFunktioner?ts#1251969604&updatedGenerellaDesignriktlinjerBeteendeoFunktioner )
 1.  [Generella designriktlinjer: Byggstenar](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerByggstenar?ts#1251969727&updatedGenerellaDesignriktlinjerByggstenar )
 1.  [Generella designriktlinjer: Visuell återkoppling](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerVisuellAterkoppling?ts#1251969771&updatedGenerellaDesignriktlinjerVisuellAterkoppling )
 1.  [Generella designriktlinjer: Grafisk form](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerGrafiskForm?ts#1251969808&updatedGenerellaDesignriktlinjerGrafiskForm )
 1.  [Tillämpade designriktlinjer, Bättre koll på jobbet](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/TillampadeDesignriktlinjerBattreKollPaJobbet?ts#1251969900&updatedTillampadeDesignriktlinjerBattreKollPaJobbet )
 1.  [Tillämpade designriktlinjer, Bättre koll på jobbet: Förväntade effekter och målgrupper](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignForvantadeEffekter )
 1.  [Tillämpade designriktlinjer, Bättre koll på jobbet: Principdesign](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignPrincipdesign )
 1.  [Tillämpade designriktlinjer, Bättre koll på jobbet: Innehåll](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignInnehall )
 1.  [Tillämpade designriktlinjer, Bättre koll på jobbet: Beteenden och funktioner](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignBeteendeFunktioner )
 1.  [Tillämpade designriktlinjer, Bättre koll på jobbet: Detaljdesign](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignDetaljdesign )
 1.  [Tillämpade designriktlinjer, Bättre koll på jobbet: Ännu inte utrett (ej uppdaterad)](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/AnnuInteUtrett?ts#1251892328&updatedAnnuInteUtrett )
 1.  [Tillämpade designriktlinjer, Bättre koll på jobbet - Kunskapsstöd: Detaljdesign](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/Kunskapsstod )
 1.  [Bilaga 1: Informationsstyrning](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBilaga1Informationsstyrning )
 1.  [Bilaga 2: Att utforma](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBilaga2AttUtforma )
 1.  [Bilaga 3: Exempelprojekt evenemangskalendern](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBilaga3ExempelProjektEvenemangskalendern )
