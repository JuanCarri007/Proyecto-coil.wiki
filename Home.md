# Reto COIL
## Integrantes: Juan David Cárdenas Rincón, Jonny Fabian Duarte Acosta, Juan José Guillen Sanabria, Pedro Daniel Yegros Castillo
# Problemática
¿Cómo se pueden reducir las complicaciones en el diagnóstico de un embarazo de alto riesgo y del feto durante el trabajo de parto en hospitales Latinoamericanos utilizando tecnologías 4.0? [1]
# Objetivos
## Objetivo general
Proponer una solución basada en las tecnologías 4.0 para mejorar la monitorización remota de la embarazada de alto riesgo y del feto durante el trabajo de parto en hospitales de América Latina, que permita reducir las complicaciones y mejorar los resultados perinatales [1].
## Objetivos específicos
> 1. Analizar las necesidades de monitorización remota de las embarazadas de alto riesgo y los fetos durante el trabajo de parto en hospitales de América Latina.
> 2. Desarrollar un sistema de monitorización remota basado en las tecnologías 4.0 que cumpla con las necesidades identificadas.
> 3. Evaluar la efectividad del sistema de monitorización remota en términos de su capacidad para reducir las complicaciones y mejorar los resultados perinatales.
# Etapas de diseño
## 1. Investigación y definición.
Debido el contexto en el que se está desarrollando esta problemática, se supone un entorno basado en embarazos en los países Latinoamericanos. Teniendo en cuenta el objetivo de reducir complicaciones y prevenir partos prematuros ya sea que se presente por distintos factores relacionados a la salud, ya sea anomalías fetales, estilo de vida (Tabaco, alcohol y drogas) y factores importantes como la edad de la madre.

Así mismo, cabe resaltar que el problema se aborda durante el trabajo de parto. Además, existen distintas problemáticas que pueden alterar el trabajo de parto, como lo son las náuseas y vómitos persistentes, anemia, presión arterial alta [2].Así mismo, otro factor determinante es la reducción del flujo sanguíneo, ralentizando el crecimiento del feto y generando complicaciones que se traducen a posibilidad de preeclampsia [2].  
## 2. Conceptualización
Ahora, teniendo en cuenta que el objetivo principal es el desarrollo de una solución que mejore la monitorización remota en embarazos de alto riesgo durante el trabajo de parto se definieron distintas variables a controlar para el diseño de la solución:
> * Frecuencia cardiaca del feto y de la madre.
> * Presión sanguínea.
> * Posición del bebé.
> * Contracciones.
> * Oxígeno en sangre.

Cabe resaltar que, el manejo y diagnóstico de embarazos de alto riesgo y la atención correspondiente durante el trabajo de parto son cuestiones críticas en la salud, a pesar de los avances médicos y tecnológicos, la tasa alta de mortalidad en embarazos se atribuye en la atención efectiva de embarazos complicados, según la OMS, en 2020 al día murieron casi 800 mujeres por causas relacionadas al embarazo y partos [3].
## 3. Diseño preliminar
Basado en los requerimientos planteados al objetivo de realizar una solución apoyada en tecnologías 4.0 que busque una oportunidad de mejora en torno a la monitorización remota de las mujeres embarazadas de alto riesgo y del feto durante el trabajo de parto en hospitales de América Latina, se propone un sistema de realidad aumentada que ayude a los médicos a tomar decisiones informadas en tiempo real, así mismo, permite la colaboración remota del embarazo, es decir que, además de tener distintas perspectivas, elimina la barrera del no poder colaborar con médicos donde sea que estén.

Al tener un mejor registro y visualización de los datos biométricos de la madre y del feto, se tiene una poderosa herramienta que ayude a comprender mejor la salud y se realice una toma de decisiones informada, se tiene mayor información sobre las anomalías mejorando la atención al parto.

El uso de sensores y la implementación de una aplicación de realidad aumentada ofrecen una solución que mejora el diagnóstico y la atención en los embarazos de alto riesgo durante el trabajo de parto. Los sensores permiten la recolección de datos como la frecuencia cardiaca fetal, contracciones uterinas y otros indicadores vitales tanto de la madre como del feto. En este contexto, proporciona a los profesionales de la salud una herramienta visual e interactiva que les permite acceder a los datos en tiempo real de manera más intuitiva y precisa.

Así mismo, la solución se refuerza con la inclusión de una página web, la cual permitirá un amplio acceso a la visualización de datos en tiempo real, con el fin de supervisar y analizar los datos recopilados por los sensores. Además, se realiza la incorporación de un sistema de inteligencia artificial, el cual se considera crucial para mejorar la detección temprana de problemas, encargándose de analizar los datos recopilados y establecer patrones, generando un sistema de alarmas y notificaciones automáticas cada que se detecte un registro anormal, asegurando así una respuesta oportuna.

La implementación de sensores, realidad aumentada, una plataforma web y un sistema de inteligencia artificial crean un sistema integral de monitoreo y alerta que mejora la seguridad de las embarazadas de alto riesgo y de los fetos, disminuyendo la probabilidad de complicaciones y contribuyendo a un mejor pronóstico en los hospitales de América Latina.

# Etapas de desarrollo
Para comenzar con la etapa de desarrollo de la solución, se definieron los componentes necesarios para la implementación:
Primero se definieron los valores para definir estadísticas importantes en el proceso:
> * Contracciones de la madre.
> * Temperatura corporal.
> * Ritmo cardiaco.
> * Oxígeno en sangre.
> * Posición del bebé.
> * Tiempo de parto.

