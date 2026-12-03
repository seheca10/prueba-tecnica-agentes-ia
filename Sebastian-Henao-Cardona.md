# Sebastian Henao Cardona

Dec 2, 2026

**Prueba técnica: desarrollo con agentes de IA.** Desarrollador con unos 10 años de experiencia, freelance, con base en Colombia. Trabajo principalmente con Laravel y uso Claude Code con la metodología SDD (spec-driven development). Donde no he usado algo, lo digo.

## Bloque 1. Herramientas y fundamentos

### 1. Tu experiencia con harnesses

*¿Qué harnesses de agentes has usado para desarrollar? ¿Cuál te gusta más y por qué? ¿En qué situación elegirías otro?*

*Incluye en tu respuesta:*

- *Cuánto tiempo los usaste y en qué tipo de proyectos.*
- *Qué diferencias concretas notaste entre ellos, más allá de «este es mejor».*
- *Qué modelo usas con cada uno y si cambias de modelo según la tarea.*

*Por qué lo preguntamos: queremos saber si tu experiencia viene de uso real y si comparas herramientas por razones técnicas.*

**Respuesta**

Mi harness principal es Claude Code, que uso desde hace unos ocho meses, desde que regresé a Colombia, y en ese tiempo me he especializado en desarrollo asistido por IA. Lo uso en proyectos de clientes, sobre todo en Laravel, como un sistema de inventarios de propiedades con tickets PQRS para una inmobiliaria. También probé Antigravity y OpenCode, pero poco tiempo, así que mi comparación entre ellos es limitada.

Lo que más me gusta de Claude Code como herramienta, y no solo como modelo, es que carga automáticamente el archivo CLAUDE.md al iniciar cada sesión, tiene hooks integrados y permite usar subagentes con su propio contexto, lo que ayuda a delegar tareas rutinarias. Los subagentes no los uso mucho en el día a día, pero entiendo cómo funcionan y cómo orquestarlos, y estoy aplicando SDD, donde el spec define la tarea antes de implementarla.

De OpenCode me sorprendieron dos cosas cuando lo probé: cambiar de modelo entre proveedores es muy simple, incluso con opciones gratuitas, y tiene los modos plan y build separados, con atajos de teclado para alternar entre ellos, lo que va en línea con mi hábito de planear antes de ejecutar. Si cambiara de harness, lo haría por OpenCode, sobre todo si necesito flexibilidad de proveedores. De Antigravity no puedo comparar con criterio porque lo usé muy poco.

En modelos, uso Opus para el procesamiento profundo: desarrollo nuevo y planes para implementar módulos. Uso Sonnet para tareas más rutinarias y monótonas. Reconozco que no he comparado harnesses con el mismo modelo de forma sistemática.

### 2. El modelo y el harness

*Explica con tus palabras qué hace el harness que el modelo por sí solo no hace. Si mañana cambias de harness pero mantienes el mismo modelo, ¿qué cambia en tu forma de trabajar y qué no?*

*Incluye en tu respuesta:*

- *Las piezas que, según tú, componen un harness.*
- *Un caso en que el harness, y no el modelo, fue la causa de un buen o un mal resultado.*

*Por qué lo preguntamos: separar el modelo de la herramienta es la base para diagnosticar problemas y elegir bien.*

**Respuesta**

El modelo solo recibe texto y devuelve texto. El harness es la capa que le da capacidades adicionales: puede crear y editar archivos, conectarse a sistemas externos mediante MCP, orquestar agentes y subagentes, y ejecutar hooks. También carga el contexto, como el CLAUDE.md, y gestiona qué puede hacer el agente sin pedirme aprobación.

Mi caso real: cuando empecé usaba Claude desde el navegador, en un chat. Pasar a Claude Code, donde el agente genera y edita archivos directamente en el proyecto, me dio un abanico de posibilidades mucho más amplio. El modelo era el mismo; lo que cambió fue el harness.

