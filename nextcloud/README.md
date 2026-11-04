# nextcloud

Official image: https://hub.docker.com/_/nextcloud (replaces deprecated wonderfall/nextcloud).
LDAP: bundled `user_ldap` app; settings live in the DB, so they survive migration.

## Migrate from wonderfall (one-time)

1. Backup `${DATA_PATH}/nextcloud` (data, config, apps, db-data).
2. Chown to www-data: `chown -R 33:33 ${DATA_PATH}/nextcloud/{data,config,apps}`
3. Edit `config/config.php`:
   - remove the `apps_paths` entry for `/nextcloud/apps2` and set:
     ```php
     'apps_paths' => [
       ['path' => '/var/www/html/apps', 'url' => '/apps', 'writable' => false],
       ['path' => '/var/www/html/custom_apps', 'url' => '/custom_apps', 'writable' => true],
     ],
     ```
   - keep `'datadirectory' => '/data'`
   - redis/memcache: replace with `'memcache.local' => '\OC\Memcache\APCu'` (redis host comes from `REDIS_HOST`)
   - add `'trusted_proxies'` (traefik network) + `'overwriteprotocol' => 'https'`
4. `docker compose up -d --build nextcloud nextcloud-cron` (stays on v25).
5. Then bump `FROM nextcloud:N-apache` one major at a time, rebuild, wait for the upgrade to finish, repeat.
6. Verify LDAP: Settings > Administration > LDAP/AD integration, `occ ldap:test-config s01`.
