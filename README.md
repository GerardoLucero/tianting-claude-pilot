# tianting-claude-pilot

Piloto desechable para comprobar si Claude Code (`anthropics/claude-code-action`) funciona con federacion de identidad
(WIF) desde GitHub Actions, sin guardar ninguna clave, y medir calidad, latencia y coste.

**Este repo es publico. No pongas aqui datos reales, secretos, nombres de infraestructura propia ni logs de nada que importe.**
Solo casos sinteticos. Cuando se use con datos reales debe moverse a un repo privado.

## Puesta en marcha (la hace el dueno del repo)
1. Crear en GitHub un repo publico llamado `tianting-claude-pilot` y subir esta carpeta.
2. En la Consola de Anthropic (Settings > Workload identity > Connect workload > GitHub Actions):
   - emisor: `https://token.actions.githubusercontent.com` (publico, modo discovery);
   - cuenta de servicio dedicada (por ejemplo `tianting-pilot`) en un workspace propio, con limite de gasto bajo si la Consola lo permite;
   - regla de federacion MUY estrecha: `subject_prefix` = `repo:<tu-usuario>/tianting-claude-pilot:ref:refs/heads/main`,
     `audience` = `https://api.anthropic.com`, `oauth_scope` = `workspace:developer`, `token_lifetime_seconds` = 600.
3. En el repo: Settings > Secrets and variables > Actions > **Variables** (no son credenciales): `ANTHROPIC_FEDERATION_RULE_ID`,
   `ANTHROPIC_ORGANIZATION_ID`, `ANTHROPIC_SERVICE_ACCOUNT_ID`, `ANTHROPIC_WORKSPACE_ID`.
4. Settings > Actions > General: "Fork pull request workflows": exigir aprobacion; permisos del GITHUB_TOKEN en solo lectura.
5. No crear el secreto `ANTHROPIC_API_KEY`: una clave estatica anula la federacion.
6. Actions > claude-pilot > Run workflow, con un caso de `casos-sinteticos.md`.

## Que mide
Que el canje de token funcione, que la accion corra sin evento de issue o PR, latencia, tokens y coste en la Consola, y la
calidad de la respuesta frente a la respuesta esperada. La accion esta pensada para eventos de PR e issue; que funcione con
`workflow_dispatch` y un `prompt` no esta confirmado en su documentacion y es parte de lo que prueba este piloto.

## Limites conocidos
- Los registros son publicos: la accion no imprime la salida completa por defecto (`show_full_output` es false), pero no pongas nada sensible en el prompt.
- El runner no ve ninguna red privada: Claude solo trabaja con el texto del prompt.
- Resultado: lo lees en el registro de la ejecucion o en la Consola; este piloto no publica la respuesta en ningun comentario.
