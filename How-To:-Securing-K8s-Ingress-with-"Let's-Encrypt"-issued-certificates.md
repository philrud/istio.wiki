This tutorial demonstrates the use of Istio as a secure Kubernetes Ingress controller with TLS certificates issued by "Let's Encrypt". We will start with a clean Istio installation, create an example service, expose it using the Kubernetes `Ingress` resource and get it secured by instructing `cert-manager` (bundled with Istio) to manage issuance and renewal of TLS certificates that will be further delivered to the Istio IngressGateway and hot-swapped as necessary via the means of SDS (Secrets Discovery Service).

## Installing Istio

First make sure that your platform of choice is properly configured by following the corresponding guide under the [Platform Setup](https://preliminary.istio.io/docs/setup/kubernetes/platform-setup/) section of the official Istio documentation.

We will be using Helm as a preferred method of installing Istio (specifically the `helm template` option). First let's create a namespace for Istio components and label the default namespace to use 'automatic sidecar injection' feature:
```
$ kubectl create namespace istio-system
$ kubectl label namespace default istio-injection=enabled
```

Get the recent build of Istio 1.1 and unpack the archive:
```
$ helm repo add istio.io "https://gcsweb.istio.io/gcs/istio-prerelease/daily-build/release-1.1-latest-daily/charts/"
$ mkdir -p $HOME/istio-fetch
$ helm fetch istio.io/istio-init --untar --untardir $HOME/istio-fetch
$ helm fetch istio.io/istio --untar --untardir $HOME/istio-fetch
```

Render Helm templates with a set of specific options necessary to enable Istio IngressGateway with K8s Ingress support, SDS and `cert-manager`:
```
$ helm template $HOME/istio-fetch/istio \
  --namespace=istio-system \
  --set gateways.enabled=true \
  --set gateways.istio-ingressgateway.enabled=true \
  --set gateways.istio-ingressgateway.sds.enabled=true \
  --set global.k8sIngress.enabled=true \
  --set global.k8sIngress.enableHttps=true \
  --set global.k8sIngress.gatewayName=ingressgateway \
  --set certmanager.enabled=true \
  --set certmanager.email=mailbox@donotuseexample.com \
  > $HOME/istio-fetch/istio.yaml
```

Install Istio CRDs and then apply the resource definitions generated in the previous step:
```
$ helm template $HOME/istio-fetch/istio-init --name istio-init --namespace istio-system | kubectl apply -f -
$ kubectl get crds | grep 'istio.io\|certmanager.k8s.io' | wc -l
-> make sure all 56 CRDs are installed
$ kubectl apply -f $HOME/istio-fetch/istio.yaml
```

## Configuring DNS name and Gateway

Take a note of the external IP address of the `istio-ingressgateway` service:
```
kubectl -n istio-system get service istio-ingressgateway
```
Configure your DNS zone so that the domain you'd like to use for this tutorial is resolving to the external IP address of `istio-ingressgateway` service (that you've captured in the previous step). You will need a real domain name for this tutorial in order to get a TLS certificate issued. Let's store the configured domain name into an environment variable for further use:
```
INGRESS_DOMAIN=mysubdomain.mydomain.edu
```

Our Istio installation contains an automatically generated `Gateway` resource configured to serve the routes defined by the Kubernetes `Ingress` resources. By default it does not use SDS (Secrets Discovery Service), so we need to modify it in order to enable the delivery of the TLS certificates to the `istio-ingressgateway` via SDS:
```
$ kubectl -n istio-system edit gateway
```
...and modify the `tls` section corresponding to the `https-default` port as follows:
```
...
    tls:
      mode: SIMPLE
      privateKey: "use sds"
      serverCertificate: "use sds"
      credentialName: "ingress-cert-staging"
...
```

Now it's time to setup a demo application.

## Setting up a demo application

We will be using a simple `helloworld` application for this tutorial. The following command will spin up the `Deployment` and `Service` for the demo application and expose the service using an `Ingress` resource that will be handled by `istio-ingressgateway` (notice the use of `INGRESS_DOMAIN` variable we defined earlier):

```
$ cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: helloworld
  labels:
    app: helloworld
spec:
  ports:
  - port: 5000
    name: http
  selector:
    app: helloworld
---
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: helloworld
spec:
  template:
    metadata:
      labels:
        app: helloworld
    spec:
      containers:
      - name: helloworld
        image: istio/examples-helloworld-v1
        resources:
          requests:
            cpu: "100m"
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 5000
---
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  annotations:
    kubernetes.io/ingress.class: istio
  name: helloworld-ingress
spec:
  rules:
    - host: "$INGRESS_DOMAIN"
      http:
        paths:
          - path: /hello
            backend:
              serviceName: helloworld
              servicePort: 5000
---
EOF
```

Now we should be able to access our demo application via HTTP:
```
$ curl http://$INGRESS_DOMAIN/hello
Hello version: v1, instance: helloworld-5d498979b6-jp2mf
```
HTTPS access still won't work as we don't have any TLS cerificates. Let's fix that.

## Getting a "Let's Encrypt" certificate issued using the "cert-manager".

At this point our Istio installation should have "cert-manager" up and running with two `ClusterIssuer` resources configured (for production and staging ACME-endpoints provided by "Let's Encrypt"). We will be using staging endpoint for this tutorial (feel free to try swapping `letsencrypt-staging` for `letsencrypt` to get a browser-trusted certificate issued).

In order to have a certificate issued and managed by the "cert-manager" we need to create a `Certificate` resource:
```
$ cat <<EOF | kubectl apply -f -
apiVersion: certmanager.k8s.io/v1alpha1
kind: Certificate
metadata:
  name: ingress-cert-staging
  namespace: istio-system
spec:
  secretName: ingress-cert-staging
  issuerRef:
    name: letsencrypt-staging
    kind: ClusterIssuer
  commonName: $INGRESS_DOMAIN
  dnsNames:
  - $INGRESS_DOMAIN
  acme:
    config:
    - http01:
        ingressClass: istio
      domains:
      - $INGRESS_DOMAIN
---
EOF
```
Notice that the `secretName` matches the `credentialName` attribute value that we previously used while configuring the `Gateway` resource. The `Certificate` resource will be processed by the "cert-manager" and a new certificate will eventually be issued. Consult the status of the `Certificate` resource to check the progress:

```
$ kubectl -n istio-system describe certificate ingress-cert-staging
-> status should eventually flip to 'Certificate issued successfully'
```

At this point the service should become available over HTTPS as well:
```
$ curl --insecure http://$INGRESS_DOMAIN/hello
Hello version: v1, instance: helloworld-5d498979b6-jp2mf
```

Note that we have to use `--insecure` flag as certificates issued by the "staging" ACME-endpoints aren't trusted.