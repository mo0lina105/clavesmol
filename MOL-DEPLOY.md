# clavesmol - Vaultwarden para MOL Ingeniería (Claves MOL)

Basado en **Vaultwarden 1.37.5** (AGPL-3.0), https://github.com/dani-garcia/vaultwarden
tag `1.37.5` (commit `6ed6921c`). Como el código está modificado y se ofrece a usuarios
por red, la AGPL exige poner el código fuente modificado a disposición de esos usuarios
si lo solicitan.

## Cambios frente al original

1. **Marca MOL en la interfaz**: `docker/branding/boveda-mol/` reemplaza logos, iconos y
   favicons de la bóveda web; `src/static/templates/scss/user.vaultwarden.scss.hbs`
   aplica el color de acento MOL (#2563ff); iconos del panel de administración en
   `src/static/images/`.
2. **Correos en español con marca MOL**: todas las plantillas de
   `src/static/templates/email/` traducidas, logo MOL en el encabezado y pie de
   página de MOL Ingeniería.
3. **Valores seguros por defecto** (en `docker/Dockerfile.mol`): registro cerrado
   (solo por invitación), sin pistas de contraseña, sin acceso de emergencia,
   eventos de auditoría activos, límites de intentos de inicio de sesión, sesión de
   administrador de 20 minutos, SMTP de Purelymail.
4. **Optimizado para Cloud Run**: compila solo con PostgreSQL, escucha en el puerto
   8080, caché de iconos y temporales en `/tmp`.

## Variables que se configuran en Cloud Run (no van en el código)

| Variable | Valor |
|---|---|
| `DOMAIN` | `https://claves.mol.com.co` |
| `DATABASE_URL` | Secreto: cadena de conexión **directa** de Neon (base `vaultwarden`) |
| `ADMIN_TOKEN` | Secreto: hash Argon2 de la contraseña del panel `/admin` |
| `SMTP_FROM` / `SMTP_USERNAME` | Buzón de Purelymail que envía los correos |
| `SMTP_PASSWORD` | Secreto: contraseña de ese buzón |

## Cloud Run

- Imagen: Artifact Registry `mol/clavesmol` (la compila `cloudbuild.yaml`).
- Instancias: mínimo 0, **máximo 1**.
- Volumen: bucket de Cloud Storage montado en `/data` (llave RSA y adjuntos).
- Puerto 8080, dominio `claves.mol.com.co`.

## Generar el hash del ADMIN_TOKEN

```sh
docker run --rm -it vaultwarden/server:1.37.5 /vaultwarden hash
```
