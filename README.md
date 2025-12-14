# Kubebuilder Book Tutorials

This repository contains the code examples and tutorials from the [Kubebuilder Book](https://book.kubebuilder.io/). The Kubebuilder Book is a comprehensive guide to building Kubernetes APIs using the Kubebuilder framework.

## What You'll Learn

- Building Kubernetes operators
- Defining custom resources with CRDs
- Implementing controllers
- Adding webhooks and validation
- Testing and deploying operators

## Prerequisites

- Go 1.21+
- Kubernetes cluster (minikube, kind, or similar)
- kubectl
- kubebuilder

## Installation

Install Kubebuilder:

```bash
curl -L -o kubebuilder "https://go.kubebuilder.io/dl/latest/$(go env GOOS)/$(go env GOARCH)"
chmod +x kubebuilder && mv kubebuilder /usr/local/bin/
```

## Resources

- [Kubebuilder Book](https://book.kubebuilder.io/)
- [Kubebuilder GitHub](https://github.com/kubernetes-sigs/kubebuilder)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

## License

Apache License 2.0