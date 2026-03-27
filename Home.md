# Proyecto: Rover HANDS-ON 5-6
## Descripcion Reto:
Durante la competencia, nuestro robot autónomo deberá competir contra otro robot en una pista de 250 cm × 120 cm, con bordes marcados por cinta negra, una zona neutra central marcada con cinta amarilla de 40 cm × 40 cm, y dos zonas de bandera delimitadas con cinta roja y cinta azul. En cada ronda, de máximo 10 minutos, el robot debe transportar y depositar una caja/llave de 3×3×3 cm dentro de la zona neutra antes de poder buscar la bandera del oponente. 

Después podrá iniciar la búsqueda de la bandera enemiga usando una cámara. Al capturarla, y transportarla hasta su “zona segura” gana la ronda. Si el robot sale de la pista, pierde la ronda inmediatamente, igualmente si intenta buscar la bandera antes de depositar la llave. Además, debe identificarse como equipo rojo o azul mediante un LED. El ganador será el primero que gane 2 de 3 rondas.  


## Necesidades, metas y criterios de éxito
### Necesidades identificadas (derivadas del entorno y reglas)
1.	Navegar de manera autónoma dentro de la pista sin salir del borde negro y reconociendo las zonas por color (negro, amarillo, rojo, azul).
2.	Depositar llave/caja en zona neutra, buscar y capturar bandera enemiga y transportar y depositar bandera en zona segura, en ese mismo orden, de lo contrario seremos descalificados.
3.	Detectar la bandera enemiga con visión por cámara. 
4.	Manipular y trasladar dos objetos de dimensiones y formas distintas.
5.	Señalizar equipo (LED rojo/azul) y señalizar la detección de bandera. 
### Metas del proyecto
1.	Completar el depósito de la llave en la zona neutra sin penalización y dentro de los 3 primeros minutos de la ronda.
2.	Detectar la bandera enemiga y orientar la navegación hacia ella usando la cámara, con un ángulo de error menor a 15 grados.
3.	Capturar y trasladar la bandera hasta la zona segura antes del límite de 10 minutos por ronda.
4.	Sostener la bandera con una fuerza menor a 5N, este valor pueda que sea modificado en función del peso de la bandera/llave.
5.	No arrastrar la llave / bandera, elevándolo mínimo a 1 cm de la pista.
6.	Detecte al oponente a una distancia mínima de 10 cm y lo evite para hacer el recorrido más rápido.
### Criterios de éxito
1.	El robot enciende con su LED de equipo correcto (rojo o azul) durante toda la ronda.
2.	El robot deposita la llave dentro del área amarilla 40×40 cm antes de iniciar la búsqueda de la bandera.
3.	El robot detecta la bandera enemiga y logra acercarse, capturar y transportarla hasta su zona segura, o en su defecto, al finalizar los 10 minutos, logra que la bandera quede más cerca de su zona segura que el oponente.
4.	Hace todo lo estipulado previamente de manera autónoma, sin intervención humana.
## Requerimientos y restricciones base (con criterio de verificación)
### Requerimientos funcionales
1.	El robot debe identificar las líneas/zonas por color negro, amarillo, rojo y azul para reconocer borde y áreas de juego durante la ronda, con ≥ 90% de aciertos en 10 lecturas por color.
2.	El robot debe cargar y depositar la caja/llave de 3×3×3 cm dentro de la zona neutra 40×40 cm antes de iniciar búsqueda de bandera en menos de 10 minutos de iniciada la ronda.
3.	El robot debe detectar la bandera del oponente mediante cámara y dirigirse hacia ella desde cualquier posición inicial válida. Debe hacerlo en los primeros 5 minutos de la competencia y el robot reducirá la distancia a la bandera en al menos 50 cm sin salirse de pista.
4.	El robot debe capturar y transportar la bandera hasta la zona segura correspondiente en menos de 10 minutos
### Requerimientos técnicos
1.	El robot debe cumplir dimensiones máximas < 30 × 20 × 20 cm.
2.	El sistema de percepción debe usar una cámara capaz de distinguir banderas roja y azul sin modificar las banderas. Con una tasa de clasificación correcta ≥ 90% en 10 pruebas por color con posiciones arbitrarias dentro de zona.
3.	El robot debe disponer de un actuador/mecanismo capaz de manipular dos objetos: (a) caja 3×3×3 cm y (b) bandera 5×15 cm. Se probara con 10 ciclos seguidos de “tomar → transportar 50 cm → soltar” para cada objeto con ≥ 9/10 exitosos por objeto.

### Requerimientos operacionales 
1.	El robot debe iniciar cada ronda en “posición lista” y ejecutar la secuencia correcta: primero llave, luego bandera.
2.	El robot debe evitar salir de la pista (dos ruedas fuera) durante toda la ronda.
3.	El robot debería señalizar visualmente la detección de bandera además del LED de equipo (por ejemplo, patrón de parpadeo), en ≤ 1 s y permanece activa mientras se ejecuta aproximación/captura.
## Retos operativos y de diseño asociados (cómo condicionan el diseño)
1.	El robot necesita distinguir con alta confiabilidad el borde negro, la zona amarilla y las zonas roja/azul, mientras que también debe detectar una bandera roja/azul por cámara sin modificarla. Esto condiciona el diseño hacia (a) iluminación/posición de sensores para color del suelo, (b) calibración de visión para rojo/azul, y (c) estrategias para evitar falsos positivos cuando el robot vea su propia zona. 
2.	No basta con “capturar bandera”: el sistema debe garantizar por lógica de control que no activará el modo búsqueda de bandera hasta confirmar que la caja fue depositada dentro de la zona neutra. Esto condiciona el diseño del software a incluir un estado de misión verificable (por ejemplo, “llave completada = true”) basado en detección de zona amarilla + confirmación de liberación del objeto. 
3.	La caja es pequeña (3×3×3 cm) y la bandera es alta (5 cm diámetro, 15 cm alto). Un mismo mecanismo puede fallar si no se diseña para ambas geometrías. Esto condiciona el diseño mecánico hacia soluciones que permitan (a) agarre preciso para la caja, y (b) retención estable de la bandera mientras se navega, sin que se caiga al girar o al cruzar líneas. 
4.	Salir con dos ruedas fuera implica perder de inmediato. Esto obliga a priorizar el control de trayectoria y la detección temprana del borde negro, incluso si la bandera está cerca del borde. Condiciona el diseño a incluir márgenes de seguridad, rutinas de recuperación y control de velocidad cerca del límite. 
