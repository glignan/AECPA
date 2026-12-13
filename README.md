# AECPA

## Análisis espectral, correlación cruzada y predicción mediante modelos ARIMA

## Descripción general

AECPA es una aplicación para el análisis de series temporales. Este
documento describe, paso a paso, el uso de sus principales herramientas:
análisis espectral, extracción de componentes mediante un filtro pasa
banda Butterworth, correlación de Pearson, correlación cruzada, análisis de
regresión y predicción con modelos ARIMA/SARIMAX.

Las instrucciones se acompañan de capturas de pantalla de la interfaz.
Los nombres de los botones y de los campos se presentan entre comillas
angulares para facilitar su identificación en el programa.

## Recomendaciones generales

-   Compruebe que el archivo de Excel contiene las hojas y columnas
    indicadas antes de iniciar cada procedimiento.
-   Introduzca los nombres de las hojas tal como aparecen en el libro de
    Excel.
-   Verifique los números de columna y la correspondencia entre las
    fechas y los valores de las series.
-   Cuando un procedimiento solicite frecuencias o períodos, respete el
    orden de los picos seleccionados y utilice comas como separadores.
-   Guarde los gráficos y los resultados con nombres que permitan
    identificar claramente la serie y el método aplicado.

La siguiente imagen muestra el menú principal del programa AECPA:
<p align="center">
  <img src="data/01.png" width="50%" height="50%"></img>
</p>
### Análisis espectral: gráfico de la serie temporal original

<p align="center">
  <img src="data/02.png" width="50%" height="50%"></img>
</p>
Se abrirá el Explorador de archivos de Windows. Seleccione el archivo de
Excel que contiene los datos de la serie temporal que desea analizar:
<p align="center">
  <img src="data/03.png" width="50%" height="50%"></img>
</p>
Una vez seleccionado el archivo, indique el nombre de la hoja de Excel
que contiene los datos, el número de la columna que contiene las fechas
y el número de la columna correspondiente a la serie que desea analizar.
A continuación, pulse el botón «Continuar»:
<p align="center">
  <img src="data/04.png" width="50%" height="50%"></img>
</p>
En la siguiente ventana, introduzca el título de la figura y los nombres
de los ejes. Después, pulse «Continuar»:
<p align="center">
  <img src="data/05.png" width="50%" height="50%"></img>
</p>
Se abrirá el Explorador de archivos de Windows para que indique el
nombre y la ubicación con los que desea guardar la figura:
<p align="center">
  <img src="data/06.png" width="50%" height="50%"></img>
</p>
Después de guardar la figura, esta también se mostrará en la pantalla:
<p align="center">
  <img src="data/07.png" width="50%" height="50%"></img>
</p>
### Análisis espectral: cálculo de la densidad espectral

<p align="center">
  <img src="data/08.png" width="50%" height="50%"></img>
</p>
Al seleccionar esta opción, se abrirá el Explorador de archivos de
Windows. Seleccione el archivo que contiene los datos para calcular la
densidad espectral:
<p align="center">
  <img src="data/09.png" width="50%" height="50%"></img>
</p>
Indique el nombre de la hoja de Excel, el número de la columna de fechas
y el número de la columna de la serie que desea analizar. A
continuación, pulse «Continuar»:
<p align="center">
  <img src="data/10.png" width="50%" height="50%"></img>
</p>
En la siguiente ventana, introduzca el título de la figura y los nombres
de los ejes:
<p align="center">
  <img src="data/11.png" width="50%" height="50%"></img>
</p>
Al pulsar «Continuar», se mostrará el gráfico de densidad espectral de
la serie:
<p align="center">
  <img src="data/12.png" width="50%" height="50%"></img>
</p>
El gráfico muestra la densidad espectral de la serie analizada. Al
situar el cursor sobre el gráfico, en la esquina inferior derecha de la
ventana aparecen sus coordenadas (por ejemplo, «x = 0.0347, y = 10.1»).
El valor de «x» representa la frecuencia correspondiente a la posición
del cursor. Desplace el cursor hasta los límites izquierdo y derecho del
pico seleccionado y anote ambas frecuencias. Estos valores se utilizarán
posteriormente para configurar el filtro pasa banda:
<p align="center">
  <img src="data/13.png" width="50%" height="50%"></img>
