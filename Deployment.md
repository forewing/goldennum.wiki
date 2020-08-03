Note: this section only include deployment guide, for configuration, please go to [Configuration Guide].(https://github.com/forewing/goldennum/wiki/Configuration) 

## From Binary

- Get a copy of the server binary matching your OS/Arch

- Run the binary

## From Docker

### Config

#### Using environment variable

- We provide a example `docker-compose.yml` file, which use environment config methods.

- Edit `.env` file.

#### Using command flags

- Remove env_file config (or keep it to override some fields).

- Set your flags in command.

```
# env_file:
#   .env
command: -bind=0.0.0.0:8008 -debug
```

#### Using config file

- Remove env_file config (or keep it to override some fields).

- Add volumes for your config file.

- Add command to set config file path.

```yml
# env_file:
#   .env
command: -conf=/app/conf.yml
volumes:
  - REAL_PATH/conf.yml:/app/conf.yml
```

### Database

#### sqlite3

- Set volumes for sqlite3 database file for data persistence.

```yml
```

## From Source