---
title: "OSCP: Todo lo que debes saber para aprobar en tu primer intento"
description: "En este post comparto mi experiencia con OSCP. Te explico cómo está estructurado el examen, qué habilidades necesitas dominar, cómo organizar tu preparación, las herramientas y plataformas que recomiendo, así como los errores que debes evitar."
pubDate: 2026-11-23T12:00:00-06:00
heroImage: '../../../assets/oscp/oscp.png'
lang: "es"
translationKey: "oscp-first-attempt-guide"
category: "OSCP"
---

Prepararte para **OSCP** va más allá de resolver máquinas de práctica. Durante el examen necesitas una metodología que te ayude a decidir qué comprobar, reconocer cuándo una ruta no está dando resultados y volver a enumerar sin perder de vista el tiempo ni la documentación.

En este post comparto la preparación que seguí antes de aprobar **OSCP** en mi primer intento, además de lo que ocurrió durante el examen. Repaso su estructura, el cambio en la puntuación y los recursos que utilicé. A partir de los bloqueos que encontré, explico qué me ayudó a seguir avanzando y qué cambiaría si volviera a presentarme.

---

## El cambio en la puntuación de OSCP

OffSec anunció un cambio en la forma de calcular el resultado del examen OSCP. En su documentación oficial, este cambio se presenta bajo el nombre **OSCP+**. Si tu examen **comienza a partir del 1 de diciembre de 2026 a las 08:00 GMT**, tus puntos se convertirán a una escala de **100 a 500**, en la que necesitarás **400 puntos escalados para aprobar**. Los intentos que comiencen antes de ese momento conservan el sistema tradicional de **70 puntos brutos sobre 100**. El cambio afecta al cálculo del resultado final; la estructura del examen, el valor bruto de los objetivos y los requisitos del reporte siguen siendo los mismos. OffSec explica el proceso en sus <a href="https://help.offsec.com/hc/en-us/articles/54589877508884-OSCP-Equated-Scaled-Scoring-FAQ" target="_blank" rel="noopener noreferrer">preguntas frecuentes sobre la puntuación escalada</a>.

¿Por qué introducir esta escala? Según OffSec, no todos los sets tienen exactamente la misma dificultad. Si uno resulta más difícil, podría bastar con menos de los 70 puntos brutos que antes se exigían; en un set más sencillo, podrían hacer falta más. **Entiendo esa intención y me parece razonable:** la idea es que la dificultad del set no favorezca ni perjudique a quien lo recibe. También conviene aclarar que la nueva escala no funciona como un porcentaje directo: **400 de 500 no equivale al 80 % de los puntos brutos**.

Sin embargo, hay algo que **no termina de convencerme: la incertidumbre que este sistema genera para quien presenta el examen**. OffSec no publica la conversión entre puntos brutos y puntuación escalada de cada set, así que no sabes cuántos puntos necesitas realmente para llegar a 400. Con el sistema anterior, alcanzar 70 te daba una referencia clara, siempre que hubieras documentado correctamente los objetivos. Ahora podrías llegar a esos mismos 70 puntos y seguir sin saber si son suficientes.

La duda también afecta a la estrategia. Las tres máquinas independientes suman un máximo de **60 puntos brutos**; si un set difícil necesitara 60 o menos para aprobar, en teoría sería posible conseguirlo sin completar Active Directory. Sin embargo, como desconoces la conversión de tu set, no puedes saber si ese escenario aplica a tu examen ni confiar tu preparación a esa posibilidad.

Ante esa falta de una referencia pública, si tuviera que presentarme de nuevo **apuntaría personalmente a conseguir al menos 80 puntos brutos**. Es una meta que yo elegiría para tener margen sobre los antiguos 70 puntos, **no un requisito oficial ni una garantía** de alcanzar los 400 escalados. Mi preparación, de todos modos, estaría orientada a comprometer todas las máquinas, incluido el entorno completo de Active Directory, en lugar de detenerme al llegar a una cifra que parece suficiente.

Por último, esta incertidumbre hace todavía más importante **entregar siempre el reporte**, tal como recomienda OffSec. Aunque creas que te faltaron puntos, podrías haber alcanzado la calificación necesaria sin saberlo. Además, únicamente se asignan puntos por los objetivos que documentes conforme a los requisitos del examen.

## ¿Cómo está compuesto el examen OSCP?

El examen OSCP se divide en dos partes que, en conjunto, reúnen **seis máquinas**: tres objetivos independientes, conocidos como *standalone*, y un entorno de Active Directory con otras tres.

