---
title: "Lección 5 - Personaliza y usa la habilidad quality-checks"
description: "Explora la habilidad existente quality-checks, personaliza el formato del informe y úsala para validar el filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Desarrollar software no consiste solo en escribir código. Ya hemos comprobado manualmente que funciona y hemos utilizado archivos de instrucciones para asegurarnos de que sigue nuestros estándares. Pero ¿qué ocurre con las pruebas, el análisis estático (lint) y las demás tareas de integración continua (CI)?

Para este tipo de tareas, las **habilidades de agente** son la opción ideal. Ayudan a Copilot a entender cómo debe ejecutar operaciones como estas.

En esta lección:

- explorarás la habilidad existente `quality-checks`;
- personalizarás el formato de los resultados;
- ejecutarás la habilidad y revisarás el informe.

## Escenario

Tailspin Toys utiliza la habilidad `quality-checks` para ejecutar pruebas unitarias, análisis estático (lint) y comprobaciones de tipos. El equipo quiere mejorar el informe para que los resultados sean más fáciles de leer.

## Instrucciones, scripts y recursos

Las habilidades de agente agrupan instrucciones reutilizables para tareas, scripts ejecutables y recursos auxiliares que un agente carga cuando los necesita. En esencia, una habilidad es una carpeta con un archivo Markdown llamado `SKILL.md`. El archivo contiene frontmatter con un nombre y una descripción que indican qué es la habilidad, una introducción sobre lo que hace y directrices sobre cuándo debe utilizarse. La carpeta también puede incluir subcarpetas con scripts y otros recursos que la habilidad puede usar.

> [!NOTE]
> Una habilidad no necesita archivos ni carpetas adicionales. La habilidad `quality-checks` de Tailspin Toys solo contiene `SKILL.md` porque utiliza los comandos existentes del proyecto.

Las habilidades pueden estar en la carpeta `.github/skills` de un proyecto para que el equipo pueda compartirlas y reutilizarlas, o en la carpeta de habilidades del usuario, `~/.copilot/skills`.

## Explora la habilidad

Vamos a explorar la habilidad `quality-checks` que ha creado el equipo de Tailspin Toys para ejecutar pruebas unitarias, análisis estático (lint) y comprobaciones de tipos.

1. Si no tienes abierto un lienzo **Files**, selecciona **+** en el panel de revisión y, después, **File**.
2. Busca `.github/skills/quality-checks/SKILL.md`.
3. Lee `name` y `description` al principio. La descripción ayuda a Copilot a decidir cuándo utilizar la habilidad.
4. Lee las instrucciones y observa cómo guían a Copilot para ejecutar las pruebas y el análisis estático.

## Ejecuta la habilidad antes de hacer un cambio

Las habilidades se pueden invocar directamente con un comando de barra diagonal (`/`) o mediante lenguaje natural. Pidamos a Copilot que ejecute las tres comprobaciones de la habilidad.

1. Selecciona **Interactive** en el menú desplegable de modos para confirmar que Copilot está en ese modo.
2. Usa este prompt para invocar la habilidad:

   ```plaintext
   Ejecuta la habilidad quality-checks para las pruebas unitarias, el análisis estático (lint) y las comprobaciones de tipos.
   ```

3. Anota el informe que aparece al final.

## Personaliza el informe

Queremos un informe mejor que indique qué se ha ejecutado, si se ha superado y qué han comunicado realmente las herramientas. Actualizaremos la habilidad para que genere ese informe.

1. Vuelve al lienzo **Files**.
2. Si aún no está abierto, abre `.github/skills/quality-checks/SKILL.md`.
3. Añade esta sección al final del archivo:

   ```markdown
   ## Formato del informe

   Al terminar, indica cada comando que se haya ejecutado y si se ha superado, ha fallado o ha quedado bloqueado. Incluye el recuento de pruebas, la duración, los errores, las advertencias y otras métricas solo si la herramienta los proporciona. Indica el siguiente paso para cada fallo o bloqueo y nunca presentes una comprobación omitida o incompleta como si se hubiera superado.
   ```

El archivo se guardará automáticamente.

## Ejecuta la habilidad actualizada

Una vez realizado el cambio, comprobemos el resultado. Usaremos exactamente el mismo prompt que antes.

1. Selecciona **Interactive** en el menú desplegable de modos para confirmar que Copilot está en ese modo.
2. Usa el mismo prompt para invocar la habilidad:

   ```plaintext
   Ejecuta la habilidad quality-checks para las pruebas unitarias, el análisis estático (lint) y las comprobaciones de tipos.
   ```

3. Anota el informe final.

## Resumen y siguientes pasos

Has personalizado y utilizado una habilidad de agente existente. En esta lección:

- exploraste la habilidad `quality-checks` para ejecutar pruebas unitarias, análisis estático (lint) y comprobaciones de tipos;
- personalizaste el formato de los resultados;
- ejecutaste la habilidad y revisaste el informe.

Este cambio acompañará al cambio de filtrado en la solicitud de incorporación de cambios. A continuación, permitirás que Copilot interactúe directamente con el sitio [mediante el servidor MCP de Playwright][next-lesson].

## Más ejemplos de habilidades

Estos ejemplos de la comunidad sirven de referencia; revisa sus requisitos previos y su comportamiento antes de adoptarlos:

- [Especificación de Agent Skills][skill-spec]
- [Flujo de trabajo de contribución: `make-repo-contribution`][contribution-example]
- [Documentos de requisitos: `prd`][prd-example]
- [Diagramas y un script de exportación integrado: `drawio`][drawio-example]
- [Pruebas del navegador: `webapp-testing`][browser-example]

El ejemplo de contribución original se llama `make-repo-contribution`; las plantillas antiguas de Tailspin Toys utilizaban otro nombre, `make-contribution`. Este taller no depende de ninguna de esas habilidades de contribución.

[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
