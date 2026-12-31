# Deploy Bold Reports single-container on AKS

These manifests run the supplied single-container image on AKS. An existing Azure Files share provides shared SMB storage. Choose either the NGINX ingress or the Traefik ingress, not both. Both terminate TLS and send HTTP to the application. The Traefik route listens only on HTTPS; configure HTTP-to-HTTPS redirection on the Traefik entry point if needed.

## Prerequisites

- An AKS cluster with the Azure Files CSI driver enabled, Linux nodes with SMB connectivity to the storage account, and enough capacity for each pod's resource requests. The share must exist and allow access from the nodes.
- A working metrics server for the horizontal pod autoscaler (HPA). The example starts with one replica and scales to three at 80% CPU utilization. Adjust the limits for the cluster and workload. Ensure the cluster can add nodes if needed.
- An installed NGINX ingress controller with ingress class `nginx`, or Traefik with its CRDs and a `websecure` entry point. Point the application's DNS record to the selected controller's external address. The manifests do not install a controller.
- A TLS certificate covering the application host and a Kubernetes TLS secret named `boldreports-single-tls` in `bold-services`. Create this secret through your approved secret-management process.
- Registry access to the specified image. If it is private, create an image pull secret in `bold-services` through your approved secret-management process and add `imagePullSecrets` to the pod spec.
- A Kubernetes secret named `boldreports-azurefile-secret` in `bold-services`, containing the keys `azurestorageaccountname` and `azurestorageaccountkey`. Create it through your approved secret-management process; do not put its values in these manifests.

## Configure and deploy

1. Create the namespace from `namespace.yaml`, then create the Azure Files and TLS secrets in that namespace.
2. In `storage.yaml`, replace `REPLACE_WITH_FILE_SHARE_NAME` with the existing Azure Files share name. Replace `REPLACE_WITH_UNIQUE_VOLUME_HANDLE` with an identifier unique to this volume in the cluster. The capacity is Kubernetes binding metadata for this existing share; it does not change the Azure Files quota. Set the share quota separately and adjust both capacity values if needed. The retain policy leaves the share in place when the claim is removed.
3. In `deployment.yaml`, set `APP_BASE_URL` to the external HTTPS URL. The resource requests and limits match the supplied deployment. Adjust the image and optional libraries if required.
4. In the chosen ingress file, replace `reports.example.com` with the same host as `APP_BASE_URL`. Change the TLS secret name or ingress class if your installation uses different names. For Traefik, adjust the entry point if necessary. NGINX uses cookie affinity and a 200 MB upload limit; Traefik uses a secure sticky cookie.
5. Apply `storage.yaml`, `deployment.yaml`, `service.yaml`, `hpa.yaml`, and the ingress file for the chosen controller. Wait for the claim to bind and the deployment to become ready. Check the ingress address, certificate, application setup, and HPA metrics before sending traffic.

The application uses the same shared `/application/app_data` directory on every replica. The image must support concurrent initialization and scheduled jobs across replicas; confirm this for the selected image before production use. Validate multi-replica operation, uploads, report execution, and scheduling against the target AKS cluster. The readiness and liveness probes use `/`, as in the supplied EKS deployment; verify that this path behaves correctly for your image and startup time.
