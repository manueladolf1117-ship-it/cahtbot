# bot_baloncesto.py
# Chatbot que indica movimientos de baloncesto (consola + usable desde web)

import re
from typing import Optional

# Base de movimientos: cada entrada tiene nombre, alias (para coincidencias), descripción y consejos
MOVIMIENTOS = [
    {
        "id": 1,
        "nombre": "Pick and Roll",
        "alias": ["pick and roll", "p&r", "pick n roll", "pick-roll"],
        "descripcion": (
            "Pick and Roll: Un bloqueo (screen) del compañero para liberar al manejador del balón, "
            "seguido de un corte del bloqueador hacia la canasta (roll) para recibir pase.\n"
            "Objetivo: Crear mismatches o ventajas cercanas al aro."
        ),
        "cuando": "útil en situaciones uno-contra-uno y para atacar defensas que cambian bloques.",
        "diagrama": "[PG]→ usa screen de [C], [C] corta hacia aro → pase interior"
    },
    {
        "id": 2,
        "nombre": "Pick and Pop",
        "alias": ["pick and pop", "pop"],
        "descripcion": (
            "Pick and Pop: Similar al pick and roll pero el bloqueador (screen) se abre (pop) para recibir "
            "un tiro de media/larga distancia en lugar de cortar al aro.\n"
            "Objetivo: Crear espacio para tiro del bloqueador."
        ),
        "cuando": "útil si el bloqueador es buen tirador desde fuera.",
        "diagrama": "[PG] usa screen, [C] abre hacia esquina → tiro"
    },
    {
        "id": 3,
        "nombre": "Isolation (Iso)",
        "alias": ["isolation", "iso", "aislamiento"],
        "descripcion": (
            "Iso: Aislar al mejor manejador o anotador en un lado de la cancha para que ataque su defensor uno a uno.\n"
            "Objetivo: Beneficiarse de ventaja individual."
        ),
        "cuando": "cuando tienes un claro mismach ofensivo o el defensor rival está fatigado.",
        "diagrama": "Otros jugadores clear out → 1v1 en canto/medio"
    },
    {
        "id": 4,
        "nombre": "Give and Go",
        "alias": ["give and go", "give-and-go", "give & go"],
        "descripcion": (
            "Give and Go: Pase rápido y corte. El jugador pasa y corta hacia la canasta esperando recibir el retorno.\n"
            "Objetivo: Movimiento rápido para crear ventaja por desajuste o creación de línea de pase."
        ),
        "cuando": "bueno en transición y contra defensa relajada.",
        "diagrama": "A pasa a B → A corta hacia aro → B devuelve pase a A"
    },
    {
        "id": 5,
        "nombre": "Backdoor Cut",
        "alias": ["backdoor", "backdoor cut", "corte por detrás"],
        "descripcion": (
            "Backdoor Cut: Cortar por detrás del defensor cuando este está muy centrado o sobre-presa en el pase exterior.\n"
            "Objetivo: Canasta fácil por sorpresa."
        ),
        "cuando": "cuando defensor está sobrepresionado en el exterior o no mira por detrás.",
        "diagrama": "Jugador exterior finge recibir → corta hacia aro por detrás del defensor"
    },
    {
        "id": 6,
        "nombre": "Curl",
        "alias": ["curl", "curl cut", "curl cut"],
        "descripcion": (
            "Curl: El jugador corre alrededor del bloqueador (screen) hacia el aro (curl) para recibir pase y finalizar.\n"
            "Objetivo: Generar lanzamiento cercano al aro o bandeja."
        ),
        "cuando": "útil con bloqueos indirectos para crear confusión en la defensa.",
        "diagrama": "Jugador corre alrededor del screen → recepción cerca del aro"
    },
    {
        "id": 7,
        "nombre": "Flare Screen",
        "alias": ["flare", "flare screen"],
        "descripcion": (
            "Flare Screen: Screen que libera al tirador hacia la línea de 3 puntos, alejándolo del aro.\n"
            "Objetivo: Crear espacio para tiros externos."
        ),
        "cuando": "para generar tiros abiertos desde esquina o ala.",
        "diagrama": "Screen lateral → tirador abre hacia 3pt"
    },
    {
        "id": 8,
        "nombre": "Stagger Screen",
        "alias": ["stagger", "stagger screen"],
        "descripcion": (
            "Stagger Screen: Dos bloqueos escalonados para liberar a un tirador, añadiendo más resistencia defensiva.\n"
            "Objetivo: Forzar desconcierto en la defensa y abrir al tirador."
        ),
        "cuando": "cuando la defensa es buena en romper screens individuales.",
        "diagrama": "Dos bloqueadores en línea → tirador sale hacia tiro"
    },
    {
        "id": 9,
        "nombre": "Slip Screen",
        "alias": ["slip", "slip screen"],
        "descripcion": (
            "Slip Screen: El bloqueador finge hacer el screen pero rápidamente corta hacia el aro porque la defensa se anticipa.\n"
            "Objetivo: Aprovechar defensas que 'bloquean' anticipando el contacto."
        ),
        "cuando": "cuando la defensa intenta anticipar o robar el screen.",
        "diagrama": "Screen falso → bloqueador corta hacia canasta"
    },
    {
        "id": 10,
        "nombre": "Dribble Handoff (DHO)",
        "alias": ["dribble handoff", "dho", "hand-off"],
        "descripcion": (
            "Dribble Handoff: El manejador entrega el balón al compañero en movimiento, que recibe y ataca.\n"
            "Objetivo: Mantener movimiento y crear ventaja con cambio de ritmo."
        ),
        "cuando": "útil para romper zonas estáticas y crear rutas de penetración.",
        "diagrama": "Jugador A dribble y entrega a B → B ataca"
    },
    # Añadir más movimientos hasta 20 si lo deseas...
    {
        "id": 11,
        "nombre": "Post-up",
        "alias": ["post-up", "post"],
        "descripcion": (
            "Post-up: Jugador cerca del aro recibe de espaldas y juega de espaldas al aro para anotar o asistir.\n"
            "Objetivo: Aprovechar ventaja física en el poste bajo."
        ),
        "cuando": "cuando tienes un jugador fuerte cerca del aro frente a un defensor más débil.",
        "diagrama": "Jugador baja al poste → recibe pase → gira / lanza"
    },
    {
        "id": 12,
        "nombre": "Fast Break",
        "alias": ["fast break", "contraataque", "transicion rapida"],
        "descripcion": (
            "Fast Break: Ataque rápido tras recuperación para anotar antes de que la defensa se organice.\n"
            "Objetivo: Anotar con ventaja numérica rápida."
        ),
        "cuando": "tras rebounds defensivos o robos con espacio en campo abierto.",
        "diagrama": "Recuperación → pases rápidos → bandeja/layup"
    },
    {
        "id": 13,
        "nombre": "Give-and-Go (variation)",
        "alias": ["give and go 2"],
        "descripcion": "Variante rápida del give-and-go.",
        "cuando": "situaciones de pick & roll rápidas o en esquina.",
        "diagrama": "A pasa a B → A corta → B devuelve"
    },
    {
        "id": 14,
        "nombre": "Baseline Drive",
        "alias": ["baseline drive", "drive por linea de fondo"],
        "descripcion": "Conducción fuerte por la línea de fondo para crear ángulos de pase y finalizaciones.",
        "cuando": "cuando la defensa ayuda por el centro dejando la línea de fondo abierta.",
        "diagrama": "Drive por línea de fondo → pase a corta o culminación"
    },
    {
        "id": 15,
        "nombre": "Weak-side Cut",
        "alias": ["weak-side cut", "corte lado débil"],
        "descripcion": "Corte en el lado débil para recibir pases tras atraer la defensa hacia el balón.",
        "cuando": "cuando la defensa colapsa al lado fuerte.",
        "diagrama": "Lado fuerte atrae → corte lado débil hacia aro"
    },
    {
        "id": 16,
        "nombre": "Offensive Rebound Funnel",
        "alias": ["offensive rebound", "rebote ofensivo"],
        "descripcion": "Posicionar jugadores para asegurar rebote ofensivo tras tiro y convertir segunda oportunidad.",
        "cuando": "en equipos que buscan puntos extra tras fallos.",
        "diagrama": "Tiro → jugadores en zonas de rebote → segundo tiro"
    },
    {
        "id": 17,
        "nombre": "Trap",
        "alias": ["trap", "trapping"],
        "descripcion": "Dobles o trap al manejador del balón para forzar errores o pases forzados.",
        "cuando": "al forzar turnover o en final de posesión.",
        "diagrama": "2 defensores cierran al ball handler → forzar pase"
    },
    {
        "id": 18,
        "nombre": "Help Defense Rotate",
        "alias": ["help defense", "rotacion"],
        "descripcion": "Rotaciones defensivas coordinadas para cubrir cortes y ayudar en penetraciones.",
        "cuando": "cuando el defensor directo es superado por penetración.",
        "diagrama": "Penetración → ayuda del ala → rotaciones entre defensores"
    },
    {
        "id": 19,
        "nombre": "Zone Offense",
        "alias": ["zone offense", "ataque contra zona"],
        "descripcion": "Movimientos y pases diseñados para desorganizar una defensa zonal (overload, skip-pass).",
        "cuando": "cuando el rival juega zona 2-3 o 3-2.",
        "diagrama": "Mover balón rápido → skip passes → cortar a huecos en la zona"
    },
    {
        "id": 20,
        "nombre": "Baseline Out-of-Bounds (BLOB)",
        "alias": ["blob", "baseline out of bounds"],
        "descripcion": "Jugadas diseñadas para sacar del fondo y crear situación de tiro o bandeja inmediata.",
        "cuando": "cuando se inicia la posesión desde línea de fondo.",
        "diagrama": "Caja en el fondo → pase y corte hacia aro"
    },
     {
        "id": 21,
        "nombre": "Hammer Action",
        "alias": ["hammer action", "hammer"],
        "descripcion": "Acción donde un jugador penetra por línea de fondo y otro recibe pantalla en lado débil para tiro de esquina.",
        "cuando": "Cuando quieres generar triple abierto en lado débil.",
        "diagrama": "Penetración baseline → screen weakside → pase esquina."
    },
    {
        "id": 22,
        "nombre": "Spain Pick and Roll",
        "alias": ["spain pnr", "spain pick roll"],
        "descripcion": "Variación de P&R donde un tercer jugador realiza un back-screen al defensor del bloqueador.",
        "cuando": "Contra defensas que contienen bien el pick and roll.",
        "diagrama": "P&R + pantalla en el interior del roll."
    },
    {
        "id": 23,
        "nombre": "Horns Set",
        "alias": ["horns", "horns set"],
        "descripcion": "Dos jugadores en postes altos para crear opciones múltiples (iso, P&R, handoff).",
        "cuando": "Para iniciar ofensivas versátiles.",
        "diagrama": "Postes altos → opciones múltiples."
    },
    {
        "id": 24,
        "nombre": "Elevator Screen",
        "alias": ["elevator", "elevator doors"],
        "descripcion": "Dos bloqueadores cierran como puertas para liberar al tirador.",
        "cuando": "Ideal para tiradores rápidos.",
        "diagrama": "Tirador entra → puertas cierran → tiro."
    },
    {
        "id": 25,
        "nombre": "Flex Cut",
        "alias": ["flex cut"],
        "descripcion": "Corte diagonal desde lado débil usando pantalla baja.",
        "cuando": "En ofensivas clásicas tipo flex.",
        "diagrama": "Pantalla baja → corte diagonal."
    },
    {
        "id": 26,
        "nombre": "Flex Screen",
        "alias": ["flex screen"],
        "descripcion": "Pantalla baja diagonal para liberar cortes al aro.",
        "cuando": "Para movimientos continuos sin balón.",
        "diagrama": "Pantalla baja → bandeja."
    },
    {
        "id": 27,
        "nombre": "Iverson Cut",
        "alias": ["iverson cut"],
        "descripcion": "Corte por la parte alta pasando entre dos pantallas paralelas.",
        "cuando": "Para liberar a un creador o tirador.",
        "diagrama": "Cruce sobre pantallas paralelas."
    },
    {
        "id": 28,
        "nombre": "Horn Flare",
        "alias": ["horn flare"],
        "descripcion": "Variación del set Horn donde un poste realiza flare para tirador.",
        "cuando": "Para abrir tiro de 3 desde la esquina.",
        "diagrama": "Horns → flare a esquina."
    },
    {
        "id": 29,
        "nombre": "Chin Action",
        "alias": ["chin", "chin action"],
        "descripcion": "Acción Princeton basada en back-screens.",
        "cuando": "Para castigar defensas agresivas.",
        "diagrama": "Backscreen → corte al aro."
    },
    {
        "id": 30,
        "nombre": "Point Series (Princeton)",
        "alias": ["point series", "princeton point"],
        "descripcion": "Basada en pases al poste alto y cortes.",
        "cuando": "Cuando niegan pases exteriores.",
        "diagrama": "Pase poste alto → corte backdoor."
    },
    {
        "id": 31,
        "nombre": "Dribble Pitch",
        "alias": ["dribble pitch", "pitch"],
        "descripcion": "Similar a handoff pero con pase corto tipo pitch.",
        "cuando": "Para cambiar de lado rápidamente.",
        "diagrama": "Dribble → pase corto → tiro/drive."
    },
    {
        "id": 32,
        "nombre": "Zipper Cut",
        "alias": ["zipper cut"],
        "descripcion": "Corte vertical desde la línea de fondo hacia el perímetro usando pantalla.",
        "cuando": "Para liberar manejadores.",
        "diagrama": "Corte vertical por pantalla."
    },
    {
        "id": 33,
        "nombre": "UCLA Cut",
        "alias": ["ucla cut"],
        "descripcion": "Corte hacia el aro desde el perímetro usando pantalla del poste alto.",
        "cuando": "Al buscar bandejas rápidas.",
        "diagrama": "Pantalla poste alto → corte directo."
    },
    {
        "id": 34,
        "nombre": "Shuffle Cut",
        "alias": ["shuffle", "shuffle cut"],
        "descripcion": "Corte diagonal usando pantalla del poste.",
        "cuando": "Para liberar finalizadores.",
        "diagrama": "Pantalla lateral → corte diagonal."
    },
    {
        "id": 35,
        "nombre": "Double Drag Screen",
        "alias": ["double drag", "double screen"],
        "descripcion": "Dos bloqueos consecutivos altos en transición.",
        "cuando": "En ataques rápidos.",
        "diagrama": "Pantalla 1 → pantalla 2 → drive."
    },
    {
        "id": 36,
        "nombre": "Floppy Action",
        "alias": ["floppy"],
        "descripcion": "Un tirador elige entre dos caminos con pantallas.",
        "cuando": "Para liberar shooters.",
        "diagrama": "Pantalla doble → salida por lado A/B."
    },
    {
        "id": 37,
        "nombre": "Ram Screen",
        "alias": ["ram screen"],
        "descripcion": "Pantalla previa para dificultar la defensa del P&R principal.",
        "cuando": "Para crear ventaja antes del pick and roll.",
        "diagrama": "Pantalla previa → P&R."
    },
    {
        "id": 38,
        "nombre": "Ghost Screen",
        "alias": ["ghost screen"],
        "descripcion": "Finta de pantalla que nunca se realiza, liberando espacio.",
        "cuando": "Contra defensas que cambian todo.",
        "diagrama": "Finta de screen → pop."
    },
    {
        "id": 39,
        "nombre": "Step-Up Screen",
        "alias": ["step up", "step up screen"],
        "descripcion": "Pantalla orientada hacia línea de fondo.",
        "cuando": "Cuando quieres atacar por baseline.",
        "diagrama": "Pantalla hacia fondo → drive."
    },
    {
        "id": 40,
        "nombre": "Laker Cut",
        "alias": ["laker cut"],
        "descripcion": "Acción post-up donde jugador pasa y corta por el medio.",
        "cuando": "Tras pase interior.",
        "diagrama": "Pase al poste → corte centro."
    },
    {
        "id": 41,
        "nombre": "Pistol Action",
        "alias": ["pistol", "21 series"],
        "descripcion": "Hand-off + pick and roll rápido en transición.",
        "cuando": "Transición secundaria.",
        "diagrama": "Pase lateral → handoff → P&R."
    },
    {
        "id": 42,
        "nombre": "Chicago Action",
        "alias": ["chicago", "pin down into DHO"],
        "descripcion": "Down screen seguido de handoff.",
        "cuando": "Para liberar tiradores al movimiento.",
        "diagrama": "Pantalla → DHO → tiro."
    },
    {
        "id": 43,
        "nombre": "Zoom Action",
        "alias": ["zoom action"],
        "descripcion": "Pantalla + handoff sobre el mismo eje.",
        "cuando": "Contra defensas que persiguen a tiradores.",
        "diagrama": "Down screen → handoff."
    },
    {
        "id": 44,
        "nombre": "Stack Pick and Roll",
        "alias": ["stack pnr"],
        "descripcion": "Dos jugadores en stack realizan pantallas rápidas.",
        "cuando": "Para confundir cambios.",
        "diagrama": "Stack → P&R."
    },
    {
        "id": 45,
        "nombre": "Cross Screen",
        "alias": ["cross screen"],
        "descripcion": "Pantalla cruzada para liberar al poste.",
        "cuando": "Para generar post-up.",
        "diagrama": "Pantalla cruzada → poste recibe."
    },
    {
        "id": 46,
        "nombre": "Down Screen",
        "alias": ["down screen"],
        "descripcion": "Pantalla descendente para tirador.",
        "cuando": "Para tiro de media distancia.",
        "diagrama": "Pantalla hacia abajo → catch and shoot."
    },
    {
        "id": 47,
        "nombre": "Flare Action",
        "alias": ["flare action"],
        "descripcion": "Movimiento de pantalla para abrir hacia la zona de 3.",
        "cuando": "Para triples abiertos.",
        "diagrama": "Pantalla lateral → flare."
    },
    {
        "id": 48,
        "nombre": "Stagger Away",
        "alias": ["stagger away"],
        "descripcion": "Doble pantalla alejada del balón.",
        "cuando": "Para capturar defensas dormidas.",
        "diagrama": "Dos pantallas → salida."
    },
    {
        "id": 49,
        "nombre": "Pin-In Screen",
        "alias": ["pin in"],
        "descripcion": "Bloqueo hacia dentro para liberar tirador en esquina.",
        "cuando": "Contra defensas que ayudan mucho.",
        "diagrama": "Bloqueo interior → esquina libre."
    },
    {
        "id": 50,
        "nombre": "Pin-Down Screen",
        "alias": ["pin down"],
        "descripcion": "Pantalla vertical hacia abajo.",
        "cuando": "Liberar tiradores desde la línea base.",
        "diagrama": "Pantalla descendente → tiro."
    },
    {
        "id": 51,
        "nombre": "Box Set",
        "alias": ["box", "box set"],
        "descripcion": "Formación caja con infinitas variaciones.",
        "cuando": "Jugadas ATO y saques.",
        "diagrama": "Formación caja → opción variable."
    },
    {
        "id": 52,
        "nombre": "Diamond Set",
        "alias": ["diamond set"],
        "descripcion": "Formación diamante utilizada en sistemas clásicos.",
        "cuando": "Para liberar tiradores en el centro.",
        "diagrama": "Diamante → salida central."
    },
    {
        "id": 53,
        "nombre": "Hammer Stagger",
        "alias": ["hammer stagger"],
        "descripcion": "Hammer + doble pantalla.",
        "cuando": "Para triples de esquina muy abiertos.",
        "diagrama": "Baseline drive → doble pantalla weakside."
    },
    {
        "id": 54,
        "nombre": "Lob Play",
        "alias": ["lob", "oop"],
        "descripcion": "Jugadas para recibir alley-oop.",
        "cuando": "Con jugadores atléticos.",
        "diagrama": "Pantalla → lob."
    },
    {
        "id": 55,
        "nombre": "Back Screen",
        "alias": ["back screen"],
        "descripcion": "Pantalla por detrás del defensor.",
        "cuando": "Para liberar cortes al aro.",
        "diagrama": "Pantalla espalda → bandeja."
    },
    {
        "id": 56,
        "nombre": "Rip Screen",
        "alias": ["rip screen"],
        "descripcion": "Pantalla lateral usada para liberar al poste.",
        "cuando": "Para post-up.",
        "diagrama": "Pantalla lateral → poste recibe."
    },
    {
        "id": 57,
        "nombre": "Diagonal Screen",
        "alias": ["diagonal screen"],
        "descripcion": "Pantalla diagonal para liberar a un jugador en movimiento.",
        "cuando": "Para romper defensas de cambios.",
        "diagrama": "Pantalla diagonal → tiro."
    },
    {
        "id": 58,
        "nombre": "Dribble Drag",
        "alias": ["dribble drag"],
        "descripcion": "Pase adelantado seguido de P&R.",
        "cuando": "En transición secundaria.",
        "diagrama": "Pase → drag screen."
    },
    {
        "id": 59,
        "nombre": "Shake Action",
        "alias": ["shake action"],
        "descripcion": "Jugador del lado débil sube para recibir mientras penetran.",
        "cuando": "Contra ayudas fuertes.",
        "diagrama": "Penetración → shake weakside."
    },
    {
        "id": 60,
        "nombre": "Skip Pass Action",
        "alias": ["skip pass"],
        "descripcion": "Pase largo por encima de la defensa zonal.",
        "cuando": "Contra zonas.",
        "diagrama": "Skip → tiro."
    },
    {
        "id": 61,
        "nombre": "Triple Hand-off",
        "alias": ["triple handoff"],
        "descripcion": "Tres handoffs consecutivos.",
        "cuando": "Para confundir defensas pegadas.",
        "diagrama": "DHO → DHO → DHO."
    },
    {
        "id": 62,
        "nombre": "Circle Cut",
        "alias": ["circle cut"],
        "descripcion": "Corte circular por la zona.",
        "cuando": "Cuando el poste recibe.",
        "diagrama": "Poste recibe → corte circular."
    },
    {
        "id": 63,
        "nombre": "Snake Dribble",
        "alias": ["snake dribble"],
        "descripcion": "Moverse en zigzag tras pantalla.",
        "cuando": "Contra defensas que persiguen por detrás.",
        "diagrama": "P&R → zigzag."
    },
    {
        "id": 64,
        "nombre": "Euro Step",
        "alias": ["eurostep", "euro"],
        "descripcion": "Paso lateral en dos tiempos.",
        "cuando": "Para evitar defensores estáticos.",
        "diagrama": "Paso 1 → paso 2 lateral."
    },
    {
        "id": 65,
        "nombre": "Spin Move",
        "alias": ["spin"],
        "descripcion": "Giro rápido para cambiar dirección.",
        "cuando": "En penetraciones congestionadas.",
        "diagrama": "Drive → giro."
    },
    {
        "id": 66,
        "nombre": "Hop Step",
        "alias": ["hop step"],
        "descripcion": "Salto dividido para cambiar ritmo.",
        "cuando": "Para atacar espacios.",
        "diagrama": "Hop → finalización."
    },
    {
        "id": 67,
        "nombre": "Step Back",
        "alias": ["stepback"],
        "descripcion": "Retroceso para crear espacio.",
        "cuando": "Contra defensores agresivos.",
        "diagrama": "Drive → stepback → tiro."
    },
    {
        "id": 68,
        "nombre": "Pullback Dribble",
        "alias": ["pullback"],
        "descripcion": "Drible hacia atrás para resetear.",
        "cuando": "Al ser contenido.",
        "diagrama": "Avanza → pullback."
    },
    {
        "id": 69,
        "nombre": "Hesi (Hesitation Move)",
        "alias": ["hesi"],
        "descripcion": "Finta de parada.",
        "cuando": "Para atacar defensores que reaccionan rápido.",
        "diagrama": "Finta → aceleración."
    },
    {
        "id": 70,
        "nombre": "In and Out",
        "alias": ["in and out"],
        "descripcion": "Finta de cambio de mano.",
        "cuando": "Para romper ritmo defensivo.",
        "diagrama": "Finta → cambio de dirección."
    },
    {
        "id": 71,
        "nombre": "Shamgod",
        "alias": ["shamgod"],
        "descripcion": "Movimiento avanzado para recuperar balón tras finta larga.",
        "cuando": "Jugadores muy técnicos.",
        "diagrama": "Extiende → recupera."
    },
    {
        "id": 72,
        "nombre": "Behind the Back Dribble",
        "alias": ["behind the back"],
        "descripcion": "Cambio detrás de la espalda.",
        "cuando": "Para proteger el balón.",
        "diagrama": "Doble cambio detrás."
    },
    {
        "id": 73,
        "nombre": "Between the Legs",
        "alias": ["between legs"],
        "descripcion": "Cambio de mano entre piernas.",
        "cuando": "Para cambiar ritmo.",
        "diagrama": "Crossover bajo."
    },
    {
        "id": 74,
        "nombre": "Double Cross",
        "alias": ["double cross"],
        "descripcion": "Doble cambio de dirección.",
        "cuando": "Para romper al defensor.",
        "diagrama": "Cross → cross."
    },
    {
        "id": 75,
        "nombre": "Reject Screen",
        "alias": ["reject screen"],
        "descripcion": "Atacar en dirección contraria al screen.",
        "cuando": "Cuando defensa sobreanticipa.",
        "diagrama": "Finta usar screen → rechaza."
    },
    {
        "id": 76,
        "nombre": "Short Roll",
        "alias": ["short roll"],
        "descripcion": "Roll corto para pase interior.",
        "cuando": "Contra traps en P&R.",
        "diagrama": "P&R → roll corto → pase esquina."
    },
    {
        "id": 77,
        "nombre": "Long Roll",
        "alias": ["long roll"],
        "descripcion": "Roll profundo hacia canasta.",
        "cuando": "Contra defensas que no ayudan.",
        "diagrama": "P&R → roll profundo."
    },
    {
        "id": 78,
        "nombre": "Seal Move",
        "alias": ["seal"],
        "descripcion": "Sellar al defensor para recibir.",
        "cuando": "Post-up explosivo.",
        "diagrama": "Sellar → recibir."
    },
    {
        "id": 79,
        "nombre": "Drop Step",
        "alias": ["drop step"],
        "descripcion": "Paso de poder en el poste.",
        "cuando": "En poste bajo.",
        "diagrama": "Giro → paso fuerte."
    },
    {
        "id": 80,
        "nombre": "Up and Under",
        "alias": ["up and under"],
        "descripcion": "Finta de tiro seguida de paso lateral.",
        "cuando": "Contra defensores que saltan.",
        "diagrama": "Finta → paso → bandeja."
    },
    {
        "id": 81,
        "nombre": "Fadeaway",
        "alias": ["fadeaway"],
        "descripcion": "Tiro alejándose.",
        "cuando": "Contra defensores altos.",
        "diagrama": "Salto atrás → tiro."
    },
    {
        "id": 82,
        "nombre": "Hook Shot",
        "alias": ["hook shot"],
        "descripcion": "Tiro gancho clásico.",
        "cuando": "Contra defensores fuertes.",
        "diagrama": "Gancho."
    },
    {
        "id": 83,
        "nombre": "Baby Hook",
        "alias": ["baby hook"],
        "descripcion": "Gancho corto y rápido.",
        "cuando": "Cerca del aro.",
        "diagrama": "Mini gancho."
    },
    {
        "id": 84,
        "nombre": "Jump Hook",
        "alias": ["jump hook"],
        "descripcion": "Gancho saltando.",
        "cuando": "Para evitar tapones.",
        "diagrama": "Gancho en salto."
    },
    {
        "id": 85,
        "nombre": "Skyhook",
        "alias": ["skyhook"],
        "descripcion": "Gancho clásico estilo Kareem.",
        "cuando": "Contra defensas grandes.",
        "diagrama": "Gancho alto."
    },
    {
        "id": 86,
        "nombre": "Drop Coverage Attack",
        "alias": ["attack drop"],
        "descripcion": "Técnica para atacar defensas en drop.",
        "cuando": "Vs P&R tradicional.",
        "diagrama": "Snake / pull-up."
    },
    {
        "id": 87,
        "nombre": "Hedge Attack",
        "alias": ["hedge attack"],
        "descripcion": "Leer hedge defensivo para pase o split.",
        "cuando": "Vs hedge agresivo.",
        "diagrama": "Split → floater."
    },
    {
        "id": 88,
        "nombre": "Split the Screen",
        "alias": ["split", "split screen"],
        "descripcion": "Dividir entre defensor del balón y del bloqueador.",
        "cuando": "Vs hedge o show.",
        "diagrama": "Drible entre ambos."
    },
    {
        "id": 89,
        "nombre": "Switch Attack",
        "alias": ["switch attack"],
        "descripcion": "Atacar el cambio de defensa para mismatch.",
        "cuando": "Tras P&R.",
        "diagrama": "Mismatch → iso."
    },
    {
        "id": 90,
        "nombre": "Scram Switch",
        "alias": ["scram"],
        "descripcion": "Cambio defensivo de emergencia.",
        "cuando": "Vs poste bajo.",
        "diagrama": "Switch off-ball rápido."
    },
    {
        "id": 91,
        "nombre": "Veer Back",
        "alias": ["veer back"],
        "descripcion": "Defensa cambia y ayuda desde atrás.",
        "cuando": "Contra penetraciones fuertes.",
        "diagrama": "Ayuda tardía."
    },
    {
        "id": 92,
        "nombre": "Tag the Roller",
        "alias": ["tag"],
        "descripcion": "Defensor ayuda sobre el roll.",
        "cuando": "Vs P&R rápido.",
        "diagrama": "Ayuda → recuperación."
    },
    {
        "id": 93,
        "nombre": "Nail Help",
        "alias": ["nail help"],
        "descripcion": "Ayuda desde el punto central.",
        "cuando": "Contra penetraciones centrales.",
        "diagrama": "Defensa clavo."
    },
    {
        "id": 94,
        "nombre": "Low-Man Rotation",
        "alias": ["low man"],
        "descripcion": "El jugador más cercano al aro rota.",
        "cuando": "Para evitar bandejas.",
        "diagrama": "Rotación del low-man."
    },
    {
        "id": 95,
        "nombre": "X-Out Rotation",
        "alias": ["x-out"],
        "descripcion": "Rotación cruzada en cierre defensivo.",
        "cuando": "Contra skip pass.",
        "diagrama": "Cruce defensivo."
    },
    {
        "id": 96,
        "nombre": "Scramble Defense",
        "alias": ["scramble"],
        "descripcion": "Defensa rota agresivamente tras desajuste.",
        "cuando": "Contra equipos de pase rápido.",
        "diagrama": "Rotaciones múltiples."
    },
    {
        "id": 97,
        "nombre": "Press Break",
        "alias": ["press break"],
        "descripcion": "Movimiento para romper presión.",
        "cuando": "Vs full court press.",
        "diagrama": "Pases largos + cortes."
    },
    {
        "id": 98,
        "nombre": "Full Court Press",
        "alias": ["press"],
        "descripcion": "Defensa a cancha completa.",
        "cuando": "Para forzar errores.",
        "diagrama": "Marcaje total."
    },
    {
        "id": 99,
        "nombre": "3-2 Zone",
        "alias": ["3-2 zone"],
        "descripcion": "Defensa zonal 3 arriba y 2 abajo.",
        "cuando": "Vs tiradores exteriores.",
        "diagrama": "3 arriba / 2 abajo."
    },
    {
        "id": 100,
        "nombre": "1-3-1 Zone",
        "alias": ["1-3-1"],
        "descripcion": "Defensa triangular con un defensor profundo.",
        "cuando": "Para trampas en esquinas.",
        "diagrama": "1 arriba / 3 medio / 1 fondo."
    },
    {
        "id": 101,
        "nombre": "2-3 Zone",
        "alias": ["2-3 zone"],
        "descripcion": "Clásica defensa zonal.",
        "cuando": "Para proteger pintura.",
        "diagrama": "2 arriba / 3 abajo."
    },
    {
        "id": 102,
        "nombre": "Matchup Zone",
        "alias": ["matchup zone"],
        "descripcion": "Zona que adopta principios de hombre a hombre.",
        "cuando": "Para confundir ofensivas.",
        "diagrama": "Zona híbrida."
    },
    {
        "id": 103,
        "nombre": "Triangle and Two",
        "alias": ["triangle and two"],
        "descripcion": "Defensa mixta sobre dos tiradores.",
        "cuando": "Contra equipos con dos estrellas.",
        "diagrama": "Triángulo + marcaje individual."
    },
    {
        "id": 104,
        "nombre": "Box and One",
        "alias": ["box and one"],
        "descripcion": "Cuatro en zona y uno persigue al mejor jugador.",
        "cuando": "Contra un jugador dominante.",
        "diagrama": "Caja + persecución."
    },
    {
        "id": 105,
        "nombre": "Run and Jump",
        "alias": ["run and jump"],
        "descripcion": "Trampa en media cancha con cambio sorpresa.",
        "cuando": "Para forzar pérdidas inesperadas.",
        "diagrama": "Trampa móvil."
    },
    {
        "id": 106,
        "nombre": "Blitz the Screen",
        "alias": ["blitz"],
        "descripcion": "Doble defensor agresivo en P&R.",
        "cuando": "Contra grandes manejadores.",
        "diagrama": "Doble presión en P&R."
    },
    {
        "id": 107,
        "nombre": "Drop Defense",
        "alias": ["drop"],
        "descripcion": "El defensor del bloqueador se hunde.",
        "cuando": "Para contener penetraciones.",
        "diagrama": "Drop → contest."
    },
    {
        "id": 108,
        "nombre": "Show Defense",
        "alias": ["show"],
        "descripcion": "Defensa se muestra agresivamente en pantalla.",
        "cuando": "Para evitar pull-ups.",
        "diagrama": "Show → recuperación."
    },
    {
        "id": 109,
        "nombre": "Soft Hedge",
        "alias": ["soft hedge"],
        "descripcion": "Versión suave del hedge.",
        "cuando": "Contra manejadores promedio.",
        "diagrama": "Hedge suave."
    },
    {
        "id": 110,
        "nombre": "Ice Coverage",
        "alias": ["ice", "down coverage"],
        "descripcion": "Forzar al manejador hacia la banda en P&R lateral.",
        "cuando": "Contra guardias laterales.",
        "diagrama": "Forzar a línea."
    },
    {
        "id": 111,
        "nombre": "Stunt Defense",
        "alias": ["stunt"],
        "descripcion": "Ayuda breve para frenar penetración.",
        "cuando": "Contra drives rápidos.",
        "diagrama": "Paso rápido → vuelve."
    },
    {
        "id": 112,
        "nombre": "Closeout",
        "alias": ["closeout"],
        "descripcion": "Cierre defensivo hacia tirador.",
        "cuando": "Tras rotaciones.",
        "diagrama": "Arranque rápido → freno."
    },
    {
        "id": 113,
        "nombre": "Hard Closeout",
        "alias": ["hard closeout"],
        "descripcion": "Closeout agresivo.",
        "cuando": "Contra tiradores letales.",
        "diagrama": "Cierre con salto."
    },
    {
        "id": 114,
        "nombre": "Chase Defense",
        "alias": ["chase"],
        "descripcion": "Perseguir tirador a través de pantallas.",
        "cuando": "Vs sistemas con tiradores móviles.",
        "diagrama": "Persecución sobre pantallas."
    },
    {
        "id": 115,
        "nombre": "Top-Lock",
        "alias": ["top lock"],
        "descripcion": "Defensor se pone arriba del tirador para evitar pantalla.",
        "cuando": "Contra tiradores que usan stagger.",
        "diagrama": "Defensa arriba del tirador."
    },
    {
        "id": 116,
        "nombre": "Trail Defense",
        "alias": ["trail"],
        "descripcion": "Perseguir detrás del jugador.",
        "cuando": "Contra tiradores que salen de pantalla.",
        "diagrama": "Seguir desde atrás."
    },
    {
        "id": 117,
        "nombre": "Gap Defense",
        "alias": ["gap"],
        "descripcion": "Defensa posicionada entre balón y atacante sin balón.",
        "cuando": "Para evitar penetraciones.",
        "diagrama": "Defensor en el hueco."
    },
    {
        "id": 118,
        "nombre": "Pack Line Defense",
        "alias": ["pack line"],
        "descripcion": "Sistema defensivo en línea semicircular.",
        "cuando": "Para evitar penetraciones.",
        "diagrama": "Linea imaginaria → ayuda."
    },
    {
        "id": 119,
        "nombre": "Shell Drill Spacing",
        "alias": ["shell spacing"],
        "descripcion": "Rotaciones defensivas de práctica aplicadas a juego real.",
        "cuando": "Para disciplina defensiva.",
        "diagrama": "Posicionamiento correcto."
    },
    {
        "id": 120,
        "nombre": "5-Out Spacing",
        "alias": ["5-out"],
        "descripcion": "Todos los jugadores abiertos fuera del arco.",
        "cuando": "Para máximo espacio ofensivo.",
        "diagrama": "5 jugadores abiertos."
    },
]


