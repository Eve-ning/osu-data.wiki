# Pull `.osu` files given MySQL query

> Explanation of code is writted in a quote.

Quick Example: 

```bash
mysql -u root -h 127.0.0.1 --port=3307 -p -D osu -N \
-e "SELECT beatmap_id FROM osu_beatmaps WHERE playmode=3 AND diff_size=7 LIMIT 10;" \
| xargs -i \
docker cp osu.files:/osu.files/2023_06_01_osu_files/{}.osu ./
```

---

We break it down into a few steps

1) Connect to MySQL Container
2) Run MySQL Query
3) Pipe MySQL Query to a for loop
4) For each, copy from Docker

## Connect to MySQL Container

If you haven't start up the Docker Containers:
- `osu.mysql`
- `osu.files`

Try connecting to it

```bash
docker exec -it osu.mysql sh
```
> Using `docker`, `exec` (execute) `-i` (interactively) with `-t` (TTY) to container `osu.mysql` the command `sh` (shell)

This should bring up a bash shell

Login to MySQL

```bash
mysql -u root -p
```
> Connect to `mysql` with `-u` (user) root, and `-p` (prompt for password)

By default the password is `p@ssw0rd1`.

Switch to the `osu` database `USE osu;` and create your query.

## Run the query from host

Once you designed the query, you can run it from the host, without connecting to the container.
This is because we've exposed the MySQL database on port 3307 (default)

On a fresh terminal:
```bash
mysql -u root -h 127.0.0.1 --port=3307 -p -D osu -N -e "<QUERY>"
```
> Connect to `mysql`,
> - with `-u` (user) root
> - on `-h` (host) 127.0.0.1
> - on `--port` 3307
> - with `-p` (prompt for password)
> - on `-D` (database) osu
> - with `-N` (no column headers)
> - `-e` (execute) the QUERY

For example,

```bash
mysql -u root -h 127.0.0.1 --port=3307 -p -D osu -N -e "SELECT beatmap_id FROM osu_beatmaps WHERE playmode=3 AND diff_size=7 LIMIT 10;"
```

returns 

```
+--------+
| 192345 |
| 192492 |
| 192564 |
| 193130 |
| 193131 |
| 193132 |
| 196931 |
| 204359 |
| 204360 |
| 204361 |
+--------+
```

## Pipe to a for loop

We use our example to illustrate

Next, we need to append `.osu` to these lines, then perform a `cp` (copy) from the docker container `osu.files`.

```bash
mysql -u root ... -e " ... LIMIT 10;" | xargs -i echo {}.osu
```
> Connect to `mysql`
> ... run the query
> - Pipe to `xargs` (a looping tool)
> - with `-i` (For each element, replace `{}` with its value)
> - `echo` (print) out the value

returns

```
192345.osu
192492.osu
192564.osu
193130.osu
193131.osu
193132.osu
196931.osu
204359.osu
204360.osu
204361.osu
```

## Copy from Docker

Finally, we copy these files from Docker.

```
mysql -u root ... -e " ... LIMIT 10;" | xargs -i docker cp osu.files:/osu.files/2023_06_01_osu_files/{}.osu ./
```
> ... run the query
> - `xargs -i` for each element
> - `docker cp` (docker copy)
> - from `osu.files:/osu.files/2023_06_01_osu_files/{}.osu` (<CONTAINER_NAME>:<PATH_TO_FILE>)
> - to `./` (this directory)

> ❗ `2023_06_01_osu_files` in the above script should be replaced with the correct YEAR and MONTH.
