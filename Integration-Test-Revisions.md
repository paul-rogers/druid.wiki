## Proposed Plan of Attack

Work from the bottom up.

* Work out the Docker file used to create the Docker images.
* What does that Docker file need? Where does it get the Druid artifacts? What other artifacts does it need?
* What is the runtime setup? What is expected to occur in the shared directory?
* How many container images does the build create? How do they differ?
* How do the integration tests launch the desired Docker containers?
* How do the integration tests interact with the Docker containers?
* How do we build the public Docker file and its scripts used by the tutorial?

From this, we can work out an alternative design:

* Modify the `pom.xml` files and projects to produce the needed artifacts in the correct way.
* Produce Docker images as Maven artifacts (though, unfortunately, they can't live in the Maven build tree.)
* Work our the proper way to launch the images and run the integration tests.

The alternative design:

* Build the context manually. Keep notes, or create an ad-hoc script.
* Test the original Docker file.
* Validate the container manually.
* Create a script to validate the container.
* Launch the container to at least ensure the service starts.
* Modify the Dockerfile and the associated scripts.
* Re-validate the container build.
* Create a new `druid-docker` project.
* Create the Docker context in that project's target directory in the `test-compile` phase.
* Create the Docker container in the `package` phase.
* Run tests from the `integration-test` module.

Or:

* Create a new branch, cherry-pick changes from extn branch (Done)
* Create a `docker` directory for docker-related items. (Done)
* Create a `base-docker` project (Done)
* Create a trivial container following [this outline](https://dzone.com/articles/build-docker-image-from-maven) (Done)
* Add additional content step-by-step (Done)
  * ZK
  * Python
  * MySQL
  * Scripts
  * Keys
  * Other odd bits
  * Entry point
* Create the shared folder contents
  * Put in `base-docker/target/shared`
  * Copy files in the `compile` phase
* Create a the `test-docker` project. (Done)
  * Expand Druid tarball into directories
* Modify integration tests
  * Copy base shared folder to a temp location
  * Launch containers
  * Run tests

Migration path:

* Create the above in parallel with the existing material
* Migrate integration tests
* Create the test which is the goal of this whole mess.
  * Port the test code
* Later migrate the docker build
* What to do with the K8s integration test stuff?

References:

* [Build Docker Image From Maven](https://dzone.com/articles/build-docker-image-from-maven)

## Design Details

### `test-docker`

Placed in the build sequence after `distribution`, before `integration-tests`.

## Operational Notes

List images:

```bash
docker images
```

Launch a disposable container with a shell:

```bash
docker run --rm -it --entrypoint sh org.apache.druid/test-docker:0.23.0-SNAPSHOT
```