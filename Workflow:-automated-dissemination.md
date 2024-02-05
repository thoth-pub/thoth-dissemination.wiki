This page explains the process for automated dissemination of Thoth works to other platforms, and denotes the steps the Project Manager needs to take to ensure it runs smoothly.

## Background

At present, works are automatically disseminated to the Internet Archive and to Loughborough University's Figshare repository. The same process is also used to register DOIs with Crossref. Any individual publisher can opt in to any individual platform (this is controlled via repository variables). The automated process for each platform runs on a scheduled basis. It aims to perform a "catch-up" dissemination of works which have become valid for submission since the previous run.

The process for each platform is controlled via a GitHub Action named **[XX]-bulk-disseminate** (where XX = IA for Internet Archive, FS for Figshare, CR for Crossref, etc). They can be found under the **Actions** tab of this GitHub repository. [The direct link to the Actions tab is here.](https://github.com/thoth-pub/thoth-dissemination/actions)

From each Action's page, anyone can view details about times when the process was run, and members of Thoth can enable/disable the process. Successful runs are marked with a green tick, and failed runs are marked with a red cross.

Works which have been successfully disseminated via this process may be made visible on the target platform, sometimes under a dedicated Thoth Archiving Network collection. It may take a few hours before a disseminated work is made fully available.

## Dissemination platforms

| Platform | Publishers | Schedule | Target | Action name | Action link | Repository variables | Collection link 
| :---     | :---       | :---     | :---   | :---        | :---        | :---                 | :---
| Internet Archive | Open Book Publishers, punctum | 1st of every month, before UK OOB | All works published since last run | `ia-bulk-disseminate` | [https://github.com/thoth-pub/thoth-dissemination/actions/workflows/ia_bulk_disseminate.yml](https://github.com/thoth-pub/thoth-dissemination/actions/workflows/ia_bulk_disseminate.yml) | `IA_ENV_PUBLISHERS`, `IA_ENV_EXCEPTIONS` | [https://archive.org/details/thoth-archiving-network](https://archive.org/details/thoth-archiving-network)
| Loughborough Figshare | Open Book Publishers | 7th of every month, before UK OOB | All works published in preceding month | `fs-bulk-disseminate` | [https://github.com/thoth-pub/thoth-dissemination/actions/workflows/fs_bulk_disseminate.yml](https://github.com/thoth-pub/thoth-dissemination/actions/workflows/fs_bulk_disseminate.yml) | `FS_ENV_PUBLISHERS` | [https://repository.lboro.ac.uk/Thoth_Archiving_Network](https://repository.lboro.ac.uk/Thoth_Archiving_Network)
| Crossref | Open Book Publishers | Hourly, around 45 minutes past | All published works updated since last run | `cr-bulk-disseminate` | [https://github.com/thoth-pub/thoth-dissemination/actions/workflows/cr_bulk_disseminate.yml](https://github.com/thoth-pub/thoth-dissemination/actions/workflows/cr_bulk_disseminate.yml) | `CR_ENV_PUBLISHERS` | N/A (check DOI link(s) to confirm success)

## Project Manager's responsibilities

The Project Manager needs to check that each process ran successfully. Depending on their GitHub settings, they may receive an email alerting them that the process failed. They can also find this out from the Action's page. If the process ran as expected and all parts of the process succeeded, no further action is required (with the exception of Crossref; see below).

If any part of the process failed, the run as a whole will be denoted as failed on the Action's page and in the notification email (if any). The Project Manager then needs to investigate the failure(s) further, and potentially discuss with the publishers and/or the Thoth development team to establish next steps.

By clicking on the failed run on the Action's page, the Project Manager can view it in more detail. Each of the works identified for dissemination is handled in a separate part of the run (or 'job'), so it should be easy to see which were successfully disseminated and which failed to be disseminated. The names of the 'jobs' each contain the Thoth ID of the work in question.

Clicking on a single job displays the full log of what took place during the dissemination attempt. If the attempt failed, the final line of the log should be an `ERROR` message. This message should help the Project Manager to determine the cause of the failure and how to fix it. They can check with the Thoth development team if the message is not clear.

### Example
![Screenshot of two lines from a log message. The first is an info line reading 'Beginning upload of 7fbc96cf-4c88-4e70-b1fe-d4e69324184a to InternetArchive'. The second is an error line reading 'No PDF Full Text URL found for Work'.](https://user-images.githubusercontent.com/73792779/210393177-4592279f-358c-49a7-a833-61058162afa9.png)

This is a snippet from the log of a job which failed. The `INFO` message in line 6 shows the Thoth ID of the work being uploaded (`7fbc96cf-4c88-4e70-b1fe-d4e69324184a`). The `ERROR` message in line 7 explains that the failure was due to a missing PDF URL. The Dissemination Service needs a URL from which it can retrieve the PDF of the work in order to submit it to the platform.

In this case, the Project Manager should inform the publisher that if they want this work to be disseminated, they need to update its Thoth record accordingly. Once this has been done, the Project Manager can re-run the job to try the upload of the single work again.

Other error messages may indicate different problems, such as missing platform credentials (which the Thoth team needs to resolve), or perhaps an issue with the platform's server (which might be resolved by simply re-running the job if temporary, or might need to be reported to the platform itself).

For Crossref, the job itself may succeed, but Crossref may later report back an error via email to `distribution@thoth.pub` (an alias of `info@thoth.pub`). Email filters ensure that any such emails go into the subfolder **Crossref submissions > Error reports**. This subfolder should be regularly checked in case of errors which the publisher needs to rectify. Once any error report email has been dealt with, it can be moved to the subfolder **Crossref submissions > Checked**.