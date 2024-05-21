Requirements:

| Command | Source |
| ------- | ------ |
| OpenShift client | https://mirror.openshift.com/pub/openshift-v4/clients/ocp/stable/ |
| Kuadrant operator | Available in Openshift OperatorHub |
| Sail operator (nigthly version 18.1.2024) | Available in Openshift OperatorHub |
| Gateway API CRD | https://github.com/kubernetes-sigs/gateway-api/releases/ |
| testsuite tools | https://github.com/3scale-qe/tools |


## Step 0 Log in to the openshift cluster and prepare working directory

Use `oc` command to log in to target the Openshift cluster.


## Step 1 Istio deployment: Sail operator

Due to a Sail operator being in heavy development with often changing API a specific version of Sail operator must be used (nightly version 18.1.2024). A manual approval strategy is needed to prevent automatic updates.


0. Upload Subscription object which defines the Sail operator with a frozen version.
```bash
oc create -n "openshift-operators" -f - <<EOF
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: sailoperator
spec:
  channel: 3.0-nightly
  installPlanApproval: Manual
  name: sailoperator
  source: community-operators
  sourceNamespace: openshift-marketplace
  startingCSV: sailoperator.v3.0.0-nightly-2024-01-18
EOF
```
1. Wait for the subscription to create InstallPlan.
```bash
oc wait -n "openshift-operators" subscriptions/sailoperator --for=jsonpath='{.status.installPlanRef.name}'
```
2. Save the name of the InstallPlan to bash variable "ISTIO_PLAN".
```bash
ISTIO_PLAN=$(oc get -n "openshift-operators" subscriptions/sailoperator -o "jsonpath={.status.installPlanRef.name}")
```
3. Approve the InstallPlan and install the Sail operator.
```bash
oc patch -n "openshift-operators" --type=json InstallPlan/$ISTIO_PLAN -p '[{"op": "replace", "path": "/spec/approved", "value": true}]'
```
4. Wait for the installation to finish.
```bash
oc wait -n "openshift-operators" InstallPlan/$ISTIO_PLAN --for=condition=Installed=True
```
5. Create a new project with the name "istio-system".
```bash
`oc new-project "istio-system"`
```
6. Create new Istio CR with name "defualt".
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
  version: v1.20.1
  values:
     pilot:
      autoscaleMin: 2
    global:
      hub: gcr.io/istio-release
EOF
```
7. Wait until the "default" istio is healthy.
```bash
oc wait -n "istio-system" istio/default --for=condition=Ready=True
```
8. Install additional CRD for Gateway API objects. For more information visit: https://gateway-api.sigs.k8s.io/guides/#installing-gateway-api
```bash
oc apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.0.0/standard-install.yaml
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

0. Create a new project for OperatorGroup and where all cluster-wide operators should be installed.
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
2. Create a new Kuadrant operator source to control Kuadrant version. You can choose image you want to use by editing following command:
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
3. Wait for the catalog source to be ready.
```bash
oc wait -n "openshift-marketplace" Catalogsource/kuadrant-upstream --for=jsonpath='{.status.connectionState.lastObservedState}'=READY
```
4. Upload the Subscription object that will install the Kuadrant operator.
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
oc wait -n "global-operators" subscriptions/kuadrant-operator --for=jsonpath='{.status.installPlanRef.name}' && KUADRANT_PLAN=$(oc get -n "global-operators" subscriptions/kuadrant-operator -o "jsonpath={.status.installPlanRef.name}") && oc wait -n "global-operators" InstallPlan/$KUADRANT_PLAN --for=condition=Installed=True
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
NAMESPACE=tools ./base/rhsso/deploy-rhsso.sh
```


## Step 4 Testuite run

In this step, the Openshift namespaces will hold the object required for testing Kuadrant and run the testuiste.

0. Create default projects where test objects are created.
```bash
oc new-project "kuadrant"
oc new-project "kuadrant2"
```
1. Run `make test` in the root of testsuite repository.

