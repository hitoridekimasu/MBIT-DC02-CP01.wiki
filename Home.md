Welcome to the MBIT-DC02-CP01 wiki!

- Antecedentes

Los antecedentes descritos en el enunciado del caso práctico que debemos tomar como hipótesis son los siguientes:
•	Debemos obtener un repositorio de términos para poder traducir a diferentes idiomas.
•	Disponemos de unos diccionarios de inglés a diferentes idiomas.
•	Cada fichero contiene términos y su traducción a un determinado idioma, separados por un tabulador.
•	Para evitar complejidad: No nos importa si todos los términos figuran en todos los idiomas. Tampoco si un término tiene varias acepciones en un mismo idioma.

A continuación se describen los procesos seguidos para dar con el resultado al caso práctic.

- Preprocesado de datos

Descargo todos los diccionarios en una carpeta local: /Users/hitoridekimasu/Documents/MasterBD/DC02-Hadoop_y_Distribuciones_Cloudera/Caso practico/diccionarios

Concateno todos los diccionarios en un archivo: 

cat *.txt > ./diccionarios.dat
 
- Modificación de mapper

Modificación de mapper para eliminar las líneas que empiezan por # y los textos entre corchetes y paréntesis:
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import sys
import re

# input comes from STDIN (standard input)
terms=''
for line in sys.stdin:
    # Limpiamos espacios, buscamos el tabulador y separamos en 2 elementos (tupla)
    if (not re.search('^#',line)):
        line=re.sub('\[.*?]','',line)
        line=re.sub('\(.*?\)','',line)
        terms = line.strip().split('\t')
        # Volcamos la salida por consola
        print '\t'.join(terms)

Prueba en local

cat diccionarios.dat | python2 mapper.py | sort

Da problemas el sort al comparar líneas:

sort: string comparison failed: Illegal byte sequence
sort: Set LC_ALL='C' to work around the problem.
sort: The strings compared were `weekday\td\355a de la semana' and `weekend\tfin de semana'. 

Aplicamos LC_ALL=’C’:

cat diccionarios.dat | python2 mapper.py | LC_ALL='C' sort

Funciona correctamente

- Aplicamos el reducer: 

cat diccionarios.dat | python2 mapper.py | LC_ALL='C' sort | python2 reducer.py > resultado.txt

Funcionamiento correcto

cat diccionarios.dat | python2 mapper.py | LC_ALL='C' sort | python2 reducer.py | grep house

house	CASA|CASITA|Haus|Rente|Unterkunft|casa|casa|casa|das Haus|la casa|maison

El resultado no está ordenado por idioma, incluso, varias traducciones del mismo idioma aparecen desordenadas porque están en mayúscula y minúscula y el comando sort ordena por encima las que están en mayúscula.

cat diccionarios.dat | python2 mapper.py | LC_ALL='C' sort | grep house


house	CASA
house	CASITA
house	Haus
house	Rente
house	Unterkunft
house	casa
house	casa
house	casa
house	das Haus
house	la casa
house	maison

Vamos a modificar el mapper y el reducer pasar todo a minúsculas y para a evitar que en el resultado aparezcan palabras repetidas.

- Mapper: pasamos todo a minúsculas (lower)

#!/usr/bin/env python
# -*- coding: utf-8 -*-
import sys
import re

# input comes from STDIN (standard input)
terms=''
for line in sys.stdin:

    if (not re.search('^#',line)):
        # print 'orig: '+line
        line=re.sub('\[.*?]','',line)
        line=re.sub('\(.*?\)','',line)
        terms = line.strip().split('\t')
        if len(terms)>1:
            terms[1]=terms[1].lower()
        # Volcamos la salida por consola
        print '\t'.join(terms)

- Reducer: saltamos las palabras que ya están en la traducción repetidos

#!/usr/bin/env python
from operator import itemgetter
import sys
import re

current_word = None
word = None
trad_complete = None
# input comes from STDIN
for line in sys.stdin:
    # remove leading and trailing whitespace
    line = line.strip().split('\t')

    # parse the input we got from mapper.py
    word = line[0]
    try:
       trad = line[1]
    except:
       trad = ''
       pass
    if current_word == word:
        if trad_complete.find(trad)<0:
            trad_complete = trad_complete + "|" + trad
    else:
        if current_word:
            print '%s\t%s' % (current_word, trad_complete)
        trad_complete = trad
        current_word = word

# do not forget to output the last word if needed!
if current_word == word:
    print '%s\t%s' % (current_word, trad_complete)

Resultado:

house	casa|casita|das haus|la casa|maison|rente|unterkunft

Una vez probado en local, lo vamos a ejecutar en Hadoop.
 
- Levantamos Cluster


Subimos archivos
Subimos los scripts y los diccionarios concatenados. 
 
Creamos la carpeta de salida de resultados MapReduce.

Comando Hadoop - MapReduce
Ejecutamos el siguiente comando.

hadoop jar /usr/lib/hadoop-mapreduce/hadoop-streaming.jar \
-files mapper.py,reducer.py \
-mapper mapper.py \
-reducer reducer.py \
-input /tmp/diccionarios.dat \
-output /tmp/resultado

Al haber utilizado 6 tareas de Reduce, tenemos que combinar los resultados de salida.

hadoop fs -getmerge /tmp/resultado/ ./resultado/

Resultado: 

house	casa|casita|la casa|haus|das haus|rente|unterkunft|maison

El resultado es correcto, pero las partes de cada reducer no se han unido ordenadamente. Vamos a intentar utilizar un único reducer para que la salida esté ordenada.

- Comando Hadoop para el uso de un único reducer

hadoop jar /usr/lib/hadoop-mapreduce/hadoop-streaming.jar \
-D mapred.reduce.tasks=1 \
-files mapper.py,reducer.py \
-mapper mapper.py \
-reducer reducer.py \
-input /tmp/diccionarios.dat \
-output /tmp/salida

hadoop fs -getmerge /tmp/salida/ ./salida.txt

- Resultado final

cat salida.txt | grep house

house	casita|casa|la casa|maison|rente|das haus|unterkunft

