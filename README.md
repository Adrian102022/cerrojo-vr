# CERROJO VR

Simulador de armas en realidad virtual para Meta Quest 3S. Se juega en el navegador, sin instalar nada y sin cuentas.

### [▶ Jugar ahora](https://adrian102022.github.io/cerrojo-vr/)

![Cañón del modo Francotirador, visto desde la Atalaya](img/canon-clear.jpg)

## Cómo entrar

- **En las gafas:** abre el enlace en Meta Quest Browser y pulsa **Entrar en VR**.
- **En un ordenador:** abre el enlace y pulsa **Modo PC**.

## Qué incluye

- **23 armas que se manejan con las manos.** Cada una se carga a su manera: cargadores, peines, tambores, cerrojos, palancas y cartuchos de uno en uno.
- **Visores y accesorios** que se montan en el arma, con miras telescópicas de hasta ×25.
- **Inventario corporal:** una pistola en el cinturón, un arma larga en la espalda y la munición en el cinturón.
- **Contador de munición** discreto. Se puede mover, cambiar de tamaño o apagar.
- **Lecciones de recarga** que salen una vez por arma, solo en el campo de tiro, y se repiten desde el menú.
- **Cuerpo a cuerpo** con puños, culatazos, cuchillo, hachuela y bastón.
- **Granadas** de fragmentación, humo y cegadoras, con su anilla y su palanca.
- **Botín:** las armas de los androides caídos se recogen con la munición que les quedaba.
- **Androides** que se cubren, flanquean y cambian de posición, con cuatro niveles de dificultad.

![Armas del juego](img/armas.jpg)

## Modos de juego

| Modo | De qué va |
| --- | --- |
| Campo de tiro | Todas las armas sobre la mesa, blancos de 7 a 300 m y diez ejercicios con medallas |
| Francotirador | Doce misiones a larga distancia en un cañón |
| Operación de limpieza | Un mapa grande para explorar y una guarnición que eliminar, con ruido o en silencio |
| Armería | Para ver las armas y montar accesorios |
| Derribo | Noventa segundos: tira las siluetas naranjas y respeta las blancas |
| Combate | Enfrentamientos contra androides con el equipo que elijas |
| Supervivencia | Oleadas crecientes, munición contada y tienda entre rondas |
| Sandbox | Tu propio escenario: coloca blancos, androides y explosivos |

| Campo de tiro | Armería | Combate |
| --- | --- | --- |
| ![Campo de tiro](img/campo-de-tiro.jpg) | ![Armería](img/armeria.jpg) | ![Combate contra androides](img/combate.jpg) |

## Operación de limpieza

Una hoya de 400 m de lado para recorrer a pie: pueblo con azoteas, almacenes, cantera, estación en la meseta, ruinas, poza, campamento, granja, puente, un avión estrellado y un control de carretera. En las casas se entra: tienen dos puertas, muebles, escalera y azotea, y los androides también las cruzan. La guarnición (12, 17, 22 o 28 androides, según la dificultad) cambia de sitio en cada partida.

Descansan junto al fuego, charlan, trabajan, vigilan o patrullan hasta que te ven, te oyen o encuentran a un compañero caído. Entonces avisan a los que tienen cerca. Agacharse, el silenciador, el humo y los golpes por la espalda ayudan a pasar desapercibido.

- El reloj de la muñeca dice cuántos quedan. Si faltan tres o menos y no aparecen, el juego nombra la zona, nunca el punto exacto.
- Los marcadores solo salen sobre los que ya has descubierto.
- Con la palanca a fondo hacia delante, corres.

## Equipo de mano

| Objeto | Cómo se usa |
| --- | --- |
| Puños | Aprieta el agarre con la mano vacía y golpea de verdad. Los movimientos lentos o cortos no cuentan |
| Culatazo | Golpea con cualquier arma que lleves en la mano |
| «Púa», «Ronzal» y «Badajo» | Cuchillo, hachuela y bastón extensible. Van en la cadera libre. El bastón se abre de un latigazo o con A / X. Los dos primeros se clavan al lanzarlos |
| «Castaña», «Niebla» y «Relámpago» | Fragmentación, humo y cegadora. Van en el cinturón. Quita la anilla con la otra mano, o con A / B, y lánzala: la mecha corre al soltarla |
| Armas de los androides caídos | Recógelas del suelo: conservan las balas que les quedaban. Si la funda está ocupada, al guardarla se cambia por la que tenías |

Se elige en **Arsenal → Equipo**. La fuerza mínima del golpe y los marcadores se ajustan en **Comodidad → Combate**.

## Francotirador

Tres puestos sobre un cañón de unos 800 m, con blancos fijos, vagonetas, drones, vigías, duelos y la escolta de un camión. Puedes elegir entre nueve rifles, dos de ellos automáticos, y diez opciones de mira. Una tableta mide la distancia y el viento; en los niveles fáciles también te dice por dónde se ha ido la bala.

![Panel de misiones](img/preparacion.jpg)

| Vigías | Escolta |
| --- | --- |
| ![Androide de guardia en una azotea](img/vigia.jpg) | ![Camión del convoy](img/escolta.jpg) |

El clima cambia la visibilidad y el viento:

| Niebla | Ocaso |
| --- | --- |
| ![Cañón con niebla](img/canon-fog.jpg) | ![Cañón al ocaso](img/canon-dusk.jpg) |
| **Noche** | **Tormenta de arena** |
| ![Cañón de noche](img/canon-night.jpg) | ![Cañón con tormenta de arena](img/canon-storm.jpg) |

## Controles (Touch Plus)

| Acción | Mando |
| --- | --- |
| Coger, sostener y sacar de una funda | Agarre (botón lateral) |
| Disparar y pulsar en los paneles | Gatillo |
| Selector de tiro, retén o martillo, según el arma | A / X de la mano que empuña |
| Soltar el cargador o abrir el arma | B / Y de la mano que empuña |
| Moverse o teletransportarse | Stick de la mano libre |
| Girar | Stick de la mano dominante |
| Menú y pausa | Pulsar el stick izquierdo, o el reloj de la muñeca |

## Estado

En desarrollo. Operación de limpieza, el cuerpo a cuerpo, las granadas y los rifles automáticos son recientes y aún no se han probado a fondo en las gafas: puede haber fallos y ajustes de dificultad pendientes.

Hecho con Three.js, WebXR y Rapier. Este repositorio contiene la versión compilada, no el código fuente. Las armas son inventadas. [Créditos y licencias](CREDITOS.md).
