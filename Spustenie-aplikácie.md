# Spustenie aplikácie
1. naklonujte repozitár [pb138-AccountingWebODS](https://github.com/tatiana-fritzova/pb138-AccountingWebODS.git)
2. stiahnite a rozbaľte [Jetty](https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-distribution/9.4.11.v20180605/jetty-distribution-9.4.11.v20180605.zip)
3. supstite `mvn clean install` v WebAccountingODS
4. do $jettyhome/webapps nakopírujte WebAccountingODS/targer/WebAccountingODS-1.0-SNAPSHOT.war
5. spustite Jetty
6. aplikácia je dostupná na http://localhost:8080/