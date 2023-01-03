This page explains the process for automated dissemination of Thoth works to other platforms, and denotes the steps the Project Manager needs to take to ensure it runs smoothly.

**This workflow document is a draft. The automated dissemination process is not yet fully finalised or enabled. Not all links work yet.**

## Background

At present, works are only automatically disseminated to the Internet Archive. So far, Open Book Publishers and punctum have opted in; more publishers can easily be added. The automated process runs shortly after midnight on the first day of every month. It aims to identify and disseminate all works published in the previous month (i.e. since the last time the process was run).

The process is controlled via a GitHub Action named **bulk-ia-upload**. This can be found under the **Actions** tab of this GitHub repository. [The direct link to the bulk-ia-upload GitHub Action is here.](https://github.com/thoth-pub/thoth-dissemination/actions/workflows/bulk_ia_upload.yml)

From the bulk-ia-upload page, anyone can view details about times when the process was run, and members of Thoth can enable/disable the process. Successful runs are marked with a green tick, and failed runs are marked with a red cross.

Works which have been successfully disseminated via this process will be visible in [the Internet Archive's Thoth Archiving Network collection](https://archive.org/details/thoth-archiving-network). It may take a few hours before a disseminated work is made fully available by the Archive.

## Project Manager's responsibilities

On the first day of every month, the Project Manager needs to check that the process ran successfully. Depending on their GitHub settings, they may receive an email alerting them that the process either succeeded or failed. They can also find this out from the bulk-ia-upload page. If the process ran as expected and all parts of the process succeeded, no further action is required.

If any part of the process failed, the run as a whole will be denoted as failed on the bulk-ia-upload page and in the notification email (if any). The Project Manager then needs to investigate the failure(s) further, and potentially discuss with the publishers and/or the Thoth development team to establish next steps.

By clicking on the failed run on the bulk-ia-upload page, the Project Manager can view it in more detail. Each of the works identified for dissemination is handled in a separate part of the run (or 'job'), so it should be easy to see which were successfully disseminated and which failed to be disseminated. The names of the 'jobs' each contain the Thoth ID of the work in question.

Clicking on a single job displays the full log of what took place during the dissemination attempt. If the attempt failed, the final line of the log should be an `ERROR` message. This message should help the Project Manager to determine the cause of the failure and how to fix it. They can check with the Thoth development team if the message is not clear.

### Example
![Screenshot of two lines from a log message. The first is an info line reading 'Beginning upload of 7fbc96cf-4c88-4e70-b1fe-d4e69324184a to InternetArchive'. The second is an error line reading 'No PDF Full Text URL found for Work'.](https://user-images.githubusercontent.com/73792779/210393177-4592279f-358c-49a7-a833-61058162afa9.png)

This is a snippet from the log of a job which failed. The `INFO` message in line 6 shows the Thoth ID of the work being uploaded (`7fbc96cf-4c88-4e70-b1fe-d4e69324184a`). The `ERROR` message in line 7 explains that the failure was due to a missing PDF URL. The Dissemination Service needs a URL from which it can retrieve the PDF of the work in order to submit it to the platform.

In this case, the Project Manager should inform the publisher that if they want this work to be disseminated, they need to update its Thoth record accordingly. Once this has been done, the Project Manager can re-run the job to try the upload of the single work again.

Other error messages may indicate different problems, such as missing platform credentials (which the Thoth team needs to resolve), or perhaps an issue with the platform's server (which might be resolved by simply re-running the job if temporary, or might need to be reported to the platform itself).