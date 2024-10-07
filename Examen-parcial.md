<h1 align="center">Integrantes</h1><h2 align="center"> Daniela Cortés Méndez <br> Fergio Andrés González Roa <br> Kareen Alejandra Latorre Martínez</h2>

## Contexto
Se plantea como escenario que AgroSurcos S.A. está comprometida con la optimización de su proceso de riego por surcos para enfrentar los desafíos actuales de sequía y políticas de sostenibilidad. Actualmente manejan este proceso completamente manual usando compuertas de exclusa y dependen de la observación y percepción de los niveles de agua por parte de los operarios por lo que se busca mejorar la eficiencia en el uso del agua y reducir el consumo diario en un 20% a través de la automatización del sistema de riego con un controlador lógico programable (PLC) y una interfaz hombre-máquina (HMI) para controlar de manera automática las compuertas, además de monitorear los niveles de agua en los surcos.

El objetivo de este proyecto es reducir el consumo de agua en un 20% mediante el diseño e implementación de un sistema de control automatizado que utiliza sensores para detectar los niveles de agua tanto en el río frío como en los surcos, junto con actuadores para abrir y cerrar las compuertas de manera eficiente teniendo en cuenta las condiciones del río.

## Definición de entradas y salidas
Para comenzar definimos un conjunto de entradas y salidas, y utilizamos álgebra booleana para garantizar que la lógica siga las condiciones dadas:

### Entradas:
* Botón de encendido (I1): Activa el proceso de riego, permitiendo que las compuertas se abran y el sistema funcione.

* Botón de apagado (P1): Desactiva el proceso de riego, cerrando las compuertas y deteniendo el flujo de agua.

* Sensor de nivel en el río Frío (R1): Verifica si el nivel de agua en el Río Frío es igual o superior a 80 cm, una condición necesaria para abrir las compuertas.

* Sensor de nivel del surco 1 (S1): Detecta cuando el nivel de agua en el surco 1 alcanza los 15 cm, indicando que está lleno.

* Sensor de nivel del surco 2 (S2): Detecta cuando el nivel de agua en el surco 2 alcanza los 15 cm, señalando que ha alcanzado el nivel adecuado.

* Sensor de nivel del surco 3 (S3): Detecta cuando el nivel de agua en el surco 3 ha llegado a los 15 cm, lo que indica que está lleno.

* Contador de sensores (C1): Lleva el control de cuántos sensores de nivel están activados, señalando que todos los surcos están llenos.

* Contador de litros de la compuerta 1 (C2): Registra la cantidad de agua que ha pasado por la compuerta 1 durante el proceso de riego.

* Contador de litros de la compuerta 2 (C3): Registra la cantidad de agua que ha pasado por la compuerta 2, asegurando que no se exceda el límite.

### Salidas: 

* Apertura de compuertas (A1): Activa el mecanismo que permite la apertura de las compuertas, iniciando el flujo de agua.

* Cierre de compuertas (A2): Activa el mecanismo que cierra las compuertas, deteniendo el paso de agua una vez cumplidas las condiciones de riego.

* Indicador de nivel en el surco 1 (L1): Enciende una luz cuando el surco 1 ha alcanzado el nivel adecuado de agua.

* Indicador de nivel en el surco 2 (L2): Enciende una luz que señala que el surco 2 ha alcanzado el nivel adecuado de agua.

* Indicador de nivel en el surco 3 (L3): Enciende una luz cuando el surco 3 ha alcanzado el nivel de agua necesario.

* Luz de encendido (L4): Indica que el sistema de riego está activo, proporcionando una señal visual de que el proceso está en marcha.

* Luz de apagado (L5): Indica que el sistema de riego está inactivo y que las compuertas están cerradas.

* Relay interno de encendido/apagado (ON): Controla el estado del sistema, activando o desactivando el riego según corresponda.

* Relay interno de temporización (IR2): Maneja los temporizadores del sistema, permitiendo que el riego se ejecute durante un tiempo controlado.

## Lógica del sistema

