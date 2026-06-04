This page explains how the Project Manager can check the status of automated dissemination attempts, and take action on failures. More detailed information on automated dissemination can be found in [the workflow document](https://github.com/thoth-pub/thoth-dissemination/wiki/Workflow:-automated-dissemination).

Note that the tips on handling failures are also relevant for [semi‐manual dissemination](https://github.com/thoth-pub/thoth-dissemination/wiki/Semi%E2%80%90manual-dissemination) attempts.

Examples in this document are based on the [Internet Archive dissemination process](https://github.com/thoth-pub/thoth-dissemination/actions/workflows/ia_bulk_disseminate.yml). Processes for other target platforms function similarly.

_Note that the IA process was originally named `bulk_ia_upload` rather than `ia_bulk_disseminate`. The screenshots throughout reflect this._

## Checking runs
- Go to the relevant Action page ([see table](https://github.com/thoth-pub/thoth-dissemination/wiki/Workflow:-automated-dissemination#dissemination-platforms)) for the process to be checked (e.g. [Internet Archive](https://github.com/thoth-pub/thoth-dissemination/actions/workflows/ia_bulk_disseminate.yml)). The first entry in the list of "workflow runs" should be the most recent run.
- If the process has not run on schedule, inform the development team.
- If the process has run and is marked with a green tick, the full process completed successfully. No further action is required.
- If the process has run and is marked with a red cross, part(s) of the process failed. Click on the entry to find out more.  
    <img title="Here, the most recent run was last month, and it failed." src="https://user-images.githubusercontent.com/73792779/213200872-9f641849-1d72-43da-aa6b-99beb748cd00.png" width="500">

### Investigating failed runs
- The error will display at the bottom of the page under the heading "Dissemination error for work ID x":

<img width="1043" height="291" alt="Screenshot 2025-08-05 at 10 40 02" src="https://github.com/user-attachments/assets/8010d033-9328-400e-8dbf-ba79ddc00b18" />


### Interpreting error messages
- Errors may occur for a variety of reasons. The automated process may have been set up incorrectly, the Thoth record for the work to be uploaded may be incomplete, the target platform may be experiencing an outage, and so on. Error messages should describe the problem, giving hints as to how to resolve it.

- __Example__: _"Error uploading to [platform]: credentials may be incorrect"_  
__Meaning__: The process failed to log in to the target dissemination platform, so was not allowed to upload.  
__Action required__: The Project Manager or Thoth development team need to check that the login details are present and correct in https://github.com/thoth-pub/thoth-dissemination/settings/secrets/actions. Note that this message may also occur as a result of unexpected temporary glitches unrelated to credentials problems, so it may be worth attempting "Re-run jobs" (see below) if no obvious credentials are missing.  

- __Example__: _"No PDF Full Text URL found for Work"_  
__Meaning__: The Thoth record for the work to be uploaded doesn't include a PDF Publication with a canonical Location containing a Full Text URL. The process needs this in order to retrieve a copy of the PDF of the work which it can then upload to the target platform.  
__Action required__: The Project Manager needs to inform the publisher of the work about the problem. The Thoth ID of the work is displayed in the log, and also in the name of the process part. If the publisher then corrects the Thoth record, the Project Manager can use the "Re-run jobs" option on the main page of the failed run to retry the upload of the individual work. They should then check whether it succeeds or fails as above.  
    <img title="Re-run jobs option" src="https://user-images.githubusercontent.com/73792779/213202787-7bbd19e9-bcc9-4f92-bc5b-0cf1cb8e0e12.png" width="700">

- __Example__: _"Error uploading to Internet Archive: We encountered an internal error. Please try again."_  
__Meaning__: The process didn't work as expected, seemingly due to a problem at the target platform's end.  
__Action required__: The problem may be temporary, so the Project Manager can try "Re-run jobs" as above and see if the retried upload succeeds. Otherwise, they should inform the Thoth development team, who may need to contact the target platform for help.

- __Example__: _"ssl.SSLEOFError: EOF occurred in violation of protocol"_  
__Meaning__: This error sometimes occurs with SWORDv2 workflows (e.g. Cambridge University Library), and may indicate that the connection to the platform was lost before the upload attempt could complete.  
__Action required__: The problem may be temporary, so try "Re-run jobs", as above.  

- __Example__: _"No record found for publisher [ID]: ID may be incorrect"_  
__Meaning__: The ID may indeed be incorrect. However, this error often simply means that the Thoth GraphQL API was temporarily unavailable at the time that the process was run (so searching for the ID didn't find anything) (see [related issue](https://github.com/thoth-pub/thoth-client/issues/35)).  
__Action required__: Double-check that the ID given in the error message refers to an existing Thoth publisher (e.g. by visiting `thoth.pub/admin/publisher/[ID]`). If not, check whether the relevant [repository variable](https://github.com/thoth-pub/thoth-dissemination/wiki/Workflow:-automated-dissemination#managing-publisher-opt-ins) needs to be corrected. If (or when) the ID is correct, it may be necessary to "Re-run jobs" as above.  

- __Example__: _"Not a valid Crossref DOI prefix: [prefix]"_  
__Meaning__: The DOI entered in Thoth for this work has a publisher prefix which doesn't match any publisher prefixes registered in Crossref.  
__Action required__: Check if the prefix is registered to a different DOI agency (e.g. DataCite), rather than to Crossref. If so, it's meaningless to submit DOI information for this work to Crossref. The Project Manager should add the Thoth ID for the work to **CR_ENV_EXCEPTIONS**, as mentioned in [the main workflow document](https://github.com/thoth-pub/thoth-dissemination/wiki/Workflow:-automated-dissemination#other-maintenance).  

- __Example__: _"Uploaded content is unacceptable. - Syntax error detected in pdf data. You may be able to repair the pdf file with a repair tool, pdftk is one such tool."_  
__Meaning__: This is an Internet Archive error caused by their validity checks on uploaded PDF files.  
__Action required__: The Project Manager needs to inform the publisher of the work about the problem, and explain that the work will not be able to be archived to Internet Archive unless they provide a "repaired" version of the PDF. If and when this is provided, inform the Thoth development team so that they can manually fix the upload; at present, it's not possible to resolve the issue by re-running the job.  

- __Example__: _"Figshare API error (HTTP status 422) "Invalid params: ""_  
__Meaning__: This is an instance of a known bug in Figshare, which we have contacted Figshare Support about but unfortunately not been able to resolve. It usually occurs when one of the work contributors has a common name which matches multiple existing author records within Figshare.  
__Action required__: No workaround, currently. Make a note that the work could not successfully be disseminated to Figshare, and consider contacting Figshare Support again.  

- __Example__: _"Strategy for reusable workflow 'bulk-disseminate' produced [xxx] configurations which exceeds the maximum of 256 configurations."_  
__Meaning__: This is an instance of [a known bug](https://github.com/thoth-pub/thoth-dissemination/issues/22), which occurs when over 256 works are found to require dissemination in the same run.  
__Action required__: If all of the works genuinely need to be disseminated, this can be done manually. Find the "List of IDs found" in the logs for `obtain_new_ids` (under the step "Get list of work IDs using Python script"). Chop it up into batches of less than 256 works each. Then run `manual-disseminate` for each of these batches.  

**Re-running failed jobs:** the general rule of thumb is to only ever re-run failed jobs, there is no need to re-run all jobs as those marked with a green tick have succeeded. Each job is an individual upload/dissemination. To re-run just one job - hover over the list of jobs on the left and a re-run symbol will pop up for each one:
<img width="330" alt="Screenshot 2025-02-17 at 13 49 01" src="https://github.com/user-attachments/assets/c88a7c23-4bd5-4b96-b299-aef9295c5af4" />

- If in doubt, ask the Thoth development team.