```
kubebuilder init --domain example.com --repo github.com/chadmcrowell/podset-operator


kubebuilder create api --group apps --version v1 --kind PodSet

# edit api/v1/podset_types.go => add 
PodSetSpec 
	Replicas int32  `json:"replicas"`
	Image    string `json:"image"` 
PodSetStatus 
	Ready   bool   `json:"ready"`
	Message string `json:"message,omitempty"`


make manifests

# after updating internal/controller/podset_controller.go
make install 
kubectl get crds | grep podsets
make run
# update config/samples/apps_v1_podset.yaml
...
spec:
  replicas: 3
  image: nginx:latest
...
kubectl apply -f config/samples/apps_v1_podset.yaml

# back to controller logs, see :
ConfigMap already exists, updating
Successfully reconciled PodSet

# see config maps:
kubectl get cm : podset-sample-config 

# build controller's image and push it
make docker-build docker-push IMG=fahem19/podset-controller:v0.1.0

# deploy it 
make deploy IMG=fahem19/podset-controller:v0.1.0

# delete old cm and see if it will be created 
kubectl delete cm podset-sample-config
--> NO

# check controller logs, and see:
"error": "configmaps is forbidden: User \"system:serviceaccount:podset-operato-system:podset-operato-controller-manager\" cannot create resource \"configmaps\" in API group \"\" in the namespace \"default\""}

# edit internal/controller/podset_controller.go
// +kubebuilder:rbac:groups="",resources=configmaps,verbs=get;list;watch;create;update;patch;delete

make docker-build docker-push IMG=fahem19/podset-controller:v0.2.0
make deploy IMG=fahem19/podset-controller:v0.2.0
kubectl delete -f config/samples/apps_v1_podset.yaml
kubectl apply -f config/samples/apps_v1_podset.yaml
kubectl get cm # see cm


```