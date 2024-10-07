<h1 align="center">Integrantes</h1><h2 align="center"> Daniela Cortés Méndez <br> Fergio Andrés González Roa <br> Kareen Alejandra Latorre Martínez</h2>

## Contexto
Se plantea como escenario que AgroSurcos S.A. está comprometida con la optimización de su proceso de riego por surcos para enfrentar los desafíos actuales de sequía y políticas de sostenibilidad. Actualmente manejan este proceso completamente manual usando compuertas de exclusa y dependen de la observación y percepción de los niveles de agua por parte de los operarios por lo que se busca mejorar la eficiencia en el uso del agua y reducir el consumo diario en un 20% a través de la automatización del sistema de riego con un controlador lógico programable (PLC) y una interfaz hombre-máquina (HMI) para controlar de manera automática las compuertas, además de monitorear los niveles de agua en los surcos.

El objetivo de este proyecto es reducir el consumo de agua en un 20% mediante el diseño e implementación de un sistema de control automatizado que utiliza sensores para detectar los niveles de agua tanto en el río frío como en los surcos, junto con actuadores para abrir y cerrar las compuertas de manera eficiente teniendo en cuenta las condiciones del río.

## Definición de entradas y salidas
Para comenzar definimos un conjunto de entradas y salidas, y utilizamos álgebra booleana para garantizar que la lógica siga las condiciones dadas:

### Entradas:
* Botón encendido (I1): Inicia el proceso de riego.

* Botón apagado (P1): Finaliza el proceso de riego.

* Sensor río frío (R1): Detecta si el nivel de agua en el Río Frío es mayor o igual a 80 cm para permitir la apertura de las compuertas.

* Sensor surco 1 (S1): Detecta si el nivel de agua en el surco 1 ha alcanzado 15 cm.

* Sensor surco 2 (S2): Detecta si el nivel de agua en el surco 2 ha alcanzado 15 cm.

* Sensor surco 3 (S3): Detecta si el nivel de agua en el surco 3 ha alcanzado 15 cm.

* Contador sensores (C1): Lleva el control de los sensores activados.

* Contador litros puerta 1 (C2): Cuenta la cantidad de agua que ha pasado por la compuerta 1.

* Contador litros puerta 2 (C3): Cuenta la cantidad de agua que ha pasado por la compuerta 2.

### Salidas:

* Abrir compuertas (A1): Activa el mecanismo para abrir las compuertas y permitir el flujo de agua.

* Cerrar compuertas (A2): Activa el mecanismo para cerrar las compuertas y detener el flujo de agua.

* Luz surco 1 (L1): Indica que el surco 1 ha alcanzado el nivel adecuado de agua.

* Luz surco 2 (L2): Indica que el surco 2 ha alcanzado el nivel adecuado de agua.

* Luz surco 3 (L3): Indica que el surco 3 ha alcanzado el nivel adecuado de agua.

* Luz encendido (L4): Indica que el proceso de riego está activo.

* Luz apagado (L5): Indica que el proceso de riego está inactivo.

* Relay interno de on/off (IR1): Controla el estado del sistema (encendido o apagado).

* Relay interno de temporización (IR2): Controla los temporizadores para gestionar el tiempo de riego.

## Lógica del sistema

El diseño se basa en la activación de las compuertas mediante una serie de condiciones lógicas, combinadas con la activación de los sensores y temporizadores. Determinamos que el sistema debe cumplir con que:

* La apertura de las compuertas ocurre solo si el nivel de agua en el río frío (R1) es suficiente y el proceso se inicia con el botón de encendido (I1). 
* Los sensores en cada surco (S1, S2, S3) determinan si el nivel de agua en los surcos ha alcanzado los 15 cm, y en ese momento las compuertas se cierran automáticamente. 
* El sistema está equipado con luces indicadoras (L1, L2, L3) para mostrar el estado de cada surco y una interfaz visual en la HMI para el monitoreo en tiempo real.

Por lo cual las salidas lógicas serían:

**Abrir compuertas**

<div align="center">
    <img src="https://github.com/user-attachments/assets/6b684e95-4664-40ae-9e69-6dbfcddbecc7" alt="Circuito lógico para 1" width="300"/>
     <p align="center"><strong>Figura 2. Circuito lógico para A1</strong></p>
</div>

**Cerrar compuertas**

<div align="center">
    <img src="https://github.com/user-attachments/assets/96667a03-efe0-49c4-928c-44be85374065" alt="Circuito lógico para 1" width="300"/>
     <p align="center"><strong>Figura 2. Circuito lógico para A1</strong></p>
</div>

**Luz surco 1**

<div align="center">
    <img src="https://github.com/user-attachments/assets/6b6c17de-0596-4091-b81f-728e99e6ed9c" alt="Circuito lógico para L1" width="300"/>
     <p align="center"><strong>Figura 4. Circuito lógico para L1</strong></p>
</div>

**Luz surco 2**

<div align="center">
    <img src="https://github.com/user-attachments/assets/96c6106f-d58a-4fa2-b19f-1bfa9d82237a" alt="Circuito lógico para L2" width="300"/>
     <p align="center"><strong>Figura 5. Circuito lógico para L2</strong></p>
</div>

**Luz surco 3**

<div align="center">
    <img src="https://github.com/user-attachments/assets/4ccebbd6-01df-43b7-ae96-8cf5336c86fa" alt="Circuito lógico para L3" width="300"/>
     <p align="center"><strong>Figura 6. Circuito lógico para L3</strong></p>
</div>

**Luz de encendido**

<div align="center">
    <img src="https://github.com/user-attachments/assets/c100941b-1a6d-4324-8c79-94fd38861403" alt="Circuito lógico para L4" width="300"/>
     <p align="center"><strong>Figura 7. Circuito lógico para L4</strong></p>
</div>


**Luz de apagado**

<div align="center">
    <img src="https://github.com/user-attachments/assets/d7534c71-f51f-4701-acf7-23ebc1466890" alt="Circuito lógico para L5" width="300"/>
     <p align="center"><strong>Figura 8. Circuito lógico para L5</strong></p>
</div>