En la primera parte puedes encontrarte con distintas combinaciones de Linux y Windows. Por ejemplo, podrían tocarte dos máquinas Linux y una Windows; en mi caso fue al revés: **dos Windows y una Linux**. Se les llama *standalone* porque cada una se resuelve por separado, sin formar parte de la cadena de Active Directory.

Cada una vale hasta **20 puntos brutos**. Obtienes 10 al conseguir acceso inicial y otros 10 si escalas privilegios hasta `root` o administrador. Por lo tanto, comprometer las tres por completo te daría **60 puntos brutos**.

La segunda parte corresponde al entorno de **Active Directory** y representa los **40 puntos restantes**. A diferencia de las *standalone*, sus tres máquinas pertenecen a una misma red y están relacionadas entre sí. Para iniciar este escenario, OffSec te proporciona credenciales que simulan un *assumed breach*. Esto quiere decir que partes de un acceso inicial y, desde ahí, debes enumerar el entorno para encontrar rutas que te permitan avanzar hacia los demás objetivos.

Para entender cómo se reparten esos 40 puntos, imaginemos que las máquinas se llaman **MS01**, **SRV01** y **DC01**. Utilizo estos nombres solo como ejemplo; no corresponden a los objetivos reales del examen:

- **MS01:** 10 puntos por completar el objetivo de la primera máquina.
- **SRV01:** 10 puntos por completar el objetivo de la segunda máquina.
- **DC01:** 20 puntos por comprometer el controlador de dominio.

OffSec también te indica las **direcciones IP de los seis objetivos**, de modo que puedes centrarte en las máquinas asignadas sin tener que descubrir otras adicionales. Tanto las IP como las instrucciones específicas aparecen en el entorno del examen y en tu panel de control. Si quieres consultar el desglose oficial, la <a href="https://help.offsec.com/hc/en-us/articles/4547917816468-OffSec-OSCP-Exam-with-AD-Preparation" target="_blank" rel="noopener noreferrer">descripción de la estructura del examen</a> detalla cómo se distribuyen los puntos.

Sumando ambas partes, puedes obtener un máximo de **100 puntos brutos**. Para trabajar en esos objetivos cuentas con **23 horas y 45 minutos de examen práctico**. Después dispones de **24 horas adicionales para entregar el reporte**, aunque ese plazo se calcula desde la hora programada de finalización del examen, incluso si acabas antes.

Como el tiempo de la parte práctica también incluye tus descansos, conviene reservar espacio para comer, tomar notas y guardar capturas mientras avanzas. Así llegarás al reporte con la evidencia necesaria para explicar cómo alcanzaste cada objetivo.

## ¿Qué evalúa realmente OSCP?

Desde mi experiencia, OSCP pone a prueba tu metodología, tu capacidad para resolver problemas y, sobre todo, tu resistencia mental cuando las cosas no salen como esperabas. Creo que ahí cobra sentido el conocido lema de OffSec: **«Try Harder»**. No se trata solo de conocer técnicas, sino de saber investigar y adaptarte cuando tu primer intento no funciona.

### Las máquinas *standalone*

En las máquinas independientes puedes encontrarte escenarios muy distintos. En algunos, la ruta de entrada puede partir de un servicio vulnerable; en otros, tendrás que enumerar una aplicación web y entender cómo explotarla. Por eso, descargar un exploit público y ejecutarlo sin analizar las condiciones del objetivo no siempre será suficiente.

Al comenzar con una de estas máquinas, **tu objetivo es encontrar un camino válido hacia el acceso inicial**. Ese acceso podría llegar mediante una *reverse shell*, unas credenciales que te permitan conectarte a un servicio o cualquier otra técnica dentro del alcance del examen. Tener claro el objetivo te ayuda a decidir qué hallazgos merece la pena investigar primero.

Es fácil perder tiempo siguiendo una vulnerabilidad que quizá exista, pero que no te acerca a conseguir acceso. Imagina que estás analizando una aplicación web y empiezas a profundizar en una posible **Server-Side Template Injection**. Antes de dedicarle horas, conviene preguntarte si has confirmado esa hipótesis y si no estás pasando por alto una ruta más sencilla. La idea no es descartar técnicas avanzadas, sino elegir el siguiente paso según la evidencia que tengas.

Ahí es donde resulta fácil caer en un *rabbit hole*: una línea de investigación que consume tiempo sin acercarte al objetivo. Para reconocerlo, me ayuda fijar una referencia de tiempo. Por ejemplo, si llevo **15 o 20 minutos intentando crackear una o varias contraseñas** y no obtengo ningún resultado útil, probablemente ese no sea el camino que convenga priorizar en ese momento. No es una regla absoluta, pero sí una señal para detenerme y revisar mi hipótesis.

