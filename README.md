# Trabajo-APAIT-Grupo-L

Nuestro grupo ha unificado todas las funciones y cálculos en un mismo script (TrabajoGEE.js).

El script está dividido en secciones enumeradas, dependiendo de la parte del código:

1. Máscara de nubes y cálculo de imágenes PRE y POST
2. Cálculo de índices NBR pre y NBR post
3. Diferencia de NBRs (dNBR)
4. Cálculo de puntos para el gráfico de serie temporal
5. Gráfico de serie temporal
6. Gráfico al hacer click en un punto
7. Composite SWIR
8. Histograma de dNBR
9. Cálculo del umbral de Otsu
10. Capas de quemado según Otsu y bibliografía, y cálculo de las superficies quemadas según estos umbrales
11. Clases de severidad y gráfico de severidad
12. Leyenda de severidad
13. Máscara bruta y sus ha
14. Filtro de Moda 3x3 y sus ha
15. Eliminar grupos pequeños y sus ha
16. Máscaras auxiliares (cobertura suelo, clases que pueden arder, coberturas descartadas , sombreado y pendiente)
17. Gráfica de ha de los puntos 13, 14, 15 y 16, y ha finales
18. Área media de un pixel
19. Superficie afectada para escala 20, 60 y 200m
20. Función de superficie por clase
21. Gráfica de ha por clase de severidad
22. Gráfica de ha por cobertura de suelo
23. Hectáreas afectadas por provincia
24. Cálculo de celdas y gráfica de celdas según ha afectadas
25. Exportación de tablas a Drive
26. Puntos de validación
27. Aciertos y errores de puntos
28. Matriz de confusión y métricas (exactitud global, kappa, exactitud del productor y del usuario por clase)
29. Producto de referencia, en nuestro caso EFFIS, con capa del perímetro EFFIS, la referencia EFFIS y el acuerdo. Cálculo de ha según EFFIS
30. Cálculo de la superficie quemada en la zona protegida de San Juan de la Peña


## Assets

Usamos dos assets, los dos zips en el repositorio:
- **rednat_enp.shp.zip** es la zona protegida de San Juan de la Peña, solo que dentro del zip están todas las zonas protegidas de Aragón. En el código aplicamos un filtro para sacar la que queremos.
  Para que funcione, en la **línea 13** (sin contar los imports de los puntos afectados, según el código que aparece en el github es la **línea 655**), en el path, hay que añadir el respectivo path tras crear el asset según el zip. En nuestro código está con nuestro path.
- **zona_quemada.zip** es la zona afectada según la referencia EFFIS, hay que hacer lo mismo que antes pero en la **línea 445** (sin contar los imports, según el código que aparece en el github es la **línea 1087**)

