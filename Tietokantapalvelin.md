### # Verkkoon on asennettu tietokantapalvelin *DBServer1, joka käyttää Microsoft SQL Server Standard 2019 tietokantamoottoria.

---

asennus hakemisto/root: C:\Program Files\Microsoft SQL Server\

Instance ID: MSSQLSERVER

database C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data userdatabase C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data userdatabase log C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data backup directory C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup

Analysis service Data directory C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Data Log file directory C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Log Temo directory C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Temp Backup directory C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Backup

Asennuksen initialisointitiedosto C:\Program Files\Microsoft SQL Server\150\Setup Bootstrap\Log\20220922_112536\ConfigurationFile.ini

## SQl server- palvelutilit
Tietokantapalvelimen keskitettyä halluintaa varten luotiin seuraavat tunnukset:
| Name	| Type	| Description |
|---|---|---|	
DBagent	| User | Hallinta-agentti		
DBAnalysis |	User | SQL Server Ananlysis Service		
DBintergration | User |	SQL Intergration Servises (SIS)	
DBServer |       User |	SQL server Database engine	
         * Kaikkien palvelutunnusten salasana `Q2werty`.

## Palomuuri
Tietokantapalvelimen paikalliseen palomuuriin on tehty sääntö `SQL server`, joka sallii sisääntulevan liikenteen `TCP`-porttiin `1433`.

---

[palomuuri asetus](https://github.com/RikuLehtonen97/kyberturvallisuus/blob/main/docs/SQL%20palomuuri%20asetus.txt)

## SQL Server protokollat
Palvelimella käytössä seuraavat protokollat:


| Protocol Name | Status |
|---|---|
Shared Memory | Enabled
Named Pipes | Enabled
TCP/IP | Enabled

Managment studio ja muut asiakasohjelmistot käyttävät seuraavia protokollia:

| Name | Order | Enabled |
|---|---|---|
Shared Memory | 1 | Enabled
TCP/IP | 2 | Enabled
Named Pipes | 3 | Enabled

