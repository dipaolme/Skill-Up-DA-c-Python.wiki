Bienvenido a  Skill-Up-DA-c-Python wiki!

# Proyecto de ETL
Se desarrollo un proceso de extracción , transformación y carga utilizando python junto con librerias como airflow, pandas, numpy, la carga se realizo en amazon S3. El proyecto consiste en realizar una consulta sql Postgres sobre una base de datos, acerca del registro de inscripciones en las principales universidad de Argentina lo cual comprende al proceso de extracción. Para el proceso de transformación se normalizaron las columnas, se calcularon edades, se cambiaron a minusculas y se agrego una columna faltante por universidad ya sea location o postalcode, guardando los datos en formato txt. En el proceso de carga, se subieron a un bucket aws S3 la información transformada.

