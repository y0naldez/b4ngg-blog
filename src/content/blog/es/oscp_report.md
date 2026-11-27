---
title: "OSCP: Cómo redactar el reporte del examen"
description: "Guía para estructurar y redactar un reporte para el examen OSCP de OffSec, con un ejemplo ilustrativo en PDF."
pubDate: 2026-11-26T12:00:00-06:00
heroImage: '../../../assets/oscp/oscp_report.png'
lang: "es"
translationKey: "oscp-report-example"
category: "OSCP"
---

En este post explicaré cómo estructurar y redactar un reporte para el examen OSCP de OffSec. Recorreremos los campos de la plantilla para entender qué información corresponde a cada uno, cómo presentar las pruebas y qué errores conviene evitar. Al final encontrarás un PDF para ver estas indicaciones aplicadas a un documento de ejemplo.

---

## Sections

Para explicar cómo se redacta el reporte, tomaré como referencia la <a href="https://docs.sysreptor.com/offsec-reporting-with-sysreptor" target="_blank" rel="noopener noreferrer">plantilla de OSCP disponible en SysReptor</a>.

En esta plantilla, **Sections** agrupa cinco apartados: **Student**, **Document Control**, **High-Level Summary**, **Methodologies** y **Appendix**. Cada uno tiene una función dentro del documento. En nuestro ejemplo no utilizaremos **Appendix**; a continuación veremos, uno por uno, los otros cuatro apartados y qué información corresponde a cada uno.

---

### Student

La primera sección, **Student**, reúne el nombre, el OSID y el correo del estudiante que presenta el reporte.

### Document Control

En **Document Control** se registran el título, la fecha y la versión del reporte.

### High-Level Summary

Esta sección permite entender el resultado sin leer todavía cada comando. En SysReptor contiene dos campos: **High-Level Summary** y **Recommendations**.

#### High-Level Summary

Este campo responde a tres preguntas: **qué se evaluó, hasta dónde se llegó y por qué importa**. Empieza con una descripción breve del alcance y del punto de partida de la evaluación. Después resume el resultado confirmado en cada entorno: qué sistemas fueron comprometidos, con qué nivel de acceso se terminó y cuáles quedaron sin comprometer. Termina con las debilidades principales y el impacto que podrían tener. Así, quien lea solo esta parte entenderá el resultado del trabajo sin tener que reconstruirlo a partir de los comandos.

Redáctalo como una síntesis, no como una cronología de la explotación. Cada resultado que menciones debe estar respaldado más adelante en **Findings**. Si encontraste una credencial pero no comprobaste que funcionara en otro equipo, descríbela como una posible ruta pendiente de validar; no afirmes que hubo movimiento lateral. Deja los comandos, las capturas y la explicación de cada paso para la sección técnica.

#### Recommendations

Aquí conviertes las debilidades del resumen en **acciones que permitan reducir el riesgo**. Agrupa las recomendaciones por problema y presenta primero las más urgentes. Para cada una, indica qué debe cambiarse y qué riesgo disminuye con ese cambio. Por ejemplo, si una captura de red quedó accesible para usuarios que no deberían verla, la recomendación debe indicar que se restrinja su descarga; «mejorar la seguridad» no le dice al lector qué hacer.

Mantén esta parte al nivel de medidas generales y deja las instrucciones técnicas específicas junto al hallazgo correspondiente. No añadas recomendaciones desconectadas de lo observado ni describas como vulnerables sistemas cuya configuración no comprobaste. Si una posible ruta quedó sin validar, puedes recomendar que se investigue, dejando claro que todavía no es un hallazgo confirmado.

### Methodologies

En **Methodologies** se describe el proceso que siguió la evaluación. Esta parte ayuda al lector a entender desde dónde comenzaron las pruebas, cómo se identificaron las posibles rutas de acceso y qué se hizo al terminar. La plantilla la divide en seis campos que veremos a continuación.

#### Methodologies

