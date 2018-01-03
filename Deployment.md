The Ansible scripts in this repository can be used to deploy to any environment, from production to a local Vagrant.
The CLI tool in the `bin` folder is useful for this and many other things. So, for instance, executing
`bin/helium-cli deploy 0.1.0 qa` will deploy the tag `0.1.0` of all projects to the QA environment, provisioning the
nodes as necessary along the way. Alternatively, a branch can also be specified, for example
`bin/helium-cli deploy feature-27-branch devbox`.

Remote deployments will not work without a permissioned SSH key at `~/.ssh/id_rsa`, an inventory file for the given
environment in `ansible/group_vars`, and the necessary private configuration files (for instance, SSL certificates) in
`ansible/private`.

### Environments

#### Making a New Environment Configuration

Environment's are groups of hosts (or just one, if the environment is a small, all-in-one host) and their associated
inventory files. For example, the deploy command in the section above `bin/helium-cli deploy v0.1.0 qa` will only work
if a `qa` group has been defined under the `ansible` folder with the necessary hosts and inventory files.

#### Making a New Group Configuration

To create a new group, create a new `.yml` file in this folder and define what it deploys to what hosts. Each host
referenced in the new group `.yml` should also be defined in the `hosts` file. Each group/host combination should have
a corresponding `.yml` file under `group_vars`.

Note that `devbox.yml` sets `clone_code=False`. This is because in the Vagrant environment, project code is mounted
using shared folders. In all other environments, this flag should be omitted (which will default it to `True`).

Creating a new inventory file in is documented [here](Group-Variables).

### Current Risks

These deployment configurations currently have two accepted risks:

* Reliance on Git for deployment (lack of a guarantee that is being deployed is what was tested)
* Deployments are done onto live nodes (chance of downtime)

#### Reliance on Git

The current deployment process has live nodes that request the tag from Git and clone it onto their box. Not only does this
introduce a dependency on Git and access from an external server to the project, it also introduces risk. While the new
code to be deployed is cloned and prepared in a staging area before moving it into place (thus making it live), this
method leaves a chance of downtime for any release, likely lasting less than a few seconds.

The proposed solution to this is to generate artifacts when Git tags are created use those for deployment instead. This
also eliminates the risk of what you deploy potentially being different than what you tested (for instance, if the Git
tag changed, the clone failed or was corrupted, etc.).

The current blocker is cost constraints for infrastructure and the financial cost that is incurred by this
process. It is not prioritized at this stage of the project.

#### Zero Downtime Releases

Even if artifacts are used (as described in the above section), without rolling deployments, there is still the chance
of downtime during the deployment window.

There are a few possible solutions to this. One is to implement a rigid blue/green deployment infrastructure. Another
more cost efficient method that could probably be implemented sooner would be to prebuilt AMIs (or similar containers)
and utilize rolling deployments through an ELB. 

The current blocker is cost constraints for engineering resources, infrastructure and the financial cost that is
incurred by this process. It is not prioritized at this stage of the project.
