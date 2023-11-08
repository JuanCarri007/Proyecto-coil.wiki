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
> * Temperatura corporal.
> * Ritmo cardiaco.
> * Oxígeno en sangre.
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

<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/59969474-c0d0-4c81-8d6a-e2a727f59c7d" width="250" height="250">

Figura 6. Arduino Nano [9]

<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/fe4983ea-730a-46ab-b137-c1dcc90e20e2" width="250" height="250">

Figura 7. Sensor de temperatura referencia MLX90614 [13]

</div>

La monitorización cardíaca fetal electrónica es crucial a lo largo de las tres etapas fundamentales: el embarazo, el trabajo de parto y el parto. Ofrece información valiosa sobre el bienestar del feto y permite la detección temprana de posibles complicaciones. Además, evalúa la intensidad y duración de las contracciones uterinas, lo que mejora el seguimiento de la madre en trabajo de parto [10].

La monitorización fetal externa se puede llevar a cabo de varias maneras, ya sea mediante estetoscopios especializados o sensores planos colocados en el abdomen de la madre. Estos sensores utilizan ultrasonido para registrar la frecuencia cardíaca fetal y medir las contracciones uterinas. La información recopilada se representa en sonidos audibles o gráficos, lo que permite una evaluación precisa de la salud del feto [11].

Sin embargo, la monitorización externa tiene limitaciones en la detección de la salud fetal durante la inmovilidad. Para superar esta limitación, se combina con la ecografía fetal en ciertas ocasiones, lo que proporciona una visión más completa de la condición del feto [11].

Además, la oximetría de pulso se realiza en áreas como dedos o lóbulos de la oreja para medir la saturación de oxígeno en la sangre del feto. Esta técnica utiliza haces de luz para detectar la absorción de luz en sangre oxigenada o desoxigenada, lo que brinda información crucial sobre la oxigenación del feto durante el proceso de gestación y parto [12].

# Etapas de validación
Por el propósito de evaluar el método de envío de información en un entorno simulado, se llevó a cabo la siguiente simulación: 
<div align="center">
 
<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/f9ce4edf-af0b-438a-b62e-21adbb9d9979">

Figura 6. Diagrama de simulación de envío de datos

</div>

Adicionalmente, se llevó a cabo la simulación en packet tracer, en la cual el sensor capta una señal, la cual es enviada a la placa donde se transmiten los datos a un led y a una laptop, va conectada a un router en el que solo pueden acceder usuarios autorizados. Los mensajes se mandan de la laptop al router pero no del router a la laptop evitando así accesos no autorizados, luego los datos pasan a un modem y de este a la nube y el los servidores donde estará almacenado. 

