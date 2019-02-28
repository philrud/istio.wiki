This tutorial demonstrates the use of Istio as a secure Kubernetes Ingress controller with TLS certificates issued by "Let's Encrypt". We will start with a clean Istio installation, create an example service, expose it using the K8s Ingress and get it secured by configuring 'cert-manager' (bundled with Istio) to manage issuance and renewal of TLS certificates that will be delivered to the Istio Gateway and hot-swapped as necessary via the means of SDS (Secrets Discovery Service).

First make sure that your platform of choice is properly configured by following the corresponding guide under the https://preliminary.istio.io/docs/setup/kubernetes/platform-setup/ section of the official Istio documentation.

We will be using as a preferred method of installing Istio (specifically the `helm template` option). First let's create a namespace for Istio components and label the default namespace to use 'automatic sidecar injection' feature:
```
kubectl create namespace istio-system
kubectl label namespace default istio-injection=enabled
```

Get the recent build of Istio 1.1 and unpack the archive:
```
curl https://storage.googleapis.com/istio-prerelease/daily-build/release-1.1-20190227-09-16/istio-release-1.1-20190227-09-16-linux.tar.gz -o istio.tgz
tar xzvf istio.tgz
cd istio-release-1.1-20190227-09-16
```

Render Helm templates with a set of specific options necessary to enable K8s Ingress support, SDS and cert-manager:
```
helm template install/kubernetes/helm/istio \
  --namespace=istio-system \
  --set gateways.enabled=true \
  --set gateways.istio-ingressgateway.enabled=true \
  --set gateways.istio-ingressgateway.sds.enabled=true \
  --set global.k8sIngress.enabled=true \
  --set global.k8sIngress.enableHttps=true \
  --set global.k8sIngress.gatewayName=ingressgateway \
  --set certmanager.enabled=true \
  --set certmanager.email=philrud@google.com \
  > ../istio.yaml
```


