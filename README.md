# Mis agentes para GitHub Copilot

Colección de agentes personalizados (custom agents) para GitHub Copilot.

## Agentes disponibles

| Agente | Para qué sirve |
|---|---|
| [`java-deprecated-cleaner`](agents/java-deprecated-cleaner.agent.md) | **Solo Java + Gradle.** Hace una sola cosa: actualiza el **código Java** deprecado o reemplazado por una API nueva (p. ej. `RestTemplate` → `RestClient`) con reemplazos que ya existen en las versiones actuales, **sin cambiar la funcionalidad de producción ni actualizar dependencias**. |
| [`java-wildcard-imports-cleaner`](agents/java-wildcard-imports-cleaner.agent.md) | **Solo Java + Gradle.** Hace una sola cosa: reemplaza los imports con comodín (`*`) por imports explícitos, comprobando que el bytecode quede **idéntico**. |
| [`snyk-vulnerability-fixer`](agents/snyk-vulnerability-fixer.agent.md) | Lee los reportes de Snyk y todo el build de Gradle, te muestra a qué versión subirá cada dependencia vulnerable y, cuando lo apruebas, aplica las correcciones **sin cambiar la funcionalidad de producción**. |

## Cómo instalar un agente

1. Copia el archivo `.agent.md` del agente a la carpeta `.github/agents/` de tu proyecto:
   ```
   tu-proyecto/
   └── .github/
       └── agents/
           └── snyk-vulnerability-fixer.agent.md
   ```
2. Abre Copilot Chat en tu IDE (VS Code, IntelliJ o Eclipse).
3. Elige el agente en el selector de agentes del chat.

---

## java-deprecated-cleaner

> ⚠️ **Solo para proyectos en Java con Gradle.** Hace **una sola cosa**: actualizar el código Java deprecado o reemplazado por una API nueva. Solo código: no toca propiedades ni scripts de Gradle.

### Qué hace (en este orden)
1. **Lee todo el código completo**, de la primera a la última línea, con una bitácora para no perder dónde se quedó.
2. **Pide el entorno:** la ruta y la versión del JDK y de Gradle, sin descargar nada. Guarda una línea base.
3. **Detecta en el código** lo marcado `@Deprecated` (`-Xlint:deprecation`) y las APIs ya reemplazadas por otra nueva aunque no estén marcadas, como `RestTemplate` → `RestClient`.
4. **Reemplaza cada uso** por su equivalente que ya exista en las versiones actuales, estudiando el código fuente local de ambos. Para `RestTemplate` → `RestClient` copia la misma configuración (fábrica HTTP, pool, timeouts, interceptores, convertidores, manejo de errores y codificación de URL). Si no da exactamente el mismo resultado, lo deja y lo documenta.
5. **Verifica** que todo compile, que los tests sigan pasando y que no quede ningún aviso de deprecación.

### Reglas principales
- No altera la funcionalidad de producción ni hace ningún otro cambio.
- No actualiza dependencias, plugins, JDK ni Gradle.
- **Nunca hace commit ni push.**
- **Nunca modifica archivos XML, XSD, WSDL ni XJB**, ni el código generado.
- **No abre URLs:** estudia las APIs con el código local que descarga Gradle.
- Los `@Deprecated` propios del proyecto no se borran; solo se migran sus usos internos.
- Documenta todo en `.agent-reports/deprecados/`. **La bitácora nunca se sube:** queda excluida en `.gitignore` y el agente comprueba al final que git la ignora.

---

## java-wildcard-imports-cleaner

> ⚠️ **Solo para proyectos en Java con Gradle.** Hace **una sola cosa**: quitar los imports con comodín.

### Qué hace (en este orden)
1. **Lee todo el código completo**, de la primera a la última línea, con una bitácora para no perder dónde se quedó, y lista todos los comodines.
2. **Pide el entorno:** la ruta y la versión del JDK y de Gradle, sin descargar nada. Compila y guarda una copia del bytecode.
3. **Reemplaza cada comodín** (`import x.*;` e `import static x.Clase.*;`) solo por los imports que el archivo usa de verdad, comprobando en el código del proyecto o en el JAR de la versión exacta que cada clase existe, y respetando a qué clase apunta hoy cada nombre.
4. **Verifica** con `javap` que el bytecode de todas las clases es idéntico y que no queda ningún comodín.

### Reglas principales
- Solo cambia líneas `import` en archivos `.java`: nada de lógica, formato ni otros archivos.
- No toca el código generado ni archivos XML, XSD, WSDL o XJB.
- No actualiza dependencias, plugins, JDK ni Gradle, y no abre URLs.
- **Nunca hace commit ni push.**
- Documenta todo en `.agent-reports/comodines/`. **La bitácora nunca se sube:** queda excluida en `.gitignore`.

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
