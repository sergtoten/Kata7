# KATA7

#### - OBJETIVOS
La séptima kata muestra el uso de GitHub Actions para automatizar las pruebas y la publicación de un proyecto. 
Se configura un workflow que ejecuta los tests en cada push a master, empaqueta los JAR y, al subir un tag v*, 
publica una release con ellos. La aplicación de Fibonacci sirve solo como proyecto de ejemplo.
#### - CÓMO COMPILAR Y EJECUTAR

**Compilar y ejecutar los tests** (desde la raíz del proyecto):
```bash
mvn test
```

**Generar los JAR sin repetir los tests:**
```bash
mvn package -DskipTests
```
Se generan `applications/fibonacci-service/target/fibonacci-service-1.0.jar` y `applications/fibonacci-client/target/fibonacci-client-1.0.jar`.

**Ejecutar el servicio** (necesita un Consul accesible):
```bash
java -jar applications/fibonacci-service/target/fibonacci-service-1.0.jar <id> <host> <puerto> <urlConsul>
```
Por ejemplo:
```bash
java -jar applications/fibonacci-service/target/fibonacci-service-1.0.jar node-1 localhost 8081 http://localhost:8500
```
Al arrancar, el servicio se registra en Consul como `fibonacci_service_v1` y expone `/` (secuencia) y `/health` (comprobación de salud).

**Ejecutar el cliente:**
```bash
java -jar applications/fibonacci-client/target/fibonacci-client-1.0.jar
```
El cliente envía peticiones continuamente a `http://localhost:8080/api/v1/fibonacci/?n=<términos>` con un número aleatorio de términos entre 1 y 47. Espera que en ese puerto haya un NGINX que reparta las peticiones entre los nodos registrados en Consul. Por cada respuesta muestra el nodo que la atendió (cabecera `X-Node`) y el cuerpo.

**Integración continua:** el workflow `.github/workflows/tests-and-release.yaml` ejecuta los tests y empaqueta los JAR en cada push a `master`. Al subir un tag `v*`, publica además una release con los JAR adjuntos.

#### - DEPENDENCIAS Y VERSION DE JDK
- **Build System:** Maven (proyecto multimódulo)
- **JDK:** 25
- **Dependencies:**
  - Javalin 7.2.4 (servidor web del servicio)
  - Gson 2.14.0 (serialización JSON del servicio)
  - JUnit Jupiter 5.11.4 (tests)
  - Plugins: maven-compiler-plugin, maven-surefire-plugin, maven-shade-plugin (JAR ejecutable del servicio) y maven-jar-plugin (JAR del cliente)

#### - ESTRUCTURA DE LA ENTREGA Y CLASES PRINCIPALES
- **Estructura:**
```
Kata7/
├── .github/
│   └── workflows/
│       └── tests-and-release.yaml
├── applications/
│   ├── fibonacci-client/
│   │   ├── src/
│   │   │   ├── main/java/kata5/
│   │   │   │   ├── FibonacciClient.java
│   │   │   │   └── Main.java
│   │   │   └── test/java/kata5/
│   │   │       └── FibonacciClientTest.java
│   │   └── pom.xml
│   └── fibonacci-service/
│       ├── src/
│       │   ├── main/java/kata5/
│       │   │   ├── Fibonacci.java
│       │   │   ├── Main.java
│       │   │   └── Webservice.java
│       │   └── test/java/kata5/
│       │       ├── FibonacciTest.java
│       │       └── WebserviceTest.java
│       └── pom.xml
├── pom.xml
├── .gitignore
└── README.md
```

### - Clases Principales:

**`fibonacci-service`**
- **`Fibonacci`**: calcula la secuencia de Fibonacci con los `n` primeros términos. Usa `int`, por eso el máximo es 47 sin desbordamiento.
- **`Webservice`**: servicio web sobre Javalin. Expone `/` (devuelve la secuencia en JSON para el parámetro `n`, con la cabecera `X-Node` identificando el nodo) y `/health`. Valida que `n` sea un entero entre 0 y 47 y responde 400 si no. Al arrancar se registra en Consul; si el registro falla, detiene el servidor y lanza la excepción.
- **`Main`**: punto de entrada. Recibe por argumentos `id`, `host`, `puerto` y `urlConsul`, y arranca el `Webservice`.

**`fibonacci-client`**
- **`FibonacciClient`**: construye la petición HTTP GET hacia el balanceador (con timeout de 5 s) y muestra la respuesta, indicando el nodo que respondió o el código de error si no fue 2xx.
- **`Main`**: bucle que pide continuamente secuencias de longitud aleatoria entre 1 y 47, con una pausa de 100 ms entre peticiones.

**Tests**
- **`FibonacciTest`**: comprueba la secuencia vacía y el orden de los términos.
- **`WebserviceTest`**: comprueba las respuestas correctas, el caso límite de 47 términos, el endpoint `/health`, el rechazo de entradas inválidas y el registro en un Consul simulado.
- **`FibonacciClientTest`**: comprueba la petición construida y cómo se muestran las respuestas correctas y erróneas.

**Ficheros de configuración**
- **`pom.xml` (raíz)**: POM padre `es.ulpgc.katas:kata7:1.0` de tipo `pom`, con los dos módulos y la versión de Java.
- **`applications/*/pom.xml`**: definen cada módulo, sus dependencias y el empaquetado de su JAR ejecutable.
- **`tests-and-release.yaml`**: workflow de GitHub Actions con el job `test` y el job `release`.

#### - FLUJO DE GIT USADO
Se trabajó con las ramas `develop`, `repetition1`, `repetition2`, `repetition3` y `master`. La rama principal es `master`, y el workflow de GitHub Actions se dispara con los pushes a ella.

## ENLACE AL VIDEO EXPLICATIVO
En esta ocasión no se realizó ningún video
