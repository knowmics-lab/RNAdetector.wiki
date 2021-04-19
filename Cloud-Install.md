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

8. To conclude the server setup, you can follow the procedure detailed in the section **Setting up RNAdetector server** at the bottom of this page.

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
  
Now, you are ready to deploy RNAdetector on a Kubernetes cluster. The following procedure will give a provider-agnostic example.

1. Download and extract the content of the RNAdetector repository from the following URL: **https://github.com/alessandrolaferlita/RNAdetector/archive/refs/heads/master.zip**
```console
$ wget https://github.com/alessandrolaferlita/RNAdetector/archive/refs/heads/master.zip && unzip master.zip
```

2. If you wish to perform a single instance deployment, enter the **RNAdetector-master/cloud/kubernetes/single-instance/** directory. For a scalable instance deployment, please use the **RNAdetector-master/cloud/kubernetes/scalable-instance/**. The rest of this guide will use the *scalable instance* example.

```console
$ cd RNAdetector-master/cloud/kubernetes/scalable-instance/
```

3. Test the connection with the Kubernetes cluster with the `kubectl get svc` command

<p align="center"><img src="screen/deployment/kubernetes/kubectl-get-svc.png" alt="docker run --rm hello-world" width="500"></p>

4. Now you can store the RNAdetector key and password in the secret store of the kubernetes cluster with:

```console
$ kubectl create secret generic rnadetector --from-literal=mysql_password="[MYSQL_PASSWORD]"--from-literal=rnadetector_key="[APP_KEY]"
```

The `APP_KEY` variable is fundamental for the session encryption. A random value can be generated at the following link [https://rnadetector.atlas.dmi.unict.it/key-generate.php](https://rnadetector.atlas.dmi.unict.it/key-generate.php). The `DB_PASSWORD` variable is the password used for the internal database. A strong and complicated password is the best choice for security and privacy.

5. After storing the secrets, you can deploy the internal database with:
```console
$ kubectl apply -f 01-mysql-volume.yml && kubectl create -f 02-mysql-container.yml && kubectl create -f 03-mysql-service.yml 
```
You can verify that the server is running by using the `kubectl get pods` command.
If the pod is being created you will see an output similar to this:
```console
$ kubectl get pods
NAME                    READY   STATUS              RESTARTS   AGE
mysql-b69697994-w8jhc   0/1     ContainerCreating   0          20s
```
When the pod has been created the output will be the following:
```console
$ kubectl get pods
NAME                    READY   STATUS    RESTARTS   AGE
mysql-b69697994-w8jhc   1/1     Running   0          28s
```

7. As soon as the mysql pod is running, you can create the RNAdetector instance with:
```console
$ kubectl apply -f 04-rnadetector-volume.yml && kubectl create -f 05-rnadetector-container.yml 
```
You can verify that the server is running by using the `kubectl get pods` command.
If the pod is being created you will see an output similar to this:
```console
$ kubectl get pods
NAME                          READY   STATUS              RESTARTS   AGE
mysql-b69697994-w8jhc         1/1     Running             0          14m
rnadetector-cd64b8db7-j4tz4   0/1     ContainerCreating   0          2s
rnadetector-cd64b8db7-pmsr8   0/1     ContainerCreating   0          2s
rnadetector-cd64b8db7-zpd22   0/1     ContainerCreating   0          2s
```
**Please notice that only one rnadetector container will show if you are creating a single instance.**
When the pod has been created the output will be the following:
```console
$ kubectl get pods
NAME                          READY   STATUS              RESTARTS   AGE
mysql-b69697994-w8jhc         1/1     Running             0          16m
rnadetector-cd64b8db7-j4tz4   1/1     Running             0          109s
rnadetector-cd64b8db7-pmsr8   1/1     Running             0          109s
rnadetector-cd64b8db7-zpd22   1/1     Running             0          109s
```

8. When creating a scalable instance, you also need to create a scaler that manages load balancing with:
```console
$ kubectl create -f 06-rnadetector-scaler.yml
```
9. Finally, you can expose the RNAdetector service using:
```console
$ kubectl create -f 07-rnadetector-service.yml
```
To determine the IP address (or URL) to use for connecting to the RNAdetector service you can use the `kubectl get svc` command and look at the "External IP" column corresponding with the **rnadetector** service.
```console
$ kubectl get svc
NAME          TYPE           CLUSTER-IP    EXTERNAL-IP     PORT(S)        AGE
kubernetes    ClusterIP      10.8.0.1      <none>          443/TCP        32m
mysql         ClusterIP      10.8.13.157   <none>          3306/TCP       19m
rnadetector   LoadBalancer   10.8.13.65    35.188.21.199   80:31732/TCP   48s
```
In this example you will be able to connect using the url http://35.188.21.199/

10. To conclude the server setup, you can follow the procedure detailed in the section **Setting up RNAdetector server** at the bottom of this page.

### Setting up RNAdetector server

After the RNAdetector container has been started, a public web server is activated and a default user account is created. Therefore, the first step for setting up the server is creating a new user account and removing the default user.

1. You shoud access the URL of the RNAdetector server
2. Click on the **Login** button at the top-right corner of the web page.

<p align="center"><img src="screen/deployment/ws/ws-login.png" alt="docker run --rm hello-world" width="500"></p>

3. You can enter the control panel using the default credentials. E-mail address: **admin@admin** Password: **password**

4. By clicking on the **Manage users** button on the dashboard you can add or remove users.

<p align="center"><img src="screen/deployment/ws/ws-dashboard.png" alt="docker run --rm hello-world" width="500"></p>

5. Now you can create a new user account with the **New User** button. **The new user must be an administrator with a strong password**.

<p align="center"><img src="screen/deployment/ws/ws-users.png" alt="docker run --rm hello-world" width="500"></p>
<p align="center"><img src="screen/deployment/ws/ws-new-user.png" alt="docker run --rm hello-world" width="500"></p>

6. By clicking on the **Create user** button, a new account will be created and you will be redirected to the users list.

<p align="center"><img src="screen/deployment/ws/ws-users-1.png" alt="docker run --rm hello-world" width="500"></p>

7. You can now click on the **Delete** beside the admin user to remove its user account. As soon as you click the button, you will be disconnected from the dashboard and you will have to use the new user account to login back.

8. The server is now ready!! You can easily create other user account following the procedure detailed in steps 4-7. We suggest to create only one admin account.

### Connecting RNAdetector GUI with your remote server

1. Access the URL of the RNAdetector server and login with your user account

2. Click on the **Reset access token** button to create a new secret access key for the GUI authentication. Copy the value displayed in the green box and store it safely. Anyone with this key will be able to access your account. Please remember that any time you click the **Reset access token** a new key will be generated and all the old ones will not be valid anymore.

<p align="center"><img src="screen/deployment/ws/ws-user-token.png" alt="docker run --rm hello-world" width="500"></p>

3. Download the RNAdetector GUI for your operating system and install the application

4. As soon as the application starts, click on the **Custom Setup** button to start the configuration procedure.

<p align="center"><img src="screen/deployment/rnadetector-01.png" alt="docker run --rm hello-world" width="500"></p>

5. Deactivate the option **Use a local docker installation?** and click on the **Next** button.

<p align="center"><img src="screen/deployment/rnadetector-02.png" alt="docker run --rm hello-world" width="500"></p>

6. In the **Connection parameters** step, fill the **API Hostname** with the IP address or the URL of the RNAdetector server. Furthermore, you should specify the API Port field. If you are using docker please refer to the **deploy.conf** file. For a Kubernetes cluster, if you are using the default values please specify the port 80. Finally, put in the API Key field, the key generated previously. Finally, click on the **Next** button to proceed with the next step.

<p align="center"><img src="screen/deployment/rnadetector-03.png" alt="docker run --rm hello-world" width="500"></p>

7. Now click on the **Install** button to complete the setup process. RNAdetector will check the parameters and reload the interface as soon as the connection is established.

<p align="center"><img src="screen/deployment/rnadetector-04.png" alt="docker run --rm hello-world" width="500"></p>

8. **Congratulations! You are ready to use RNAdetector!**



