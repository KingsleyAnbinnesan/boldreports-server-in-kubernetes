# Deploy Bold Reports single-container on AKS

These manifests run the supplied single-container image on AKS. An existing Azure Files share provides shared SMB storage. Choose either the NGINX ingress or the Traefik ingress, not both. Both terminate TLS and send HTTP to the application. The Traefik route listens only on HTTPS; configure HTTP-to-HTTPS redirection on the Traefik entry point if needed.

## Prerequisites

- An AKS cluster with the Azure Files CSI driver enabled, Linux nodes with SMB connectivity to the storage account, and enough capacity for each pod's resource requests. The share must exist and allow access from the nodes.
- A working metrics server for the horizontal pod autoscaler (HPA). The example starts with one replica and scales to three at 80% CPU utilization. Adjust the limits for the cluster and workload. Ensure the cluster can add nodes if needed.
- An installed Kubernetes ingress-nginx controller with ingress class `nginx`, or Traefik with its CRDs and a `websecure` entry point. The NGINX annotations target ingress-nginx, not other NGINX controllers. Point the application's DNS record to the selected controller's external address. The manifests do not install a controller.
- An accessible database for application setup. This repository lists Microsoft SQL Server 2012 or later, PostgreSQL, and MySQL as supported databases. Confirm database and version support for the selected single-container image, and provide network access and setup credentials through your approved secret-management process.
- A TLS certificate covering the application host and a Kubernetes TLS secret named `boldreports-single-tls` in `bold-services`. Create this secret through your approved secret-management process.
- Registry access to the specified image. If it is private, create an image pull secret in `bold-services` through your approved secret-management process and add `imagePullSecrets` to the pod spec.
- An Azure storage account name and key for the existing share. The CSI driver reads these from a Kubernetes secret, not from the Azure Files share.

## Configure and deploy

1. Create the namespace from `namespace.yaml` and create the TLS secret in that namespace.
2. Create the Azure Files secret in `bold-services`. Copy `azurefile-secret.example.yaml` to a private location outside version control. Replace `REPLACE_WITH_BASE64_STORAGE_ACCOUNT_NAME` and `REPLACE_WITH_BASE64_STORAGE_ACCOUNT_KEY` with the base64-encoded account name and account key, respectively, without line breaks. Apply the copy to the cluster as a Kubernetes Secret, then securely remove the copy. Do not commit or share it. Base64 is encoding, not encryption; restrict access to the secret and use encryption at rest for Kubernetes secrets. The CSI driver expects the exact key names shown in the example.
3. In `storage.yaml`, replace `REPLACE_WITH_STORAGE_ACCOUNT_NAME` and `REPLACE_WITH_FILE_SHARE_NAME` with the account and existing share names in plain text, not base64. The account must match the Azure Files secret. Replace `REPLACE_WITH_UNIQUE_VOLUME_HANDLE` with an identifier unique to this volume in the cluster, such as the account and share names joined with an underscore. The capacity is Kubernetes binding metadata for this existing share; it does not change the Azure Files quota. Set the share quota separately and adjust both capacity values if needed. The retain policy leaves the share in place when the claim is removed.
4. In `deployment.yaml`, set `APP_BASE_URL` to the external HTTPS URL. The resource requests and limits match the supplied deployment. Adjust the image and optional libraries if required.
5. In the chosen ingress file, replace `reports.example.com` with the same host as `APP_BASE_URL`. Change the TLS secret name or ingress class if your installation uses different names. For Traefik, adjust the entry point if necessary. NGINX uses cookie affinity and a 200 MB upload limit; Traefik uses a secure sticky cookie.
6. Apply `storage.yaml`, `deployment.yaml`, `service.yaml`, `hpa.yaml`, and the ingress file for the chosen controller. Wait for the claim to bind and the deployment to become ready. Check the ingress address, certificate, application setup, and HPA metrics before sending traffic.

## Security and validation

The application uses the same shared `/application/app_data` directory on every replica. Azure Files mounts use `0777` modes in this example because the image's runtime user and groups are not specified. This permits all local users with access to the mount to read and write application data. Before production, identify the image's required UID and GID, set the CSI mount ownership and the most restrictive compatible directory and file modes, and test access across replicas. Restrict access to the storage account and Kubernetes secrets.

The ingress controllers terminate TLS; traffic from the controller to the application uses HTTP. Restrict direct access to the service using cluster network policies appropriate to your controller and network plugin. If your security policy requires encryption in transit inside the cluster, configure a supported encrypted backend or service mesh and validate it before production. The example does not provide in-cluster encryption or a network policy.

The service account token is not mounted by default. Restore token mounting only if this image requires Kubernetes API access, and grant only the permissions it needs.

The HPA can run up to three replicas, as requested. Validate concurrent initialization, scheduled jobs, upgrades, and multi-replica operation with the selected image before production. Test Azure Files mounting, ingress TLS, uploads and long-running reports for the chosen controller. The NGINX example uses 300-second proxy timeouts; Traefik timeouts depend on its controller configuration. The readiness and liveness probes use `/`, as in the supplied EKS deployment; verify that this path behaves correctly for your image and startup time.
