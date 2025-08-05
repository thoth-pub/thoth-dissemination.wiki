Much of the functionality of this repository relies on GitHub Actions, which can be awkward to test. There are third-party tools available for "running" GitHub Actions locally; the alternative is to push the changes to GitHub and run the Action directly there.

### Some tips:
* It is **strongly recommended** to do test Action runs in a **fork**, not the production repository itself! Ensure that the fork contains no genuine platform credentials, as a failsafe against accidentally triggering an unwanted dissemination.
* An Action can only be run if it exists in the default branch of the repository/fork.
* However, it is possible to select a non-default branch when running an Action.