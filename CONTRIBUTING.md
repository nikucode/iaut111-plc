# Reglas de contribución y alcance

## Qué contiene este repositorio

Documentación técnica y código **propios** de tres trabajos de laboratorio IAUT111:

- Tarea 3: diseño de control de estacionamiento y artefactos exportados de su Ladder.
- Tarea 4: Ladder completo del semáforo, mapa de tags y documentación de pruebas.
- Solemne: documentación de ingeniería de la dosificadora rotativa.

## Qué queda fuera por decisión

| Excluido | Motivo |
|---|---|
| Proyectos TIA (`.ap19`, `.zap19`), `PEData.plf`, `Vci`, `XRef` | Binarios propietarios y datos locales |
| `FC9000` y plantillas Siemens/Factory I/O | Bloques de terceros sin permiso de redistribución |
| Proyectos base o de referencia de otras personas | Autoría y permisos no verificados |
| Videos, PDF originales e informes completos | Privacidad, tamaño y derechos |
| Conversaciones, handoffs, AGENTS, bitácoras internas | Contexto privado, no pedagógico |
| Credenciales, rutas absolutas, nombres y datos de red privada | Privacidad y seguridad |

## Cómo proponer un cambio

1. Abre un issue describiendo el problema y el resultado esperado.
2. Si el cambio afecta un estado técnico, adjunta la evidencia que lo respalda
   (registro, captura, salida de compilación) o indica explícitamente que es una hipótesis.
3. No subas binarios de TIA, capturas con datos personales ni material del curso.
4. Mantén el estilo: Markdown legible, tablas, enlaces relativos, español técnico.

## Reglas de evidencia

- Una afirmación sin artefacto verificable se redacta como hipótesis, no como resultado.
- No se cambia `DISEÑADO` → `COMPILADO` sin un registro de compilación.
- No se cambia `SIMULADO` → `VALIDADO` sin pruebas repetibles y su evidencia.
- Una entrega académica no equivale a validación funcional.

## Privacidad

No se publican nombres de personas, usuarios del sistema, rutas locales, correos,
identificadores académicos ni direcciones de infraestructura privada. Las direcciones
de PLC (`%I`, `%Q`, `%M`) y los valores de configuración genéricos se conservan porque
son necesarios para entender el sistema.

## Licencia propuesta

Recomendación, **aún no aplicada**:

- **MIT** para el código y los archivos de Ladder exportados.
- **CC BY 4.0** para la documentación.

Ambas permiten uso, modificación y redistribución con atribución. No se crea un archivo
`LICENSE` hasta que el autor lo apruebe explícitamente. Mientras no exista licencia, el
contenido queda con todos los derechos reservados por defecto.
