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
```