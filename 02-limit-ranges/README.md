# Lab 2 · Give containers sensible defaults and bounds

A preview service accepts contributions from several teams. Some developers omit resource settings. Others request sizes outside the team's policy. First inspect how Kubernetes fills missing values. Then repair a preview Pod with two explicit violations.

## Understand the container policy

Open `02-limit-range.yaml`. Its type is Container, so the settings apply to each container admitted in this namespace. This lab uses one container per Pod, making the applied settings easy to inspect.

| Field | CPU | Memory | Meaning in this lab |
|---|---:|---:|---|
| min | 50m | 32Mi | A container request must meet the floor. |
| defaultRequest | 100m | 64Mi | Request assigned to the blank starter container. |
| default | 250m | 128Mi | Limit assigned to the blank starter container. |
| max | 500m | 256Mi | A container limit must stay within the ceiling. |

For each resource, keep the request at or below the limit. A developer can choose a valid amount different from the default. Creating this policy before the Pods matters because defaulting happens at admission.

## 1. Observe defaults in the stored Pod

Run from this exercise folder. Inspect `03-defaults.yaml` first. Its container specifies a name and an image and omits the resources block.

```bash
kubectl apply -f 01-namespace.yaml
kubectl apply -f 02-limit-range.yaml
kubectl describe limitrange container-policy -n desc-limit-lab
kubectl apply -f 03-defaults.yaml
kubectl get pod defaults-demo -n desc-limit-lab -o jsonpath='{.spec.containers[0].resources}{"\n"}'
```

Compare the live requests and limits with the defaultRequest and default rows. Explain why the API response includes values absent from the submitted YAML.

## 2. Diagnose two violations

Read `04-preview.yaml`. Compare its CPU request to the minimum and its memory limit to the maximum. Check the other two quantities independently before submitting it.

```bash
kubectl apply -f 04-preview.yaml
kubectl get pods -n desc-limit-lab
```

Expect an admission error and no preview Pod. Record the error. Identify both offending quantities from the manifests even if your cluster reports only one in the response.

## 3. Make the smallest changes

Raise the CPU request to the minimum and lower the memory limit to the maximum. Preserve the explicit memory request and CPU limit. Edit only `04-preview.yaml` and retry.

```bash
kubectl apply -f 04-preview.yaml
kubectl wait -n desc-limit-lab --for=condition=Ready pod/preview --timeout=120s
kubectl get pod preview -n desc-limit-lab -o jsonpath='{.spec.containers[0].resources}{"\n"}'
```

**Success check.** The preview Pod requests 50m CPU and 64Mi memory. Its limits are 250m CPU and 256Mi memory. Compare both Pods: why does preview keep a 256Mi memory limit while defaults-demo received 128Mi?

**Submit** both stored resource blocks, the original denial, the corrected manifest and your explanation. Compare your edit with `solution/04-preview.yaml` after testing.

## Cleanup

```bash
kubectl delete -f 01-namespace.yaml
```

[Return to the resource management guide](../README.md)