A continuación se puede acceder a los documentos de descarga, en donde se encuentra: Simulacion.pkt
[Archivos](https://www.dropbox.com/scl/fo/o92ggcelcpf706358zozu/h?rlkey=9i8bctpha7x8qdekpbxv0hfi2&dl=0)

Ahora, como se mencionó anteriormente, la solución implementada presenta 2 aplicativos y un sistema de inteligencia artificial que notifique al médico sobre posibles alteraciones a la salud, con el propósito inicial de tomar medidas correctivas en un tiempo justo.

En el siguiente link se podrá acceder a la página web en donde se encuentra la solución planteada: [Solución](https://coil-cbaeb.web.app/)

A continuación se puede ver la interfaz principal del aplicativo web:

<div align="center">

<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/d853f668-2821-4d47-add4-0c9cd990ae99">

Figura 7. Interfaz principal página web

</div>

Adicionalmente, en la aplicación de realidad aumentada se visualizan distintas interfaces:

<div align="center">

<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/f148f816-1101-4aca-be6f-5a89cf5027c2">

Figura 8. Ejemplo dashboard de información madre AR App

<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/467f0b78-4101-43c5-9d33-0c3f05ec1225">

Figura 9. Ejemplo dashboard de información feto AR App

<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/e0192386-c0ee-4ef0-b37d-d007b470a9f3">

Figura 10. Interfaz sistema de alerta AR App

</div>

# Configuración experimental

<div align="center">

<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/ffeef80e-7f67-4b76-8f04-61817aeb4595">

Figura 11. Diagrama de infraestructura

</div>

En la figura 11 se muestra el diagrama de infraestructura, el cual consiste inicialmente en el envío de información por medio analógico de parte de los sensores hacia un arduino Nano. Posteriormente, el Arduino se conecta a la red a través de una interfaz de red Wi-Fi. Una vez conectado, el Arduino crea un socket, el cual se utiliza para enviar datos al socket del application server, el cual escucha las peticiones, al recibir una solicitud de entrada, la acepta y comienza la recepción de datos de los sensores. Cabe resaltar que el almacenamiento de datos se realiza en el DB Server. Luego, se crea una solicitud a la API, la cual procesa la información y envía una respuesta al firewall con el fin de garantizar la integridad de los datos, además, del lado del aplicativo web cuenta con certificados SSL/TLS y del aplicativo AR cuenta con cifrado de datos, los cuales posteriormente se dirigen a la nube para ser accedido por los clientes.

# Desafíos
* Un desafío crucial durante la elaboración del proyecto se encontró a la hora de la comunicación, ya que al ser un trabajo con distintas universidades, los temas de organización del tiempo y coordinación fueron complejos de manejar.
* Así mismo, otro desafío importante se encontró en la adquisición de nuevo conocimiento tanto para la Universidad de Paraguay como la de Colombia, dado que no se tenía una experiencia previa en el campo de la biomedicina, así mismo, para algunos integrantes del grupo internacional no tenían conocimientos sobre el desarrollo web o infraestructura.
# Conclusiones
* Para iniciar, se puede concluir que la solución presentada suple correctamente con los requerimientos presentados al inicio del proyecto, integrando tecnologías 4.0 de manera efectiva para abordar el problema.
* Así mismo, se considera un éxito el trabajo colaborativo internacional, el aplicar diferentes enfoques y perspectivas para la resolución de problemas desde distintas ramas de la ingeniería permitió el desarrollo de una solución acertada.

# Acta de reunión

<div align="center">

<img src="https://github.com/JuanCarri007/Proyecto-coil/assets/71296301/80284dd8-1f66-41a2-a39f-b0d64c3375a6">

Figura 12. Acta de reunión

</div>

# Referencias
* [1] J.M.A López King, "Módulo COIL UCAP-Unisabana 2023-2".
* [2] "¿Cuáles son algunas complicaciones comunes del embarazo?", Eunice Kennedy Shriver National Institute of Child Health and Human Development, 21 de abril de 2021. https://espanol.nichd.nih.gov/salud/temas/pregnancy/informacion/complicaciones
* [3] "Mortalidad materna", World Health Organization: WHO, 22 de febrero de 2023. https://www.who.int/es/news-room/fact-sheets/detail/maternal-mortality
* [4] "“Sensor de Pulso Cardíaco TZT” - TDElectrónica", TdElectrónica, 3 de febrero de 2023. https://tdelectronica.com/producto/sensores/sensor-de-pulso-cardiaco-tzt/
* [5] "SENSOR ULTRASONIDO HC-SR04", TuVoltio. https://www.tuvoltio.com/categorias/2-electronica/1770-sensor-ultrasonido-hc-sr04
* [6] "Oximetro de pulso (pulsoximetro), portatil sensor tipo dedo integrado, ref a 320 - imcolmedica S.A", IMCOLMEDICA S.A, 23 de octubre de 2023. https://imcolmedica.com.co/product/oximetro-de-pulso-pulsoximetro-portatil-sensor-tipo-dedo-integrado-ref-a-320/
* [7] "Dinamómetro desechable mide contracciones uterinas", Hospimedica.es, 8 de diciembre de 2014. [En línea]. Disponible en: https://www.hospimedica.es/cuidados-criticos/articles/294756088/dinamometro-desechable-mide-contracciones-uterinas.html
* [8] "Electrodos de ECG desechables Fabricantes y proveedores de electrodos de ECG desechables para adultos médicos - precio de fábrica - Tecnología Pray-Med". https://www.pray-med.net/others/accessories/disposable-ecg-electrodes-medical-adult.html
* [9] “Arduino Nano - Smoothie”. Smoothie. [En línea]. Disponible: https://smoothie.com.co/products/arduino-nano.php
* [10] "Monitoreo fetal", Stanford Medicine Children’s health. https://www.stanfordchildrens.org/es/topic/default?id=fetalmonitoring-90-P05558#:~:text=El%20monitoreo%20de%20la%20frecuencia,la%20frecuencia%20card%C3%ADaca%20del%20beb%C3%A9.
* [11] "Monitorización cardiaca fetal electrónica", Cigna healthcare. https://www.cigna.com/es-us/knowledge-center/hw/pruebas-mdicas/monitorizacin-cardaca-fetal-electrnica-hw214546
* [12] “Oximetría de pulso”. ATS - American Thoracic Society. [En línea]. Disponible: https://www.thoracic.org/patients/patient-resources/resources/spanish/pulse-oximetry.pdf
* [13] “Sensor de temperatura infrarrojo sin contacto MLX90614 GY-906 para Arduino - Tecnopura”. Tecnopura. [En línea]. Disponible: https://www.tecnopura.com/producto/sensor-de-temperatura-infrarrojo-sin-contacto-mlx90614-gy-906-para-arduino/