</p>
### Análisis espectral: filtro pasa banda

Para la extracción de los componentes de la serie temporal se utiliza un filtro pasa banda de tipo **Butterworth**. Este filtro permite seleccionar las componentes comprendidas entre las frecuencias límite especificadas para cada pico del espectro.

<p align="center">
  <img src="data/14.png" width="50%" height="50%"></img>
</p>
Al seleccionar esta opción, se abrirá el Explorador de archivos de
Windows. Seleccione el archivo de datos al que desea aplicar el filtro
pasa banda:
<p align="center">
  <img src="data/15.png" width="50%" height="50%"></img>
</p>
Indique el nombre de la hoja de Excel, el número de la columna de fechas
y el número de la columna de la serie que desea filtrar. Después, pulse
«Continuar»:
<p align="center">
  <img src="data/16.png" width="50%" height="50%"></img>
</p>
En el siguiente paso hay que llenar todas de las casillas para extraer
los componentes determinados de la serie inicial. En el campo
«Cuasiperíodos», introduzca los períodos correspondientes a los picos
seleccionados, separados por comas. En el campo «FLI», introduzca las
frecuencias del límite izquierdo de cada pico, en el mismo orden,
separadas por comas. En el campo «FLS», introduzca las frecuencias del
límite derecho de cada pico, respetando el mismo orden y separándolas
por comas. Al pulsar «Continuar», los componentes extraídos se guardarán
en el archivo de Excel y se mostrará un gráfico con los resultados:\
<p align="center">
  <img src="data/17.png" width="50%" height="50%"></img>
</p>
<p align="center">
  <img src="data/18.png" width="50%" height="50%"></img>
</p>
### Exit

Esta opción cierra el programa.

<p align="center">
  <img src="data/19.png" width="50%" height="50%"></img>
</p>
### Correlación y regresión: correlación de Pearson

<p align="center">
  <img src="data/20.png" width="50%" height="50%"></img>
</p>
Al seleccionar esta opción, se abrirá el Explorador de archivos de
Windows. Seleccione el archivo que contiene las dos series que desea
comparar mediante el coeficiente de correlación de Pearson:
<p align="center">
  <img src="data/21.png" width="50%" height="50%"></img>
</p>
Después de seleccionar el archivo, indique los nombres de las hojas de
Excel que contienen la primera y la segunda serie, así como los números
de las columnas en las que se encuentran los datos:
<p align="center">
  <img src="data/22.png" width="50%" height="50%"></img>
</p>
A continuación, se mostrarán los resultados del cálculo del coeficiente
de correlación de Pearson:
<p align="center">
  <img src="data/23.png" width="50%" height="50%"></img>
</p>
### Correlación y regresión: correlación cruzada

<p align="center">
  <img src="data/24.png" width="50%" height="50%"></img>
</p>
Al seleccionar esta opción, se abrirá el Explorador de archivos de
Windows. Seleccione el archivo que contiene las series para realizar el
análisis de correlación cruzada:
<p align="center">
  <img src="data/25.png" width="50%" height="50%"></img>
</p>
Después de seleccionar el archivo, indique los nombres de las hojas que
contienen la primera y la segunda serie, los números de las columnas
correspondientes y el número de la columna que contiene las fechas:
<p align="center">
  <img src="data/26.png" width="50%" height="50%"></img>
</p>
El programa mostrará los resultados del análisis de correlación cruzada:
<p align="center">
  <img src="data/27.png" width="50%" height="50%"></img>
</p>
### Correlación y regresión: análisis de regresión

<p align="center">
  <img src="data/28.png" width="50%" height="50%"></img>
</p>
Al seleccionar esta opción, se abrirá el Explorador de archivos de
Windows. Seleccione el archivo que contiene los datos para realizar el
análisis de regresión:
<p align="center">
  <img src="data/29.png" width="50%" height="50%"></img>
