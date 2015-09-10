


#Modul/portletstruktur
N?r man skapar en modul i ramverket beh?ver man se till att den portlet som renderar HTML-koden g?r det enligt en best?md struktur. Elementet `.module-content` kan i princip inneh?lla vad som helst som ?r till?tert enligt HTML-specifikationen.

N?r det g?ller rubriken kan den antingen vara l?nkad eller ol?nkad.

Moduler har ingen angiven bredd eller h?jd. Bredden anpassar sig efter det element de ligger i och h?jden efter modulens inneh?ll.

##Modul utan l?nkad rubrik
En modul utan l?nkad rubrik best?r av en rubrik (som ska vara niv? `h2`) och ett inneh?ll enligt f?ljande struktur:


    <div class="module">
        <h2>Modulnamn</h2>
        <div class="module-content">
            <p>Lorem ipsum dolor sit amet?</p>
        </div>
    </div>
    

##Modul med l?nkad rubrik

En modul kan ocks? ha en l?nkad rubrik. Tanken ?r att alla l?nkade rubriker ska ha en ikon, s? d?rf?r g?r CSS-koden att l?nken har utrymme f?r det. F?r att ange vilken ikon en modul anv?nder beh?ver modulen ha ett `id`:


    <div id#"module-news" class"module">
        <h2><a href="verksamhetsnytt.html">Verksamhetsnytt</a></h2>
        <div class="module-content">
            <h3>Underrubrik</h3>
            <p>Lorem ipsum dolor sit amet?</p>
            <ul>
                <li>En punktlista med n?gra punkter i</li>
                <li>En punktlista med n?gra punkter i</li>
                <li>En punktlista med n?gra punkter i</li>
            </ul>
            <p>Duis aute irure dolor in reprehenderit?</p>
        </div>
    </div>
    

H?r ?r den CSS som styr ikonen:


    1. module-news h2 a {
        background:url(../i/icons/chart_organisation.png) no-repeat 0 50%;
    }
    

Ikonen ska vara 16 x 16 pixlar stor.