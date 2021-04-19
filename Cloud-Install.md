<img src="screen/logoRNAdetectorBlack.png" width="300" alt="RNAdetector">

## Installing RNAdetector on the cloud
### Introduction

RNAdetector uses a client-server architecture for flexibility and easy deployment. The server can be easily installed on a local or remote cluster and the GUI will provide all its functions seamlessly.
At the present time, RNAdetector can be installed on a **kubernetes** cluster (on a local infrastructure or through a cloud-based service such as Google Cloud, Amazon AWS, or Microsoft Azure) or on a local server through **docker-compose**.
In the following sections, we will detail the procedures needed to deploy RNAdetector on such architectures, and how to connect the GUI to a remote cluster.

### Docker-compose deployment

First, you need to have a docker environment already installed on your server and an user account allowed to deploy docker containers. To verify if docker is available for your user account, you can run the following command:

```console
$ docker run --rm hello-world
```

The command downloads a test image and runs it in a container. When the container runs, it prints an information message and exits:

<p align="center"><img src="screen/deployment/docker-compose/hello_world_output.png" alt="docker run --rm hello-world" width="400"></p>

*If Docker is not available in your system, please install it by following the procedure for your linux distribution.*

You will also need **docker-compose** for an easy deployment of RNAdetector. You can test if it is already installed in your system by running the `docker-compose --version` command:

```console
$ docker-compose --version
docker-compose version 1.29.1, build 1110ad01
```

If **docker-compose** is not available, please follow the installation procedure at the [Docker Docs](https://docs.docker.com/compose/install/) website.

Now, to deploy RNAdetector, you can perform the following procedure:

1. Download and extract the content of the RNAdetector repository from the following URL: **https://github.com/alessandrolaferlita/RNAdetector/archive/refs/heads/master.zip**
```console
$ wget https://github.com/alessandrolaferlita/RNAdetector/archive/refs/heads/master.zip && unzip master.zip
```

2. Enter the **RNAdetector-master/cloud/docker-compose/**

```console
$ cd RNAdetector-master/cloud/docker-compose/
```

3. Edit the **deploy.conf** file with your preferred text editor. This file is fundamental for the deployment and the security of your installation.
You will need to set the `APP_PORT` variable to a free network port on your machine. The port is used by the GUI to connect to your server. The `APP_URL` variable is used to set an user-friendly URL for your machine. If you don't know leave the default value. The `APP_KEY` variable is fundamental for the session encryption. A random value can be generated at the following link [https://rnadetector.atlas.dmi.unict.it/key-generate.php](https://rnadetector.atlas.dmi.unict.it/key-generate.php). Finally, the `DB_PASSWORD` variable is the password used for the internal database. A strong and complicated password is the best choice for security and privacy.

<p align="center"><img src="screen/deployment/docker-compose/deploy_conf_edit.png" alt="docker run --rm hello-world" width="400"></p>

4. Now you can perform the deployment using the **deploy.bash** script. First run the `./deploy.bash mysql` command:

<p align="center"><img src="screen/deployment/docker-compose/deploy_bash_mysql.png" alt="docker run --rm hello-world" width="400"></p>

5. To check whether the database server is running you can run the `./deploy.bash logs` command. When the database is started you will get the following output:

```console
$ ./deploy.bash logs
....
....
mysql_1        | 2021-04-18T18:20:57.524724Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.0.23'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server - GPL.

```

6. Now, you can run the `./deploy.bash app` command to start the RNAdetector server.

<p align="center"><img src="screen/deployment/docker-compose/deploy_bash_app.png" alt="docker run --rm hello-world" width="500"></p>

7. After a few minutes, the RNAdetector server will be available at the url **http://*YOUR_IP_ADDRESS*:*APP_PORT*/**. Where `YOUR_IP_ADDRESS` is the ip address (or URL) of your machine, and `APP_PORT` is the number you specified in the **deploy.conf** file.

8. To conclude the server setup, you can follow the procedure detailed in the section **TODO** at the bottom of this page.

### Kubernetes deployment

RNAdetector can be deployed in any Kubernetes cluster using the **kubectl** utility. We provide two configurations: single instance or scalable instance. The first configuration is suitable for a single user or when the Kubernetes cluster has a single node. For use with multiple users, the second configuration is recommended since it provides a scalable environment.

Each node in the Kubernetes cluster should have at least 8 cores and 16Gb of RAM for use with Salmon or Hisat2. For STAR, we recommend at least 32Gb of RAM per single instance. A minimum of 2Tb of disk space is suggested.

Since many cloud providers have a Kubernetes service, it is also possible to deploy RNAdetector to these facilities. Our configuration files are also suitable for cloud deployment. To create a cluster, refer to each provider's guide:

  * **Google Cloud Platform**:  [https://cloud.google.com/kubernetes-engine/docs/how-to/creating-a-zonal-cluster](https://cloud.google.com/kubernetes-engine/docs/how-to/creating-a-zonal-cluster)
  * **Amazon AWS**: [https://docs.aws.amazon.com/eks/latest/userguide/getting-started-console.html](https://docs.aws.amazon.com/eks/latest/userguide/getting-started-console.html)
  * **Microsoft Azure**: [https://www.youtube.com/watch?v=OP4L0es8WNo](https://www.youtube.com/watch?v=OP4L0es8WNo)
  
Installing **kubectl** depends on your operating system. Refer to the Kubernetes docs for more details:

  * **Linux**: [https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
  * **Windows**: [https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/)
  * **MacOs**: [https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/](https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/)

You will also need to configure **kubectl** to connect to your cluster. Please refer to your provider for more details. For cloud providers, the following resources might be used:

  * **Google Cloud Platform**:  [https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl](https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl)
  * **Amazon AWS**: [https://docs.aws.amazon.com/eks/latest/userguide/getting-started-console.html](https://docs.aws.amazon.com/eks/latest/userguide/getting-started-console.html) section **Configure your computer to communicate with your cluster**
  * **Microsoft Azure**: [https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough-portal](https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough-portal#connect-to-the-cluster) section **Connect to the cluster**
  
Now, you are ready to deploy RNAdetector on a Kubernetes cluster. The following procedure will provide a provider-agnostic example.