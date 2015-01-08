#Scripts de prueba para scrapeo de páginas deportivas.
Para ralizar el scrapeo hemos utilizado la herramienta [Beautiful Soup](http://www.crummy.com/software/BeautifulSoup/bs4/doc/#). 

**Beautiful Soup** es una libreria de python para explorar datos de archivos HTML y XML. Esta herramienta construye el árbol de etiquetas de la página HTML de tal manera que podemos extraer la información deseada de manera rápida y eficaz.

También hemos utilizado el modulo **csv** de python para crear archivos csv (ya que este es un formato sencillo para importar y exportar datos, en nuestro caso para crear tablas y gráficos en wordpress).

A continuación se muestran los tres script de prueba y sus correspondientes ficheros "csv" generados que hemos realizado:

### Script 1
~~~
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import requests
from bs4 import BeautifulSoup
import csv
c = csv.writer(open("clasificacion.csv", "wb"))

url = "http://www.marca.com/futbol/primera/clasificacion.html?cid=MENUDES3601&s_kw=futbol_liga-bbva_clasificacion"
r = requests.get(url)
soup = BeautifulSoup(r.content)


c.writerow(["Posicion","Equipo","P.J.","P.G.","P.E.","P.P.","G.F.","G.C.","Ptos"])

listas = []

table = soup.find("table")
for row in table.findAll("tr"):
	celdas = row.findAll("td")
	fila = []
	celdas2 = celdas[:9]
	for celda in celdas2:
		dato = celda.string
		fila.append(dato)
	listas.append(fila)



listas = listas[2:]
for equipo in listas:
	l = []
	for col in equipo:
		l.append(col.encode('utf8'))
	c.writerow(l)
~~~~

Salida del fichero csv generado:
~~~~
Posicion,Equipo,P.J.,P.G.,P.E.,P.P.,G.F.,G.C.,Ptos
1,R. Madrid,15,13,0,2,55,13,39
2,Barcelona,16,12,2,2,41,7,38
3,Atlético,16,11,2,3,31,14,35
4,Valencia,16,9,4,3,29,13,31
5,Villarreal,16,9,3,4,27,14,30
6,Sevilla,15,9,3,3,25,17,30
7,Málaga,16,9,3,4,20,15,30
8,Celta,16,5,5,6,17,18,20
9,Eibar,16,5,5,6,19,22,20
10,Espanyol,16,5,5,6,20,24,20
11,Athletic,16,5,4,7,14,20,19
12,Getafe,16,4,5,7,12,20,17
13,Rayo,16,5,2,9,17,31,17
14,R. Sociedad,16,3,6,7,17,22,15
15,Levante,16,3,6,7,12,30,15
16,Almería,16,3,4,9,13,24,13
17,Deportivo,16,3,4,9,13,27,13
18,Granada,16,2,7,7,10,26,13
19,Córdoba,16,1,8,7,11,27,11
20,Elche,16,2,4,10,13,32,10
~~~~