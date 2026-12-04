# Tu cierre de Q4

El documento de cierre del trimestre de tu producto, el que preparas para tu equipo y para dirección, hecho por tu
asistente con tus datos: objetivos frente a resultados, lo que lanzasteis, lo que no salió y por qué, métricas,
aprendizajes y apuestas para el Q1. Y un resumen de ocho líneas para mandar por Slack o por email.

Es el **día 9 del calendario de adviento de [Cardan School](https://www.cardanschool.com/adviento?utm_source=tu-cierre-q4&utm_medium=readme&utm_campaign=adviento-2026)**.

## Cómo se usa

Pega esto en tu asistente (Claude, ChatGPT, Claude Code, Codex…):

> Haz el cierre de mi Q4 siguiendo github.com/CardanSchool/tu-cierre-q4

Te pregunta, de una en una, por tus objetivos, lo que lanzasteis, tus métricas y lo que viene. Si tiene acceso a tus
herramientas (Linear, Jira, GitHub, Notion…), te pide permiso para leerlas. No se inventa ninguna cifra: lo que no le
des queda como «falta el dato».

Para ver cómo queda, mira el [ejemplo](ejemplo/cierre-q4.md) (ficticio).

## Qué hay

| Archivo | Qué es |
|---|---|
| `AGENTS.md` | Las instrucciones que sigue tu asistente |
| `plantilla/cierre-q4.md` | Los apartados del documento, en su orden |
| `plantilla/resumen.md` | El resumen para mandar |
| `ejemplo/cierre-q4.md` | Un cierre entero, con un producto y unas cifras inventados |
| `test/` | Los tests: `npm test`, sin dependencias (Node 18 o superior) |

## Tus datos

Lo que compartes pasa por la conversación con tu asistente: mira si tu empresa lo permite y, si dudas, dale solo
cifras agregadas, sin nombres de clientes ni datos personales. Tu asistente solo lee tus herramientas con tu permiso
y no escribe nada en ellas.

## Mejóralo tú

Es de código abierto. Pega en tu asistente «Quiero proponer una mejora a Tu cierre de Q4» y te ayuda a preparar el
*pull request* paso a paso, sin enviar nada sin tu OK. Ideas: plantillas para otros marcos (sin OKR, por
iniciativas), una versión en inglés, apartados para equipos de plataforma. Lo que se acepta, en
[`CONTRIBUTING.md`](CONTRIBUTING.md).

Licencia MIT.