Cuando eso ocurre, vuelvo a la enumeración: reviso los servicios, la aplicación y los hallazgos que quizá descarté demasiado pronto. Insistir en la misma idea sin nueva evidencia suele aportar menos que mirar otra vez el entorno. **Enumerar, volver a enumerar y comprobar lo que pasaste por alto: en OSCP, la enumeración es tu mejor amiga.**

Para que ese regreso a la enumeración sea más útil, recomiendo revisar el temario de **PEN-200**. Te ayudará a identificar qué conocimientos conviene priorizar y qué preguntas hacerte ante cada servicio, en lugar de ejecutar herramientas sin un propósito claro.

### El entorno de Active Directory

Hay una idea que considero importante antes de practicar esta parte: **el entorno de AD de OSCP no se resuelve únicamente con técnicas de Active Directory**. También tendrás que aplicar habilidades que usarías frente a una máquina *standalone* de Windows. En particular, saber enumerar el sistema, revisar lo que encuentras después de conseguir acceso y escalar privilegios localmente puede ser la clave para llegar al siguiente objetivo.

Como expliqué antes, OffSec plantea el entorno como un escenario de *assumed breach*: te proporciona credenciales iniciales para simular que la organización ya ha sufrido una intrusión. A partir de ese acceso debes investigar qué usuarios, permisos, servicios o archivos tienes a tu alcance. Esa información puede llevarte a nuevas credenciales, a una oportunidad de escalada local o a una configuración incorrecta del dominio. En ocasiones tendrás que combinar varias de estas posibilidades.

Si te concentras solo en buscar ataques específicos de AD, es fácil pasar por alto lo que ocurre dentro de la máquina Windows a la que ya accediste. Incluso cuando existe una técnica de dominio más adelante en la cadena, **una enumeración local incompleta o un bloqueo en la escalada de privilegios pueden impedirte llegar hasta ella**. Por eso recomiendo practicar también la recolección de información después del acceso, en lugar de asumir que todo se resolverá con herramientas de AD.

Además, **considero indispensable practicar *pivoting* antes de enfrentarte a este entorno**. Si otro objetivo se encuentra en un segmento al que no llegas directamente, necesitarás utilizar una máquina comprometida como punto de acceso hacia esa red. No hace falta comenzar con topologías extremadamente complejas, pero sí deberías saber configurar tus herramientas y comprobar que puedes alcanzar los sistemas internos antes del examen. Más adelante volveré sobre el *pivoting* al hablar de las herramientas que utilicé; por ahora, quédate con la idea de que debes prepararlo con la misma seriedad que la enumeración de Windows.

## ¿Por qué se considera tan difícil OSCP?

Una de las principales dificultades de OSCP no está necesariamente en las vulnerabilidades, sino en **las condiciones bajo las que tienes que resolverlas**. Aunque conozcas una técnica, aplicarla después de horas de trabajo, con tiempo limitado y sin algunas de las herramientas que sueles utilizar puede convertirse en un reto muy distinto.

Con el tiempo limitado que ya mencioné, cada decisión cuenta. El reloj sigue avanzando mientras investigas, comes o descansas, así que debes saber cuándo insistir en una hipótesis y cuándo cambiar de enfoque. A medida que pasan las horas también se acumula el cansancio, y un error sencillo puede costarte mucho más tiempo del habitual.

A esa presión se suman las restricciones sobre las herramientas. OffSec prohíbe las de explotación automatizada, como **SQLmap**, y limita el uso de **Metasploit y Meterpreter** a una sola máquina. Tampoco permite utilizar **chatbots o asistentes de inteligencia artificial**, como ChatGPT, durante el examen. Puedes consultar documentación, tus notas y otros recursos en línea conforme a las reglas oficiales; la diferencia es que tendrás que analizar esa información y aplicarla por tu cuenta. Antes de presentarte, revisa las restricciones completas en la <a href="https://help.offsec.com/hc/en-us/articles/360040165632-OSCP-Exam-Guide" target="_blank" rel="noopener noreferrer">guía del examen de OffSec</a>.

Cuando pienso en mi propio intento, **no considero que las vulnerabilidades que me tocaron fueran especialmente complejas**. Sin embargo, la presión del reloj, el cansancio y esas restricciones hicieron que algunas situaciones se volvieran mucho más difíciles de lo que habrían sido durante una práctica normal. Varias veces me quedé atascado por problemas que ni siquiera tenían que ver con descubrir una vulnerabilidad: una herramienta devolvía un error, un comando tenía la sintaxis incorrecta o me faltaba un parámetro.