Si mañana cambio de harness y mantengo el mismo modelo, no cambia la capacidad de interpretación del modelo ni mi método de trabajo con SDD. Lo que cambia es cómo interactúa con el sistema operativo y con sistemas externos, cómo se orquestan agentes y subagentes, y la forma en que yo me comunico con la herramienta y le doy permisos.

## Bloque 2. Contexto e instrucciones

### 3. Primer día en una base de código heredada

*Llegas a un repositorio grande, con varios años de historia y en el que han trabajado muchas personas. No conoces el código. ¿Qué instrucción le das al agente para empezar?*

*Escribe el prompt literal, tal cual lo pegarías, y después explica por qué lo escribiste así.*

*Por qué lo preguntamos: la primera instrucción decide si el agente entiende antes de tocar o si empieza a cambiar cosas que no conoce.*

**Respuesta**

Una práctica que uso es pedirle a un modelo que me ayude a estructurar el prompt para que sea claro y preciso. El prompt que le daría al agente es este:

> Estoy recibiendo este repositorio de un proyecto que no conozco. En esta fase no edites ni crees ningún archivo: solo necesito exploración y lectura. Quiero un mapa de cómo funciona el proyecto, dividido en partes: la estructura general y el propósito de cada módulo; las entradas de información a la aplicación; las conexiones con terceros y servicios externos; cómo funciona la autenticación; qué tests están implementados; cómo se instala y se corre el proyecto, incluyendo build y tests; y las zonas de riesgo, como código frágil, sin tests o con deuda técnica. Cita el archivo concreto en el que se apoya cada afirmación. Si hay algo que no puedes leer o confirmar, márcalo como «no revisado» y lo revisamos entre los dos. Después de esto, propón un plan de trabajo para mejorarlo.

Lo escribí así porque primero hay que entender y después planear. Prohibirle editar evita que cambie código que no conoce. Pedirle que cite archivos me permite verificar sus afirmaciones, y que marque lo no confirmado evita que se base en suposiciones. Después del mapa reviso el plan con el agente y lo convertimos en specs con SDD.

### 4. El archivo de instrucciones del repositorio

*¿Qué pondrías en el archivo de instrucciones persistentes del proyecto (CLAUDE.md, AGENTS.md o equivalente)? ¿Qué no pondrías nunca? ¿Cómo lo mantienes al día cuando el código y el equipo cambian?*

*Si tienes uno real, puedes compartir un fragmento sin datos sensibles.*

*Por qué lo preguntamos: ese archivo es la memoria del agente entre sesiones; bien hecho sube la calidad de todo lo que produce, mal hecho la baja.*

**Respuesta**

En el CLAUDE.md pongo lo que el agente no puede deducir leyendo el código: los comandos para instalar, correr y probar el proyecto; las convenciones que no son obvias; las reglas de arquitectura que no se pueden romper, y las restricciones de producción. No pongo nunca claves, credenciales ni datos de clientes; tampoco permisos, que van en la configuración del harness, ni lo que ya se ve en el código.

Este es un fragmento real del CLAUDE.md de la intranet de inventarios y PQRS que mantengo para una inmobiliaria, sin los nombres del cliente:

```markdown
- Todo el código nuevo va en inglés (Laravel/PSR-12). Parte del código existente tiene nombres en español (`CatalogoPermisos`, tablas como `propiedads`). No los renombres por iniciativa propia: muchos están atados a datos de producción.
- `CONTEXT.md`, `MEMORY.md` y `specs/` los escribieron herramientas anteriores y exageran el avance. Tómalos como pistas y verifica contra el código.
- Los tests usan la BD `<proyecto>_testing`. `tests/CreatesApplication.php` aborta si la BD activa no termina en `_testing`. Esto existe porque una configuración cacheada hizo una vez que la suite borrara la BD de desarrollo. Nunca ejecutes `php artisan config:cache` en local. Nunca debilites el guard.
- Nunca edites una migración que ya pudo haber corrido en producción; crea una nueva.
```

