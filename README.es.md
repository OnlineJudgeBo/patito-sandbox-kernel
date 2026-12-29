# patito-sandbox-kernel

[English](README.md) · Español

El motor de calificación de Patito Online Judge. Toma los envíos pendientes de la base del juez, los compila
y ejecuta dentro de [isolate](https://github.com/ioi/isolate) y guarda el veredicto.

Reemplaza al motor anterior, [`onlinejudge-kernel`](https://github.com/OnlineJudgeBo/onlinejudge-kernel) (archivado): lee las mismas carpetas `data/<problem_id>/`
y las mismas tablas, así que la web, la API de administración y el IDE no necesitan cambios.

## Cómo funciona

1. Cada `sleepSeconds` segundos busca filas de `solution` con `result < 2`.
2. Toma una fila con un update atómico, así varios motores pueden compartir una base.
3. El código se compila dentro de una caja del sandbox.
4. Cada caso corre en una caja nueva con los límites del problema. La calificación se detiene en el primer
   caso que no es aceptado (estilo ICPC).
5. Se guardan el veredicto, el tiempo, la memoria y el mensaje del compilador o de ejecución, y se actualizan
   los contadores del usuario y del problema.

Los veredictos usan los códigos que el resto de la plataforma ya conoce: 4 aceptado, 5 error de presentación,
6 respuesta incorrecta, 7 tiempo límite, 8 memoria límite, 9 salida límite, 10 error de ejecución, 11 error de compilación.

## Lenguajes

| `solution.language` | Lenguaje | Herramientas en la imagen |
| --- | --- | --- |
| 0 | C | gcc |
| 1, 16 | C++ (16 agrega `-std=c++17`) | g++ |
| 3 | Java | OpenJDK 17 |
| 9 | C# | .NET 8 (`csc` llamado directamente) |
| 22 | Kotlin | Kotlin 2.1 sobre OpenJDK 17 |
| 6, 17, 19 | Python 3 | Python 3.12 |
| 18 | Go | Go 1.22 |
| 21 | JavaScript | Node.js 22 |
| 20 | PSeInt | `pseint` y `psexport` traducen a C++, después g++ |

Java, Kotlin, C#, Python, JavaScript y PSeInt reciben el tiempo y la memoria extra de `bonusTimeSeconds` y `bonusMemoryMB`.
Un envío en cualquier otro lenguaje queda pendiente.

## Configuración

`$CONF` (por defecto `/home/judge/etc/judge.json`). Solo las claves de la base son obligatorias; una clave desconocida es un error.

```json
{
  "dbHost": "patito-db",
  "dbPort": 3306,
  "dbUser": "judge",
  "dbPassword": "secret",
  "dbName": "jol",
  "parallel": 2,
  "sleepSeconds": 1,
  "languages": [0, 1, 3, 16, 18, 19, 20, 21],
  "javaXms": "-Xms64m",
  "javaXmx": "-Xmx128m",
  "bonusTimeSeconds": 2,
  "bonusMemoryMB": 512,
  "similarity": true,
  "stuckMinutes": 15,
  "shadow": false
}
```

| Clave | Significado | Por defecto |
| --- | --- | --- |
| `dbHost`, `dbPort`, `dbUser`, `dbPassword`, `dbName` | base de datos | puerto 3306 |
| `parallel` | envíos calificados al mismo tiempo | 1 |
| `sleepSeconds` | segundos entre dos revisiones de la cola | 5 |
| `languages` | ids de lenguaje que este motor puede tomar | todos los soportados |
| `javaXms`, `javaXmx` | flags de memoria de la JVM | `-Xms64m`, `-Xmx128m` |
| `bonusTimeSeconds`, `bonusMemoryMB` | margen extra para Java, Kotlin, C#, Python, JavaScript y PSeInt | 0 |
| `similarity` | guarda los códigos aceptados de concursos y atiende pedidos de similitud | true |
| `stuckMinutes` | vuelve a encolar un envío tomado hace este tiempo y sin veredicto; 0 lo desactiva | 15 |
| `shadow` | compara con el motor anterior en vez de calificar (ver más abajo) | false |

Los casos se leen de `$JUDGE_HOME/data/<problem_id>/` (por defecto `/home/judge`): cada `<nombre>.in`
con su `<nombre>.out`, en orden de nombre.

## Ejecutar

```bash
docker compose up --build
```

El contenedor debe ser **privilegiado** y el host debe usar **cgroup v2**: isolate crea
namespaces y un control group por caja. El entrypoint prepara los control groups por su cuenta,
no hace falta systemd.

## Desarrollo

```bash
docker run --rm -v "$PWD":/src -w /src golang:1.24 go test ./...
```

Las pruebas unitarias reemplazan isolate con un sandbox falso, así que corren en cualquier lado.

## Ejecuciones desde el IDE

Un envío con una fila en `custom_input` (o sin problema) es una ejecución, no un envío: usa las
entradas de `custom_input_case`, termina con result 13 y la salida del programa en
`runtimeinfo`, y no cambia ningún contador. Una entrada con salida esperada se compara.

## Control de similitud

Los códigos aceptados de concursos se guardan en `data/contests/<contest>/problem/<problem>/<solution>.<ext>`.
Cada envío aceptado de un concurso se compara apenas se guarda su veredicto, con
[Dolos](https://dolos.ugent.be), contra las soluciones aceptadas que otros usuarios mandaron al mismo
problema en el mismo lenguaje. Su coincidencia más cercana va a `similar_code` cuando es 70 % similar o más.

Cuando la API de administración deja `data/contests/<contest>/similarity.request`, se revisa de nuevo
todo el concurso: se borran las filas anteriores de ese concurso y cada solución recibe su coincidencia más cercana.

## Antes de pasar a producción

Revisa que el host pueda correr el sandbox (cgroup v2 y contenedores privilegiados):

```sh
docker run --rm --privileged ghcr.io/onlinejudgebo/patito-sandbox-kernel:develop --check
```

Compara con el motor en uso. Con `"shadow": true` nada se califica de verdad: los envíos que
ya tienen veredicto se califican otra vez, del más nuevo al más viejo, y los dos veredictos van a `shadow_verdict`.

```sql
SELECT legacy_result, result, COUNT(*) FROM shadow_verdict
WHERE result <> legacy_result GROUP BY legacy_result, result;
```

Dale al motor su propio usuario de base de datos:

```sql
CREATE USER 'judge'@'%' IDENTIFIED BY '...';
GRANT SELECT, UPDATE ON jol.solution TO 'judge'@'%';
GRANT SELECT, UPDATE ON jol.problem TO 'judge'@'%';
GRANT SELECT, UPDATE ON jol.user_activity TO 'judge'@'%';
GRANT SELECT ON jol.source_code TO 'judge'@'%';
GRANT SELECT ON jol.custom_input TO 'judge'@'%';
GRANT SELECT ON jol.custom_input_case TO 'judge'@'%';
GRANT SELECT, INSERT, DELETE ON jol.compileinfo TO 'judge'@'%';
GRANT SELECT, INSERT, DELETE ON jol.runtimeinfo TO 'judge'@'%';
GRANT SELECT, INSERT, DELETE ON jol.similar_code TO 'judge'@'%';
-- solo para el modo shadow
GRANT CREATE ON jol.* TO 'judge'@'%';
GRANT SELECT, INSERT, UPDATE ON jol.shadow_verdict TO 'judge'@'%';
```

## Juez especial y graders

Un problema con `spj` activado (`1` o `Y`) se revisa con un programa en vez de compararse. El motor
usa el primero de estos que encuentre en `data/<problem_id>/`:

| Archivo | Se llama como | Resultado |
| --- | --- | --- |
| `checker.cpp` (testlib) | `checker <input> <output> <answer>` | código de salida: 0 aceptado, 1 respuesta incorrecta, 2 error de presentación, 7 puntaje parcial (`quitp`) |
| `checker_cms.cpp` (CMS) | `checker <input> <answer> <output>` | imprime el resultado, una fracción de 0 a 1 |
| `spj` (binario del motor anterior) | `spj <input> <answer> <output>` | código de salida 0 aceptado, cualquier otro respuesta incorrecta |

- Un checker en código fuente se compila en el sandbox la primera vez y otra vez cuando cambia; el
  binario queda en `checker` y la salida del compilador en `checker.log`. La imagen trae testlib
  0.9.45; si hay un `testlib.h` junto al checker, se usa ese.
- Un checker que no compila, se cae o sale con otro código da error de ejecución con
  un mensaje, nunca respuesta incorrecta.
- El puntaje parcial es el puntaje del caso dentro de sus grupos; el caso se acepta solo con 1.

Un problema con grader se resuelve escribiendo una función: el grader tiene el punto de entrada, lee
el caso, llama a la función e imprime el resultado. El problema acepta los lenguajes para los que trae
grader; un envío en otro lenguaje recibe error de compilación.

| Archivo | Lenguaje | El envío escribe | Se compila y corre como |
| --- | --- | --- | --- |
| `grader.cpp` y `*.h` | C++ | la función declarada en el header | `g++ Main.cc grader.cpp`, `./Main` |
| `grader.java` (clase `grader`) | Java | `public class Main` con un método estático | `javac Main.java grader.java`, `java grader` |
| `grader.py` | Python 3 | una función en su archivo, importada con `from Main import ...` | `python3 grader.py` |

El código del grader se borra antes de correr el programa, excepto `grader.py`, que es lo que corre:
un envío en Python puede leerlo, y uno en Java puede leer `grader.class`.

## Grupos de puntaje

Un envío se califica en todos los casos, en vez de detenerse en el primer fallo, cuando su problema
tiene `data/<problem_id>/scoring.json` o su concurso se ordena por puntos (`contest.obi`).

```json
{ "groups": [
  { "name": "Subtarea 1", "points": 10, "type": "sum", "tests": "s1_*" },
  { "points": 20, "type": "min", "tests": ["s2_*", "extra"] }
] }
```

- `tests` son globs (`*`, `?`, `[set]`) sobre el nombre del caso sin `.in`. Un caso puede estar en varios
  grupos; un caso que no está en ninguno no suma nada.
- `type`: `sum` paga en proporción a los casos aprobados (por defecto), `min` el peor caso (todo o
  nada), `mul` el producto. Una diferencia solo de espacios igual gana el caso, y un checker
  puede dar una fracción.
- Sin grupos el puntaje es la proporción de casos aceptados.
- El puntaje va a `solution.pass_rate` como fracción de 0 a 1 y los puntos de cada grupo a
  `solution_subtask`. El veredicto que se muestra es el código más alto entre los casos.
- Los dos necesitan la migración de puntaje por grupos de la API de administración. Sin ella el motor sigue funcionando, pero
  un puntaje completo se guarda como 0.99 y los grupos no se registran.

## Todavía no soportado

- Los otros lenguajes del motor anterior (Pascal, PHP, ...).
