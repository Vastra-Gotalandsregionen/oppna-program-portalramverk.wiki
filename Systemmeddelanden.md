


#Systemmeddelanden

CSS f?r flera typer av systemmeddelanden finns f?rberett:

  * Felmeddelande (`.error`)
  * Varning (`.warning`)
  * Bekr?ftelse (`.confirmation`)

Samtliga systemmedelanden ska ocks? ha klassen `system-info`.

Ett systemmeddelande omges av ett `div`-element med klassen `system-info` samt den klass som motsvarar meddelandets typ. I detta element ska en rubrik (niv? `h2` eller `h3`) samt en eller flera stycken (`p`) eller listor (`ul`, `ol`) finnas.

Exampel p? systemmeddelanden finns i `profil_annie/index-felmeddelanden.html`.

##Felmeddelande

    <div class="system-info error">
        <h3>Ett felmeddelande</h3>
        <p>H?r har det uppst?tt ett kritiskt fel som du beh?ver k?nna till. Det p?verkar systemet si och s?.</p>
    </div>
    

##Varning

    <div class="system-info warning">
        <h2>En varning</h2>
        <p>H?r ?r en varning. Felet ?r inte kritiskt.</p>
    </div>
    

##Bekr?ftelse

    <div class="system-info confirmation">
        <h2>En bekr?ftelse</h2>
        <p>H?r ?r en bekr?ftelse p? att n?got utf?rdes som det ska.</p>
    </div>
    