Presenta el enfoque general de la evaluación. Explica el orden de las etapas que realizaste —por ejemplo, reconocimiento, enumeración, validación, acceso y revisión posterior— y cualquier condición que cambiara el punto de partida, como recibir credenciales para un escenario de *assumed breach*. Esto permite entender por qué ciertas pruebas se hicieron antes que otras.

Escribe solo las etapas que efectivamente realizaste. Aquí se describe el proceso común; los comandos, resultados y decisiones particulares de cada máquina se desarrollan en **Findings**.

#### Information Gathering

Identifica los sistemas incluidos en el alcance y la información disponible antes de intentar acceder a ellos: nombres, direcciones IP, funciones conocidas, redes a las que había conectividad y credenciales iniciales proporcionadas. Si el acceso a una red interna dependía de una máquina con dos interfaces, explícalo aquí. El lector podrá entender de dónde salieron los objetivos y desde qué posición se evaluaron.

Aclara qué información se recibió al inicio y qué se descubrió durante las pruebas. Incluir un sistema en el alcance no significa que se haya comprometido; el resultado de cada objetivo se documenta después. Evita publicar contraseñas en la versión pública del reporte.

#### Service Enumeration

Este campo explica **cómo identificaste los servicios disponibles** y qué buscabas al hacerlo. Describe la secuencia general: descubrimiento de puertos, identificación de servicios y versiones, y comprobaciones adicionales según los resultados. Si usaste distintas técnicas para servicios web, SMB o WinRM, indica el criterio que te llevó a examinarlos.

No conviertas este campo en un listado de todas las salidas de escaneo. En **Findings**, dentro del objetivo correspondiente, se incluyen los comandos exactos, los resultados relevantes, las capturas y la interpretación que justificó el siguiente paso. Una versión detectada por sí sola tampoco debe presentarse como una vulnerabilidad confirmada.

#### Penetration

Resume cómo se validaron las rutas identificadas y qué acceso se consiguió. Distingue el acceso inicial de una escalada de privilegios o de un posible movimiento hacia otro sistema. Indica el nivel de acceso alcanzado y el método general que lo permitió, sin repetir todavía toda la secuencia de comandos.

Limita el resultado a lo que pudiste comprobar. Encontrar una credencial o identificar una técnica posible no demuestra que esa credencial funcione ni que la técnica haya tenido éxito. El recorrido detallado y sus evidencias deben aparecer en **Findings**.

#### Maintaining Access

Explica cómo conservaste el acceso durante el tiempo necesario para continuar las pruebas y si estableciste algún mecanismo de persistencia. Si solo utilizaste una sesión SSH o WinRM y no creaste cuentas, tareas o servicios para volver a entrar, indícalo de forma breve. Así queda claro qué acceso se mantuvo y si se introdujeron cambios en el sistema.

Describe únicamente los mecanismos que realmente configuraste. Una sesión abierta permite seguir trabajando, pero no demuestra que exista persistencia después de cerrarla.

#### House Cleaning

Registra qué dejaste en los sistemas durante la evaluación y qué hiciste con ello al terminar: archivos transferidos, herramientas ejecutadas, cuentas creadas o configuraciones modificadas. Señala qué artefactos se eliminaron, cuáles permanecieron y cómo comprobaste su estado. Esto permite conocer los cambios que pudo dejar la prueba.

Si no verificaste la eliminación de un archivo o la reversión de un cambio, déjalo indicado. La limpieza debe describir acciones comprobadas; una afirmación general de que «todo quedó como antes» necesita evidencia que la respalde.

## Findings

En SysReptor, **Findings** reúne los resultados técnicos por objetivo. Cada máquina tiene su propio registro: identificación, servicios encontrados, acceso inicial, escalada de privilegios y pruebas del resultado. Esta organización permite que otra persona siga la ruta desde la primera observación hasta el acceso conseguido y compruebe qué evidencia respalda cada afirmación.

