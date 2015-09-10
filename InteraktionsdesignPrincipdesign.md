


# B?ttre koll p? jobbet: Principdesign 
Principdesignen beskriver systemets struktur. Den definierar ocks? vilka delar i systemet som tar stort utrymme i gr?nssnittet och vilka delar som ?r mindre framtr?dande. 

## Utg?ngspunkt 
Portalen best?r av en samling av information som en anv?ndare kan t?nkas beh?va i sitt arbete. Informationen finns inte direkt lagrad i Portalen, utan den genereras fr?n andra webbsidor och system. 
Det finns tv? olika karakt?rer f?r de system som Portalen str?cker ?ver. F?r det f?rsta finns de system som ligger direkt i Portalen, exempelvis e-postprogram, vilket ger anv?ndaren en m?jlighet att b?de l?sa information h?mtat fr?n systemet och m?jlighet att agera i systemet. 
F?r det andra finns det system som Portalen endast kan visa information ifr?n, s?som system f?r labbsvar, faktura hantering och diktat. Om anv?ndaren sedan vill agera p? informationen eller l?sa ytterligare information, m?ste hon klicka p? en l?nk som ?ppnar systemet i ett nytt f?nster.
Hur anv?ndaren kan navigera sig bland de tv? typerna av system finns presenterade mer detaljerat under l?nkar i [avsnitt Beteenden och funktioner](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignBeteendeFunktioner ).

## Navigering 
F?ljande figur beskriver hur Portalen ?r uppbyggd. 


![](http://lh6.ggpht.com/_mHREyZKezxI/SpzqTq-Ll2I/AAAAAAAAABk/SO0pCzoxaNw/s640/Picture%201.png)

_Figur 1: Navigering i Portalen_

## Areaindelning 
Den generella areaindelningen f?r Portalen ?r uppdelad i sju huvudsakliga omr?den. Dessa kan antingen vara fasta eller dynamiska. De fasta funktionerna best?r av de funktioner som syns och g?r att interagera med oberoende var anv?ndaren befinner sig i Portalen. Dock skall de fasta delarna inte finnas med d? anv?ndaren ?ppnar upp ett system i ett nytt f?nster fr?n n?gon av Portalens genv?gar. De dynamiska funktionerna ?ndras beroende p? var anv?ndaren ?r i Portalen (se figur nedan).

![](http://lh6.ggpht.com/_mHREyZKezxI/Spzy-IvB3eI/AAAAAAAAABs/s8MuKDed36k/s720/Picture%202.png)

_Figur 2: Generell areaindelning av Portalen_

Den generella areaindelningen inneh?ller sex areor:
 1.  Systemnamn (Fasta)? H?r visas bland annat Portalens logotyp/varum?rke och vem som ?r inloggad.
 1.  Prim?r navigering (Fasta)? Den prim?ra navigeringen utg?rs av en upps?ttning flikar, som kan variera beroende p? vem som ?r inloggad. Denna navigering utg?r huvudsakliga navigeringen i Portalen. 
 1.  S?k (Fasta)? H?r finns en s?kfunktion som anv?ndaren kan anv?nda f?r att s?ka efter information. 
 1.  L?nkar till genv?gar och kontakter (Fasta) ? H?r finns de snabbgenv?gar som anv?ndaren kan anv?nda sig av f?r att snabbt ?ppna upp ett program eller en webbsida. Vilka genv?gar som visas ?r beroende av vem som ?r inloggad samt vilka personliga inst?llningar anv?ndaren gjort. Vidare finns det ?ven en snabbl?nk till anv?ndarens kontakter.
 1.  Mina uppgifter (Fasta) ? H?r finns information/p?minnelser som anv?ndaren antingen har skapat ?t sig sj?lv eller s?dana som anv?ndaren i och med sin yrkesroll och personliga inst?llningar f?r automatiskt skickat till sig. Anv?ndaren kan se om det finns n?gra nya uppgifter och ?ven ha m?jligheten att skapa nya uppgifter. Vidare f?r anv?ndaren information om att det exempelvis finns tv? nya labbsvar. Men hon kan d?remot inte se exakt vilka labbsvar det handlar om utan att klicka p? l?nken som ?ppnar det aktuella systemet.
 1.  Samarbetsfunktioner (Fasta) ? Till samarbetsfunktionen h?r E-post, snabbmeddelanden och diskussionsgrupper, vilka anv?ndaren kan anv?nda f?r att kommunicera med sina medarbetare. Anv?ndaren kan se om det finns n?gra nya inl?gg/meddelanden. F?r e-post och diskussionsgrupper kan anv?ndaren klicka sig till den del av Portalen d?r finns presenterade mer detaljerat. 
 1.  Inneh?ll och sekund?rnavigering (Dynamisk) ? H?r presenteras inneh?llet som finns under de olika flikarna. Hur och vilken typ av information som presenteras p?verkas av vem som ?r inloggad.



<br><br>
*Inneh?llsf?rteckning* (?terfinns l?ngst ner p? varje sida)
 1.  [Introduktion till interaktionsdesign f?r portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/DesignriktlinjerAnvandargranssnitt )
 1.  [Generella designriktlinjer: Portalramverket](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerPortalramverket?ts#1251969346&updatedGenerellaDesignriktlinjerPortalramverket )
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
 1.  Till?mpade designriktlinjer, B?ttre koll p? jobbet: Principdesign
 1.  [Till?mpade designriktlinjer, B?ttre koll p? jobbet: Inneh?ll](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignInnehall )
 1.  [Till?mpade designriktlinjer, B?ttre koll p? jobbet: Beteenden och funktioner](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignBeteendeFunktioner )
 1.  [Till?mpade designriktlinjer, B?ttre koll p? jobbet: Detaljdesign](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/InteraktionsdesignDetaljdesign )
 1.  [Till?mpade designriktlinjer, B?ttre koll p? jobbet: ?nnu inte utrett (ej uppdaterad)](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/AnnuInteUtrett?ts#1251892328&updatedAnnuInteUtrett )
 1.  [Till?mpade designriktlinjer, B?ttre koll p? jobbet - Kunskapsst?d: Detaljdesign](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/Kunskapsstod )
 1.  [Bilaga 1: Informationsstyrning](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBilaga1Informationsstyrning )
 1.  [Bilaga 2: Att utforma](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBilaga2AttUtforma )
 1.  [Bilaga 3: Exempelprojekt evenemangskalendern](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/GenerellaDesignriktlinjerBilaga3ExempelProjektEvenemangskalendern )