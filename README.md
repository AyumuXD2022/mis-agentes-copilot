# Mis agentes para GitHub Copilot

Colección de agentes personalizados (custom agents) para GitHub Copilot.

## Agentes disponibles

| Agente | Para qué sirve |
|---|---|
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
