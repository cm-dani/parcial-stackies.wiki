<h1 align="center">Integrantes</h1><h2 align="center"> Daniela Cortés Méndez <br> Sergio Andrés González Roa <br> Kareen Alejandra Latorre Martínez</h2>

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

Una vez definidas hicimos una tabla para resumirlas y tener clara la funcionalidad de cada una para plantear la lógica del sistema:

<div align="center">
    <img src="https://github.com/user-attachments/assets/c1400b7d-e659-472f-88b4-280cbf3785ae" alt="Circuito lógico para 1" width="600"/>
     <p align="center"><strong>Figura 1. Tabla de variables definidas</strong></p>
</div>

## Lógica del sistema propuesto

El diseño se basa en la activación de las compuertas mediante una serie de condiciones lógicas, combinadas con la activación de los sensores y temporizadores. Determinamos que el sistema debe cumplir con que:

* La apertura de las compuertas ocurre solo si el nivel de agua en el río frío (R1) es suficiente y el proceso se inicia con el botón de encendido (I1). 
* Los sensores en cada surco (S1, S2, S3) determinan si el nivel de agua en los surcos ha alcanzado los 15 cm, y en ese momento las compuertas se cierran automáticamente. 
* El sistema está equipado con luces indicadoras (L1, L2, L3) para mostrar el estado de cada surco y una interfaz visual en la HMI para el monitoreo en tiempo real.

Primero utilizamos un latch para almacenar el estado de encendido (ON) o apagado (OFF). Esto se controla a través del botón de encendido I1 y el botón de apagado P1, nuestra variable ON se mantiene activa hasta que se presiona el botón de apagado y su estado es crucial para el control del sistema.

El relay interno IR1 que se utiliza para controlar diferentes secciones del sistema. Empleamos contactos negados en combinación con este relay para gestionar las condiciones iniciales de llenado de los surcos, si IR1 está activo y se cumplen las condiciones, se enciende la variable ON.

El contador C1 monitorea los sensores de nivel en cada surco, y si todos los surcos están llenos, es decir, si S1, S2, y S3 detectan niveles adecuados de agua, C1 se activará.

<div align="center">
    <img src="https://github.com/user-attachments/assets/f1d30050-6485-42b9-96f6-8201197df6b7" alt="Circuito lógico para IR1" width="300"/>
     <p align="center"><strong>Figura 2. Circuito lógico para IR1</strong></p>
</div>

<div align="center">
    <img src="https://github.com/user-attachments/assets/ae943391-2e77-48ea-947b-d0e4cc8ed799" alt="Circuito lógico para IR1" width="300"/>
     <p align="center"><strong>Figura 3. Circuito lógico para ON</strong></p>
</div>

<div align="center">
    <img src="https://github.com/user-attachments/assets/5dec2df1-6562-4bb3-b11a-028fc415046d" alt="Circuito lógico para 1" width="300"/>
     <p align="center"><strong>Figura 4. Circuito lógico para C1</strong></p>
</div>

Por lo cual las salidas lógicas serían:

**Abrir compuertas**

<div align="center">
    <img src="https://github.com/user-attachments/assets/cb256d08-57b1-4b21-8325-164e4d3a39ef" alt="Circuito lógico para 1" width="300"/>
     <p align="center"><strong>Figura 5. Circuito lógico para A1</strong></p>
</div>


**Cerrar compuertas**

<div align="center">
    <img src="https://github.com/user-attachments/assets/dd74b074-02a6-4252-b3ee-76931a8d219b" alt="Circuito lógico para L2" width="300"/>
     <p align="center"><strong>Figura 6. Circuito lógico para A2</strong></p>
</div>

Los leds L1-L3 corresponden a los niveles de los surcos se encenderán cuando el sistema esté ON y el nivel de agua en su surco haya alcanzado los 15 cm.

**Luz surco 1**