La plantilla separa los objetivos **Standalone Machines** del **Active Directory Set**. Primero veremos qué información se escribe en cada campo de una máquina standalone; después abordaremos el set AD. El PDF enlazado al final muestra cómo se ve un reporte ya redactado.

### Standalone Machines

**Standalone Machines** reúne las máquinas evaluadas de forma independiente del set de Active Directory. Para cada una se crea un registro con dos partes: los datos que identifican el objetivo y el recorrido técnico. En este último se explican las pruebas en orden, con sus comandos, resultados y capturas. Cada imagen debe mostrar el resultado que describes y llevar un pie que indique qué demuestra.

#### Standalone #1

##### Datos iniciales del objetivo

###### Target Name

Escribe un nombre que permita reconocer el objetivo de forma inequívoca. Si la plantilla muestra **Target #1**, puedes sustituirlo por un identificador como **Standalone #1**. Usa esa misma identificación en los títulos y las referencias a las capturas para que el lector sepa a qué máquina pertenece cada prueba.

###### IP Address

Anota la IP asignada al objetivo y comprueba que coincida con la que aparece en los comandos y las capturas. Si la dirección cambia durante una práctica, deja claro a qué sesión corresponde cada evidencia. Una IP inconsistente puede hacer imposible verificar que los resultados pertenecen al objetivo descrito.

###### Target Type

Selecciona el grupo al que pertenece la máquina. En este caso corresponde **Standalone Machines**, porque el objetivo se evalúa de forma independiente. Este campo ayuda a que el reporte y su índice mantengan separados los recorridos standalone y los del set AD.

###### Severity

Indica la gravedad de la debilidad documentada y justifícala con el acceso obtenido, las condiciones necesarias para explotarla y su impacto. La severidad debe reflejar lo que demuestran las pruebas; obtener una flag no basta por sí solo para asignar **Critical**. Si la plantilla reúne varias debilidades bajo un objetivo, explica qué parte de la cadena sustenta la valoración elegida.

##### Recorrido técnico

###### Service Enumeration

Empieza con el **escaneo completo de puertos**: incluye el comando que ejecutaste, la IP objetivo, la salida con los puertos abiertos y una captura legible de esa salida. Si después hiciste un escaneo dirigido para identificar servicios y versiones, añade también su comando, los resultados relevantes y otra captura. Explica por qué pasaste del primer escaneo al segundo y qué servicio decidiste investigar a partir de ellos.

Documenta las comprobaciones posteriores que influyeron en esa decisión, incluso cuando el resultado fue negativo. Acompaña cada resultado importante con su captura y una frase que indique qué demuestra. Evita pegar salidas extensas sin señalar las líneas útiles; **una versión detectada todavía no demuestra una vulnerabilidad**.

###### Initial Access

Explica la ruta desde el servicio investigado hasta la **primera sesión** en el objetivo. Para cada paso, muestra la solicitud, comando o acción realizada, el fragmento de respuesta que motivó el siguiente paso y una captura que lo respalde. Si intervino una credencial, indica cómo se obtuvo y qué prueba confirmó que funcionaba, sin exponer su valor en la versión pública.

Termina con el comando que produjo la sesión y una captura donde se vean la conexión, la identidad obtenida y el equipo al que se accedió. Si usaste la misma credencial en servicios distintos, documenta la validación en cada uno. La narración debe permitir reproducir el acceso sin obligar al lector a adivinar cómo se pasó de un hallazgo a una shell.

###### Privilege Escalation

Comienza mostrando **desde qué usuario o nivel de acceso partiste**. Incluye los comandos de enumeración local que revelaron permisos, servicios o configuraciones relevantes, sus salidas y capturas. Explica por qué uno de esos resultados permitía intentar una escalada. Después documenta el comando o la técnica utilizada, su resultado y una captura que confirme la nueva identidad o los privilegios obtenidos.