Cada regla lleva su porqué. Sin él, el agente aplica mal la regla en los casos borde, o la toma por un error y la «corrige»: por ejemplo, podría debilitar el guard para que los tests pasen.

Para mantenerlo al día, lo actualizo después de cambios grandes. El proyecto es mío: la primera mitad la escribí yo solo, sin asistencia, y la IA entró cuando iba por la mitad. Conozco el código desde antes de usar el agente, así que puedo detectar cuándo se equivoca. Tras actualizar el proyecto a Laravel 12, agregué al CLAUDE.md que la app conserva el esqueleto de Laravel 8 y que los componentes Livewire viven en `App\Http\Livewire`, porque eso no se deduce de la versión instalada. También lo depuro, porque tiende a llenarse de cosas que gastan contexto. Siendo honesto, el archivo empezó con el comando init y durante un tiempo no lo revisé con disciplina; es algo que estoy corrigiendo.

Sobre el equipo: trabajo como freelance, casi siempre solo, así que no tengo un proceso de equipo probado. Lo haría así: el archivo vive en el repositorio, sus cambios pasan por pull request como cualquier código, y cuando una corrección se repite en las revisiones, se vuelve una regla. Lo que debe cumplirse siempre lo llevaría a un hook en vez de una regla escrita.

### 5. De un ticket vago a una tarea para el agente

*Te llega este ticket: «El checkout está lento, hay que mejorarlo». Conviértelo en la instrucción que le darías al agente. ¿Qué partes de este trabajo le delegarías y cuáles harías tú?*

*Por qué lo preguntamos: lo que entrega un agente depende sobre todo de cómo se le define el trabajo.*

**Respuesta**

Lo primero es entender dónde está el cuello de botella antes de cambiar nada. Para eso hago una revisión manual y también le pido al agente que investigue. La instrucción que le daría es esta:

> El checkout está lento. En esta fase no modifiques código. Analiza el flujo y mide dónde se pierde el tiempo: consultas a la base de datos, llamadas a servicios externos como el pago, procesamiento de datos u obtención de la ubicación. Dame los cuellos de botella con datos, no con suposiciones, y propón opciones con el impacto esperado y el riesgo de cada una. Marca lo que no puedas medir.

Antes de optimizar definiría con el negocio qué significa «lento» y cuál es la meta, por ejemplo bajar de seis a dos segundos, para saber cuándo terminé.

En el reparto, el agente perfila, propone opciones, corrige el código y escribe los tests. Yo decido qué opción se implementa, porque puede tener compromisos de negocio, sobre todo si toca el pago. También hago la revisión del fix y del diff, y el pull request lo apruebo yo, porque soy quien acepta el trabajo del agente.

### 6. Sesiones largas y contexto

*Llevas dos horas en una sesión con el agente. Empieza a olvidar decisiones que tomaron juntos, repite errores que ya había corregido o se contradice. ¿Qué está pasando y qué haces? ¿Cómo organizas el trabajo desde el principio para que no ocurra?*

*Por qué lo preguntamos: entender los límites del contexto separa a quien usa un agente de quien sabe dirigirlo en tareas grandes.*

**Respuesta**

Lo que está pasando es que el contexto de la sesión se va llenando de archivos leídos, salidas de comandos y conversación. Cuando se acerca al límite, el harness recorta o comprime y se pierden decisiones tempranas; por eso parece que el agente olvida, repite errores o se contradice.

En el momento en que empieza a fallar, le pido un resumen del estado y de las decisiones tomadas, abro una sesión limpia y retomo desde ese resumen o desde el spec.