<div align="center">
    <img src="https://github.com/user-attachments/assets/6c893ef0-5e2c-4a50-bf13-ee181c09a4c3" alt="Circuito lógico para L1" width="300"/>
     <p align="center"><strong>Figura 7. Circuito lógico para L1</strong></p>
</div>

**Luz surco 2**

<div align="center">
    <img src="https://github.com/user-attachments/assets/b232614a-1ac5-448c-ba67-39c637498ace" alt="Circuito lógico para L2" width="300"/>
     <p align="center"><strong>Figura 8. Circuito lógico para L2</strong></p>
</div>

**Luz surco 3**

<div align="center">
    <img src="https://github.com/user-attachments/assets/1d4e5f30-6a4d-41af-947f-26c35189bc77" alt="Circuito lógico para L3" width="300"/>
     <p align="center"><strong>Figura 9. Circuito lógico para L3</strong></p>
</div>

**Luz de encendido**

<div align="center">
    <img src="https://github.com/user-attachments/assets/be425826-560e-45ff-b047-42fa7ae78bde" alt="Circuito lógico para L4" width="300"/>
     <p align="center"><strong>Figura 10. Circuito lógico para L4</strong></p>
</div>

La variable ON activará un led que indica el estado de encendido del sistema permitiendo al usuario saber que el sistema está activo.

**Luz de apagado**

<div align="center">
    <img src="https://github.com/user-attachments/assets/5caf88be-f328-4cbd-ada7-37f4575d1efb" alt="Circuito lógico para L5" width="300"/>
     <p align="center"><strong>Figura 11. Circuito lógico para L5</strong></p>
</div>

Este led por su parte indica que el sistema está apagado (L5) se activará cuando ON esté desactivado.

El sistema de riego comienza cuando se presiona el botón de encendido (I1), lo que activa el sistema y permite que las compuertas se preparen para abrirse. Este estado de encendido se mantiene gracias a un latch, lo que significa que el sistema sigue funcionando incluso si el botón de encendido deja de ser presionado, hasta que se pulsa el botón de apagado (P1) y finaliza el proceso. 

Ya con el sistema está encendido, el siguiente paso depende de los sensores que monitorean el nivel de agua en el río Frío (R1) pues si el nivel del río es igual o superior a 80 cm, las compuertas están listas para abrirse, siempre y cuando ninguno de los surcos esté lleno. Aquí entran a colación los sensores de los surcos (S1, S2, S3) que detectan si el nivel de agua en los surcos ha alcanzado los 15 cm ya que si los surcos no estén llenos el agua podrá fluir y las compuertas se mantendrán abiertas.

El sistema también incluye una serie de leds que funcionan como indicadores visuales para el operador. Los leds L1, L2, y L3 se encienden para indicar que los surcos 1, 2 y 3 (respectivamente) han alcanzado su nivel máximo de agua. De esta manera, el operador puede monitorear fácilmente cuáles surcos ya están llenos y si el riego está siendo efectivo.

Después en cuanto los sensores detectan que todos los surcos están llenos, el contador C1 se activa disparando el cierre de las compuertas para evitar que el agua siga fluyendo innecesariamente y garantizar el ahorro. No obstante, la búsqueda de la reducción del consumo de agua diario se plante en este sistema con contadores de litros para cada una de las compuertas (C2 y C3), estos controlan la cantidad de agua que ha pasado por las compuertas así si se alcanza el límite preestablecido de agua las compuertas también se cerrarán automáticamente evitando sobrellenado y desperdicio de agua.

El temporizador controla la cantidad de tiempo que las compuertas permanecen abiertas y con este buscamos imitar el funcionamiento de un caudalímetro. Esto permite que el sistema mida de manera aproximada el volumen de agua que fluye, garantizando que el riego sea eficiente y que no se desperdicie agua. El temporizador avanza yse generan pulsos que simulan el flujo de agua, incrementando los contadores correspondientes y permitiendo que las compuertas se cierren una vez que se haya alcanzado el volumen deseado de los 8000 litros. Este proceso se repetirá hasta que se complete o el proceso de riego se detenga manualmente o cuando los sensores detectan que los surcos han alcanzado el nivel necesario de agua.


