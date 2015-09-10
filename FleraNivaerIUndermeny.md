


# Flera niv?er i undermeny 

St?d finns nu f?r flera niv?er i undermenyn.

Det enda man beh?ver g?ra f?r att l?gga till fler niv?er ?r att skapa ett ul-element med klassen `nav-sub` f?r varje niv?. En konsekvens av detta ?r att den f?rsta niv?n, som tidigare hade `id#"nav-sub"`, nu i st?llet ska ha `class"nav-sub"`.

I samband med denna justering av menyn ?ndrades ocks? den visuellt dolda st?dtexten "Navigering" till "Huvudnavigering" p? samtliga sidor. Dessutom finns nu en s?dan st?dtext f?r varje undermeny. Syftet med texten ?r att g?ra det tydligt f?r den som anv?nder sk?rml?sare eller navigerar utan CSS hur de olika alternativen i navigeringen h?nger ihop.

##Kodexempel

Filen `profil_annie/mitt_jobb/index-undermenyer.html` inneh?ller f?ljande exempel p? undermeny i flera niv?er:


    <div id#"nav" class"clearfix">
        <p class="structural"><strong>Huvudnavigering</strong></p>
        <ul id="nav-main">
            <li id#"tab-start"><a href"../index.html" accesskey="1">Start</a></li>
            <li id#"tab-mitt-jobb" class"sel"><a href#"../mitt_jobb/index.html" class"sel">Mitt jobb</a></li>
            <li id#"tab-system-x"><a href"../vard/patientoversikt.html">V?rd</a></li>
            <li id#"tab-system-y"><a href"inactive">System Y</a></li>
            <li id#"tab-hitta"><a href"../hitta/index.html">Hitta</a></li>
            <li id#"tab-installningar"><a href"../installningar/index.html">Egna inst?llningar</a></li>
        </ul>
        <p class="structural"><strong>Navigering f?r Mitt jobb</strong></p>
        <ul class="nav-sub">
            <li class#"sel"><a href"index.html" class="sel">Nytt</a></li>
            <li><a href="dokument.html">Dokument</a></li>
            <li><a href="bevakningar.html">Bevakningar</a></li>
            <li><a href="inactive">Diskussionsgrupper</a></li>
            <li><a href="kalender.html">Kalender</a></li>
            <li><a href="uppgifter.html">Uppgifter</a></li>
            <li><a href="epost.html">E-post</a></li>
            <li><a href="kontakter.html">Kontakter</a></li>
        </ul>
        <p class="structural"><strong>Navigering f?r Mitt jobb - Nytt</strong></p>
        <ul class="nav-sub">
            <li><a href="kalender.html">Kalender</a></li>
            <li><a href="index.html">Nytt</a></li>
            <li><a href="dokument.html">Dokument</a></li>
            <li class#"sel"><a href"bevakningar.html" class="sel">Bevakningar</a></li>
            <li><a href="inactive">Diskussionsgrupper</a></li>
        </ul>
        <p class="structural"><strong>Navigering f?r Mitt jobb - Nytt - Bevakningar</strong></p>
        <ul class="nav-sub">
            <li><a href="kalender.html">Kalender</a></li>
            <li class#"sel"><a href"bevakningar.html" class="sel">Bevakningar</a></li>
            <li><a href="inactive">Diskussionsgrupper</a></li>
            <li><a href="index.html">Nytt</a></li>
            <li><a href="dokument.html">Dokument</a></li>
            <li><a href="inactive">Diskussionsgrupper</a></li>
        </ul>
    </div>
    