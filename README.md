# Homelab Deployments (MIRROR)

## Deploy

This deployment uses [doco-cd](https://doco.cd/v0.81/Getting-Started/).
1. Create webhook for repository.
2. Deploy doco-cd in target host with docker compose.
3. Include webhook secret and age key.

## Development

`.env` files are encrypted sops with age key ([doco-cd guide](https://doco.cd/v0.81/Advanced/Encryption/)):

```
sops encrypt --age <public-key> .env > .enc.env
```

A new key can be created like this:

```
age-keygen -o sops_age_key.txt
```

⚠️ **DO NOT COMMIT UNENCRYPTED ENV FILES CONTAINING SECRETS** ⚠️

In order to generate random alphanumerical secret, execute:

```
openssl rand -base64 48 | tr -dc 'A-Za-z0-9' | head -c 32
```

## Restore from backup

1. Deploy on new VM
2. Stop deployments that shall be restored through doco-cd API
    ```
    curl -X POST -H "x-api-key: <api-secret>" http://<hostname>:81/v1/api/project/searxng/stop | jq
    ```
3. Start tmp container attaching both volume containing backups and target volume:
    ```
    docker run -it --name temp_restore_container -v backup_archive:/backup:ro -v authelia_db:/target alpine /bin/sh
    ```
4. Untar the backup you want to restore
    ```
    tar -C /tmp -xvf  backup.tar.gz
    ```
5. Copy files to target volume:
    ```
    cp -r /tmp/backup/archive/<deployment>/<volume> /target/.
    ```