Una vez se tuvo claro el funcionamiento y las expresiones lógicas, se hizo una simulación en proteus antes de pasarlo a ladder para confirmar que retrataba el comportamiento esperado:

## Diagrama de circuito eléctrico
<div align="center">
    <img src="https://github.com/user-attachments/assets/d93aa950-4743-4e1c-a0f5-614b67352a6f" alt="Circuito eléctrico" width="700"/>
     <p align="center"><strong>Figura 12. Diagrama de circuito eléctrico</strong></p>
</div>

Después de confirmar que retrataba el comportamiento de la situación esperada tras la automatización se realizó la conversión de este diagrama al circuito Ladder.Teniendo en cuenta que las entradas definidas anteriormente son representadas mediante contactos y las salidas como bobinas, así como también que los elementos que utilizan la lógica AND se conectan en serie y los de lógica OR se organizan en paralelo. 

<div align="center">
    <img src="https://github.com/user-attachments/assets/d4360045-a183-460d-9aa9-91d6b02953f2" alt="Circuito eléctrico" width="700"/>
    <img src="https://github.com/user-attachments/assets/7f82e05d-137d-4341-bcec-28d63000f574" alt="Circuito eléctrico" width="700"/>
    <img src="https://github.com/user-attachments/assets/09b1dcda-3d25-4749-9348-1b060ed712ff" alt="Circuito eléctrico" width="700"/>
    <p align="center"><strong>Figura 13. Diagrama ladder en CodeSys</strong></p>
</div>


## Prototipo

Para comenzar a implementar nuestra solución en la vida real lo primero que se hizo fue conseguir materiales para el prorotipado rápido como:
* Arduino Mega
* 4 sensores de nivel (1 para el río y 3 para los surcos)
* 2 bombas de agua
* 2 mangueras para las bombas

Luego se definieron dos aspectos importantes para el correcto funcionamiento y visualización como

**Escala**

Para el diseño del sistema de riego y la construcción de la maqueta, tomamos en cuenta las dimensiones clave del terreno, como la profundidad mínima del surco y el ancho del mismo. Realizamos mediciones precisas para determinar estas dimensiones, que incluyeron tanto la profundidad mínima requerida para asegurar un riego eficiente como el ancho de los surcos medido en pies.

Con estas mediciones en mano, calculamos el largo del surco necesario para que el volumen total de agua almacenado en cada surco no superara los 8000 litros. Esta relación entre el volumen y las dimensiones del surco fue esencial para el diseño del sistema automatizado, ya que nos permitió determinar cuánto tiempo debían permanecer abiertas las compuertas para alcanzar este volumen máximo sin excederlo.

Ya con base en estas dimensiones reales calculadas, escalamos el diseño para construir la maqueta del sistema. Esta maqueta refleja de manera precisa la proporción entre el volumen de agua y las dimensiones de los surcos, lo que nos permitió simular el funcionamiento del sistema de riego de manera fiel a las condiciones reales.

**Caudalímetro**

Realizamos mediciones del tiempo y del flujo de agua en mililitros por minuto para calibrar adecuadamente el temporizador y el contador del sistema. Estas tomas de tiempo nos permitieron determinar la velocidad a la que el agua fluía a través de las compuertas. Con esta información, ajustamos el temporizador para controlar con precisión el tiempo que las compuertas debían permanecer abiertas asegurándonos de que el volumen de agua suministrado no superara los límites establecidos.

El contador, por su parte, fue configurado para acumular el volumen de agua en función de los mililitros medidos por minuto, permitiendo así un control preciso del flujo para que el sistema funcionara con la eficiencia deseada y que se cumpliera con el objetivo de un riego controlado y sin desperdicio de agua.