En momentos así, consultar una IA probablemente me habría ayudado a encontrar la causa más rápido. Durante el examen no podía hacerlo, así que tuve que revisar documentación, probar alternativas y entender por mí mismo qué estaba fallando. Precisamente ahí veo una parte importante del valor de OSCP: **pone a prueba tu capacidad para investigar, adaptarte y continuar cuando no tienes una solución evidente**.

No todo funcionará al primer intento. Habrá ocasiones en las que tendrás que cambiar de enfoque o dedicar tiempo a comprender un fallo antes de poder avanzar. Por eso, más que memorizar comandos o depender de una herramienta concreta, conviene desarrollar una metodología que te ayude a tomar decisiones incluso cuando estás cansado o te encuentras atascado.

## Mi preparación para OSCP

Antes de hablar de recursos, creo que conviene darte un poco de contexto. Cuando presenté OSCP ya había aprobado **CJCA y CPTS**, aunque llevaba aproximadamente **ocho meses estudiando pentesting** y todavía me consideraba relativamente nuevo en este campo. Esa base influyó en cómo organicé mi preparación; **no significa que necesites certificaciones previas** para enfrentarte al examen.

### Material de estudio

Compré el paquete de OffSec que incluía acceso al curso y un intento de examen, pero utilicé muy poco el contenido oficial: completé alrededor del **2 %**. Revisé algunas lecciones y decidí no continuar porque acababa de terminar la ruta *Penetration Tester* de Hack The Box Academy durante mi preparación para CPTS. En ese momento preferí dedicar más tiempo a practicar máquinas y a conocer el estilo de OffSec.

Si buscas una formación técnica amplia, **considero que la ruta de CPTS es una excelente opción**. En mi experiencia cubre prácticamente los conocimientos técnicos que necesité para OSCP y profundiza más en algunos temas. Además, completarla también te permite cumplir el <a href="https://help.hackthebox.com/en/articles/12741732-academy-certifications" target="_blank" rel="noopener noreferrer">requisito de formación para presentar CPTS</a>, de modo que puedes aprovechar ese estudio para ambas certificaciones. En mi <a href="/blog/cpts/" target="_blank" rel="noopener noreferrer">guía de preparación para CPTS</a> explico con más detalle cómo trabajé esa ruta.

Ahora bien, **dominar el contenido técnico no equivale a estar preparado para el estilo de examen de OffSec**. Saber explotar una vulnerabilidad es una parte; reconocer cómo están planteados sus escenarios, administrar el tiempo y avanzar sin depender de una solución conocida es otra. Por eso puse tanto énfasis en la práctica.

### Plataformas de práctica

Durante la preparación noté que las máquinas de **OffSec** y las de **Hack The Box** comparten fundamentos, pero no siempre presentan los problemas de la misma manera. La forma de enumerar, encontrar la ruta de entrada y completar un objetivo puede variar bastante. Por eso procuré no aplicar exactamente la misma secuencia de pasos a ambas plataformas: quería entender cómo estaban diseñados los escenarios de OffSec y ajustar mi metodología a ellos.

Para elegir máquinas utilicé las listas de <a href="https://docs.google.com/spreadsheets/d/1dwSMIAPIam0PuRBkCiDI88pU3yzrqqHkDtBngUHNCw8/" target="_blank" rel="noopener noreferrer">TJ Null</a> y <a href="https://docs.google.com/spreadsheets/d/18weuz_Eeynr6sXFQ87Cd5F0slOj9Z6rt/" target="_blank" rel="noopener noreferrer">Lain</a>, dos referencias conocidas en la comunidad. **Mi práctica se concentró principalmente en OffSec Proving Grounds**, porque sus máquinas me ayudaron a familiarizarme con la forma en que OffSec plantea este tipo de retos. Las listas sirven para orientar la práctica, aunque ninguna máquina garantiza reproducir lo que aparecerá en el examen.

Eso no significa que dejara de utilizar Hack The Box. Lo usé como complemento cuando necesitaba profundizar en un tema concreto. Por ejemplo, si Proving Grounds no te ofrece suficientes escenarios para practicar **SQL Injection**, puedes buscar máquinas adicionales en Hack The Box. También utilicé **Hack Smarter** para reforzar mis conocimientos y practicar entornos de Active Directory.

### Laboratorios OSCP A, B y C

Entre los recursos de PEN-200, reservaría un lugar especial para los laboratorios **OSCP A, B y C**. Son escenarios de práctica que incluyen máquinas *standalone* y un entorno de Active Directory. En mi opinión, **los sets de AD son especialmente útiles** porque su estructura y la forma en que debes avanzar entre máquinas se parecen bastante a lo que podrías encontrar durante el examen.