Para prevenirlo, divido el trabajo en specs cortas y medibles, parecido a un sprint pequeño en Scrum, para que el contexto no se sature. El spec de SDD funciona como estado externo a la sesión, así que puedo reiniciar sin perder nada. Procuro que el CLAUDE.md no crezca sin control. Siendo honesto, casi no uso subagentes: sé que sirven para delegar exploraciones largas, porque tienen su propio contexto y solo devuelven el resultado, y es algo que quiero incorporar.

Mi caso real: cuando empecé a usar Claude Code no tenía presente la ventana de contexto ni la cantidad de tokens. Vi cómo, al saturarse, aparecían errores y redundancias y se repetían cosas que ya estaban resueltas. Desde entonces gestiono el contexto de forma consciente.

## Bloque 3. Calidad y verificación

### 7. Tu proceso individual de calidad

*Describe, paso a paso, el proceso que sigues para desarrollar una funcionalidad con agentes, desde que recibes la tarea hasta que abres el pull request. ¿Qué haces en cada paso para garantizar que lo que entregas es de calidad?*

*Incluye en tu respuesta:*

- *En qué momentos intervienes tú y en cuáles dejas trabajar al agente.*
- *Cómo sabes que una tarea está terminada.*

*Por qué lo preguntamos: buscamos un proceso que puedas repetir todos los días, no solo buenas intenciones.*

**Respuesta**

Mi proceso, con SDD, desde que recibo la tarea hasta que abro el pull request:

1. **Entender el requerimiento (yo).** Siempre lo aclaro con el cliente antes de escribir nada, y defino cómo se ve «terminado» en términos que se puedan verificar.
2. **Explorar con el agente antes de cerrar el spec.** Converso con el agente y le pido que lea el código relacionado con la tarea y me diga qué archivos tocaría y qué reglas del CLAUDE.md aplican. Yo compruebo que esos archivos existan y que no haya inventado nada.
3. **Escribir el spec (juntos, lo apruebo yo).** Comportamiento esperado, criterios de aceptación, archivos que se tocan y qué queda fuera. Es donde más intervengo: un spec mal hecho produce código bien escrito para el problema equivocado.
4. **Implementar (agente).** Aquí lo dejo trabajar, guiado por el spec y el CLAUDE.md: controladores delgados, lógica en servicios, sin N+1 y código nuevo en inglés. Cada pieza lleva su test de feature en PHPUnit, que reviso al terminarla. Sé que definir los tests desde el spec, antes del código, es mejor, porque evita que el test valide la suposición del agente; es algo que quiero incorporar de forma sistemática.
5. **Verificar (yo).** Corro `php artisan test` yo mismo, leo el diff completo, incluido si tocó tests, y pruebo el flujo en el navegador. En cambios muy pequeños no siempre repaso el flujo completo, pero los tests los corro siempre. Lo que toca dinero, seguridad o datos lo leo línea por línea; en cambios de bajo riesgo, con más ligereza.
6. **Abrir el pull request** con el diff limitado a lo que pide el spec y una descripción de qué cambió y cómo lo probé.

La doy por terminada cuando se cumplen los criterios del spec, los tests nuevos y los existentes pasan en mi máquina, revisé el diff y el flujo funciona. Que el agente diga «listo» no cuenta.

### 8. Cuando el agente se equivoca con seguridad

*Los agentes a veces afirman que algo funciona cuando no es así: «los tests pasan», «ya corregí el bug», «esta función existe». ¿Cómo verificas lo que el agente dice que hizo?*

*Cuenta un caso real en que un agente te entregó algo incorrecto con total confianza: cómo lo detectaste y qué cambiaste en tu forma de trabajar después.*

*Por qué lo preguntamos: verificar es la habilidad más importante cuando se trabaja con agentes.*

**Respuesta**

Para verificar lo que dice el agente no me quedo con su resumen: corro los tests yo mismo, leo el diff, incluyendo si modificó tests, pruebo el flujo y, si afirma que existe una función, la busco en el código. Lo que toca dinero o datos lo reviso línea por línea.

