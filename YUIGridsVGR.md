


Yahoo!s CSS-ramverk YUI Grids CSS (/css/grids-min.css) anv?nds f?r att skapa de olika layouterna. Det ?r ett flexibelt ramverk som ger m?jlighet att skapa m?ngder med olika layouter. H?r begr?nsar vi oss dock till fem varianter, beskrivna nedan.

Mallfilerna best?r av HTML-strukturen som kr?vs samt dummyinneh?ll f?r att man ska se hur de olika blocken renderas p? sidan. Allt som b?rjar med `<!-- Inserted by portlet -->` och avslutas med `<!-- /Inserted by portlet -->` kommer att ers?ttas med portlets.

Den HTML som ?ndras finns i `div#bd`. B?de struktur och klasser kan skilja sig ?t.

Exempel p? respektive layout med realistiskt inneh?ll finns i den uppladdade k?llkoden i katalogen "prototyp". Ladda den genom att ?ppna filen `index.html` i en webbl?sare. Ange sedan ett anv?ndarnamn, till exempel "annie", f?r att "logga in".

##Layout 1: Enspalt, fullbredd

###Mall
layout-1.html

###Exempel i prototyp
Inga f?r n?rvarande

###HTML-struktur

    <!-- 100% bredd med 10px horisontell marginal, en fullbred spalt. -->
    div#doc3.yui-t7
        div.hd
        div.bd
            div.yui-b
                CONTENT
    

##Layout 2: 2-spalt, h?gerspalt har fast bredd

###Mall
layout-2.html

###Exempel i prototyp

  * profil_annie/mitt_jobb/bevakningar.html
  * profil_annie/hitta/index.html

###HTML-struktur 

    <!-- 100% bredd med 10px horisontell marginal. H?gerspalt 240px fast bredd. -->
    div#doc3.yui-t5
        div.hd
        div.bd
            div#yui-main
                div.yui-b
                    CONTENT
            div.yui-b
                CONTENT
    

##Layout 3: 2 + 1 spalter, huvudspalterna har samma bredd, h?gerspalt har fast bredd

###Mall
layout-3.html

###Exempel i prototyp

  * profil_annie/index.html

###HTML-struktur 

    <!-- 100% bredd med 10px horisontell marginal. H?gerspalt 240px fast bredd. -->
    div#doc3.yui-t5
        div.hd
        div.bd
            div#yui-main
                div.yui-b
                    div.yui-g
                        div.yui-u first
                            CONTENT
                        div.yui-u
                            CONTENT
            div.yui-b
                CONTENT
    

##Layout 4: 2 + 1 spalter, huvudspalter har en rad + 2 lika breda underspalter, h?gerspalt har fast bredd

###Mall
layout-4.html

###Exempel i prototyp

  * profil_annie/mitt_jobb/index.html

###HTML-struktur 

    <!-- 100% bredd med 10px horisontell marginal. H?gerspalt 240px fast bredd. -->
    div#doc3.yui-t5
        div.hd
        div.bd
            div#yui-main
                div.yui-b
                    CONTENT
                    div.yui-g
                        div.yui-u first
                            CONTENT
                        div.yui-u
                            CONTENT
            div.yui-b
                CONTENT
    

##Layout 5: 2 + 1 spalter, huvudspalternas bredder ?r f?rdelade 1/4 + 3/4, h?gerspalt har fast bredd

###Mall
layout-5.html

###Exempel i prototyp

  * profil_annie/hitta/traffar.html

###HTML-struktur 

    <!-- 100% bredd med 10px horisontell marginal. H?gerspalt 240px fast bredd. -->
    div#doc3.yui-t5
        div.hd
        div.bd
            div#yui-main
                div.yui-b
                    CONTENT
                    div.yui-gf
                        div.yui-u first
                            CONTENT
                        div.yui-u
                            CONTENT
            div.yui-b
                CONTENT
    