# Desafío - Consultas Agrupadas

**Desafío Latam** · Estudiante: Camilo Sánchez

Video: [Ver en YouTube]([PEGA_AQUI_EL_LINK_DEL_VIDEO](https://youtu.be/H1Esm0lDhEw))

## Descripción

Una academia de inglés recibe inscripciones por su Blog y su Página web. A partir de la tabla `INSCRITOS` se responden 10 preguntas usando consultas agrupadas en PostgreSQL.

## Requerimientos

1. Cantidad de registros (`COUNT`)
2. Total de inscritos (`SUM`)
3. Registros de mayor antigüedad (subconsulta con `MIN`)
4. Inscritos por día (`GROUP BY fecha`)
5. Inscritos por fuente (`GROUP BY fuente`)
6. Día con más inscritos y cuántos fueron
7. Día con más inscritos por el Blog
8. Promedio de inscritos por día (`AVG`)
9. Días con más de 50 inscritos (`HAVING`)
10. Promedio por día desde el tercer día

## Archivos

- `desafio-consultas-agrupadas.sql`: creación de la tabla, datos y las 10 consultas comentadas.

## Cómo ejecutarlo

Desde SQL Shell (psql), después de ingresar con el usuario `postgres`, pegar las instrucciones del archivo en orden.

Hecho con PostgreSQL 18 en Windows.