Sobre el caso real, no recuerdo uno en que el agente afirmara algo falso, como decir que los tests pasaban cuando no era cierto. Trato de ser muy estricto con lo que pido y cómo lo quiero. Lo que sí me ha pasado con frecuencia es un problema de diseño: el agente mezcla varias tareas en una misma clase o función y viola el principio de responsabilidad única, que dice que una clase debe tener una sola razón para cambiar. También ha fallado a veces con el principio abierto/cerrado, que pide que el código esté abierto a extensión y cerrado a modificación. Lo detecté al leer el código y lo corrijo con instrucciones más claras, con el spec y con el CLAUDE.md. Cambié mi forma de trabajar pidiéndole código que cualquier desarrollador pueda leer, sin sobredimensionar.

Soy consciente de que los agentes pueden afirmar cosas falsas con total seguridad, y por eso verifico siempre.

### 9. Tests cuando el agente escribe el código

*¿Cómo usas los tests cuando trabajas con un agente? ¿Qué riesgos aparecen cuando el mismo agente escribe el código y los tests que lo validan, y cómo los controlas?*

*Por qué lo preguntamos: los tests son la señal con la que el agente sabe si va bien; si están mal planteados, el agente aprende a pasarlos sin resolver el problema.*

**Respuesta**

Cada comportamiento nuevo o bug corregido lleva su test. En mis proyectos Laravel uso tests de feature con PHPUnit. En los bugs, el test debe reproducir el error primero y fallar sin el arreglo. Yo corro la suite antes de abrir el pull request y no me fío solo del «pasan» del agente.

El riesgo cuando el mismo agente escribe el código y los tests es que es juez y parte. Si entendió mal el requisito, código y tests quedan consistentes entre sí pero equivocados: el test valida su suposición y no el comportamiento real.

Lo controlo así: defino yo el comportamiento esperado, o dejo los tests definidos junto con el spec antes de que el agente toque el código; leo los asserts para comprobar que verifican el resultado real y no solo que no hubo error; compruebo que el test falla sin el fix; y puedo usar otro agente o una sesión limpia para revisar, pero solo como apoyo, porque puede compartir los mismos sesgos. La última palabra es mía. Un linter ayuda con el estilo y las malas prácticas, pero no reemplaza a los tests ni a una revisión independiente de la lógica.

## Bloque 4. Seguridad y escala

### 10. Permisos, secretos y seguridad

*¿Qué le permites hacer al agente sin pedirte permiso y qué no? ¿Cómo manejas credenciales, accesos a producción y comandos destructivos? ¿Qué riesgos ves cuando el agente lee contenido externo, como páginas web, issues o dependencias?*

*Por qué lo preguntamos: un agente con acceso a tu terminal tiene el mismo poder que tú; queremos saber cómo lo acotas.*

**Respuesta**

Mi regla es de mínimo privilegio: el agente puede editar archivos sin pedirme permiso, y todo lo demás lo consulta conmigo, porque yo soy quien orquesta. Leer archivos y correr tests o el linter son acciones de bajo riesgo que se pueden permitir; borrar archivos, instalar dependencias, hacer push o tocar la base de datos requieren mi aprobación. Tampoco le doy permiso absoluto sobre los servidores MCP conectados.

Con las credenciales: en desarrollo siempre uso claves sandbox, así que las que el agente puede ver nunca son reales. Los secretos de terceros no los manejo en el archivo `.env`: los guardo en la base de datos, cifrados y con acceso controlado por roles, para no dejar datos sensibles a la intemperie. El agente trabaja con una base de datos local o de pruebas, nunca con acceso directo a producción. Los comandos destructivos se bloquean o requieren mi aprobación. Un caso real: en uno de mis proyectos, una configuración cacheada hizo que la suite de tests borrara la base de datos de desarrollo. Desde entonces hay un guard en el código que aborta si la base activa no termina en `_testing`, y una regla de no ejecutar `config:cache` en local.

