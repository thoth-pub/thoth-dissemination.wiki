This is a quick guide to Project Manager responsibilities for the process of automated dissemination to the Internet Archive. More detailed information can be found in [the workflow document](https://github.com/thoth-pub/thoth-dissemination/wiki/Workflow:-automated-dissemination).

**This guide is a draft. The automated dissemination process is not yet fully finalised or enabled. Not all links work yet.**

The Project Manager's main responsibilities are:
1. [[On the first day of the month, check that the automated process ran, and check the outcome.|Automated-dissemination:-quick-guide#checking-runs]]
2. [[When required, maintain and update the automated process.|Automated-dissemination:-quick-guide#maintenance]]

## Checking runs
- Go to https://github.com/thoth-pub/thoth-dissemination/actions/workflows/bulk_ia_upload.yml. The first entry in the list of "workflow runs" should be the most recent run, and its date should be a little after midnight that day.
- If the process has not run for this month, inform the development team.
- If the process has run and is marked with a green tick, the full process completed successfully. No further action is required.
- If the process has run and is marked with a red cross, part(s) of the process failed. Click on the entry to find out more.

### Investigating failed runs
- The process has multiple parts. Parts which succeeded are marked with a green tick, and parts which failed are marked with a red cross. Click on a failed part to find out more.
- Clicking on a part shows the log of what happened when it was run. Points in the log where failures occurred are marked with a red cross. The last few lines of the log usually contain error messages explaining the failure.

### Interpreting error messages
- Errors may occur for a variety of reasons. The automated process may have been set up incorrectly, the Thoth record for the work to be uploaded may be incomplete, the Internet Archive may be experiencing an outage, and so on. Error messages should describe the problem, giving hints as to how to resolve it.

- __Example__: "Error uploading to Internet Archive: credentials may be incorrect"  
__Meaning__: The process failed to log in to the Internet Archive, so was not allowed to upload.  
__Action required__: The Project Manager or Thoth development team need to check that the login details are present and correct in https://github.com/thoth-pub/thoth-dissemination/settings/secrets/actions.  

- __Example__: "No PDF Full Text URL found for Work"  
__Meaning__: The Thoth record for the work to be uploaded doesn't include a PDF Publication with a canonical Location containing a Full Text URL. The process needs this in order to retrieve a copy of the PDF of the work which it can then upload to the Internet Archive.  
__Action required__: The Project Manager needs to inform the publisher of the work about the problem. The Thoth ID of the work is displayed in the log, and also in the name of the process part. If the publisher then corrects the Thoth record, the Project Manager can use the "Re-run jobs" option on the main page of the failed run to retry the upload. They should then check whether it succeeds or fails as above.

- __Example__: "Error uploading to Internet Archive: We encountered an internal error. Please try again."  
__Meaning__: The process didn't work as expected, seemingly due to a problem at the Internet Archive's end.  
__Action required__: The problem may be temporary, so the Project Manager can try "Re-run jobs" as above and see if the retried upload succeeds. Otherwise, they should inform the Thoth development team, who may need to contact the Internet Archive for help.

- If in doubt, ask the Thoth development team.

## Maintenance
- The process can be enabled and disabled at https://github.com/thoth-pub/thoth-dissemination/actions/workflows/bulk_ia_upload.yml.
- The list of publishers who have opted in to automatic upload is stored under the "ENV_PUBLISHERS" repository variable at https://github.com/thoth-pub/thoth-dissemination/settings/variables/actions. If a new publisher wants to join the scheme, the Project Manager can add their Thoth Publisher ID to this list.
- The "ENV_EXCEPTIONS" repository variable at the same link stores a list of works which should be excluded from the automatic upload process. At the moment, these only comprise legacy publications with no uploadable PDF version. (Attempting to upload them would fail due to the lack of PDF.) The Project Manager can add additional Thoth Work IDs to this list if required.