Mi recomendación es dejarlos para cuando ya tengas una metodología relativamente sólida y estés cerca de presentar el examen. Intenta resolverlos con un límite de tiempo, sin consultar *writeups* y utilizando únicamente herramientas y recursos permitidos por OffSec. Así podrás comprobar si tu forma de trabajar funciona bajo presión, qué temas todavía te frenan y qué necesitas reforzar antes del intento real.

### Cómo organicé la práctica

Organicé las máquinas por sistema operativo y tipo de entorno. Primero trabajé con **Linux**, después con **Windows** y finalmente con **Active Directory**. No buscaba solo completar más laboratorios: quería construir y perfeccionar una metodología para cada contexto.

Resolver varias máquinas Linux seguidas me permitió reconocer qué pasos de enumeración funcionaban, qué herramientas me resultaban más útiles y qué comprobaciones estaba pasando por alto. Después de cada máquina ajustaba mis notas y ponía esos cambios a prueba en la siguiente. Repetí el mismo proceso con Windows y AD.

Con el tiempo empecé a identificar patrones y a corregir errores antes de que se repitieran. Eso me dio una forma de trabajar más consistente, sin tener que improvisar desde cero frente a cada objetivo. Para mí fue una parte fundamental de la preparación: **en OSCP necesitas saber cómo continuar cuando no encuentras un camino evidente**, además de saber explotar una vulnerabilidad cuando la identificas.

### Cómo utilicé los *writeups*

Quiero ser transparente sobre otro aspecto de mi preparación: **consulté *writeups* para avanzar en bastantes máquinas, incluso después de aprobar CPTS**. Sé que algunas personas prefieren evitarlos por completo, pero a mí me ayudaron a detectar cosas que estaba pasando por alto y a mejorar mi metodología.

Eso sí, no los utilizaba como primera opción. Antes intentaba agotar las rutas que había identificado, probar otros enfoques y dedicar un tiempo razonable al problema. Si seguía atascado, consultaba la solución con una pregunta concreta en mente: **¿qué información tenía delante y no supe aprovechar, o qué alternativa no había considerado?**

Copiar los comandos hasta obtener acceso puede servir para terminar una máquina, pero aporta poco a tu capacidad para resolver la siguiente. En cambio, si entiendes por qué no encontraste ese camino por tu cuenta, añades el aprendizaje a tus notas y vuelves a reproducir la ruta sin ayuda, el *writeup* se convierte en una herramienta de aprendizaje.

Al final, el objetivo de prepararte no es demostrar que puedes completar todos los laboratorios sin consultar nada. Es aprender de cada escenario y desarrollar las habilidades necesarias para investigar por tu cuenta el día del examen.

## Herramientas que utilicé

Las mejores herramientas son aquellas cuyos resultados sabes interpretar y cuyos fallos puedes resolver. Estas son algunas de las que incorporé a mi metodología, empezando por los proyectos en los que he trabajado personalmente.

### Proyectos que he desarrollado o adaptado

- <a href="https://github.com/y0naldez/Credential-Hunting" target="_blank" rel="noopener noreferrer"><strong>Credential Hunting</strong></a> es un *fork* que he ido adaptando para buscar posibles credenciales y archivos sensibles en Linux y Windows. Lo utilicé como apoyo para la búsqueda de credenciales, sin dejar de revisar manualmente los hallazgos y su contexto.
- <a href="https://github.com/y0naldez/PrivScout" target="_blank" rel="noopener noreferrer"><strong>PrivScout</strong></a> es uno de mis proyectos para analizar y priorizar posibles rutas de escalada de privilegios en Linux. Se centra, entre otras cosas, en permisos SUID, resultados de `sudo -l` y capacidades de archivos. Utiliza referencias como GTFOBins para ayudarme a distinguir qué hallazgos merecen una revisión más profunda, en vez de limitarse a mostrar una lista extensa de resultados.
- <a href="https://github.com/y0naldez/PrivTrace" target="_blank" rel="noopener noreferrer"><strong>PrivTrace</strong></a> es mi herramienta de análisis de escalada de privilegios en Windows. Revisa los privilegios y grupos del usuario, además de servicios, tareas programadas y permisos sobre archivos o ejecutables. Su enfoque es relacionar esas condiciones para señalar posibles caminos que después debo validar manualmente.

### Otras herramientas que utilicé

