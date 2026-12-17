# ROADMAP – Sistema de Facturación Galletas (valeecokies)

Stack: **FastAPI** (backend/) + **React/Vite/Electron** (frontend/) · Docker Compose · antes Supabase/Vercel.

## Fase 0 – Limpieza (sin cambios de lógica)
- [x] Crear `archive/cloud-legacy/` y `backend/scripts/`
- [x] Mover scripts sueltos de `backend/` (ver lista en la sección final) y ajustar sus rutas de import/BD
- [ ] Eliminar archivo vacío `backend/=` y `package-lock.json` raíz vacío (tras confirmar)
- [ ] Deduplicar `frontend/public/admin.png` y `vendedor1.png` (son idénticos, 535 KB)
- [ ] Revisar que `.env.supabase.bak` no contenga secretos reales; rotar claves si los tuvo
- [ ] Actualizar README (la estructura descrita ya no coincide: no existen `pages/` ni `database/`)

## Fase 1 – Estabilizar backend
- [ ] Unificar inicialización de BD (`init_db.py` vs `init_cloud_db.py`) y añadir migraciones (Alembic)
- [ ] Convertir `test_api.py`, `test_sales.py`, `test_summary.py` en tests pytest en `backend/tests/`
- [ ] Corrección de zona horaria (UTC‑5) en el modelo, no con scripts tipo `fix_db.py`

## Fase 2 – Frontend
- [ ] Reemplazar `corregir-todo.bat` por scripts npm
- [ ] Dividir `POS.jsx` (~30 KB) en subcomponentes
- [ ] Manejo centralizado de errores en `services/api.js`

## Fase 3 – Despliegue
- [x] Objetivo decidido: **solo local** (Docker Compose / Electron)
- [ ] Consolidar `DESPLIEGUE.md` y `GUIA_FASE1.md` en una guía de instalación local
- [ ] Quitar dependencias de Supabase de `requirements.txt` y de `app/core/config.py`
- [ ] Backups: parametrizar `backup.py` (hoy tiene ruta `d:\...` hardcodeada)

## Propuesta de reubicación

| Archivo | Destino | Motivo |
|---|---|---|
| backend/init_cloud_db.py | archive/cloud-legacy/ | Init específico de Supabase |
| backend/migrate_to_cloud.py | archive/cloud-legacy/ | Migración SQLite → Supabase, ya ejecutada |
| backend/testsuperbase.py | archive/cloud-legacy/ | Prueba cliente Supabase |
| backend/check_conn.py | archive/cloud-legacy/ | Prueba conexión Supabase |
| backend/migration_data.sql, migration_data_v2.sql | archive/cloud-legacy/ | Dumps de migración |
| backend/.env.supabase.bak | archive/cloud-legacy/ (o borrar) | Config antigua; posible secreto |
| backend/Procfile, frontend/vercel.json, frontend/.env.production.example | archive/cloud-legacy/ | Heroku/Render/Vercel (decidido: solo local) |
| backend/crear_admin.py | backend/scripts/ | Utilidad de administración |
| backend/check_db_users.py | backend/scripts/ | Diagnóstico |
| backend/fix_db.py | backend/scripts/ (o archive) | Fix puntual de zona horaria |
| backend/update_toni.py | backend/scripts/ (o archive) | Cambio puntual de datos |
| backend/test_api.py, test_sales.py, test_summary.py | backend/scripts/ → luego backend/tests/ | Scripts de prueba manuales |
| backup.py | backend/scripts/ | Utilidad |

Se quedan: `backend/main.py`, `init_db.py`, `app/`, `requirements.txt`, `Dockerfile`, `.env.example`.
