#Scripts de prueba para scrapeo de páginas deportivas.
Para ralizar el scrapeo hemos utilizado la herramienta [Beautiful Soup](http://www.crummy.com/software/BeautifulSoup/bs4/doc/#). 

**Beautiful Soup** es una libreria de python para explorar datos de archivos HTML y XML. Esta herramienta construye el árbol de etiquetas de la página HTML de tal manera que podemos extraer la información deseada de manera rápida y eficaz.

También hemos utilizado el modulo **csv** de python para crear archivos csv (ya que este es un formato sencillo para importar y exportar datos, en nuestro caso para crear tablas y gráficos en wordpress).

A continuación se muestran los tres script de prueba y sus correspondientes ficheros "csv" generados que hemos realizado:

### Script 1
Este script scrapea de la página http://www.marca.com/futbol/primera/clasificacion.html?cid=MENUDES3601&s_kw=futbol_liga-bbva_clasificacion la clasificación de primera división.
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

### Script 2

Este script scrapea de la página http://www.resultados-futbol.com/estadisticas/Granada los goleadores del Granada C.F
~~~
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import requests
from bs4 import BeautifulSoup
import csv
c = csv.writer(open("goleadores.csv", "wb"))

url = "http://www.resultados-futbol.com/estadisticas/Granada"
r = requests.get(url)
soup = BeautifulSoup(r.content)


table = soup.find("div","tipo goles cards3")
titulo = table.find("div","tit")

cabecera = []
cabecera.append(titulo.string.encode('utf8'))
cabecera.append("Goles")
c.writerow(cabecera)

items = table.findAll("div", "eitem")
for item in items:
	fila = []
	a=item.find("span","jug")
	nombrejudador = a.find("a")
	fila.append(nombrejudador.string.encode('utf8'))
	num_goles=item.find("span", "num")
	fila.append(num_goles.string.encode('utf8'))
	c.writerow(fila)
~~~
Salida del fichero csv generado:
~~~
GOLEADORES,Goles
Y. El-Arabi,3
J. Córdoba,2
A. Nyom,1
Success,1
J. Babin,1
Fran Rico,1
R. Rochina,1
~~~

### Script 3
Este script scrapea algunas estadísticas de los jugadores del granada cf b de la página: http://www.resultados-futbol.com/Granada-B
~~~
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import requests
from bs4 import BeautifulSoup
import csv
c = csv.writer(open("plantillagranadab.csv", "wb"))

url = "http://www.resultados-futbol.com/Granada-B"
r = requests.get(url)
soup = BeautifulSoup(r.content)

table = soup.find("table","sdata_table")

cabecera = ["Jugador","Goles","Tarjetas Rojas","Tarjetas Amarillas"]
c.writerow(cabecera)
tbody = table.find("tbody")


trs = tbody.findAll("tr",itemprop="employee")
for tr in trs:
	lista = []
	nombre = tr.find("span",itemprop="name")
	lista.append(nombre.string.encode('utf8'))

	datos = tr.findAll("td","dat")
	datos2 = datos[2:]
	
	for i in datos2:
		lista.append(i.string.encode('utf8'))
	c.writerow(lista)
~~~
Salida del fichero csv generado:
~~~
Jugador,Goles,Tarjetas Rojas,Tarjetas Amarillas
Dimitrievski,-,-,3
Cristian,-,1,-
C. Alaminos,-,-,-
Álex Carmona,-,1,5
Fran Morante,-,-,9
Djalo M.,-,-,4
Medina,-,-,2
Luis Lozano,-,-,-
S. Marreh,-,1,4
G. Corozo,-,1,3
Sergio Martín,-,-,2
R. Boateng,2,-,5
C. Bravo,7,2,7
Adolfo Olmedo,-,-,-
K. Mercado,-,2,3
Nico,-,-,1
C. Aboagye,1,-,1
Sergio Peña,-,-,2
Uche,1,2,5
Valbert Robert,-,-,-
Luizinho,-,-,-
Cuero,8,-,-
D. Machís,2,-,1
Jafar,1,-,-
Canillas,-,-,-
M. Ramírez,-,-,-
Success,-,-,1
~~~ 