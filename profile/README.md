# enclave-ml

Code for running ML models in attested environments: a protected VM (pKVM) on
an Android phone, or a TEE server running Private Verifiable Compute (PVC).
The model key or the prompts are sent only after the environment's
attestation is verified.

The repos are parts for building prototypes, written for the thesis
*Attested On-Device Model Delivery with pKVM and Arm CCA*.

## Repositories

| Repo | What it does |
| --- | --- |
| [attested-model-delivery](https://github.com/enclave-ml/attested-model-delivery) | Delivers an encrypted model to a protected VM (pKVM) on an Android phone and runs it there. Has the delivery server, the VM payload, the `PrivateModel` Android library and a demo app. |
| [avf-attestation](https://github.com/enclave-ml/avf-attestation) | Python library and CLI that verifies Android Virtualization Framework attestation against a policy of approved builds. |
| [pvc-android](https://github.com/enclave-ml/pvc-android) | `PvcClient`, an Android library for sending prompts to a Private Verifiable Compute server after checking its attestation. |
| [pvm-pvc-app](https://github.com/enclave-ml/pvm-pvc-app) | A chat app that runs the model on the device or on a PVC server, built on the two libraries. |
| [private-verifiable-compute](https://github.com/enclave-ml/private-verifiable-compute) | A fork of PVC that lets apps check the server's attestation claims before connecting. |

## Where to start

- To run a model on the phone, start with the quick start in
  [attested-model-delivery](https://github.com/enclave-ml/attested-model-delivery).
- To call a remote model in a TEE, start with
  [pvc-android](https://github.com/enclave-ml/pvc-android).
- To see both together, try [pvm-pvc-app](https://github.com/enclave-ml/pvm-pvc-app).

On-device delivery needs a phone with protected VMs, such as a recent Pixel.

## Status

Research prototypes, v0.1. They are tested with synthetic attestation evidence
and are not audited. Do not use them to protect production models yet.

Apache-2.0