Sobre el contenido externo, páginas web, issues o dependencias, el riesgo es la inyección de prompt: un texto externo puede traer instrucciones escondidas que el agente lea como órdenes, de forma parecida a una inyección SQL, donde datos terminan interpretados como código. No confío en que el modelo lo detecte ni en una regla escrita; la defensa es limitar el daño con permisos mínimos, sin secretos reales a la vista y con aprobación humana para enviar o ejecutar acciones sensibles.

### 11. Ir más allá del chat

*¿Has usado subagentes, varios agentes en paralelo, hooks, servidores MCP o comandos personalizados? Describe uno que configuraste (o que configurarías) y qué problema resolvía.*

*Si trabajaste con varios agentes en paralelo: ¿cuándo vale la pena, cuándo no, y cómo evitas que se pisen entre ellos?*

*Por qué lo preguntamos: adaptar el harness a tu propio flujo de trabajo es señal de dominio, no solo de uso.*

**Respuesta**

Subagentes y hooks no los uso mucho: casi todos mis proyectos están en producción y las modificaciones son cortas. Los comandos personalizados los conozco, pero casi no los he usado.

Lo que sí he usado son servidores MCP con clientes reales: la conexión directa a WordPress, el MCP de Google para la consola y el MCP de Meta. Resuelven el problema de no copiar datos a mano entre herramientas y el agente.

Sobre los hooks, no los he configurado, pero configuraría uno que corra el formateador después de cada edición, y otro que bloquee el comando `config:cache`, por el incidente de la base de datos. Un hook se ejecuta siempre, a diferencia de una regla escrita que el modelo puede olvidar.

En agentes en paralelo no tengo experiencia de uso sistemático, pero tengo claro cómo lo haría: cada agente en su propio git worktree, con su rama y su carpeta de trabajo, para que no se pisen los archivos. Vale la pena con tareas independientes en módulos distintos. No vale la pena cuando las tareas dependen una de otra o tocan los mismos archivos, y hay que recordar que el cuello de botella pasa a ser mi atención al revisar cada resultado.

## Bloque 5. Criterio en un caso real

### 12. El pull request de 40 archivos

*Le pediste al agente corregir un bug que afecta a clientes en producción. Vuelve con un pull request que cambia 40 archivos, los tests pasan y su mensaje dice: «Listo, bug corregido, y de paso mejoré algunas cosas». ¿Qué haces, paso a paso?*

*Y si ese cambio se despliega y rompe algo, ¿de quién es la responsabilidad?*

*Por qué lo preguntamos: el caso junta alcance, verificación, revisión y responsabilidad sobre el código que firmas.*

**Respuesta**

Lo primero es notar que pedí corregir un bug y el pull request cambia 40 archivos: el alcance se salió de lo que pedí. Separo el fix de las mejoras: reviso y valido solo lo que pedí, y las nuevas funciones quedan aparte para revisarlas después, cada una como su propio pull request pequeño con su test. Un diff pequeño sí puedo revisarlo línea por línea, y si algo falla, el rollback es simple. Como el bug afecta a clientes en producción, lo que toca dinero o datos lo leo completo.

Para verificar el fix y su test: reviso el diff, revierto el código del fix dejando el test, ejecuto la prueba y debe fallar con el mismo error de antes. Después restauro el fix, corro la prueba y debe pasar. Eso me confirma que el test valida el bug y que el problema está resuelto. También leo los asserts y pruebo el flujo.

Las mejoras extra las reviso de forma paulatina para ver cuáles sirven y son viables en producción, y las incluyo poco a poco.

Si se despliega y rompe algo, la responsabilidad es mía, porque yo soy quien aprobó el pull request. Un cambio de proceso para que no se repita: ser más específico en la instrucción y pedir un plan aprobado con la lista de archivos que va a tocar el agente, rechazando cualquier pull request que se salga de esa lista.
