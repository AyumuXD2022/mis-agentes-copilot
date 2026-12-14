# Mis agentes para GitHub Copilot

Colección de agentes personalizados (custom agents) para GitHub Copilot.

## Agentes disponibles

| Agente | Para qué sirve |
|---|---|
| [`gradle-java-upgrade-tester`](agents/gradle-java-upgrade-tester.agent.md) | **Solo Java.** Analiza un proyecto Java con Gradle, actualiza todas sus dependencias a la última versión compatible, corrige vulnerabilidades, elimina código deprecado y genera pruebas unitarias con JaCoCo y Sonar, **sin cambiar la funcionalidad de producción**. |
| [`snyk-vulnerability-fixer`](agents/snyk-vulnerability-fixer.agent.md) | Lee los reportes de Snyk y todo el build de Gradle, te muestra a qué versión subirá cada dependencia vulnerable y, cuando lo apruebas, aplica las correcciones **sin cambiar la funcionalidad de producción**. |

## Cómo instalar un agente

1. Copia el archivo `.agent.md` del agente a la carpeta `.github/agents/` de tu proyecto:
   ```
   tu-proyecto/
   └── .github/
       └── agents/
           └── gradle-java-upgrade-tester.agent.md
   ```
2. Abre Copilot Chat en tu IDE (VS Code, IntelliJ o Eclipse).
3. Elige el agente en el selector de agentes del chat.

---

## gradle-java-upgrade-tester

> ⚠️ **Solo funciona con proyectos en Java** que usan Gradle. Las pruebas que genera son en Java (JUnit 5, Mockito, AssertJ). No es para proyectos en otros lenguajes (Kotlin, Scala, Groovy) ni para proyectos con Maven.

### Qué hace (en este orden)
1. **Lee todo el código completo**, de la primera a la última línea, y lleva una bitácora para no perder dónde se quedó. Documenta la funcionalidad de producción y hace inventario de SOAP (todos los generadores y carpetas) y de acceso a base de datos.
2. **Pide el entorno:** ruta y versión del JDK y de Gradle, y las verifica. No los descarga ni los actualiza. Guarda una línea base.
3. **Actualiza todas las dependencias** y plugins a su versión **estable más madura** y compatible (nunca beta, RC, M, SNAPSHOT…), usando solo Gradle y tus repositorios configurados, **sin abrir URLs**. Si la versión menor más nueva acaba de salir (solo `x.y.0`), se queda en la anterior. Las dependencias que no puede conocer las **ignora y te avisa el motivo**.
4. **Migra y elimina el código deprecado** manteniendo la misma funcionalidad (por ejemplo, Jackson 2 → 3), migra propiedades renombradas y revisa a fondo la persistencia.
5. **Elimina los imports con comodín** (`*`) por imports explícitos, comprobando que el bytecode quede idéntico.
6. **Agrega las dependencias de test** que hagan falta (solo en `testImplementation`/`testRuntimeOnly`).
7. **Crea los tests** (JUnit 5, Mockito, AssertJ) para todo lo que tiene lógica. Si un test falla, modifica **el test**, nunca el código de producción.
8. **JaCoCo:** excluye lo que no se testea y **todo** el código SOAP generado; revisa el reporte real una y otra vez hasta que no quede **ninguna** clase SOAP generada.
9. **`sonar-project.properties`:** excluye lo mismo que JaCoCo, sí o sí, y el SOAP generado también del escaneo.
10. **Verificación final:** build completo y una lista de comprobación.

### Reglas principales
- No altera la funcionalidad de producción.
- No descarga ni actualiza el JDK ni Gradle.
- **Nunca hace commit ni push:** todo queda en tu copia local para que lo revises.
- **Nunca modifica archivos XML, XSD, WSDL ni XJB.**
- **No abre URLs:** solo Gradle accede a los repositorios configurados.
- Solo versiones estables; las dependencias desconocidas se ignoran y se informan.
- Los tests se adaptan al código, nunca al revés.
- Lee todo el código completo; si se pierde, se recupera con su bitácora y continúa.
- Documenta todo en `.agent-reports/`. Las bitácoras internas quedan excluidas en `.gitignore`.

### Requisitos
- JDK y Gradle instalados localmente.
- Acceso al repositorio de dependencias (Maven Central o Nexus/Artifactory) configurado en el proyecto. Sin acceso, trabaja en modo `--offline` con lo que haya en caché.
- Para revisar vulnerabilidades, usa un reporte de Snyk con el agente `snyk-vulnerability-fixer` (este agente no consulta bases de vulnerabilidades por internet).

### Para reiniciarlo desde cero
Borra la carpeta `.agent-reports/` (incluida la bitácora) y los archivos temporales `agent-*` de la carpeta temporal del sistema; si no, el agente continúa donde se quedó.

### Recomendaciones de uso
- Úsalo en tu IDE, no como agente en la nube de GitHub.com, porque ese hace commit automáticamente.
- Trabaja en una rama limpia (`git status` sin cambios antes de empezar).
- En VS Code, sube el ajuste `chat.agent.maxRequests` para proyectos grandes.
- Al terminar, revisa `git diff`, `.agent-reports/03-cambios-codigo-produccion.md` y `.agent-reports/05-hallazgos.md` antes de hacer commit.

> ⚠️ Revisa siempre los cambios antes de confirmarlos. El agente documenta lo que no pudo verificar sin ejecutar la aplicación en la sección **"Verificar en ambiente"** de `05-hallazgos.md`.

---

## snyk-vulnerability-fixer

### Qué hace
1. **Entorno:** pide la ruta y versión del JDK y de Gradle, la ruta de los reportes de Snyk y si tienes Snyk CLI.
2. **Reportes:** lee completos los reportes de Snyk (JSON, SARIF, HTML o texto) y arma una tabla con todas las vulnerabilidades, agrupadas por paquete. Lee el archivo `.snyk`, pero no lo modifica.
3. **Build de Gradle:** antes de subir nada, lee **todo** el build (`settings.gradle`, todos los `build.gradle`, `gradle.properties`, catálogo de versiones, `buildSrc` y scripts aplicados). Comprueba con `dependencyInsight` qué versión se resuelve hoy y de dónde sale.
4. **Plan de versiones:** muestra a qué versión subirá cada dependencia, qué CVE corrige y qué línea del build cambia, y **espera tu aprobación**.
5. **Aplicar y verificar:** aplica un paquete a la vez, compila, corre los tests y adapta el código solo si hace falta, sin cambiar la funcionalidad.
6. **Nuevo escaneo:** con Snyk CLI u OSV, para confirmar que no quedan las vulnerabilidades corregidas ni aparecieron otras.

### Reglas principales
- No altera la funcionalidad de producción.
- No descarga ni actualiza el JDK ni Gradle.
- **Nunca hace commit ni push.**
- **Nunca modifica archivos XML, XSD, WSDL ni XJB**, ni el archivo `.snyk`.
- No cambia el build sin tu aprobación del plan de versiones.
- Lee todo completo; si se pierde, se recupera con su bitácora y continúa.

### Requisitos
- JDK y Gradle instalados localmente.
- Reportes de Snyk del proyecto (por ejemplo, `snyk test --json-file-output=snyk.json`).
- Opcional: Snyk CLI instalado y autenticado para volver a escanear al final.

## Licencia

[MIT](LICENSE)