</p>
Después de seleccionar el archivo, indique el nombre de la hoja de
Excel, el número de la columna de fechas, el número de la columna de la
variable dependiente y la cantidad de variables independientes que
incluirá en el análisis:
<p align="center">
  <img src="data/30.png" width="50%" height="50%"></img>
</p>
Para cada variable independiente, indique el número de la columna en la
que se encuentran sus datos. Cuando haya introducido todas las columnas,
pulse «Continuar»:
<p align="center">
  <img src="data/31.png" width="50%" height="50%"></img>
</p>
<p align="center">
  <img src="data/32.png" width="50%" height="50%"></img>
</p>
En el siguiente paso, pulse «Continuar» para iniciar el procedimiento:
<p align="center">
  <img src="data/33.png" width="50%" height="50%"></img>
</p>
El programa mostrará los resultados del análisis de regresión:
<p align="center">
  <img src="data/34.png" width="50%" height="50%"></img>
</p>
Representación gráfica de los resultados del análisis de regresión:
<p align="center">
  <img src="data/35.png" width="50%" height="50%"></img>
</p>






### Autocorrelación

<p align="center">
  <img src="data/35_1.png" width="50%" height="50%"></img>
</p>
Al seleccionar esta opción, se abrirá el Explorador de archivos de
Windows. Seleccione el archivo que contiene los datos para realizar el
análisis de autocorrelación:
<p align="center">
  <img src="data/35_2.png" width="50%" height="50%"></img>
</p>
Después de seleccionar el archivo, indique el nombre de la hoja de
Excel, el número de la columna de la variable para en el análisis:
<p align="center">
  <img src="data/35_3.png" width="50%" height="50%"></img>
</p>
El programa mostrará el grafico de autocorrelación:
<p align="center">
  <img src="data/35_4.png" width="50%" height="50%"></img>
</p>
Resumen de los resultados del análisis de autocorrelación:
<p align="center">
  <img src="data/35_5.png" width="50%" height="50%"></img>
</p>


### Exit

Esta opción cierra el programa.

<p align="center">
  <img src="data/36.png" width="50%" height="50%"></img>
</p>
### Predicción: estimación de los parámetros del modelo ARIMA

<p align="center">
  <img src="data/37.png" width="50%" height="50%"></img>
</p>
Al seleccionar esta opción, se abrirá el Explorador de archivos de
Windows. Seleccione el archivo de datos que se utilizará para estimar
los parámetros del modelo ARIMA:
<p align="center">
  <img src="data/38.png" width="50%" height="50%"></img>
