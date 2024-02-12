In addition to the [automated dissemination](https://github.com/thoth-pub/thoth-dissemination/wiki/Workflow:-automated-dissemination) processes which run on regular schedules, it is possible to trigger semi-manual dissemination processes for ad-hoc dissemination, where required.

This can be done via the [manual-disseminate GitHub Action](https://github.com/thoth-pub/thoth-dissemination/actions/workflows/manual_disseminate.yml).
    <img title="The manual-disseminate GitHub Actions page" src="https://github.com/thoth-pub/thoth-dissemination/assets/73792779/3ea12f28-0d16-4e6d-b041-c769925dd933" width=700>

Clicking on the grey "Run workflow" button on the Action page will open a drop-down.
    <img title="Drop-down with boxes for Thoth work IDs and name of platform" src="https://github.com/thoth-pub/thoth-dissemination/assets/73792779/1cb2116a-8727-487e-9f0a-720333c3345e" width=300>

To trigger immediate dissemination of one or more Thoth works to a specific target platform, enter the Thoth ID(s) of the work(s) and the name of the platform in the drop-down boxes, then click the green "Run workflow" button.
    <img title="Drop-down with boxes filled out with example ID and platform" src="https://github.com/thoth-pub/thoth-dissemination/assets/73792779/85452442-cb97-43ec-b371-7fddf1a2fbe8" width=300>

_Note that the name of the platform must be entered in the expected format, as listed under `--platform` in the [Options section](https://github.com/thoth-pub/thoth-dissemination?tab=readme-ov-file#options) of the usage instructions for this repository._

The process will then start, and appear as a new entry at the top of the list of "workflow runs". You can [check its progress](https://github.com/thoth-pub/thoth-dissemination/wiki/Investigating-automated-dissemination-failures) in the same way as any automated dissemination process.

For any supported platform where appropriate credentials are present in the repository, the method of submission and the content provided should conform to the agreed (manual) distribution workflow.