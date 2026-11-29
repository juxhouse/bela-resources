# Client-Controlled Deployment
(Also known as "On-Premisses Deployment" or "Bring Your Own Cloud")

With an enterprise account you can deploy BELA as a container in your own environment.

## Required Resources

Determine the required CPU, RAM, and disk resources for your BELA container(s) using this simple [calculator](https://bela.live/container-sizing).

## Provide a Host Directory

Provide a host directory to be mounted as volume `/bela-data` in the BELA container below.

 - **Using Kubernetes**: Use the security context `fsGroup` setting with any non-zero group id.

 - **Using Openshift**: Volume access is automatically enabled by the SCC (Security Context Constraints) system.

> [!CAUTION]
> **The container must be configured as a single instance.** You cannot have more than one container accessing the data volume at the same time. Configure container restart to kill the previous container BEFORE starting the new one. The container cannot be configured for horizontal scaling. On Kubernetes, Openshift, etc, use the ReadWriteOnce access mode.

## Start the BELA Container

This is a minimal example of how to start the BELA container using Docker and the token provided with your BELA Enterprise account:

```bash
BELA_DOCKERHUB_TOKEN={your-bela-token}
echo "$BELA_DOCKERHUB_TOKEN" | docker login -u juxhouse --password-stdin

BELA_HOST_DIR={your-host-directory}
docker run --pull=always --user "$(id -u):0"\
           -v "$BELA_HOST_DIR":/bela-data \
           -p 8081:8081 \
           juxhouse/bela
```

## Configure Health Checks (Optional)

If you are using a container orchestration platform such as Kubernetes, you can configure startup, readiness and liveness probes [like this](/reference/Container-Health-Checks.md).

## Configure DNS and SSL

Configure DNS to point to the host of the BELA container. BELA is tested with IPv4.

Make it an easy subdomain such as `bela.company.com`. If you make it an obscure host name like `pod2376.k8s.company.name`, people will not remember it and that will defeat the purpose of the tool.

BELA serves plain HTTP on port 8081. Configure your reverse-proxy on the host to accept SSL connections using the default port (443) and forward them to BELA's HTTP port 8081.

BELA should now be accessible by HTTPS on the domain you configured.


## Configure BELA Access

When you run BELA for the first time, this file will be created in your host directory, mentioned above:
```bash
   $HOST_DIRECTORY/config/bela.properties
```

Edit that file to configure access using this [template](/reference/bela.properties.md).

Restart the BELA container.

## Troubleshooting

Your host directory, mentioned above, will contain a `logs` folder with logs from BELA executions. It can provide error messages and insights.

Your BELA Enterprise account gives your admins access to the BELA team by popular instant messaging apps.