Posteriormente, se definieron los sensores comerciales que suplan las necesidades:
> * Sensor de pulso cardiaco TZT
> * Sensor de ultrasonido HC-SR04
> * Oxímetro de pulso Ref A 320
> * Dinamómetro de contracciones uterinas
> * Electrodo desechable
<div align="center">

<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/665e3846-9550-415d-a3e4-e783d6a188a2" width="250" height="250">

Figura 1. Sensor de pulso cardiaco TZT [4]

<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/dbffee0b-5bcf-43d3-ad72-44bbb14c1bce" width="250" height="250">

Figura 2. Sensor de ultrasonido HC-SR04 [5]

<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/033f5cf3-4a2e-4d6e-ba2b-1d398026bee3" width="250" height="250">

Figura 3. Oxímetro de pulso Ref A 320 [6]

<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/e86815f1-d5b6-4068-97d1-dfabfc4ac773" width="250" height="250">

Figura 4. Dinamómetro desechable [7]

<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/2e18c1b2-994d-4f84-a5fe-f5473c4e872a" width="250" height="250">

Figura 5. Electrodo desechable [8]

</div>

La monitorización cardíaca fetal electrónica despliega su utilidad a lo largo de tres etapas cruciales: el periodo gestacional, el trabajo de parto y el propio parto. Esta tecnología se erige como un valioso recurso para la observación detenida de la frecuencia cardíaca del feto, arrojando luz sobre su bienestar y detectando posibles complicaciones. Además, su capacidad de evaluar la duración y la intensidad de las contracciones uterinas añade una dimensión esencial al seguimiento de la madre en trabajo de parto. 

La frecuencia cardíaca del bebé se erige como un indicador clave de su salud, permitiendo a los profesionales de la salud identificar señales tempranas de bienestar o eventuales problemas, lo que otorga una tranquilidad invaluable a las futuras madres y garantiza un enfoque proactivo en la atención obstétrica.

La monitorización fetal externa se puede llevar a cabo mediante diferentes métodos. En una de las modalidades, se utilizan dispositivos especializados, como un estetoscopio diseñado para captar los latidos cardíacos del feto. Sin embargo, en la actualidad, es más común emplear una técnica que implica el uso de dos sensores planos colocados sobre el abdomen de la madre mediante cinturones elásticos. Uno de estos sensores utiliza ondas sonoras reflejadas, conocidas como ultrasonido, para registrar la frecuencia cardíaca del feto, mientras que el otro sensor mide la duración y la intensidad de las contracciones uterinas. Estos sensores están conectados a una sofisticada máquina que recopila y registra minuciosamente los datos obtenidos. 

La información relativa a los latidos del corazón del bebé puede manifestarse en forma de sonidos perceptibles, como pitidos, o plasmarse en un gráfico detallado, lo que permite un seguimiento preciso y una evaluación minuciosa de la salud del feto durante el proceso de gestación y parto.

La monitorización externa, en una cardiotocografía en reposo, registra la frecuencia cardíaca del bebé en momentos de movimiento y reposo. Sin embargo, su capacidad para evaluar la salud fetal durante la inmovilidad puede ser limitada, lo que puede reducir su eficacia. La combinación con ecografía fetal puede superar esta limitación, proporcionando una visión más completa.

La medición de la oximetría de pulso implica la colocación de un pequeño dispositivo similar a una abrazadera en áreas como un dedo de la mano, el lóbulo de la oreja o el dedo del pie. Este dispositivo utiliza haces de luz para atravesar la sangre y calibrar la cantidad de oxígeno, detectando los cambios en la absorción de luz en sangre, ya sea oxigenada o desoxigenada.

# Etapas de validación
Por el propósito de evaluar el método de envío de información en un entorno simulado, se llevó a cabo la siguiente simulación: 
<div align="center">
 
<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/f9ce4edf-af0b-438a-b62e-21adbb9d9979">

</div>

Adicionalmente, se llevó a cabo la simulación en packet tracer, en la cual el sensor capta una señal, la cual es enviada a la placa donde se transmiten los datos a un led y a una laptop, va conectada a un router en el que solo pueden acceder usuarios autorizados. Los mensajes se mandan de la laptop al router pero no del router a la laptop evitando así accesos no autorizados, luego los datos pasan a un modem y de este a la nube y el los servidores donde estará almacenado. 

[Archivos](https://www.dropbox.com/scl/fo/o92ggcelcpf706358zozu/h?rlkey=9i8bctpha7x8qdekpbxv0hfi2&dl=0)

En el siguiente link se podrá acceder a la página web en donde se encuentra la solución planteada: [Solución](https://coil-cbaeb.web.app/)
# Configuración experimental
# Conclusiones
# Desafíos
# Referencias
* [1] J.M.A López King, "Módulo COIL UCAP-Unisabana 2023-2".
* [2] https://espanol.nichd.nih.gov/salud/temas/pregnancy/informacion/complicaciones
* [3] https://www.who.int/es/news-room/fact-sheets/detail/maternal-mortality
* [4] https://tdelectronica.com/producto/sensores/sensor-de-pulso-cardiaco-tzt/
* [5] https://www.tuvoltio.com/categorias/2-electronica/1770-sensor-ultrasonido-hc-sr04
* [6] https://imcolmedica.com.co/product/oximetro-de-pulso-pulsoximetro-portatil-sensor-tipo-dedo-integrado-ref-a-320/
* [7] https://www.hospimedica.es/cuidados-criticos/articles/294756088/dinamometro-desechable-mide-contracciones-uterinas.html
* [8] https://image.made-in-china.com/202f0j00pZLlyQRKCvkH/Disposable-Medical-Adult-Non-Woven-ECG-Electrodes.webp