Si una herramienta o referencia te ayudó a elegir la técnica, identifica su origen y explica qué aportó. Una recomendación automática es una pista; la prueba de la escalada debe mostrar el resultado en el objetivo. El lector necesita ver tanto la condición aprovechada como la verificación final.

###### Post-Exploitation

Registra las comprobaciones realizadas después de obtener acceso y coloca aquí las **pruebas finales**. Para cada archivo de prueba, muestra el comando usado para leerlo, el resultado y una captura de la sesión apropiada. Si hay pruebas de usuario y de administrador, preséntalas por separado para que cada una respalde el nivel de acceso correspondiente. Cierra con un resumen breve de lo que se comprobó y de lo que quedó pendiente.

En un **examen OSCP**, los archivos y requisitos de prueba se rigen por el <a href="https://help.offsec.com/hc/en-us/articles/360040165632-OSCP-Exam-Guide" target="_blank" rel="noopener noreferrer">Exam Guide de OffSec</a>. Para cada `local.txt` o `proof.txt`, OffSec exige mostrar **el contenido del archivo en una shell interactiva, leído desde su ubicación original con `cat` o `type`, y la IP del objetivo en la captura**. En Linux se puede mostrar la IP con `ip addr` o `ifconfig`; en Windows, con `ipconfig`. El valor también debe enviarse al panel de control antes de que termine el examen. Deja visibles la flag y la IP en la captura; si ocultas contraseñas, no cubras la prueba exigida.

Antes de dar por terminado el objetivo, revisa que las IP, las identidades y las rutas sean coherentes a lo largo del texto, y que cada paso técnico importante tenga su comando, resultado y captura correspondiente.

### Active Directory Set

En **Active Directory Set** se documentan los equipos del entorno de dominio. Crea un registro para cada objetivo que debas reportar y explica hasta dónde llegaste en él, siguiendo las instrucciones del examen. La relación entre máquinas importa: indica desde cuál realizaste una prueba, a qué red podías llegar y qué identidad utilizaste. Descubrir otro host o una credencial puede abrir una ruta de investigación, pero solo debes afirmar que accediste a ese host cuando lo hayas comprobado.

Para fines prácticos, el PDF de ejemplo desarrolla una sola estación de un set ficticio. Aquí veremos cómo llenar los campos de **cualquier equipo del set**; el documento enlazado al final muestra cómo queda aplicado a ese escenario.

#### Equipo del set

##### Datos iniciales del objetivo

###### Target Name

Escribe el nombre del equipo tal como lo identificaste en el entorno o en las instrucciones del examen. Mantén ese nombre en los títulos, comandos y pies de captura. Si un nombre se resolvió a varias direcciones o cambió durante las pruebas, explica cuál corresponde al objetivo documentado.

###### IP Address

Registra la IP del equipo y verifica que coincida con la mostrada en los escaneos, las conexiones y las capturas. Si llegaste al equipo a través de una ruta interna o de otra máquina del set, aclara desde dónde era accesible; así el lector podrá entender el camino de red seguido.

###### Target Type

Selecciona **Active Directory Set**. Este campo sitúa el objetivo dentro del entorno de dominio y lo distingue de una máquina standalone. Describe su función —por ejemplo, estación de trabajo o servidor— cuando la hayas identificado y sea útil para entender la ruta.

###### Severity

Valora la gravedad según la debilidad comprobada, el acceso obtenido y el impacto que podría tener en el dominio. Sustenta la clasificación con la evidencia presentada más abajo. Una credencial encontrada o un host visible en la red no justifican por sí solos afirmar compromiso de otros sistemas.

##### Recorrido técnico

###### Service Enumeration

Comienza con el **escaneo de puertos del equipo**: muestra el comando, la IP, los servicios encontrados y una captura legible. Si ejecutaste un escaneo dirigido o enumeraste servicios como SMB, LDAP o WinRM, añade los comandos, los resultados relevantes y sus capturas. Explica qué reveló cada prueba sobre el equipo y por qué decidiste continuar por una ruta concreta.

