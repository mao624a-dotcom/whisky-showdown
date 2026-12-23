# WHISKY SHOWDOWN

Juego privado para 9 participantes, 3 rondas y 2 botellas como premios.

## Archivos
- `index.html`: interfaz inicial con acceso Firebase Authentication.
- `firebase-config.js`: configuración pública de la app web (completar).
- `firestore.rules`: reglas iniciales de seguridad para perfiles, estado y votos.

## Configurar Firebase
1. En Firebase Console → Project settings → Your apps → Web app, copia los valores de configuración.
2. Reemplaza los marcadores de `firebase-config.js`. La configuración web de Firebase identifica el proyecto; no es una contraseña.
3. En Authentication → Sign-in method, activa Email/Password.
4. Crea manualmente las cuentas del anfitrión y de los nueve jugadores en Authentication.
5. En Firestore, crea un documento `admins/{UID_DEL_ANFITRION}` (puede tener un campo `role: "host"`). Ese UID es el único que obtiene permisos de anfitrión.
6. Crea documentos `players/{UID}` para cada jugador. La estructura de perfiles y la asignación de cuentas deben validarse antes de abrir la partida.
7. Publica `firestore.rules` en Firestore → Rules y revisa el simulador de reglas antes de usar datos reales.
8. En GitHub → Settings → Pages, selecciona Deploy from a branch → main → /(root).

## Seguridad y estado
Las reglas impiden que un jugador escriba su propio perfil (incluidos puntos/vidas/inventario) y limitan cada voto a su propio UID. El anfitrión se identifica por la existencia de `admins/{uid}`; los documentos de admin no se pueden crear desde el cliente. Las reglas son una base inicial y deben probarse en el simulador antes del evento.

## Lo que aún falta
La interfaz todavía no implementa lectura/escritura de estado de partida, presentación de preguntas, revelación de votos, motor de cartas ni cálculos de puntuación. No usarla como juego operativo todavía.
