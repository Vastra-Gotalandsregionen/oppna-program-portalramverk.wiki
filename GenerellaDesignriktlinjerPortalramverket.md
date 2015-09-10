


# Generella designriktlinjer: Portalramverket 

## Portalen 
Portalen ?r den fungerande (k?rbara) till?mpningen av ramverket som byggts med syfte att skapa en ing?ng f?r den information och de funktioner som den enskilde beh?ver f?r att ha "b?ttre koll p? jobbet". 

## Principdesign 
Principdesignen f?r portalen best?r huvudsakligen av fyra delar; inneh?ll navigering, systemnamn och kortv?gar/notifikationen. De tre sistn?mnda ?r s?dana som ?r ?terkommande oberoende var anv?ndaren befinner sig i applikationen. Aktuellt inneh?ll ?r d?remot k?nsligt f?r var anv?ndaren befinner sig f?r tillf?llet. Den prim?ra navigeringen i Portalen sker via flikar. 

<br>http://lh6.ggpht.com/_mHREyZKezxI/Sp-fSEziBYI/AAAAAAAAAZs/q1yXtYZGC68/s800/Picture%2069.jpg
<br>_Figur 1: Principdesign f?r Portalen_

## Struktur 
<br>http://lh3.ggpht.com/_mHREyZKezxI/Sp-fSL5flgI/AAAAAAAAAZw/fhQ9t33Lq00/s800/Picture%2070.jpg
<br>_Figur 2: Flikar i Portalen_

Portalen best?r av ett antal flikar, s?som "Mitt jobb", "Hitta" och "Egna inst?llningar". F?r respektive flik finns det olika typer av inneh?ll. De olika flikarna och dess inneh?ll beskrivs i f?ljande stycken.

### Startsida 

<br>http://lh6.ggpht.com/_mHREyZKezxI/Sp-fSucMxzI/AAAAAAAAAZ0/CzF9c1sOahc/s800/Picture%2071.jpg
<br>_Figur 3: Portalens startsida_

Under startsidan finns det inga frist?ende applikationer, utan den best?r av ett antal portlets inneh?llandes information riktad direkt till anv?ndaren. Startsidan kan ses som en anslagstavla som informerar anv?ndaren om vad som ?r nytt, vilka uppdateringar som har gjorts och s? vidare. Anv?ndaren skall p? ett ?gonblick f? helhetssyn b?de av sitt arbete och av sin roll som anst?lld. I viss utstr?ckning skall anv?ndaren ?ven kunna agera p? informationen.

### Mitt jobb 

<br>http://lh5.ggpht.com/_mHREyZKezxI/Sp-fSzpa1lI/AAAAAAAAAZ4/UTSjctsj4q0/s800/Picture%2072.jpg
<br>_Figur 4: Mitt jobb_

Under "Mitt jobb" finns funktioner som har med det egen administrativa jobbet att g?ra som anv?nds i stort sett dagligen b?de i anv?ndarens yrkesroll och i anv?ndarens roll som anst?lld. Exempel ?r den egna kalendern, kontakter samt dokument. 

### Anv?ndarberoende system 

<br>http://lh3.ggpht.com/_mHREyZKezxI/Sp-fTFozaFI/AAAAAAAAAZ8/awgkO_GS6jU/s800/Picture%2073.jpg
<br>_Figur 5: Anv?ndarberoende system i Portalen_

Vad som finns under anv?ndaroberoende system beror, som det l?ter, p? vem anv?ndaren ?r. H?r placeras de applikationer som anv?ndaren beh?ver i sin yrkesroll. Exempel ?r journalsystem v?sentligt f?r en l?kare och sjuksk?terska, medan ett system som hanterar diktat ?r viktigt f?r en l?karsekreterare.
Notera att det som placeras h?r skall vara n?got som anv?ndaren brukar flera g?nger per dag. ?vriga applikationer borde hanteras som externa l?nkar. 

### Hitta 

<br>http://lh4.ggpht.com/_mHREyZKezxI/Sp-fTWwH_xI/AAAAAAAAAaA/WjQh9NCcozE/s800/Picture%2074.jpg
<br>_Figur 6: Under Hitta i Portalen_