- <a href="https://github.com/brightio/penelope" target="_blank" rel="noopener noreferrer"><strong>Penelope</strong></a> me ayudó a gestionar *reverse shells* y a trabajar con sesiones interactivas. La prefiero a Netcat para esta tarea por las funciones que ofrece al administrar varias sesiones.
- <a href="https://github.com/peass-ng/PEASS-ng" target="_blank" rel="noopener noreferrer"><strong>PEASS-ng</strong></a>, que incluye **LinPEAS** y **WinPEAS**, me sirvió para la enumeración local de posibles vectores de escalada en Linux y Windows. Sus resultados son puntos de partida para investigar, no vulnerabilidades confirmadas.
- <a href="https://github.com/itm4n/PrivescCheck" target="_blank" rel="noopener noreferrer"><strong>PrivescCheck</strong></a> complementó la enumeración en Windows con comprobaciones orientadas a detectar posibles rutas de escalada de privilegios. Después revisaba cada resultado en el contexto de la máquina.
- <a href="https://github.com/Pennyw0rth/NetExec" target="_blank" rel="noopener noreferrer"><strong>NetExec</strong></a> me resultó útil para enumerar servicios y equipos Windows o de Active Directory, consultar información mediante protocolos como SMB, LDAP y WinRM, y validar credenciales y permisos.
- <a href="https://github.com/login-securite/lsassy" target="_blank" rel="noopener noreferrer"><strong>Lsassy</strong></a> es una herramienta para la extracción remota de credenciales en Windows cuando dispones de los privilegios necesarios. Su funcionamiento puede depender de la versión del sistema y de las protecciones habilitadas.
- <a href="https://github.com/nicocha30/ligolo-ng" target="_blank" rel="noopener noreferrer"><strong>Ligolo-ng</strong></a> fue mi opción para *pivoting*: permite utilizar una máquina comprometida como punto de acceso hacia redes internas. Conviene practicar su configuración antes del examen para no perder tiempo aprendiéndola cuando necesites alcanzar otro segmento.

Ninguna de estas herramientas sustituye la comprobación manual. Un resultado de enumeración solo se convierte en un hallazgo útil cuando entiendes qué significa y validas sus condiciones. También conviene probar las versiones que piensas utilizar y preparar alternativas: durante mi examen perdí varias horas por problemas de compatibilidad en un Windows reciente.

## Mi experiencia durante el examen

### Proctoring y preparación del entorno

Tenía programado el examen para las **9:00 de la mañana** y me conecté al proceso de supervisión aproximadamente a las **8:48**. Esperaba comenzar la parte práctica poco después, pero las verificaciones tomaron más tiempo de lo previsto. Me pidieron desinstalar varias herramientas que utilizaba para programar y trabajar en otros proyectos, entre ellas la aplicación de Codex, Tailscale, algunos servicios de Cloudflare y varios SDK de comunicación.

El mayor problema fueron los servicios de **Cloudflare Tunnel**. Ni siquiera recordaba que seguían instalados y, cada vez que ejecutaba el script de verificación de OffSec, volvían a aparecer pese a mis intentos de eliminarlos. Por eso recomiendo revisar con antelación las aplicaciones y los servicios que tienes activos en tu equipo: descubrirlos durante el proctoring puede hacerte perder bastante tiempo. Esta fue **mi experiencia con las verificaciones de ese día**; no significa que todas esas herramientas estén prohibidas en todos los exámenes.

Después surgió otro inconveniente con mi identificación. El sistema del proctor no reconocía correctamente mis nombres, así que me solicitaron una copia escaneada del documento. Conviene comprobar antes del examen que tu nombre completo esté registrado correctamente en OffSec y coincida con tu identificación. Tener una copia digital legible también puede ayudarte si te ocurre algo parecido.

Una vez resuelto lo anterior, tuve que mostrar mi área de trabajo mediante una revisión de **360 grados con la cámara**, incluida la parte inferior del escritorio. Cuando terminaron las verificaciones, recibí las instrucciones de acceso a la VPN del examen por correo y por fin pude comenzar.

### Mi experiencia con Active Directory

Decidí empezar por **Active Directory**. Venía de presentar CPTS, donde había practicado entornos de AD más complejos, así que me sentía cómodo abordando primero esa parte. Los primeros **10 puntos** llegaron relativamente rápido: los obtuve aproximadamente **30 minutos** después de comenzar.

El bloqueo apareció poco después. Me encontré con una versión muy reciente de Windows y algunas de las herramientas que utilizaba habitualmente no eran compatibles con ella. Aunque tenía bastante claro qué necesitaba investigar, conseguir que funcionaran me tomó mucho más de lo esperado. En uno de esos problemas pasé alrededor de **tres horas** probando soluciones.