def buscar_movimiento_por_texto(texto: str) -> Optional[dict]:
    """
    Busca un movimiento por coincidencia de alias, nombre, id numérico en el texto.
    Retorna el dict del movimiento o None si no está en la base.
    """
    t = texto.lower().strip()

    # 1) Si el texto es solo un número y coincide con id:
    match_num = re.search(r"\b([1-9]|10|20)\b", t)
    if match_num:
        num = int(match_num.group(1))
        for m in MOVIMIENTOS:
            if m["id"] == num:
                return m

    # 2) Coincidencia por alias / nombre
    for m in MOVIMIENTOS:
        for alias in m["alias"] + [m["nombre"].lower()]:
            if alias in t:
                return m

    # 3) Búsqueda por palabras clave (subcadena)
    for m in MOVIMIENTOS:
        nombre_l = m["nombre"].lower()
        if any(word in t for word in nombre_l.split()):
            return m

    return None


def generar_respuesta(user_input: str) -> str:
    """
    Genera la respuesta del chatbot. Si no encuentra coincidencia, sugiere opciones.
    """
    mov = buscar_movimiento_por_texto(user_input)
    if mov:
        return (
            f"Movimiento #{mov['id']}: {mov['nombre']}\n\n"
            f"{mov['descripcion']}\n\n"
            f"Cuándo usar: {mov.get('cuando','-')}\n"
            f"Mini-diagrama: {mov.get('diagrama','-')}"
        )

    # Si no hay coincidencia, ofrecer opciones rápidas
    sugerencias = ", ".join(f"{m['id']}:{m['nombre']}" for m in MOVIMIENTOS[:8])
    return (
        "No reconocí ese movimiento. Escribe el nombre o el número del movimiento (1-20).\n"
        f"Ejemplos: 'pick and roll', 'iso', '3', 'give and go'.\n"
        f"Movimientos populares: {sugerencias}, ... (escribe 'lista' para ver todos)."
    )


def lista_completa() -> str:
    return "\n".join(f"{m['id']}. {m['nombre']}" for m in MOVIMIENTOS)


# Interfaz de consola (si se ejecuta directamente)
if __name__ == "__main__":
    print("Chatbot Movimientos Baloncesto 🏀")
    print("Escribe nombre/alias o número (1-20). 'lista' para ver todos, 'salir' para terminar.\n")
    while True:
        user = input("Tú: ").strip()
        if user.lower() in ("salir", "exit", "quit"):
            print("Chatbot: ¡Hasta luego! 🏀")
            break
        if user.lower() == "lista":
            print("Chatbot: Aquí tienes la lista completa:\n")
            print(lista_completa())
            continue
        print("Chatbot:", generar_respuesta(user))
        print()