Under "Hitta" finns s?kfunktionen. ?r det s? att anv?ndaren beh?ver s?ka bland den information som finns i applikationen som skall utvecklas, kan detta f?ras in som ett s?komr?de. Ett s?komr?de ?r en grupp av information som anv?ndaren kan s?ka p? samt ?ven sortera sin tr?fflista utifr?n (se s?komr?den under [beteenden och funktioner](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBeteendeoFunktioner )).

### Egna inst?llningar 

<br>http://lh5.ggpht.com/_mHREyZKezxI/Sp-fTz7yL3I/AAAAAAAAAaE/b6GyynU3KZQ/s800/Picture%2075.jpg
<br>_Figur 7: Egna inst?llningar_

Under "Egna inst?llningar" finns de inst?llningar som anv?ndaren kan g?ra om sig sj?lv, b?de g?llande kontaktinformation och sin profil. Vidare kan anv?ndaren ?ven anpassa startsidan efter hennes egna preferenser.

## Ramverket 
Ramverket erbjuder 4 byggstenar: 
 * Integrerad applikation ? en samling av informationer och funktioner som presenteras i helf?nster. En integrerad applikation omfattar st?d f?r att hantera de tj?nster och den information som efterfr?gas inom ett avgr?nsat och specialiserat verksamhetsomr?de.
 * Modal dialog  ? ett "tittf?nster" mot en avgr?nsad m?ngd information som ger detaljer till n?got som presenterats ?versiktligt i ramverket. 
 * Portlet ? den generella byggstenen som innefattar en samling av informationer och funktioner som kan grupperas logiskt. En samling av portlets bygger upp varje sida i ramverket. En samling av portlets bygger ?ven upp en integrerad applikation.  
 * Frist?ende applikation ? en frist?ende applikation med f?rm?ga att visa sig i ett webbf?nster.

F?r de funktioner som ?r s? pass omfattande att de inte g?r att utforma till en modal dialog eller en portlet skall antingen utformas som en integrerad eller frist?ende applikation. I de fall d? applikationen ?r n?dv?ndig f?r att anv?ndaren skall f? en ?verblick av sitt arbete samt att kunna utf?ra de mest relevanta uppgifterna borde integreras direkt i Portalen. Exempel p? detta ?r e-postprogram och anv?ndarens egen kalender. L?s mer om hur applikationer i Portalen utformas i [avsnitt Integrerad applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerIntegreradApplikation ). I de fall d? applikationen inte ?r n?dv?ndig f?r att anv?ndaren skall f? en ?verblick av sitt arbete eller f?r att kunna utf?ra de mest relevanta uppgifterna skall snarare utformas som en frist?ende applikation. L?s mer om hur frist?ende applikationer utformas i [avsnitt Frist?ende applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerFristandeApplikation ).
Det finns tv? olika typer av modala dialoger. F?r det f?rsta finns det modala dialoger f?r att l?gga till eller redigera information som "bor" i Portalen. Den andra typen av modal dialog ?r d? mer detaljerad information presenteras om n?got som finns i ett externt system. Ett exempel p? detta ?r listan med "Mina uppgifter" d?r ett antal poster presenteras. Posterna kan h?rstamma fr?n frist?ende applikationer och vill anv?ndaren l?sa mer om en s?dan post ?ppnas den detaljerade informationen i en modal dialog. L?s mer om hur modala dialoger utformas i [avsnitt Modal dialog](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerModalDialog ).
En portlet anv?nds f?r att visa information fr?n applikationer, b?de frist?ende samt de applikationer som finns integrerade direkt i Portalen. Anv?ndaren kan klicka p? en post i en portlet ?ppna en modal dialog med informationen. Om behov finns, kan anv?ndaren ?ven ?ppna den frist?ende applikationen fr?n en portlet. L?s mer om hur portlet utformas i [avsnitt Portlet](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerPortlet ).


<br><br>
*Inneh?llsf?rteckning* (?terfinns l?ngst ner p? varje sida)
 1.  [Introduktion till interaktionsdesign f?r portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/DesignriktlinjerAnvandargranssnitt )
 1.  Generella designriktlinjer: Portalramverket
 1.  [Generella designriktlinjer: Integrerad applikation](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerIntegreradApplikation?ts#1251969401&updatedGenerellaDesignriktlinjerIntegreradApplikation )
 1.  [Generella designriktlinjer: Modal dialog](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerModalDialog?ts#1251969439&updatedGenerellaDesignriktlinjerModalDialog )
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