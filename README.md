# Mis agentes para GitHub Copilot

Colección de agentes personalizados (custom agents) para GitHub Copilot.

## Agentes disponibles

| Agente | Para qué sirve |
|---|---|
| [`gradle-java-upgrade-tester`](agents/gradle-java-upgrade-tester.agent.md) | Analiza un proyecto Java con Gradle, actualiza todas sus dependencias a la última versión compatible, corrige vulnerabilidades, elimina código deprecado y genera pruebas unitarias con JaCoCo y Sonar, **sin cambiar la funcionalidad de producción**. |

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

### Qué hace
1. **Entorno:** pide la ruta y versión del JDK y de Gradle y las verifica. No los descarga ni los actualiza.
2. **Análisis:** lee **todo** el código completo, documenta la funcionalidad de producción, hace inventario de SOAP y de acceso a base de datos, y guarda una línea base.
3. **Imports:** reemplaza los imports con comodín (`*`) por imports explícitos, comprobando que el bytecode quede idéntico.
4. **Dependencias:** actualiza **todas** las dependencias y plugins a la última versión compatible (por ejemplo, Spring Boot 4.1.x → 4.2.x, Jackson 2 → 3) y corrige vulnerabilidades (CVE) consultando OSV.
5. **Migración:** adapta el código sin cambiar la funcionalidad, migra propiedades renombradas, revisa a fondo la persistencia y elimina el código deprecado.
6. **Tests:** genera pruebas unitarias (JUnit 5, Mockito, AssertJ) para todo lo que tiene lógica. Si un test falla, **no** modifica el código de producción.
7. **JaCoCo y Sonar:** excluye el código SOAP generado, el acceso a base de datos y la configuración, a partir de `sonar-project.properties`.
8. **Verificación final:** build completo y una lista de comprobación.

### Reglas principales
- No altera la funcionalidad de producción.
- No descarga ni actualiza el JDK ni Gradle.
- **Nunca hace commit ni push:** todo queda en tu copia local para que lo revises.
- **Nunca modifica archivos XML, XSD, WSDL ni XJB.**
- Los tests se adaptan al código, nunca al revés.
- Lee todo el código completo; si se pierde, se recupera con su bitácora y continúa.
- Documenta todo en `.agent-reports/`. Las bitácoras internas quedan excluidas en `.gitignore`.

### Requisitos
- JDK y Gradle instalados localmente.
- Acceso al repositorio de dependencias (Maven Central o Nexus/Artifactory). Sin acceso, trabaja en modo `--offline`.
- Salida a internet hacia `api.osv.dev` para la revisión de vulnerabilidades.

### Recomendaciones de uso
- Úsalo en tu IDE, no como agente en la nube de GitHub.com, porque ese hace commit automáticamente.
- Trabaja en una rama limpia (`git status` sin cambios antes de empezar).
- En VS Code, sube el ajuste `chat.agent.maxRequests` para proyectos grandes.
- Al terminar, revisa `git diff`, `.agent-reports/03-cambios-codigo-produccion.md` y `.agent-reports/05-hallazgos.md` antes de hacer commit.

> ⚠️ Revisa siempre los cambios antes de confirmarlos. El agente documenta lo que no pudo verificar sin ejecutar la aplicación en la sección **"Verificar en ambiente"** de `05-hallazgos.md`.

## Licencia

[MIT](LICENSE)
