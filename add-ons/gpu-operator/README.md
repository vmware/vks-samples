# GPU Operator add-on with DRA on VKS: demo

Install the GPU Operator add-on from VCF Automation, let the DRA driver publish the GPUs to Kubernetes, then run a vLLM model that gets its GPU through a ResourceClaim and answers questions in a chat app.

**Status of what's here.** This is a demo, not product documentation. It was tested on a VKS workload cluster running Kubernetes 1.37 with NVIDIA T4 vGPU workers (profile `grid_t4-4q`, 4 GB each).

**Public references**
- [VKS add-ons release notes, v3.8.0+20261118](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/release-notes/vks-addons-release-notes.html#GUID-114c2488-eccc-45c0-9289-5d2f28dab1d8-en_vks-add-ons-v3-8-0-20261118):
  lists the GPU Operator add-on (`26.3.3+vmware.1-vks.1`, "Ecosystem" support tier: Broadcom supports packaging, install
  and upgrade; runtime issues go to the upstream project). The notes do not cover DRA, vGPU, supported worker OS or
  prerequisites, so those details here come from our own testing.
- [Upstream NVIDIA GPU Operator documentation](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.3/index.html)

## What the demo shows, and what it doesn't

- **Shows:** the GPU Operator add-on sets up the NVIDIA software stack on the GPU nodes; the DRA driver publishes each GPU as a `ResourceSlice`; a pod asks for a GPU with a `ResourceClaim` and DRA allocates one; each new replica gets its own claim and its own GPU.
- **Doesn't show:** carving a GPU into smaller pieces. With vGPU, ESX fixes the size through the profile in the VM class, and DRA allocates the vGPU the node already has. 

## Files

| File | Purpose |
|---|---|
| `10-gpu-operator-add-on-overlay.yaml` | Add-on values: vGPU guest driver, DRA driver on, device plugin off |
| `20-gpu-claim.yaml` | `ResourceClaimTemplate`: one GPU from `gpu.nvidia.com` |
| `30-vllm.yaml` | vLLM serving an AI model, GPU from the claim; init container fetches the model |
| `40-chat.yaml` | Open WebUI chat front end on a LoadBalancer IP |

## Requirements

- A VKS cluster with **Ubuntu 22.04 or 24.04** workers (the driver container builds against the guest kernel) and a
  Kubernetes release that serves `resource.k8s.io/v1`. Check: `kubectl api-resources --api-group=resource.k8s.io`.
- GPU workers from a VM class with an NVIDIA GPU: a vGPU profile (this repo) or passthrough.
- **A big containerd disk on the GPU workers.** The default worker disk is small. The driver, operator and vLLM images
  plus the model fill it. So, add a node pool volume mounted at
  `/var/lib/containerd` of 100 GiB or more when you create the cluster.
- **For vGPU only (bring your own):** the NVIDIA vGPU guest driver image, whose version matches your ESX host driver
  branch; an NVIDIA License System (NLS) license server and a client configuration token generated from it; and registry
  credentials (for example an NGC API key). These are proprietary and not included in the add-on. See "vGPU licensing"
  below for how to get the token.
- Pods that can reach `auth.docker.io` and `registry-1.docker.io` (the init container downloads the model from Docker
  Hub). Test it below.
- One free GPU per vLLM replica. Scale-out beyond your number of GPUs leaves the extra replicas `Pending`.

## Before you install

Run these against the **workload cluster**. The add-on creates its own resources, but the driver needs the secrets
below to exist in its namespace first, and the namespaces need relaxed pod security because the driver and toolkit
need host access.

```sh
export KUBECONFIG=<workload cluster kubeconfig>

kubectl create namespace vmware-vks-gpu-operator    # the add-on's default namespace
kubectl create namespace aiml                       # where the demo workloads run

for ns in vmware-vks-gpu-operator aiml; do
  kubectl label namespace $ns \
    pod-security.kubernetes.io/enforce=privileged \
    pod-security.kubernetes.io/audit=privileged \
    pod-security.kubernetes.io/warn=privileged
done
```

### vGPU licensing and the driver pull secret (skip both for passthrough)

A vGPU needs a license from an NVIDIA License System (NLS) server. The driver reads two files from the `licensing-config` secret, and you provide both:

1. **`client_configuration_token.tok`: your NLS client configuration token.** This repo does not include one. It is
   generated for your own license server and is a credential for your licenses. Create it on the NVIDIA Licensing Portal
   (cloud license service) or in the web UI of your delegated license service (DLS) appliance. NVIDIA describes the steps
   under "Generating a Client Configuration Token" in the
   [NVIDIA License System User Guide](https://docs.nvidia.com/license-system/latest/). The download is named like
   `client_configuration_token_<timestamp>.tok`. Copy it to the directory where you run the commands below and rename
   it to `client_configuration_token.tok`, because the file name becomes the key in the secret. The worker nodes must
   be able to reach the license server (NVIDIA lists ports 443 and 80).
2. **`gridd.conf`: one line that sets the license type (`FeatureType`).** NVIDIA documents `1` for vGPU, where the driver
   picks the license type from the vGPU profile, and lists `4` as NVIDIA vGPU for Compute. The lab used `4`. Use the
   value that matches the license edition you own. See
   [Configuring a Licensed Client](https://docs.nvidia.com/vgpu/latest/grid-licensing-user-guide/configuring-nls-licensed-client.html).

```sh
# 1. the token: put your downloaded file here, renamed
ls client_configuration_token.tok

# 2. gridd.conf: set FeatureType for your license edition (4 = vGPU for Compute, what the lab used)
printf 'FeatureType=4\n' > gridd.conf

kubectl create secret generic licensing-config -n vmware-vks-gpu-operator \
  --from-file=gridd.conf=./gridd.conf \
  --from-file=client_configuration_token.tok=./client_configuration_token.tok
```

The driver image comes from a registry that needs credentials, so create a pull secret named `ngc-secret`. For the
NVIDIA NGC catalog (`nvcr.io`) the user name is the literal text `$oauthtoken` and the password is an NGC API key from
an account that is entitled to download the vGPU software. For your own registry, such as Harbor, use its address and
credentials, and set `driver.repository` in the overlay to match.

```sh
export NGC_API_KEY=<your NGC API key>

kubectl create secret docker-registry ngc-secret -n vmware-vks-gpu-operator \
  --docker-server=nvcr.io --docker-username='$oauthtoken' --docker-password="$NGC_API_KEY"
```

Check that pods can reach Docker Hub's registry API:

```sh
kubectl run nettest -n aiml --rm -it --restart=Never --image=curlimages/curl -- \
  curl -sI -m 10 https://registry-1.docker.io/v2/
# HTTP/2 401 with a www-authenticate header means it is reachable
```

## Install the add-on

1. Edit `10-gpu-operator-add-on-overlay.yaml`: set `driver.repository`, `image` and `version` to your vGPU guest
   driver. The version must match your ESX host driver branch.
2. In the VCF Automation Cluster Management UI, open the cluster and add the **GPU Operator** add-on. Paste the contents of the file in the overlay YAML section. 

## Verify the install

All of these should look healthy before you continue:

```sh
kubectl get ns vmware-vks-gpu-operator                       # exists
kubectl get pods -n vmware-vks-gpu-operator                  # all Running or Completed
kubectl get clusterpolicy                                    # STATUS: ready
kubectl get nodes -l nvidia.com/vgpu.present=true            # your GPU workers (vGPU label)
kubectl get deviceclass gpu.nvidia.com
kubectl get resourceslices                                   # one per GPU node, driver gpu.nvidia.com
kubectl get resourceslices -o yaml                           # the devices, their attributes and memory
```

A missing namespace or an empty `ResourceSlice` list means the add-on isn't installed or ready yet, not that something
is half working. An empty `kubectl get pods` is not a pass.

## Run the demo

```sh
kubectl apply -f 20-gpu-claim.yaml
kubectl apply -f 30-vllm.yaml
kubectl get pods -n aiml -w        # Init (model download), then Running 1/1
kubectl logs -n aiml deploy/vllm -f   # wait for "Application startup complete"

kubectl get resourceclaims -n aiml                              # STATE: allocated,reserved
kubectl describe resourceclaim -n aiml | grep -A8 Allocation    # which GPU, on which node
kubectl exec -n aiml deploy/vllm -c vllm -- nvidia-smi          # the GPU inside the pod

kubectl apply -f 40-chat.yaml
kubectl get svc chat -n aiml       # open the EXTERNAL-IP in a browser

# optional: scale out, each replica gets its own claim and GPU (needs a free GPU per replica)
kubectl scale deployment vllm -n aiml --replicas=2
kubectl get resourceclaims -n aiml
kubectl get pods -n aiml -o wide
```



## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Driver pods restart, `ClusterPolicy` stays `none` or not ready | See the driver logs (`kubectl logs -n vmware-vks-gpu-operator <driver pod> --previous`). Usual causes: standard driver on a vGPU device (`PCI ID ... not supported`), wrong vGPU image or version, or NLS licensing failure. |
| `nvidia-smi` shows an unlicensed or throttled vGPU | NLS token or `gridd.conf` is wrong, or the NLS server isn't reachable from the workers. |
| Pods `Evicted` or `ContainerStatusUnknown`, node `DiskPressure` | Worker disk too small. Add the `/var/lib/containerd` volume (see Requirements). |
| Claim `pending`, no `ResourceSlice` | The DRA kubelet plugin isn't running. `kubectl get pods -n vmware-vks-gpu-operator`, and check the `draDriver` section of the values. |
| Claim `pending`, `ResourceSlice`s exist | No free device: each GPU can back one claim. Also check node taints (for example disk pressure). |
| Init container `fetch-model` fails | Pods can't reach Docker Hub's registry API. See the connectivity test, or build the model into your own image. |
| `VLLM_PORT ... appears to be a URI` | Service-link env vars. Keep `enableServiceLinks: false`. |
| `'int' object has no attribute 'isdigit'` (FlashInfer) | Turing GPU. Keep `VLLM_USE_FLASHINFER_SAMPLER=0`. |
| `CUDA out of memory ... warming up sampler` | Lower `--max-num-seqs` and `--gpu-memory-utilization`, or use a bigger vGPU profile. |
| `CUDA driver error: operation not supported` | `expandable_segments` is set. Remove `PYTORCH_CUDA_ALLOC_CONF`. |
| Chat error `"auto" tool choice requires --enable-auto-tool-choice` | Keep the two tool flags in `30-vllm.yaml`. |
| Chat error: request has thousands of input tokens, limit 2048 | Open WebUI is adding tool or feature definitions to the prompt. Turn off tools, web search, code interpreter and similar features for the chat (and in the admin settings), or raise `--max-model-len` if the GPU has the memory. |

## Clean up

```sh
kubectl delete namespace aiml
```

Uninstall the GPU Operator add-on from VCF Automation. Delete `vmware-vks-gpu-operator` only after the add-on is gone.
