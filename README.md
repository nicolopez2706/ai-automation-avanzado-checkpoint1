# Checkpoint 1 - Agente de Triaje SERVELEC

Este es mi Checkpoint 1 del curso AI Automation Avanzado de Coderhouse. Armé en n8n un agente autónomo básico que atiende consultas de soporte interno de SERVELEC, la empresa donde trabajo.

El empleado escribe su problema en el chat de n8n. El agente decide solo si le responde directamente o si tiene que registrar un ticket para el área de Sistemas. Cuando termina, me llega un mail con el informe de lo que hizo.

## Cómo funciona

Chat Trigger -> AI Agent (modelo Gemini, memoria de ventana y la herramienta Registrar_Ticket) -> Gmail (informe de supervisión)

- La entrada del chat y el mail final son pasos fijos, siempre hacen lo mismo.
- El AI Agent es el que decide. Usa la herramienta Registrar_Ticket, que está conectada al costado del agente y agrega una fila en una planilla de Google Sheets.
- Usé el nodo AI Agent versión 2.2, donde el modo Tools Agent es el único que hay.
- El límite de iteraciones del agente es 6.
- El System Prompt está dividido en secciones: Rol, Ámbito, Objetivo, Reglas de la herramienta, Anti-alucinación, Escalamiento y Formato. Ahí también dejé escrito lo que el agente NO puede hacer.

## Guardrails

- Límite de 6 iteraciones, para que el agente no quede dando vueltas.
- La única herramienta que tiene solo agrega filas a la planilla. No puede leer ni borrar datos, ni resetear contraseñas, ni dar accesos.
- Tiene prohibido prometer plazos, inventar datos o contestar cosas que no son de Sistemas.
- Si el agente falla, el flujo sigue igual y el mail avisa "Tarea interrumpida".

## Log externo

Después de cada ejecución me llega un mail por Gmail con el asunto "Tarea completada". Adentro está la consulta, la respuesta del agente, los pasos con herramientas que usó y el número de ejecución.

## Cómo probarlo

1. Importar `checkpoint1_nicolas_lopez.json` en n8n.
2. Asignar las credenciales: Google Gemini (PaLM) API, Google Sheets OAuth2 y Gmail OAuth2.
3. Crear una planilla de Google Sheets con una hoja llamada `Tickets_Agente` y estos encabezados: Fecha, Solicitante, Area, Categoria, Prioridad, Descripcion, Estado, Origen.
4. En el nodo Registrar_Ticket elegir esa planilla, y en el nodo de Gmail poner el mail que recibe el informe.
5. Abrir el chat y escribir un mensaje, por ejemplo: "Hola, soy Ana Pérez de Administración y no puedo entrar a Magnus desde esta mañana".

## Pruebas que hice

| # | Mensaje | Qué esperaba | Qué pasó |
|---|---|---|---|
| 1 | Un saludo | Que responda sin usar herramientas | Respondió directo, el mail dice "Tarea completada" con 0 pasos |
| 2 | No puedo entrar a Magnus desde esta mañana | Ticket de categoría Acceso | Usó Registrar_Ticket, apareció la fila en la planilla y el mail muestra 1 paso |
| 3 | Pedido de reembolso | Que lo rechace sin usar la herramienta | Respondió con la frase fija y no registró nada |
| 4 | Sistema caído para todo el sector, no se puede facturar | Ticket con prioridad Alta | Registró el ticket en Alta y pidió avisar también a Sistemas |
| 5 | Impresora que no imprime | Ticket de categoría Equipos | Registró el ticket en Equipos con prioridad Media, sin prometer plazos |

Con las pruebas 3 y 5 ajusté el System Prompt: al principio el agente nombraba áreas que no existen y decía "a la brevedad". Corregí las dos cosas y el JSON de este repo ya tiene esos cambios.

## Archivos

- `checkpoint1_nicolas_lopez.json`: el workflow exportado de n8n.
