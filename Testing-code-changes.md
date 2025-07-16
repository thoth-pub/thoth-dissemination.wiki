Much of the functionality of this repository relies on GitHub Actions, which can be awkward to test. There are third-party tools available for "running" GitHub Actions locally; the alternative is to push the changes to GitHub and run the Action directly there.

### Some tips:
* It is **strongly recommended** to do test Action runs in a **fork**, not the production repository itself! Ensure that the fork contains no genuine platform credentials, as a failsafe against accidentally triggering an unwanted dissemination.
* An Action can only be run if it exists in the default branch of the repository/fork.
* However, it is possible to select a non-default branch when running an Action.
* `disseminate.yml` is configured to run the version of `disseminator.py` which is found in Dockerhub at `openbookpublishers/thoth-dissemination:latest`. Therefore, Actions runs will not pick up changes to `disseminator.py` by default.
  * This is only a problem for testing if you've made changes to Actions which themselves rely on changes to `disseminator.py` (e.g. adding a new output to `disseminator.py` which an Action now needs to handle).
  * This can be worked around by [building a Docker image locally](https://github.com/thoth-pub/thoth-dissemination/?tab=readme-ov-file#run-with-docker-locally) which includes the `disseminator.py` changes, [pushing it to a container registry](https://docs.docker.com/reference/cli/docker/image/push/), and (temporarily) amending `disseminate.yml` to use this new image instead.
    * Any container registry will do, e.g. [the GitHub one](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry), or Dockerhub if you have an account.
    * The image can be deleted once testing is complete.
    * Ensure that the image name will definitely not overwrite any of the production tags in Dockerhub under `openbookpublishers/thoth-dissemination`!