### OpenPLC
Tras esto se implementó el OpenPLC con el diagrama ladder y la lógica que se expuso anteriormente:

<div align="center">
    <img src="https://github.com/user-attachments/assets/6eb149b3-cf5e-4fb5-a788-df40d7bc68ef" alt="Ubicaciones y variables de openPLC" width="700"/>
    <img src="https://github.com/user-attachments/assets/64803b6d-5f1a-4384-ad40-159298a1b027" alt="Diagrama ladder" width="700"/>
    <p align="center"><strong>Figura 14. Diagrama ladder en OpenPLC</strong></p>
</div>

### Implementación del HMI en Codesys

Para la visualización y monitoreo del sistema de riego utilizamos Codesys para crear una interfaz hombre-máquina (HMI) que permite interactuar con el sistema y visualizar su estado en tiempo real.

Primero, se creó un objeto de visualización dentro del proyecto en Codesys. Este objeto fue el punto de partida para diseñar la interfaz, a través de las herramientas de visualización incorporamos diferentes elementos gráficos para representar los componentes del sistema de riego.

Para las imágenes estáticas (como el fondo y ciertos elementos que no cambian), utilizamos un ImagePool, donde incrustamos todas las imágenes necesarias para el proyecto. Este ImagePool nos permitió manejar de manera eficiente los gráficos utilizados en la visualización.

Para las imágenes dinámicas, es decir, aquellas que cambian según el estado de una variable (por ejemplo, si el nivel de agua en el río es suficiente), utilizamos un intercambiador de imágenes. Este intercambiador se encuentra en la sección de "switches" de las herramientas de Codesy y configuramos las propiedades del intercambiador para que las imágenes cambien de acuerdo con el estado de las variables asociadas. En el caso del río frío configuramos el intercambiador para que muestre una imagen diferente cuando la variable R1 esté en "ON" (cuando el nivel de agua sea adecuado) y otra imagen cuando esté en "OFF" (cuando el nivel de agua sea insuficiente).

Se implementaron varios monitores y paneles interactivos dentro del HMI, donde el usuario puede controlar y monitorear diferentes aspectos del sistema:

* Panel de encendido/apagado: Este panel tiene un botón de encendido que permite activar o detener el sistema de riego, también muestra indicadores que reflejan el estado del sistema para facilitar la supervisión del riego en tiempo real.
  
* Control de los sensores de nivel: Se creó un panel con interruptores para simular la activación y desactivación de los sensores de nivel en el río frío (R1) y en los surcos (S1, S2, S3). Estos interruptores permiten modificar el comportamiento de cada sensor y verificar cómo responde el sistema cuando los niveles de agua cambian.

En el panel de indicadores el usuario puede visualizar claramente el estado de las compuertas y los niveles de agua en los surcos. Esto incluye indicadores visuales que muestran si las compuertas están abiertas (A1) o cerradas (A2), así como indicadores que se activan cuando el nivel de agua en cada surco alcanza los 15 cm, lo que indica que el sistema está funcionando correctamente. Los indicadores correspondientes a los surcos son L1, L2 y L3.

Para llevar el control del consumo de agua, se implementó un contador de litros. En el diagrama ladder se agregó una variable llamada counterB, que almacena el valor acumulado del contador. Además, se creó un objeto de tipo TextList que se configuró para asociar los valores del contador a la cantidad de litros gastados, facilitando así el monitoreo del consumo de agua.

<div align="center">
    <img src="https://github.com/user-attachments/assets/e4818901-ec94-4475-998e-cbf2266f9fb9" alt="Circuito eléctrico" width="700"/>
     <p align="center"><strong>Figura 15. Implementación HMI en Codesys</strong></p>
</div>

## Actas de reunión

![image](https://github.com/user-attachments/assets/a855eb00-62e0-4eee-9247-147c449cc380)
![image](https://github.com/user-attachments/assets/4671186a-cc2d-4acb-bde6-c15592094e67)