Después de varias horas en AD decidí parar para almorzar. Mi descanso duró aproximadamente **una hora y media**, y me vino bien para alejarme del problema antes de seguir probando. No tengas miedo de hacer pausas durante el examen: cuando llevas mucho tiempo atascado, continuar sin descanso puede hacer que pases por alto lo que tienes delante. Eso sí, avisa al proctor cuando te ausentes y cuando regreses, siguiendo sus indicaciones, aunque no siempre recibas una respuesta inmediata.

Al volver, seguí trabajando en el mismo bloqueo. Tras aproximadamente **otra hora y media**, conseguí resolver el problema de compatibilidad y obtener los siguientes **10 puntos**. Ya tenía **20 puntos de AD**, pero todavía quedaba parte del entorno por comprometer. Decidí no dedicarle más tiempo en ese momento; antes de pasar a las máquinas *standalone*, tomé otro descanso de alrededor de **una hora**.

Esa etapa me dejó una lección clara: no basta con comprobar que una herramienta funciona en los laboratorios donde practicas. También conviene probarla en versiones recientes de Windows y conocer alternativas para cuando falle en pleno examen.

### Mi experiencia con las máquinas *standalone*

Al regresar de ese segundo descanso comencé con las máquinas independientes y el avance fue bastante mejor. Resolví las dos primeras en aproximadamente **una hora y cuarenta minutos cada una**, un tiempo parecido al que solía necesitar durante la práctica. Eso me permitió recuperar parte de las horas que había perdido en AD.

La última máquina, en cambio, me tomó alrededor de **tres horas**. Su vulnerabilidad no me pareció especialmente compleja; el problema era el cansancio que ya llevaba acumulado. Empecé a cometer errores que normalmente habría detectado enseguida, sobre todo con la sintaxis de algunos comandos, y perdí tiempo intentando entender por qué no funcionaban.

Al recordarlo, son fallos sencillos. Durante el examen, después de tantas horas de trabajo, se convirtieron en un bloqueo real. Fue entonces cuando entendí que **administrar el cansancio importa tanto como administrar el tiempo**.

Finalmente completé las tres *standalone* y obtuve sus **60 puntos brutos**. Sumados a los **20 puntos de AD**, terminé la parte técnica con **80 puntos brutos**, bajo el sistema de puntuación vigente en mi intento.

### Últimas horas y documentación de evidencias

Entre las máquinas, el almuerzo, la cena y los descansos, terminé el trabajo práctico aproximadamente a la **una de la madrugada**. En lugar de seguir probando rutas de ataque, dediqué las horas restantes a revisar lo que necesitaría para el reporte.

Utilicé **Obsidian**, donde ya acostumbraba documentar mis prácticas, para ordenar las capturas de pantalla, los comandos y la secuencia de pasos seguida en cada máquina. Había tomado notas durante el examen, pero aproveché ese tiempo para completar explicaciones, revisar las rutas de explotación y comprobar que no faltara ninguna evidencia importante.

Mi recomendación es **documentar mientras avanzas**, no esperar hasta el final. Después de muchas horas es fácil olvidar un comando, una credencial utilizada o un paso que explica cómo llegaste al objetivo. Conseguir acceso a las máquinas es solo una parte: también necesitas demostrarlo con claridad en el reporte.

## El reporte también forma parte del examen

Conseguir acceso no basta: hay que demostrar **cómo** se alcanzó cada objetivo y aportar las pruebas exigidas. La <a href="https://help.offsec.com/hc/en-us/articles/360046787731-OSCP-Reporting-Requirements" target="_blank" rel="noopener noreferrer">guía de requisitos del reporte</a> y la <a href="https://help.offsec.com/hc/en-us/articles/360040165632-OSCP-Exam-Guide" target="_blank" rel="noopener noreferrer">guía del examen</a> explican los requisitos de documentación, capturas y entrega. Los puntos se asignan únicamente a objetivos debidamente documentados.

Si no tienes experiencia redactando reportes, aprovecha los laboratorios OSCP A, B y C para practicar. Documenta algunas máquinas como si fueran parte del examen: objetivo, enumeración relevante, explotación, escalada, comandos y evidencia. La práctica de reportes en otras certificaciones también puede ayudarte, pero debes ajustar el resultado a las reglas específicas de OffSec. Mi <a href="/blog/cja_reporte/" target="_blank" rel="noopener noreferrer">ejemplo de reporte estilo CJCA</a> puede servir como referencia para ordenar hallazgos, aunque **no es una plantilla de OSCP**.

## ¿Qué cambiaría si volviera a presentar OSCP?

