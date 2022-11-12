Bienvenido a  Skill-Up-DA-c-Python wiki!

# Proyecto de ETL
Se desarrollo un proceso de extracción , transformación y carga utilizando python junto con librerias como airflow, pandas, numpy, la carga se realizo en amazon S3. El proyecto consiste en realizar una consulta sql Postgres sobre una base de datos, acerca del registro de inscripciones en las principales universidad de Argentina lo cual comprende al proceso de extracción. Para el proceso de transformación se normalizaron las columnas, se calcularon edades, se cambiaron a minusculas y se agrego una columna faltante por universidad ya sea location o postalcode, guardando los datos en formato txt. En el proceso de carga, se subieron a un bucket aws S3 la información transformada.



## Logging
Se opto entre:

- sin archivo de configuracion, seteando logger, formatter, handler de manera "manual", dentro del mismo dag
- con archivo de configuracion

## Sistema de archivo
se opto entre:

- guardar los archivos generedos en las carpetas que proveia astro por default (include, tests, dags, etc)
- montar nuevos volumenes costumizados 

## Transformacion

- columna Age : cond de filtrado **> 18**. Como muchos datos no cumplian con el criterio de filtrado, cada grupo tomo la decision de manera personal de como imputar dichos datos (mediana, media, numero fijo, numeros randomizados entre ciertas edades, etc)   

- output txt : **sep ='\t'**

## Dags dinamicos 
se opto entre:

- dags factory + yaml
- genrator.py + template.jinja2 + yaml