</p>
Indique el nombre de la hoja de Excel que contiene la variable, la fecha
de inicio de la serie, el nombre de la columna correspondiente y los
parámetros de búsqueda del modelo ARIMA. Para obtener información sobre
estos parámetros, consulte la [documentación de
`auto_arima`](https://alkaline-ml.com/pmdarima/modules/generated/pmdarima.arima.auto_arima.html):
<p align="center">
  <img src="data/39.png" width="50%" height="50%"></img>
</p>
<p align="center">
  <img src="data/39_1.png" width="50%" height="50%"></img>
</p>
Una vez estimados los parámetros, el programa mostrará los resultados
del modelo. Anote la especificación obtenida para utilizarla en los
procedimientos posteriores. Por ejemplo:
`SARIMAX(2, 0, 3)x(2, 1, 0, 12)`.
<p align="center">
  <img src="data/40.png" width="50%" height="50%"></img>
</p>
### Predicción: evaluación del modelo ARIMA (Test ARIMA)

<p align="center">
  <img src="data/41.png" width="50%" height="50%"></img>
</p>
Al seleccionar esta opción, se abrirá el Explorador de archivos de
Windows. Seleccione el mismo archivo de datos que utilizó para estimar
los parámetros del modelo ARIMA. Esta opción permite examinar los
resultados de la evaluación del modelo (Test ARIMA):
<p align="center">
  <img src="data/42.png" width="50%" height="50%"></img>
</p>
Seleccione la serie para la que se estimaron los parámetros del modelo
ARIMA. El programa mostrará los resultados correspondientes al modelo
SARIMAX:
<p align="center">
  <img src="data/43.png" width="50%" height="50%"></img>
</p>
Se mostrarán los resultados del modelo SARIMAX:
<p align="center">
  <img src="data/44.png" width="50%" height="50%"></img>
</p>
Representación gráfica de los resultados del modelo SARIMAX:
<p align="center">
  <img src="data/45.png" width="50%" height="50%"></img>
</p>
### Predicción: generación del pronóstico

<p align="center">
  <img src="data/46.png" width="50%" height="50%"></img>
</p>
Indique el horizonte del pronóstico, expresado en meses, y escriba el
título de la figura y los nombres de los ejes:
<p align="center">
  <img src="data/47.png" width="50%" height="50%"></img>
</p>
La siguiente figura muestra un ejemplo de pronóstico de la serie
original para un horizonte de 36 meses:
<p align="center">
  <img src="data/48.png" width="50%" height="50%"></img>
</p>
### Predicción: representación gráfica de las series

<p align="center">
  <img src="data/49.png" width="50%" height="50%"></img>
</p>
Al seleccionar esta opción, se abrirá el Explorador de archivos de
Windows. Seleccione el archivo de Excel que contiene la serie original,
sus componentes y los resultados del pronóstico. El programa utilizará
estos datos para elaborar el gráfico:
<p align="center">
  <img src="data/50.png" width="50%" height="50%"></img>
</p>
Indique cuántas hojas de Excel desea utilizar:
<p align="center">
  <img src="data/51.png" width="50%" height="50%"></img>
</p>
Seleccione el nombre de la hoja de Excel:
<p align="center">
  <img src="data/51_1.png" width="50%" height="50%"></img>
</p>
Indique cuántas series de datos se utilizarán de la hoja seleccionada:
<p align="center">
  <img src="data/51_2.png" width="50%" height="50%"></img>
</p>
Indique el número de la columna que contiene las fechas:
<p align="center">
  <img src="data/51_3.png" width="50%" height="50%"></img>
</p>
Indique el número de la columna correspondiente a la primera serie de la
hoja seleccionada:
<p align="center">
  <img src="data/51_4.png" width="50%" height="50%"></img>
</p>
Indique el número de la columna correspondiente a la segunda serie de la
hoja seleccionada:
<p align="center">
  <img src="data/51_5.png" width="50%" height="50%"></img>
</p>
Repita este procedimiento para las demás series, según la cantidad
indicada.

Indique el nombre con el que desea guardar el gráfico:
<p align="center">
  <img src="data/52.png" width="50%" height="50%"></img>
</p>
Revise y confirme la configuración de los datos seleccionados para
elaborar el gráfico:
<p align="center">
  <img src="data/52_1.png" width="50%" height="50%"></img>
</p>
El programa mostrará un mensaje para confirmar que la configuración se
ha completado correctamente:
<p align="center">
  <img src="data/52_2.png" width="50%" height="50%"></img>
</p>
<p align="center">
  <img src="data/53.png" width="50%" height="50%"></img>
</p>
### Predicción: salir

<p align="center">
  <img src="data/54.png" width="50%" height="50%"></img>
</p>
### Ayuda: abrir la página de ayuda

Esta opción abre la página de ayuda del proyecto en GitHub:
<p align="center">
  <img src="data/54_2.png" width="50%" height="50%"></img>
</p>
<p align="center">
  <img src="data/55.png" width="50%" height="50%"></img>
</p>
### Ayuda: información sobre el programa

<p align="center">
  <img src="data/60.png" width="50%" height="50%"></img>
</p>
### Ayuda: salir

Esta opción cierra el programa.

<p align="center">
  <img src="data/63.png" width="50%" height="50%"></img>
</p>
<p align="center">
  <img src="data/63_1.png" width="50%" height="50%"></img>
</p>
