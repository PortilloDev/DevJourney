# Tareas — Servidor MCP para crear y editar contenido

- [ ] 1. Instalar `laravel/mcp`, comprobar compatibilidad con Laravel 11.55 / PHP 8.4 y registrar `routes/ai.php` con un servidor vacío en `/mcp`, fuera del grupo `web` (R1)
- [ ] 2. Configuración `services.content_api.token` y middleware `ContentApiToken` (Bearer, `hash_equals`, cerrado sin token) con tests de 401 sin token, con token incorrecto y sin token configurado (R1, R2) (depende de 1)
- [ ] 3. Aplicar `ContentApiToken` y `throttle:60,1` a `/mcp`; tests de listado de herramientas con token válido, `429` al superar el límite y ausencia de herramientas de borrado (R1, R11, R13) (depende de 2)
- [ ] 4. `ContentCatalog` y herramientas `list_catalog`, `list_posts`, `get_post`, `list_challenges`, `get_challenge` (solo lectura), con tests de filtro por estado y lectura completa por slug (R8) (depende de 3)
- [ ] 5. `ContentPublisher::createPost` con validación, slug, categoría por slug, tags por nombre y transacción; herramienta `create_post`; tests de publicado/borrador, slug respetado y duplicado, tags nuevos, categoría inexistente, errores por campo sin efectos, HTML y minutos de lectura, y listado público actualizado tras la caché (R3, R4, R5, R9, R10) (depende de 3)
- [ ] 6. `ContentPublisher::createChallenge` y herramienta `create_challenge`, con tests equivalentes para challenges (R4, R5, R6, R9, R10) (depende de 5)
- [ ] 7. `updatePost` / `updateChallenge` parciales por slug (sin cambio de slug, tags sustituidos solo si se envían) y herramientas `update_post` / `update_challenge`; tests de edición parcial, slug inexistente y validación (R7, R9) (depende de 5, 6)
- [ ] 8. Registro `content.mcp.write` en cada escritura sin token ni cuerpo; test de la entrada en el log (R12) (depende de 5)
- [ ] 9. Test de borrado inexistente: invocar una herramienta de borrado devuelve error y el contenido sigue existiendo (R11) (depende de 3)
- [ ] 10. Documentar `CONTENT_API_TOKEN` en `.env.example` y `docs/infrastructure.md`, y la configuración de Claude Code y Claude Desktop en `README.md` (R1) (depende de 3)
- [ ] 11. Pasar `pint --test`, `phpstan analyse` y la suite completa con cobertura ≥ 70 % (R1–R13) (depende de 1–10)
