# Kubernetes Day 1 Notes

## 1. What Kubernetes does

Kubernetes manages containerised applications. I tell Kubernetes what I
want running, and it works to keep the actual state close to that
desired state. It can create Pods, replace failed Pods, manage
deployments, and provide networking between applications.

A **Pod** is the smallest deployable unit in Kubernetes. It usually
contains one application container, but it can contain more than one
closely related container. A Pod is not a server or a Kubernetes
Service.

## 2. The five essential `kubectl` commands

`kubectl` is the command-line tool used to communicate with the
Kubernetes API.

  -----------------------------------------------------------------------
  Command                             What I use it for
  ----------------------------------- -----------------------------------
  `kubectl get`                       Lists resources and shows their
                                      current status.

  `kubectl describe`                  Shows detailed information about a
                                      resource, including recent Events.
                                      This is one of my first commands
                                      when something is wrong.

  `kubectl logs`                      Reads the container's standard
                                      output and error (stdout/stderr).
                                      Useful for checking application
                                      messages and errors.

  `kubectl exec`                      Runs a command inside a container
                                      or opens an interactive shell.

  `kubectl delete`                    Deletes a Kubernetes resource.
  -----------------------------------------------------------------------

Useful examples:

``` bash
kubectl get pods
kubectl get pods -o wide
kubectl describe pod web
kubectl logs web
kubectl exec -it web -- bash
kubectl delete pod web
```

`kubectl get pods -o wide` also shows details such as the Pod IP and the
node where the Pod is running.

## 3. Control-plane components

The **control plane** makes cluster-wide decisions and keeps the cluster
in the desired state.

-   **kube-apiserver:** The front door to Kubernetes. `kubectl` sends
    requests to the API server, and the other control-plane components
    communicate through the Kubernetes API.
-   **etcd:** The key-value database that stores the cluster's
    configuration and state.
-   **kube-scheduler:** Chooses a suitable worker node for a newly
    created Pod that has not yet been assigned to a node.
-   **kube-controller-manager:** Runs controllers that continually
    compare the actual state with the desired state and take action when
    they differ. For example, a controller can create a replacement Pod
    when a managed Pod is missing.
-   **cloud-controller-manager (when used):** Connects Kubernetes with
    the cloud provider for cloud-specific functions, such as load
    balancers and node information.

Worker nodes run application Pods. Their main Kubernetes components
include the **kubelet**, which makes sure the Pods assigned to the node
are running, and a container runtime, which runs the containers.

## 4. Run a Pod imperatively

First I can create a Pod directly from the command line:

``` bash
kubectl run web --image=nginx:1.27 --port=80
```

Check where it is running and its IP:

``` bash
kubectl get pods -o wide
```

Inspect its configuration, status, and Events:

``` bash
kubectl describe pod web
```

Read the container logs:

``` bash
kubectl logs web
```

Open a shell inside the container:

``` bash
kubectl exec -it web -- bash
```

Inside the container, try:

``` bash
cat /etc/os-release
curl localhost
exit
```

Forward port 8080 on my machine to port 80 in the Pod:

``` bash
kubectl port-forward pod/web 8080:80
```

While port-forward is running, open `http://localhost:8080` in a
browser. Stop port-forward with `Ctrl+C`.

## 5. Create the same Pod using YAML

Imperative commands are useful for quick tests. For repeatable work, I
should keep the configuration in a YAML file.

Generate a YAML starting point:

``` bash
mkdir -p k8s
kubectl run web --image=nginx:1.27 --port=80 --dry-run=client -o yaml > k8s/pod-web.yaml
```

The `--dry-run=client` option prints the resource definition without
creating the Pod.

The file should look like this:

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  containers:
    - name: web
      image: nginx:1.27
      ports:
        - containerPort: 80
```

If the imperative Pod already exists, delete it before creating the
YAML-managed version:

``` bash
kubectl delete pod web
kubectl apply -f k8s/pod-web.yaml
```

Inspect the full live object:

``` bash
kubectl get pod web -o yaml | less
```

`kubectl apply -f` creates or updates the resource described in the
file.

## 6. Labels, namespaces, and watching Pods

A **label** is a key-value tag attached to a resource. Labels help me
select related resources:

``` bash
kubectl get pods -l app=web
```

A **namespace** separates resources into logical groups inside the same
cluster.

List Pods in every namespace:

``` bash
kubectl get pods -A
```

Create a namespace and run a test Pod in it:

``` bash
kubectl create namespace lab
kubectl run box -n lab --image=busybox:1.36 -- sleep 3600
```

Watch the Pod status update:

``` bash
kubectl get pods -n lab -w
```

Stop watching with `Ctrl+C`. The `-n lab` option tells `kubectl` to work
in the `lab` namespace.

## 7. Cause and investigate `ImagePullBackOff`

I can deliberately request an image tag that does not exist:

``` bash
kubectl run broken --image=nginx:doesnotexist
```

Check the Pod:

``` bash
kubectl get pods
```

The status may first show `ErrImagePull`, then change to
`ImagePullBackOff`.

-   **ErrImagePull** means Kubernetes tried to pull the container image
    but could not.
-   **ImagePullBackOff** means the pull failed, and Kubernetes is
    waiting before trying again. The delay is backed off between
    attempts.

The problem in this example is the invalid image tag:
`nginx:doesnotexist` cannot be found in the image registry.

To investigate, describe the Pod:

``` bash
kubectl describe pod broken
```

Look at the **Events** section near the bottom. It gives clues about why
the image could not be pulled, such as a missing image tag,
authentication failure, or registry/network issue. In this exercise, the
event should indicate that the requested image or manifest could not be
found.

This is an important troubleshooting habit:

1.  Run `kubectl get` to see the status.
2.  Run `kubectl describe` to inspect details and Events.
3.  Check `kubectl logs` if the container has started and produced logs.

For an image-pull failure, the container usually has not started, so
there may be no application logs to read. `describe` and its Events are
more useful.

Delete the intentionally broken Pod when finished:

``` bash
kubectl delete pod broken
```

## 8. Clean up

Remove the test Pod and namespace:

``` bash
kubectl delete pod web
kubectl delete namespace lab
```

Deleting the `lab` namespace also deletes resources inside that
namespace, including the `box` Pod.

## 9. Day 1 takeaways

-   `kubectl` is my command-line interface to the Kubernetes API.
-   `get` shows resource status; `describe` provides details and Events.
-   `logs` reads container output; `exec` runs commands inside a
    container.
-   `delete` removes resources.
-   The control plane stores cluster state, schedules Pods, and runs
    controllers to maintain the desired state.
-   A Pod is a Kubernetes workload unit, usually containing one
    container.
-   YAML lets me define resources in files and apply them consistently.
-   Labels select resources; namespaces organise resources.
-   `ImagePullBackOff` means Kubernetes cannot currently pull the
    requested image. I should check the image name/tag and inspect the
    Pod's Events with `kubectl describe`.
