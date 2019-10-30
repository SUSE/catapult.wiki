## Goals

Catapult aims to deploy an environment with SCF which can be reused later for development, testing, ci, or demos. There is no focus on production-ready setups. It is a development project - no support is intended - use it at your own risk.

This is achieved by:

- Run entirely locally. Allows usage for development of SCF, and iterating development on catapult itself.
- Non-interactive interface that can be used as basis for automation (eg, a pipeline)
- Defined persistent states. The state of the system is represented by the files inside of the `build<CLUSTER_NAME> folder`, and not ephemeral. *Eg: sharing that folder between colleages shares the complete system*.
- Idempotent state transitions. Running the same command should net you with an equivalent state, and not break the cluster. Allows for easy reusing of states, as one can always be sure of the current state. *eg: being able to call make scf-clean to get a clean slate, or being able to run scf-gen-config as much as needed, giving you the same scf-config-values*.
- Conscious separation of public and private API: public API is not bound to change and useful for automation such as pipelines, and private API allows for expanding functionality seamlessly in the background.
- Deferring decision taking until the last possible moment, to reduce complexity by not depending on pre-existing conditions *eg: deploying a k8s backend doesn't need information about scf or stratos, and should work separately*.
- Leverage existing solutions to deploy k8s and scf such as [cap-terraform](https://github.com/SUSE/cap-terraform) and [ekcp](https://github.com/mudler/ekcp).

## Architecture & implementation

Catapult is mainly a state machine, implemented mostly with bash scripts and Makefiles.

A simplified vision of the state machine is as follows:

![states diagram](https://github.com/SUSE/catapult/blob/master/contrib/assets/states.png)

* **States**: the state of the system is saved to file and defined by the contents of the `build<CLUSTER_NAME>`. The content represents the state of the k8s cluster and scf. Each state exposes a public API in the form of make targets, and has an internal state machine in the form of private make targets.
* **Transitions**: implemented as `make` targets, they remove or add content to the folder. Each make target accepts specific env vars.

### Example of deploying scf

```
$> make k8s
(…)
$> tree -L 1 builkind/
buildkind/
├── bin
├── .envrc
├── .helm
├── kind-config.yaml
├── kubeconfig
└── storageclass.yaml
```

Achieving the first state gives us a buildir, a kubeconfig of a cluster prepared for CAP (storageclasses,RBAC, etc), and sets up helm and .helm home. We also get artifacts specific to the backend.

```
$> make scf scf-login
(…)
$> tree -L 1 builkind/
buildkind/
├── bin
├── .cf                          (new)
├── chart                        (new)
├── .envrc
├── .helm
├── helm                         (new)
├── kind-config.yaml
├── kube                         (new)
├── kubeconfig
├── kube-ready-state-check.sh    (new)
├── scf-config-values.yaml       (new)
└── storageclass.yaml
```

We have now deployed scf and logged into it; which gives us the extracted scf chart at helm/ and kube/, the scf-config-values.yaml, and the cfcli and .cf home.

```
$> make scf-clean
(…)
$> tree -L 1 builkind/
buildkind/
├── bin
├── .envrc
├── .helm
├── kind-config.yaml
├── kubeconfig
└── storageclass.yaml
```
Deleting the scf deployment returns us to the state of getting a k8s backend, allowing us to reuse it.

### Implementation of complex states

Some states are complex enough that is useful to cut them into chunks; following the same implementation as the overall project, a Makefile with targets as state transitions. For example, the scf state:

<img src="https://github.com/SUSE/catapult/blob/master/contrib/assets/scf_states.png" alt="scf state diagram" width=50%/>

Here we do:

- `SCF_CHART=<url_or_file> make scf-chart` procures us with a chart and extracts it

- ```
   DOCKER_*=<docker_registry_creds> \
   ENABLE_EIRINI<true/false> \
   DEFAULT_STACK=<sle15,etc> \
   SCF_OPERATOR=<true/false> \
   DOCKER_*=<docker_registry_creds> \
   make scf-gen-config
  ```
  generates `scf-config-values.yaml` with the needed options

- ```ENABLE_EIRINI<true/false> \
   EMBEDDED_UAA=<true/false>
   SCF_OPERATOR=<true/false> \
   OPERATOR_CHART_URL=<url> \
   make scf-install
  ```
  calls `helm install` and installs scf

- `make scf-login` logs into scf with cfcli

## APIs

#### Public API: `make ^TAB`

The public API consists on all the `make` targets exposed by `catapult/Makefile`. Deprecated targets are marked as such when being run.
It is safe to assume this API will not change.

#### Private API

Each folder (eg: backends, modules/{scf,stratos,tests,extra,experiments}) has it's own Makefile, where additional targets are added. They can be run with `make private <module_path> <private target>`.

### Unit and integration tests

Catapult has it's own unit and integration tests, run by `make catapult-test`. They use [shunit2](https://github.com/kward/shunit2/). Running `make catapult-test` runs also `make catapult-lint`, which lints for shell and yaml errors.