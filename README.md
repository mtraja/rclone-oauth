# rclone-oauth

Aplicativo OAuth de **uso pessoal** para o [rclone](https://rclone.org/) acessar a
minha própria conta do Google Drive em uma máquina Linux.

Não é um serviço, não tem usuários além de mim, não coleta dados e não roda
servidor próprio. O `client_id`/`client_secret` ficam configurados apenas no
rclone local.

## Escopos

- `https://www.googleapis.com/auth/drive`
- `https://www.googleapis.com/auth/docs`
- `https://www.googleapis.com/auth/drive.metadata.readonly`

## Uso

```bash
rclone config        # remote do tipo "drive" com este client_id
rclone mount gdrive: ~/GoogleDrive --vfs-cache-mode full
```

## Privacidade

Ver [PRIVACY.md](PRIVACY.md).
