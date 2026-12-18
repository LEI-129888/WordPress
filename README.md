# WordPress com Docker Compose

Site WordPress com o meu CV, feito para a Ficha 6 (parte C) de Engenharia de Software, ISCTE.

São 3 contentores, definidos no `docker-compose.yml`:

- **WordPress**: o site
- **MySQL**: a base de dados `wordpress`
- **phpMyAdmin**: para administrar a base de dados

## Acessos

| O quê      | Endereço                       | Utilizador | Password                            |
| ---------- | ------------------------------ | ---------- | ----------------------------------- |
| Site       | http://localhost:8000          |            |                                     |
| wp-admin   | http://localhost:8000/wp-admin | `admin`    | `@dminP@ss321`                      |
| phpMyAdmin | http://localhost:8081          | `root`     | `MYSQL_ROOT_PASSWORD` do `.env`     |

O WordPress está na **porta 8000** e não na 80, porque uso Docker rootless, que não deixa usar portas abaixo de 1024.

## Estrutura

```
WordPress/
├── docker-compose.yml
├── .env.example       <- modelo do .env (passwords da base de dados)
├── db/
│   └── backup.sql     <- mysqldump da base de dados
├── wp-content/        <- temas, plugins e uploads
└── README.md
```

## Como pôr a correr

```bash
cp .env.example .env   # e preencher as passwords
docker compose up -d
```

Na primeira vez, o MySQL importa sozinho o `db/backup.sql` (a pasta `db/` está montada em `/docker-entrypoint-initdb.d`), por isso o site já abre com o CV.
A pasta `wp-content/` também está montada diretamente no contentor do WordPress.

Para parar: `docker compose down` (os dados ficam guardados no volume `db_data`).

## Atualizar o backup da base de dados

```bash
docker compose exec -T db sh -c 'mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --set-gtid-purged=OFF wordpress' > db/backup.sql
```
