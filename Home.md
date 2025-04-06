# Introducció

L’aranya o spider que durà a terme el scraping del lloc web escollit es defineix a la classe «BisbatLleidaSpider». Aquesta aranya es crea amb l’eina scrapy i realitza un recorregut de les notícies del portal de notícies del Bisbat de Lleida de les quals recull la data, el titular i l’enllaç a la notícia. L’aranya també té la capacitat de continuar navegant per les següents pàgines de notícies.

# Classe BisbatLleidaSpider

La implementació d’aquesta classe comença amb la definició d’un nom per l’aranya. En aquest cas, el nom escollit és «BisbatLleida».
Seguidament es defineix una llista amb les adreces web que s'utilitzaran per dur a terme el scraping. En aquest cas concret, l’enllaç correspon a la primera pàgina (la més actual) del portal de notícies de l’entitat eclesiàstica.

## Mètode parse

Aquest mètode és l’encarregat d’obtenir la informació que es desitja de totes les pàgines del portal de notícies i de guardar-la en un fitxer csv.
El bucle for itera sobre totes les notícies, les quals es localitzen mitjançant la crida a response.css.
Com s’ha esmentat anteriorment, per cada notícia que es trobi en el portal es selecciona la data, el titular i l’enllaç a la notícia. Cal esmentar, que l’enllaç complert de la notícia no s’obté directament, sinó que, per aconseguir-lo es concatenen la URL del lloc web oficial del Bisbat de Lleida i l’enllaç que s’extreu de l’scraping.
Tota la informació es retorna amb la instrucció yield que funciona com un return però permet continuar executant la funció.
Seguidament, es comprova si hi ha una pàgina següent de notícies (si no n’hi ha next_page serà None) i si es dona el cas de que hi ha més pàgines de notícies, es torna a utilitzar la instrucció yield per seguir l’enllaç de la pàgina següent (response.follow) i tornar a executar la funció parse().

## Fitxer settings.py

En aquest fitxer s’ha definit, en primer lloc, el diccionari FEEDS el qual indica a l’aranya on i com guardar les dades. En aquest cas, les dades es guardaran en un fitxer CSV anomenat BisbatNews. S’ha establert l’opció overwrite a True per sobreescriure el fitxer en cas que aquest ja existeixi.
Per una altra banda, s’ha establert la variable DOWNLOAD_DELAY a 10 seguint les indicacions del fitxer robots.txt per deixar 10 segons entre peticions per tal de no saturar el servidor del portal de notícies.