El diseño se basa en la activación de las compuertas mediante una serie de condiciones lógicas, combinadas con la activación de los sensores y temporizadores. Determinamos que el sistema debe cumplir con que:

* La apertura de las compuertas ocurre solo si el nivel de agua en el río frío (R1) es suficiente y el proceso se inicia con el botón de encendido (I1). 
* Los sensores en cada surco (S1, S2, S3) determinan si el nivel de agua en los surcos ha alcanzado los 15 cm, y en ese momento las compuertas se cierran automáticamente. 
* El sistema está equipado con luces indicadoras (L1, L2, L3) para mostrar el estado de cada surco y una interfaz visual en la HMI para el monitoreo en tiempo real.

Primero utilizamos un latch para almacenar el estado de encendido (ON) o apagado (OFF). Esto se controla a través del botón de encendido I1 y el botón de apagado P1, nuestra variable ON se mantiene activa hasta que se presiona el botón de apagado y su estado es crucial para el control del sistema.

El relay interno IR1 que se utiliza para controlar diferentes secciones del sistema. Empleamos contactos negados en combinación con este relay para gestionar las condiciones iniciales de llenado de los surcos, si IR1 está activo y se cumplen las condiciones, se enciende la variable ON.

El contador C1 monitorea los sensores de nivel en cada surco, y si todos los surcos están llenos, es decir, si S1, S2, y S3 detectan niveles adecuados de agua, C1 se activará.


Por lo cual las salidas lógicas serían:

**Abrir compuertas**

<div align="center">
    <img src="https://github.com/user-attachments/assets/cb256d08-57b1-4b21-8325-164e4d3a39ef" alt="Circuito lógico para 1" width="300"/>
     <p align="center"><strong>Figura 2. Circuito lógico para A1</strong></p>
</div>

**Cerrar compuertas**

<div align="center">
    <img src="https://github.com/user-attachments/assets/dd74b074-02a6-4252-b3ee-76931a8d219b" alt="Circuito lógico para L2" width="300"/>
     <p align="center"><strong>Figura 2. Circuito lógico para A2</strong></p>
</div>

Los leds L1-L3 corresponden a los niveles de los surcos se encenderán cuando el sistema esté ON y el nivel de agua en su surco haya alcanzado los 15 cm.

**Luz surco 1**

<div align="center">
    <img src="https://github.com/user-attachments/assets/6c893ef0-5e2c-4a50-bf13-ee181c09a4c3" alt="Circuito lógico para L1" width="300"/>
     <p align="center"><strong>Figura 4. Circuito lógico para L1</strong></p>
</div>

**Luz surco 2**

<div align="center">
    <img src="https://github.com/user-attachments/assets/b232614a-1ac5-448c-ba67-39c637498ace" alt="Circuito lógico para L2" width="300"/>
     <p align="center"><strong>Figura 5. Circuito lógico para L2</strong></p>
</div>

**Luz surco 3**

<div align="center">
    <img src="https://github.com/user-attachments/assets/1d4e5f30-6a4d-41af-947f-26c35189bc77" alt="Circuito lógico para L3" width="300"/>
     <p align="center"><strong>Figura 6. Circuito lógico para L3</strong></p>
</div>

**Luz de encendido**

<div align="center">
    <img src="https://github.com/user-attachments/assets/be425826-560e-45ff-b047-42fa7ae78bde" alt="Circuito lógico para L4" width="300"/>
     <p align="center"><strong>Figura 7. Circuito lógico para L4</strong></p>
</div>

La variable ON activará un led que indica el estado de encendido del sistema permitiendo al usuario saber que el sistema está activo.

**Luz de apagado**

<div align="center">
    <img src="https://github.com/user-attachments/assets/5caf88be-f328-4cbd-ada7-37f4575d1efb" alt="Circuito lógico para L5" width="300"/>
     <p align="center"><strong>Figura 8. Circuito lógico para L5</strong></p>
</div>

Este led por su parte indica que el sistema está apagado (L5) se activará cuando ON esté desactivado.

