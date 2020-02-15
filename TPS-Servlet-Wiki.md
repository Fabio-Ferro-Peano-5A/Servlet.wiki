# SERVLET
Le ****Servlet**** sono un oggetto della classe java che ci permettono di lavorare  in browser.
Questi oggetti sono caricati ed utilizzati dal web server all’interno del processo di richiesta/risposta di servizi.

Inoltre esse consentono l'estensione dei servizi in rete, e il web server agisce come "container".
## Container
Un ****container**** è un ambiente software in grado di eseguire le servlet. Il container può essere parte di un web server  oppure può essere all’interno di un Application Server. Esistono vari servler engine, come ****Tomcat****.

## Schema Servlet
![](https://github.com/Fabio-Ferro-Peano-5A/Servlet/blob/master/Immagini/Servlet%20Request%20Response%20Model.PNG)

## Metodi utilizzati visti a lezione:

- doGet (HttpServletRequest request, HttpServletResponse response)
       ---> Recupera le informazioni identificate da una richiesta Uniform Resource Identifier (URI).
- doPost (HttpServletRequest request, HttpServletResponse response) 
       ---> Richiede che il server passi il corpo della richiesta alla risorsa identificata dall'URI della richiesta per l'elaborazione.


