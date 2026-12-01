# Users (`ez2-web-users`)

El proyecto Silence del ejercicio [Users](https://iissi-us.github.io/ez2/web/users/) de IISSI-2, hecho paso a
paso, con un commit por cada paso de su página. La base de datos, `users_db`, es la del
[ejercicio de IISSI-1](https://iissi-us.github.io/ez1/sql/users/).

## Cómo empezar

Para trabajar en él, cópialo en un repositorio tuyo y privado de
[github.eii.us.es](https://github.eii.us.es): créalo vacío (sin README), invita al usuario `iissi` como
colaborador y sube a él la copia:

```bash
git clone https://github.com/IISSI-US/ez2-web-users.git
cd ez2-web-users
git remote rename origin upstream
git remote add origin https://github.eii.us.es/<UVUS>/ez2-web-users.git
git push -u origin main
silence createdb
silence run
```

Si este repositorio cambia, lo nuevo se trae con `git pull --no-rebase --no-edit upstream main`.

## Licencia

El código se publica con la licencia MIT ([LICENSE](LICENSE)), como el de la web de la asignatura.
