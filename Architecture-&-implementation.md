## Goal
To deploy an environment with SCF which can be reused later for development, testing, ci, or demos. There is no focus on production-ready setups. It is a Development project - no support is intended - use it at your own risk.

This is achieved by:

- Run entirely locally. Allows usage for development of SCF, and iterating development on catapult itself.
- Non-interactive interface that can be used as basis for automation (eg, a pipeline)
- Conscious separation of public and private API: public API is not bound to change and useful for automation such as pipelines, and private API allows for adding functionality seamlessly.
- Defined persistent states. The state of the system is represented by the files inside of the `build<CLUSTER_NAME> folder`, and not ephemeral. *Eg: sharing that folder between colleages shares the complete system*.
- Idempotent state transitions. Running the same command should net you with an equivalent state, and not break the cluster. Allows for easy reusing of states, as one can always be sure of the current state. *eg: being able to call make scf-clean to get a clean slate to deploy scf again*.
- Deferring decision taking until the last possible moment, to reduce complexity by not depending on pre-existing conditions *eg: deploying a k8s backend doesn't need information about scf or stratos, and should work separately*.

## Architecture & implementation

Catapult is a state machine, implemented mostly with bash scripts and Makefiles.

A simplified vision of the state machine is as follows:

![states diagram](https://github.com/SUSE/catapult/blob/master/contrib/assets/states.png)

* **States**: the state of the system is saved to file and defined by the contents of the `build<CLUSTER_NAME>`. The content represents the state of the k8s cluster and scf.
* **Transitions**: implementedas `make` targets, they remove or add content to the folder. Each make target accepts specific env vars.

TODO eg of a move from one state to another

### Public and private APIs

#### Public API: `make ^TAB`

The public API consists on all the `make` targets exposed by `catapult/Makefile`. Deprecated targets are marked as such when being run.
It is safe to assume this API will not change.

#### Private API

TODO
