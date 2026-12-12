# Despliegue de nexoscard.com

Producción en una EC2 de AWS propia (perfil CLI `nexoscard`, alias SSH `nexoscard`). Código en `/var/www/nexoscard`.

```bash
./deploy-nexoscard-pro.sh              # build + código + migraciones
./deploy-nexoscard-pro.sh --skip-build # solo backend
```

El script `deploy-nexoscard-pro.sh` **no está en git** (lleva la IP del servidor); existe en los equipos de Antonio.
Qué hace:
1. `npm run build` **en local** y sube `public/build` por `scp`.
2. En el servidor: `git pull origin main`, `migrate --force`, `config:clear`, `route:clear`, `view:clear` y
   `supervisorctl restart nexoscard-worker:*`. No corre `composer install`: si cambió `composer.lock`, hacerlo a mano
   en el servidor (`composer install --optimize-autoloader --no-dev`).

Reglas:
- Nunca `migrate:fresh`, `migrate:refresh` ni `db:seed` sin `--class` en producción.

## Desde una sesión en la nube o un equipo sin claves

El despliegue necesita las claves SSH/`.pem` de producción, que **no están en el repo** (viven en `~/.ssh` y
`~/servers` de los equipos de Antonio). Una sesión en la nube no puede desplegar: deja el cambio en una rama con push
(o un PR contra `main`), avisa de si lleva migraciones o cambios de frontend, y Antonio despliega desde su equipo.

**Nunca desplegar sin que Antonio lo pida.** El servidor despliega lo que está en `origin/main`: primero commit y push.
