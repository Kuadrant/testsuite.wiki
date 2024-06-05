Requirements:

| Command | Source |
| ------- | ------ |
| OpenShift client | https://mirror.openshift.com/pub/openshift-v4/clients/ocp/stable/ |
| Kuadrant operator | Available in Openshift OperatorHub |
| Sail operator (3.0-dp1) | Available in Openshift OperatorHub |
| Gateway API CRD | https://github.com/kubernetes-sigs/gateway-api/releases/ |
| testsuite tools | https://github.com/3scale-qe/tools |


## Step 0 Log in to the Openshift cluster and prepare working directory

Use `oc` command to log in to target the Openshift cluster.


## Step 1 Istio deployment: Sail operator

0. Create a new project with the name "istio-system".
```bash
`oc new-project "istio-system"`
```
1. Upload Subscription object which will install Sail operator.
```bash
oc create -n "openshift-operators" -f - <<EOF
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  namespace: istio-system
spec:
  channel: 3.0-dp1
  installPlanApproval: Automatic
  name: sailoperator
  source: community-operators
  sourceNamespace: openshift-marketplace
EOF
```
2. Wait for installation to finish.
```bash
oc wait -n "istio-system" subscriptions/sailoperator --for=jsonpath='{.status.installPlanRef.name}' && ISTIO_PLAN=$(oc get -n "istio-system" subscriptions/sailoperator -o "jsonpath={.status.installPlanRef.name}") && oc wait -n "istio-system" InstallPlan/$ISTIO_PLAN --for=condition=Installed=True
```
3. Create new Istio CR with name "defualt".
```bash
oc create -n "istio-system" -f - <<EOF
apiVersion: operator.istio.io/v1alpha1
kind: Istio
metadata:
  name: default
spec:
  updateStrategy:
    inactiveRevisionDeletionGracePeriodSeconds: 30
    type: InPlace
  namespace: istio-system
  version: v1.21.0
  values:
     pilot:
      autoscaleMin: 2
    global:
      hub: gcr.io/istio-release
EOF
```
6. Wait until Istio CR is healthy.
```bash
oc wait -n "istio-system" istio/default --for=condition=Ready=True
```
7. Install additional CRD for Gateway API objects. For more information visit: https://gateway-api.sigs.k8s.io/guides/#installing-gateway-api
```bash
oc apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.1.0/standard-install.yaml
```

### Enable tracing for Istio

1. Configure tracing for istio/default to use Jager.
```bash
oc patch -n istio-system istio/default --type=merge -p '{"spec": {"values": {"meshConfig":{"defaultConfig":{"tracing":{}},"enableTracing":true},"global":{"proxy":{"logLevel": "info"}}}}}'
oc patch -n istio-system istio/default --type=json -p '[{"op": "add", "path": "/spec/values/meshConfig/extensionProviders/-", "value": {"name": "jaeger-otlp","opentelemetry":{"service":"jaeger-collector.tools.svc.cluster.local","port":4317}}}]'
```
2. Enable tracing.
```bash
oc apply -f - <<EOF
apiVersion: telemetry.istio.io/v1alpha1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  tracing:
  - providers:
    - name: jaeger-otlp
    randomSamplingPercentage: 100
EOF
```

## Step 2 Kuadrant deployment: OperatorGroup and Kuadrant operator

In this step, the Kuadrant operator will be installed.

0. Create a new project for Kuadrant operators called `global-operators`
```bash
oc new-project "global-operators"
```
1. Create the OperatorGroup.
```bash
oc create -n "global-operators" -f - <<EOF
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: global-operators
  namespace: global-operators
spec:
  upgradeStrategy: Default
EOF
```
2. Create a CatalogSource to control deployed Kuadrant version by changing the `image` url. Available tags: https://quay.io/repository/kuadrant/kuadrant-operator-catalog?tab=tags
```bash
oc create -n "openshift-marketplace" -f - <<EOF
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: kuadrant-upstream
spec:
  image: 'quay.io/kuadrant/kuadrant-operator-catalog:latest'
  sourceType: grpc
EOF
```
3. Wait for the CatalogSource to be ready.
```bash
oc wait -n "openshift-marketplace" Catalogsource/kuadrant-upstream --for=jsonpath='{.status.connectionState.lastObservedState}'=READY
```
4. Upload the Subscription object that will install the Kuadrant operator. Choose install channel depending on what version of catalog source you chosen before. `preview` for nightly builds and `stable` for release builds.
```bash
oc create -n "global-operators" -f - <<EOF
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: kuadrant-operator
spec:
  channel: preview
  installPlanApproval: Automatic
  name: kuadrant-operator
  source: kuadrant-upstream
  sourceNamespace: openshift-marketplace
EOF
```
5. Wait for the installation to be complete.
```bash
oc wait -n "global-operators" subscriptions/kuadrant-operator --for=jsonpath='{.status.installPlanRef.name}' && KUADRANT_PLAN=$(oc get -n "global-operators" subscriptions/kuadrant-operator -o "jsonpath={.status.installPlanRef.name}") && oc wait -n "global-operators" InstallPlan/$KUADRANT_PLAN --for=condition=Installed=True --timeout=180s
```
5. Create a new project for Kuadrant CR.
```bash
oc new-project "kuadrant-system"
```
6. Deploy Kuadrant instance.
```bash
oc create -n "kuadrant-system" -f - <<EOF
apiVersion: kuadrant.io/v1beta1
kind: Kuadrant
metadata:
  name: kuadrant-sample
  namespace: kuadrant-system
spec: {}
EOF
```
7. Wait until Kuadrant is ready.
```bash
oc wait -n "kuadrant-system" kuadrant/kuadrant-sample --for=condition=Ready=True
```


## Step 3 Testsuite tools

In this step, the supporting software tools will be installed. 

0. Clone the Github repository and enter the cloned directory.
```bash
git clone https://github.com/3scale-qe/tools /tmp/tools && cd /tmp/tools
```
1. Create a project where tools will be deployed.
```bash
oc new-project "tools"
```
2. Deploy the tools.
```bash
oc apply -k overlays/kuadrant/ --namespace tools
```

> [!IMPORTANT]
> Due to bug https://github.com/3scale-qe/tools/issues/45 additional steps are needed.
>
> In Openshift UI Console go to `tools` project. Create a route to service `keycloak`. Access the newly created url in the route and log in the keycloak UI. (default user/pass is `admin`) Go to Configure / Realm settings and change the option _Require SSL_ to _None_. Finally press button "Save".


## Step 4 Testsuite run

In this step, the Openshift namespaces will hold the object required for testing Kuadrant and run the testuiste.

0. Create default projects where test objects are created.
```bash
oc new-project "kuadrant" && oc new-project "kuadrant2"
```
1. Finally run tests with `make` in the root of testsuite repository.
   - Run `make test` to run all Kuadrant tests.
   - Run `make authorino-standalone` to run Authorino tests without Kuadrant
