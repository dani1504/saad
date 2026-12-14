# Auditoría de seguridad · Autoescuela Faro

**Auditor/a:** Daniel González Castro
**Autorización:** firmada por la gerencia de la Autoescuela Faro el 11/1/2027.
**Alcance:** la red de servidores, solo dos máquinas: la web (10.80.1.10) y el servidor de datos (10.80.1.20).
Caja gris: se sabe qué máquinas hay, pero no cómo están configuradas. Sin tirar servicios, sin borrar ni cambiar nada.
La plataforma de teórica (balanceadores y nodos) **no** entra: se revisa aparte.

## Pruebas

Detrás de los dos puntos, **solo el dato**: sin la orden, sin la ruta y sin explicaciones.

- A2 · Fichero con datos de alumnos que se ve en la web: alumnos-2026.csv
- A2 · Contraseña del usuario profesor en la web: volante1
- A2 · Versión del servicio que contesta sin contraseña en datos: 8.0.2

## Hallazgos

De más grave a menos (se ordenan moviendo filas enteras). La nota, con punto; la gravedad, con la palabra de su tramo.

| ID | Máquina | Qué pasa | CVSS | Gravedad |
|---|---|---|:-:|---|
| H4 | 10.80.1.20  | En el puerto 6390 tenemos un servicio que no tiene contraseña | 9.6 | Crítica |
| H3 | 10.80.1.10 | Hydra consigue la contraseña porque es de las más usadas  | 8.8 | Alta|
| H2 | 10.80.1.10| Nos dice la carpeta que no queremos que se vea robots.txt | 6.5 | Media |
| H1 | 10.80.1.10 | 👀 Nginx dice su versión en la cabecera Server (nginx/1.26.3): el atacante sabe qué fallos buscar | 5.3 | Media |

## Recomendaciones

Una por hallazgo, en una línea: qué hay que cambiar.

- H1: 👀 `server_tokens off;` en Nginx.
- H2: Eliminar las rutas de robots.txt y restringir el acceso a esas carpetas con `deny all;` .
- H3: Establecer una contraseña compleja para el usuario profesor, exigir autenticación por clave SSH y configurar Fail2ban para bloquear intentos repetidos de inicio de sesión.
- H4: Configurar una contraseña fuerte mediante la directiva requirepass en redis.conf y limitar la escucha del servicio (bind) únicamente a las IP internas autorizadas.

## El IDS que propongo

- Dónde: ✍️ NIDS (de red), porque colocado en un punto central de la red de servidores permite vigilar todo el tráfico que entra y sale hacia las distintas máquinas (10.80.1.10 y 10.80.1.20) sin tener que instalar agentes en cada equipo.(¿de red o de equipo? ¿qué vigilaría?)
- Cómo detecta: ✍️ Por firmas, porque identifica al instante ataques conocidos y escaneos de red habituales (como ataques de fuerza bruta) con muy pocos falsos positivos. (¿firmas o anomalías?)
- Qué hace: ✍️ IDS (solo avisa), porque alerta al técnico ante un ataque sin correr el riesgo de bloquear por error a profesores o alumnos reales de la autoescuela si ocurre una falsa alarma. (¿IDS o IPS? ¿qué arriesga la autoescuela con cada uno?)

## Resumen para la gerencia

✍️ Tres o cuatro frases sin palabras técnicas: qué es lo más grave, qué puede pasar y qué hay que hacer primero.
Hemos revisado la seguridad de la autoescuela y hemos encontrado dos problemas urgentes que debemos corregir cuanto antes. El más grave es que una de nuestras bases de datos internas está abierta sin contraseña, lo que permitiría a cualquier intruso leer, cambiar o borrar información importante. Además, la cuenta de acceso de un profesor tiene una clave muy fácil de adivinar, por lo que alguien podría entrar haciéndose pasar por él y manipular datos o calificaciones. El técnico debe poner contraseña a esa base de datos y cambiar las claves débiles por otras seguras.