Si contabas con credenciales desde el inicio, indica que fueron proporcionadas para un escenario de *assumed breach* y separa las comprobaciones sin autenticación de las realizadas con esa identidad. Al enumerar recursos compartidos o información del dominio, registra los permisos observados y la cuenta con la que hiciste la consulta. Una respuesta positiva de un servicio no demuestra acceso administrativo: muestra exactamente qué acción fue posible y respáldala con la captura correspondiente.

###### Initial Access

Explica **cómo se obtuvo la primera sesión** en el equipo. Si el examen proporcionó credenciales iniciales, preséntalas como punto de partida; si las descubriste durante la evaluación, indica dónde aparecieron y cómo validaste su uso. Muestra el comando o procedimiento de conexión, el resultado y una captura de la sesión. Comprueba la identidad y el equipo con comandos como `whoami` y `hostname` para que quede claro qué acceso lograste.

Si llegaste a la sesión desde otra máquina del set, documenta también ese recorrido: qué host sirvió de origen, cómo se alcanzó la red interna y qué identidad se utilizó. No des por hecho un acceso interactivo solo porque una autenticación a un servicio funcionó. Oculta las contraseñas en una versión pública sin tapar los comandos ni las pruebas del acceso.

###### Privilege Escalation

Parte de la identidad y los privilegios de la sesión inicial. Incluye los comandos de enumeración local —por ejemplo, `whoami /priv`, la revisión de grupos o de servicios—, sus resultados y capturas. Señala la configuración que permitió intentar la escalada y explica por qué la técnica elegida era aplicable a ese equipo.

Después muestra el comando o procedimiento ejecutado y una captura de la verificación final, como `whoami` desde la nueva sesión. Si utilizaste una herramienta externa, identifica su origen. La presencia de un privilegio es el hallazgo que orienta la prueba; el nuevo nivel de acceso se afirma solo cuando el resultado lo demuestra.

###### Post-Exploitation

Registra las comprobaciones realizadas tras obtener acceso y las pruebas finales de ese equipo. Si leíste un archivo de prueba, muestra el comando, la salida y la captura desde la sesión adecuada. Si hallaste credenciales o archivos sensibles, explica dónde estaban, qué cuenta afectaban y qué riesgo sugerían; oculta la contraseña en una versión pública. Documenta cualquier intento posterior de usar esos datos en otro host en el registro de ese objetivo, y distingue lo validado de lo que quedó pendiente.

Para un examen real, la captura de `proof.txt` debe seguir la <a href="https://help.offsec.com/hc/en-us/articles/360040165632-OSCP-Exam-Guide" target="_blank" rel="noopener noreferrer">guía de OffSec</a>: leerlo con `type` desde su ubicación original en una shell interactiva, mostrar el contenido y **la IP del objetivo con `ipconfig` en la misma captura**. Envía también el valor al panel de control antes de que termine el examen. Cierra el registro con el acceso confirmado en ese equipo y los límites de lo que pudiste comprobar.

## Ejemplo de reporte en PDF

Ahora que conoces qué va en cada sección y cómo respaldar el recorrido técnico, puedes ver el <a href="https://drive.google.com/file/d/1rf6PsHAJq65m2XzwCdg63mCAzMNAJ2eL/view?usp=sharing" target="_blank" rel="noopener noreferrer">reporte de ejemplo en PDF</a>. Allí se simula cómo podría verse un reporte de examen OSCP hecho con SysReptor: **Cap**, una máquina de Hack The Box, representa el objetivo *standalone*, y una estación de un **set de Active Directory ficticio** muestra cómo se documentaría un equipo del entorno de dominio.

El PDF te permite ver juntas las secciones generales, los hallazgos y las evidencias del recorrido. Úsalo como referencia para la estructura y la presentación de tu propio reporte. El set de Active Directory y sus resultados son ilustrativos; algunos lugares para capturas permanecen señalados como espacios reservados y el documento no contiene material de un examen real.
