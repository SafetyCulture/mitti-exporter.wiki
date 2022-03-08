# iAuditor-Exporter in Docker 

Containerized iAuditor Exporter (CLI tool) on alpine to enhance iAuditor data exporting from different environments.

This wiki explains how to consume iAuditor Exporter Image.

## Before you begin 
Please note that you must have docker installed on your host machine and have admin privileges.  
We recommend that you have some basic knowledge of running containers, the use of volumes and environment variables in docker.
- Docker must be installed (Docker version 20.10) and running.
<details>
    <summary>MacOs/Linux users</summary>
    If you’re running macOS/Linux, you need access to CLI interface to run the commands such as terminal.

</details>

<details>
    <summary>Windows users</summary>
    If you’re running windows, We recommend using PowerShell on Windows as the commands supports PowerShell.

</details>

## Ready to get started?
1. Pull the iAuditor Exporter Docker Image for the GitHub Container registry.

```shell
$ docker pull ghcr.io/safetyculture/iauditor-exporter:latest
```

2. After downloading the image, you can check if the image is available for use.

```shell
$ docker images
```
![docker image listing](https://drive.google.com/file/d/1iSvXbVZT510g4wypx8_NikmvsGpzH7OF/view?usp=sharing)

3. To share data between the  container and the host machine, we need to bind folders on the host to volumes on the container.
We will create two sub-folder `export` and `config`  for the container to store all the export files and configuration files.


```
$ mkdir export && mkdir config
```
![folder structure](https://drive.google.com/file/d/11QKTrRXLcahiYRANJm8st-xWXnNsu0Mt/view?usp=sharing)

-   The `config` folder will house the iauditor-exporter.yaml, the file used to configure iAuditor Exporter.

-   The `export` folder will contain export results from the container. 

>iAuditor Exporter relies on configuration files to determine what and where to export data and from which account's perspective.

### Configuration 

4. The following command will create a new container based on the iAuditor Exporter image downloaded above.

```shell
$ docker run -it \
    --name iauditor-exporter-docker \
    --mount type=bind,source="$(pwd)"/config,target=/config \
    ghcr.io/safetyculture/iauditor-exporter:latest \
    configure \
      --config-path /config/iauditor-exporter.yaml
```
![alt text](blob:https://safetyculture.atlassian.net/e62bd0e1-35f9-459c-9276-6653d2e60d97#media-blob-url=true&id=0904d7e7-e545-4d88-a036-f697961380f5&collection=contentId-2677801324&contextId=2677801324&mimeType=image%2Fpng&name=image-20220218-050848.png&size=568186&width=1320&height=432&alt=)


In the step 4 command, 
`--name` we are assigning a name to the container, `--mount` we attach a file system mount to the container binding the host `source="$(pwd)"/config` to the container `target=/config` `ghcr.io/safetyculture/iauditor-exporter:latest` describes the image to be used for the container.  `configure`  iAuditor Exporter to get the configuration file and `--config-path /config/iauditor-exporter.yaml` specifies the path to the configuration file.

After running this command, locate the 'iauditor-exporter.yaml' file in the `"$(pwd)"/config` on the host machine and configure as desired.  To learn more about the configuration file, check out [Configure the iAuditor Exporter](https://github.com/SafetyCulture/iauditor-exporter/wiki/Configure-the-iAuditor-Exporter)

### Export to CSV

5. Run the image with the following command to export data to CSV
```shell
$ docker run -it \
    --name iauditor-exporter-docker \
    --mount type=bind,source="$(pwd)"/config,target=/config \
    --mount type=bind,source="$(pwd)"/export,target=/export \
    ghcr.io/safetyculture/iauditor-exporter:latest \
    csv \
      --config-path /config/iauditor-exporter.yaml
```


In this command,  we attach two file system mounts to the container, binding the host

-   The path to the config file `source="$(pwd)"/config, target=/config`

-   The path to the export folder `source="$(pwd)"/export, target=/export`

Locate the export data in the specified folder `"$(pwd)"/export`.  If you encounter an error when running iAuditor Exporter, you may be able to [refer to the error code and message](https://github.com/SafetyCulture/iauditor-exporter/wiki/Errors) to resolve the error yourself.

### Export to Database(Postgres)

For this step, we are connecting the iAuditor Exporter container to our database container(Postgres) on the same host. To connect both containers, We will need to get the database container's IP address on our host.
```shell
$ docker inspect postgresdb -f "{{json .NetworkSettings.Networks }}"
```
![alt text](blob:https://safetyculture.atlassian.net/512451d9-64de-4692-a16a-df7832a2dcda#media-blob-url=true&id=b66066f4-9d67-42e1-ab2e-bc13c7ab78da&collection=contentId-2677801324&contextId=2677801324&mimeType=image%2Fpng&name=dbcbbfc9-386d-4dfe-8656-9d20dd7f2701.png&size=260215&width=1287&height=194&alt=)

In this command, `docker inspect` returns information of Docker objects, in this case, the ‘postgresdb’ instance’s IP Address. The -f parameter format the output display on the network settings.

Update iauditor-exporter.yaml file with the database connection string as shown below.
```yaml
db:
  connection_string: "postgresql://<user>:<password>@172.17.0.2:5432/postgresdb"
  dialect: postgres
```

Run the image with the following command to export data to the Postgres database

```shell
$ docker run -it \
  --name iauditor-exporter-docker \
  --mount type=bind,source="$(pwd)"/config,target=/config \
  ghcr.io/safetyculture/iauditor-exporter:latest \
  sql \
    --config-path /config/iauditor-exporter.yaml
```


Alternatively, you can also run exports by supplying the database dialect and connection string flags. [Learn more](https://github.com/SafetyCulture/iauditor-exporter/wiki/Database-support)

```shell
$ docker run -it \
  --name iauditor-exporter-docker \
  --mount type=bind,source="$(pwd)"/config,target=/config \
  ghcr.io/safetyculture/iauditor-exporter:latest \
  sql --db-dialect postgres --db-connection-string postgresql://<user>:<password>@172.17.0.2:5434/postgresdb \
    --config-path /config/iauditor-exporter.yaml
```
