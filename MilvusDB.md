Setting up Milvus on Azure is a multi-step process that involves provisioning a Kubernetes cluster and then deploying Milvus using its official Helm chart. This is the recommended approach for production-grade deployments, as it leverages the scalability and reliability of a distributed architecture.

Here is a step-by-step guide to get Milvus up and running on Azure Kubernetes Service (AKS).

### Prerequisites

Before you begin, ensure you have the following installed and configured on your local machine:

  * **Azure CLI**: The command-line interface for managing Azure resources.
  * **Kubectl**: The Kubernetes command-line tool for interacting with your cluster.
  * **Helm**: The package manager for Kubernetes.

You can use the Azure Cloud Shell, which has all these tools pre-installed, to simplify the process.

### Step 1: Provision an Azure Kubernetes Service (AKS) Cluster

1.  **Log in to Azure**: Open a terminal and log in to your Azure account.
    ```bash
    az login
    ```
2.  **Create a Resource Group**: A resource group is a logical container for your Azure resources.
    ```bash
    az group create --name <your-resource-group-name> --location <your-azure-region>
    ```
      * Replace `<your-resource-group-name>` with a name like `milvus-rg`.
      * Replace `<your-azure-region>` with a region close to you, like `eastus` or `westus2`.
3.  **Create an AKS Cluster**: This command provisions the Kubernetes cluster.
    ```bash
    az aks create \
      --resource-group <your-resource-group-name> \
      --name <your-aks-cluster-name> \
      --node-count 3 \
      --node-vm-size Standard_D4s_v3 \
      --generate-ssh-keys
    ```
      * Replace `<your-aks-cluster-name>` with a name for your cluster.
      * `--node-count 3` specifies that you want a cluster with three nodes, which is a good starting point for a distributed Milvus deployment.
      * `--node-vm-size Standard_D4s_v3` specifies a virtual machine size with sufficient memory and CPU. The Milvus documentation recommends a minimum of 16 GB of RAM for production.

### Step 2: Connect to Your AKS Cluster

1.  **Get Credentials**: This command downloads the cluster credentials and configures `kubectl` to connect to your new cluster.
    ```bash
    az aks get-credentials --resource-group <your-resource-group-name> --name <your-aks-cluster-name>
    ```
2.  **Verify the Connection**: Check the status of your cluster to ensure you can connect.
    ```bash
    kubectl get nodes
    ```
    You should see a list of your three nodes with a `Ready` status.

### Step 3: Deploy Milvus with Helm

Milvus provides an official Helm chart that simplifies the deployment of all its components, including its dependencies like Etcd and MinIO (or Pulsar and MinIO/Azure Blob Storage for a distributed cluster).

1.  **Add the Milvus Helm Repository**:

    ```bash
    helm repo add milvus https://zilliztech.github.io/milvus-helm/
    ```

2.  **Update Helm Repositories**:

    ```bash
    helm repo update
    ```

3.  **Install Milvus**: You can choose between a `standalone` (single-node) and a `cluster` (distributed) deployment. For a billion queries and a robust setup, the `cluster` mode is highly recommended.

      * **Milvus Cluster Deployment**: This is the best option for your use case. It deploys all the necessary components for a scalable, distributed setup.
        ```bash
        helm install my-milvus milvus/milvus
        ```
        This command installs Milvus and its dependencies with the default, recommended configuration for a cluster.
      * **Milvus Standalone Deployment**: For a quick, non-production test, you can use the standalone mode.
        ```bash
        helm install my-milvus milvus/milvus --set cluster.enabled=false
        ```

### Step 4: Expose Milvus to the Public Internet (REST API)

By default, the Milvus service is only accessible from within the Kubernetes cluster. To allow your local Streamlit application to connect, you need to expose the `proxy` service.

1.  **Expose the Service**: You can use a Kubernetes `LoadBalancer` to expose the Milvus `proxy`. This will automatically create an Azure Load Balancer with a public IP address.

    ```bash
    helm upgrade my-milvus milvus/milvus --set service.type=LoadBalancer
    ```

      * **Note**: For production, an `Ingress Controller` is a more robust solution that allows you to manage TLS and routing for multiple services on a single public IP.

2.  **Find the Public IP Address**: It can take a few minutes for Azure to provision the Load Balancer and assign an IP address. You can check the status with the following command:

    ```bash
    kubectl get services -w
    ```

    Look for a service with the name `my-milvus-milvus-proxy`. Once the `EXTERNAL-IP` field is no longer `<pending>`, you have your public IP address.

    ```
    NAME                         TYPE           CLUSTER-IP     EXTERNAL-IP    PORT(S)          AGE
    my-milvus-milvus-proxy       LoadBalancer   10.0.123.456   20.123.45.67   19530:32250/TCP  2m
    ```

