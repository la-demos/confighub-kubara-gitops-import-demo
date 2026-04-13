

## 1. Create a Local Cluster

```bash
gitops-import/bin/create-cluster
```
Creates a Kind (Kubernetes in Docker) cluster named gitops-import. The kubeconfig is saved to var/gitops-import.kubeconfig — isolated from your global ~/.kube/config.

## 2. Install ArgoCD

```bash
gitops-import/bin/install-argocd
```

This installs ArgoCD into the cluster and configures it for local access:

- Installs ArgoCD from the official stable manifests
- Exposes the ArgoCD UI at http://localhost:9080 (no port-forward needed)
- Pre-provisions a confighub-worker service account in ArgoCD with read-only access to applications — this is the account ConfigHub uses to query ArgoCD

The admin password is printed at the end and saved to var/argocd-admin-password.txt.


## 3. Set Up Applications

```bash
kubectl apply -f applicationsets/
```

## 4. Set Labels on Argo CD to deploy 2 example applications

```bash
kubectl apply -f argocd/controlplane.yaml
```


Check in the Argo CD UI the applications are running over port-forwarding:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

![Argo CD UI showing 2 applications deployed](./images/argocd-apps.png)



## 5. Install the ConfigHub Worker

```bash
CUB_SPACE=<your-space> gitops-import/bin/install-worker
```

This is the bridge between ArgoCD and ConfigHub. The script:

- Creates a ConfigHub space (if it doesn't exist) and registers a worker in it
- Generates a non-expiring API token for the confighub-worker ArgoCD account
- Deploys the worker as a Kubernetes Deployment in the confighub namespace, configured with two capabilities:
  - kubernetes — can read cluster resources
  - argocdrenderer — can query ArgoCD and render application configs
- The worker talks to ArgoCD via internal cluster DNS (argocd-server.argocd.svc.cluster.local) and calls back to ConfigHub

## 6. Importing into ConfigHub

### 6.1 Importing via UI

Once the worker is running, you can import these applications into ConfigHub through the UI.
I followed the guide from the [docs](https://docs.confighub.com/get-started/examples/gitops-import/).

After importing, you should see something similar:

![ConfigHub UI showing the imported applications](./images/confighub-ui.png)

Now it gets interesting: what is the source of truth?

The applications are created from ApplicationSets and managed by Argo CD.
This means:

- If you remove a label, Argo CD will delete the application (due to the finalizer).
- If you change resources, Argo CD will sync them (self-healing is enabled).

So what is the idea here?

For applications created by ApplicationSets, should we:

- disable finalizers, since they are now managed by the worker via DRY?
- disable self-healing, since they are now managed by the worker via DRY?



If we look at the deployed applications themselves, they are still managed by Argo CD, including annotations:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  annotations:
    argocd.argoproj.io/manifest-generate-paths: .;..
  creationTimestamp: "2026-04-13T21:38:01Z"
  finalizers:
  - resources-finalizer.argocd.argoproj.io
  generation: 55
  name: controlplane-cert-manager
...
```

In the ConfigHub UI, it shows that the application (DRY) is ready and synced by the worker (if I understand correctly):

![ConfigHub UI showing the application is synced](./images/confighub-ui-synced.png)

Now, if I remove the label from the cluster:

![Removing the label from the cluster](./images/remove-label.png)

Argo CD deletes the application because of the finalizer:

![Application is deleted after removing the label](./images/app-deleted.png)

But ConfigHub still shows the application as synced, even though it no longer exists:

![ConfigHub UI showing the application is synced, but it not exists anymore](./images/confighub-ui-synced-but-not-exists.png)

If I try to sync, I get this error:

```bash
Apply
Automated
Application argocd/controlplane-external-secrets not found in cluster (IsAuthoritative=false requires the Application to already exist)
```


I don’t understand how the handover from Argo CD-managed applications to the ConfigHub worker is supposed to work.
The worker depends on the Application already existing. If the Application exists, the resources exist as well.

If ConfigHub takes over managing the Application, it becomes harder to keep Git or OCI as the source for updates.


The idea (simplified) could look like this:

![Overview of the handover from Argo CD to ConfigHub](./images/overview.png)

The numbers are not in order, just references.


1. **Application**
   Becomes more like a proxy or reflection for the worker?
   The setup would need changes (remove finalizers, disable self-healing, etc.).
   Argo CD UI would show resources as out-of-sync, which could confuse users.

2. **Worker**
   Uses different provider types to access the authoritative application.
   Responsible for rendering and later re-rendering to stay in sync.
   Creates two resources per application: DRY and WET.
   (Labeling, spaces, etc. are ignored here for simplicity.)

3. **ConfigHub**
   Becomes the main interface (UI, API) for users?

4. **DRY resource**
   Applying it directly does not make much sense.
   It would replace the Argo CD application and break the connection to Git/OCI (from step 1).

5. **WET resource**
   This seems to be the main benefit.
   Should WET resources be applied and kept in sync by the worker?
   Changes would then happen on the WET resource.
   It could act as a generated base unit from the Application, staying backward compatible.
   On top of that, a hardened version could be created (e.g. adding missing securityContext).

6. **Argo CD UI**
   Becomes less relevant.
   RBAC should probably be adjusted so users only have read access,
   and cannot trigger syncs, otherwise Argo CD might override WET resources.



With this setup, the chain could work:

Git / OCI provides updates → Argo CD Application references the new version → ...


### 6.1 Importing via CLI

```bash
cub gitops import --space gitops-kubara-test-2 worker-kubernetes-yaml-cluster worker-argocdrenderer-kubernetes-yaml-cluster
```


Output:

```bash
Discovered 2 GitOps resources, creating renderer units...
Created renderer unit: argocd-controlplane-cert-manager-Application-dry
Created renderer unit: argocd-controlplane-external-secrets-Application-dry
Rendering discovered resources...
Rendering complete. Creating wet units and links...
2026/04/14 01:53:33 INFO invoke get-resources: value body=none for argument body is not in enum values [yaml none json native]
Created wet unit: argocd-controlplane-cert-manager-Application-wet
Created link: argocd-controlplane-cert-manager-Application-wet-to-argocd-controlplane-cert-manager-Application-dry-ls-dbeb7bfa04
2026/04/14 01:53:34 INFO invoke get-resources: value body=none for argument body is not in enum values [yaml none json native]
Created wet unit: argocd-controlplane-external-secrets-Application-wet
Created link: argocd-controlplane-external-secrets-Application-wet-to-argocd-controlplane-external-secrets-Application-dry-ls-4206840702
GitOps import complete
```

