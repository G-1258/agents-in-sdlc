---
title: "Lección 8 - Crear y fusionar el PR de la funcionalidad"
description: "Revisa conjuntamente el filtrado, las instrucciones, la actualización del skill, el perfil de QA y las pruebas; después, crea un PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, el cambio del skill, el perfil de control de calidad (QA) y las pruebas están guardados en una misma rama. Es el momento de revisarlos conjuntamente y abrir un pull request. Tú mismo fusionaste el pull request (PR) de las valoraciones con estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Lo habitual sería dividir la funcionalidad, las actualizaciones de instrucciones, el cambio del skill y el agente de QA en varios PR. Para simplificar el taller, has mantenido todo el flujo de filtrado y calidad en una sola conversación y rama, y lo incluirás en este PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- inspeccionarás el cambio completo de la funcionalidad y las pruebas de verificación.
- crearás el PR del filtrado.
- habilitarás Agent Merge solo después de revisar los cambios y confirmarás que el PR se ha fusionado.

## Escenario

Durante el flujo de trabajo del filtrado, has usado Copilot para planificar, implementar y verificar una funcionalidad. Ahora Tailspin Toys quiere automatizar el trabajo restante del PR y mantener la autorización de fusión bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para fusionar un pull request. Al habilitarlo, Copilot resuelve los bloqueos del PR: corrige las comprobaciones de integración continua (CI) que fallan, responde a comentarios de revisión y vuelve a basar los cambios cuando es necesario. Después, habilita la fusión automática de GitHub si el repositorio lo permite.

Hasta ahora, has seleccionado **Merge pull request** personalmente. Agent Merge puede asumir esa responsabilidad. Antes de habilitarlo, revisa el trabajo y decide si está listo.

## Usa Agent Merge para gestionar el PR

Con todo el código creado, vamos a revisarlo, crear el PR y dejar que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el cuadro de diálogo del agente escribiendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea un PR nuevo con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua del PR. Cuando todas las comprobaciones se superen, realizará la fusión.
7. Asegúrate de que Copilot muestre un mensaje parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite las aprobaciones obligatorias, la protección de ramas, las colas de fusión, la configuración del repositorio ni los permisos que falten. Si el proceso se bloquea, lee el motivo indicado y completa manualmente la fusión revisada cuando el repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: la generación de código, las pruebas y la validación, y ahora el proceso de pull request. En esta lección:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- has inspeccionado el cambio completo de la funcionalidad y las pruebas de verificación.
- has creado el PR del filtrado.
- has habilitado Agent Merge solo después de revisar los cambios y has confirmado que el PR se ha fusionado.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para gestionar el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Recursos

- [Gestionar pull requests con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