Si tuviera que prepararme otra vez, me concentraría en **hacer mi metodología más fácil de seguir y más adaptable**. No intentaría resolver muchas más máquinas por el simple hecho de aumentar la cantidad; haría estos cuatro cambios concretos en mi forma de practicar.

### Añadiría checklists a cada fase de enumeración

Mi metodología ya incluía pasos para analizar una aplicación web, pero no siempre tenía una forma clara de marcar qué había comprobado y qué seguía pendiente. Prepararía una lista breve para registrar, por ejemplo, la búsqueda de directorios, la enumeración de subdominios cuando corresponda, las tecnologías identificadas y las versiones de los servicios.

También incluiría comprobaciones sencillas que es fácil olvidar, como revisar `robots.txt` o buscar vulnerabilidades conocidas de una versión concreta. El objetivo del checklist sería poder detenerme, mirar lo que ya hice y descubrir qué falta sin depender de mi memoria después de varias horas de trabajo.

### Probaría mis herramientas en versiones recientes de Windows

Antes del examen prepararía una máquina virtual con **Windows 11** para ejecutar las herramientas que suelo usar en enumeración y escalada de privilegios. Si una falla, investigaría por qué, anotaría la versión afectada y dejaría preparada una alternativa. Así comprobaría su compatibilidad durante la práctica, cuando todavía tengo tiempo para resolver el problema.

### Planificaría más descansos cuando dejara de avanzar

Si llevo mucho tiempo repitiendo pruebas sobre el mismo bloqueo sin obtener información nueva, haría una pausa antes de seguir. Al regresar revisaría qué hipótesis he descartado, qué evidencia tengo y si conviene cambiar de objetivo. La intención es volver con una decisión más clara, en lugar de seguir trabajando por inercia.

### Prepararía alternativas para las técnicas que utilizo

Por ejemplo, si durante la enumeración de Windows encuentro que mi usuario tiene `SeImpersonatePrivilege`, no prepararía una sola herramienta de la familia *Potato* para intentar aprovecharlo. Practicaría **dos o tres alternativas** y aprendería qué condiciones necesita cada una. Tener ese privilegio no garantiza que cualquier variante funcione: una herramienta puede fallar por la versión del sistema o alguna particularidad del entorno. Con otras opciones ya probadas, podría cambiar de enfoque sin empezar la investigación desde cero.

Aplicaría la misma idea a la enumeración, la transferencia de archivos y la explotación. **No se trata de acumular herramientas**, sino de entender qué posibilidad ofrece cada técnica, cómo comprobar que aplica y cuándo conviene cambiar de enfoque. Esos cambios harían mi metodología más completa sin convertir la preparación en una carrera por resolver más máquinas.

## Reflexión final

Después de aprobar OSCP en mi primer intento, lo que más valoro de la experiencia es haber puesto a prueba mi forma de trabajar. Las máquinas de práctica me dieron una base técnica, pero durante el examen tuve que decidir qué investigar, cuándo dejar una hipótesis y cómo continuar cuando una herramienta en la que confiaba dejó de funcionar. Ahí entendí que una metodología sólida te ayuda a hacer mejores preguntas y a tomar decisiones con la información que tienes, incluso cuando todavía no ves el camino completo.

También aprendí a prestar más atención al cansancio. Al principio podía detectar un error en un comando casi de inmediato; muchas horas después, ese mismo error podía mantenerme atascado. Tomar un descanso, volver a enumerar o revisar mis notas no era perder tiempo si me permitía regresar con una idea más clara. Haber practicado distintas técnicas fue útil, pero **aprender a reconocer cuándo necesitaba cambiar de enfoque** resultó igual de importante.

El examen también me recordó cuánto importa **volver a lo básico**. En una época en la que es muy fácil pedirle a una IA que explique un error o complete un comando, podemos dejar de practicar la búsqueda por cuenta propia y la lectura de documentación técnica. A mí me ayudó mucho **googlear mensajes de error, consultar la documentación de las herramientas y comprobar si lo que encontraba aplicaba a mi caso**. La respuesta no siempre estaba en el primer resultado: tenía que entender qué hacía un parámetro, revisar la versión que estaba utilizando y probar la solución en el entorno.

Me quedo con una lección que aplicaré en los próximos laboratorios y evaluaciones: **prepararse bien es construir un proceso que puedas ajustar cuando el escenario cambie**. Cada bloqueo que analizas, cada alternativa que pruebas y cada hallazgo que documentas fortalece ese proceso. Saber volver a esas habilidades básicas me ayudó a seguir avanzando durante mi primer examen.