### Step 5: Connect Your Streamlit App

Now that your Milvus instance is running on Azure and is accessible via a public IP, you can configure your local Streamlit application to connect to it.

1.  **Install the Milvus Python SDK**:

    ```bash
    pip install pymilvus
    ```

2.  **Connect in Your Streamlit Code**: Use the public IP address you found in the previous step and the default Milvus port (19530).

    ```python
    from pymilvus import MilvusClient

    # Replace with the public IP address of your Milvus proxy service
    MILVUS_HOST = "20.123.45.67"
    MILVUS_PORT = 19530

    client = MilvusClient(
        uri=f"http://{MILVUS_HOST}:{MILVUS_PORT}"
    )

    # Now you can use the client to interact with your Milvus database
    # For example:
    # client.create_collection(...)
    # client.insert(...)
    # client.search(...)
    ```

### Important Considerations

  * **Security**: The current setup exposes Milvus to the public internet. For a production application, you should:
      * **Enable TLS/SSL**: Secure the communication by using HTTPS. This can be configured via an Ingress Controller with a TLS certificate.
      * **Implement Authentication**: Configure Milvus to require a username and password for access.
      * **Restrict IP Access**: If your Streamlit application runs from a static IP, you can configure Azure Network Security Groups (NSGs) to only allow traffic from that specific IP address, further securing the deployment.
  * **Scalability**: Milvus's distributed nature allows it to scale horizontally. You can add more nodes to your AKS cluster and increase the replicas of Milvus components to handle higher loads for both data ingestion and vector search.

Running `helm upgrade` with `--set service.type=LoadBalancer` only changes how the Milvus service is exposed, it doesn't enable or manage user authentication. To add a username and password, or change existing ones, you need to enable authentication through the Milvus Helm chart's configuration. This is done by modifying the `values.yaml` file and then running a **`helm upgrade`** command with the new configuration.

-----

### Step-by-Step Instructions

#### 1\. Enable Authentication

First, you need to tell Milvus to enable its authentication feature. You can't do this directly with the `--set` flag for a single value. Instead, you should create a separate `milvus-auth.yaml` file.

  * **Create the `milvus-auth.yaml` file**: This file will contain the configuration to enable security.

    ```yaml
    extraConfigFiles:
      user.yaml: |+
        common:
          security:
            authorizationEnabled: true
    ```

    This tells the Helm chart to inject a configuration into Milvus that turns on authentication.

  * **Upgrade your Helm deployment**: Use the `helm upgrade` command with the `-f` flag to apply this new configuration file.

    ```bash
    helm upgrade my-milvus milvus/milvus --reuse-values -f milvus-auth.yaml
    ```

    The `--reuse-values` flag is crucial as it preserves all your previous configurations (like the `LoadBalancer` service type) while applying the new authentication settings.

After the upgrade is complete, Milvus will restart its components. During this process, it will automatically create a default **`root`** user with the password **`Milvus`**.

-----

#### 2\. Change the Default Credentials

For security, you must immediately change the default `root` password. You can do this using the Milvus REST API. Your local Streamlit app or a command-line tool like `curl` can be used.

**API Endpoint:** `/v2/vectordb/users/update_password`

**Example `curl` command:**
You'll need to authenticate with the default `root:Milvus` credentials. The authorization token is created by base64-encoding `root:Milvus`.

```bash
curl --request POST \
  --url "http://<your-milvus-host>:19530/v2/vectordb/users/update_password" \
  --header 'accept: application/json' \
  --header 'Authorization: Bearer root:Milvus' \
  --header 'content-type: application/json' \
  --data-raw '{
    "userName": "root",
    "oldPassword": "Milvus",
    "newPassword": "your_new_secure_password"
  }'
```

Remember to replace `<your-milvus-host>` with the public IP address of your Milvus proxy service.

-----

#### 3\. Create a New User (Recommended)

It is best practice to create a new, non-root user for your application and then use those credentials.

**API Endpoint:** `/v2/vectordb/users/create`

**Example `curl` command to create a new user:**
You must be authenticated as `root` to create new users.

```bash
curl --request POST \
  --url "http://<your-milvus-host>:19530/v2/vectordb/users/create" \
  --header 'accept: application/json' \
  --header 'Authorization: Bearer root:your_new_secure_password' \
  --header 'content-type: application/json' \
  --data-raw '{
    "userName": "my_app_user",
    "password": "my_app_secure_password"
  }'
```

After creating the user, you can then use `my_app_user` and `my_app_secure_password` to authenticate all future requests from your Streamlit application, allowing you to avoid using the `root` account.