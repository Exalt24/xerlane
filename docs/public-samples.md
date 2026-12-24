# Public XER samples

Run on 2026-12-24. No sample file is committed here. The licence is the one on the repository that holds the file; whether that repository's owner also holds the rights to the schedule inside it was not checked.

| Source (commit) | Licence | Files |
|---|---|---|
| [joniles/mpxj](https://github.com/joniles/mpxj/tree/f94c3de33b/junit/data) (`f94c3de33b`) | LGPL-2.1 | four `junit/data/*Calendar.xer`, `assignment/resource-rates-test.xer`, `calendar/invalid/invalid-8.4.xer`, `generated/task-percentcomplete/percent-complete-8.4.xer` |
| [CodeVision3000/P6-Viewer](https://github.com/CodeVision3000/P6-Viewer/tree/c32dc4c465/XER%20Files) (`c32dc4c465`) | MIT | `Hotel Project.xer`, `TERMINAL BUILDING-AIRPORT.xer`, `sample.xer` |
| [aspose-tasks-cloud/Aspose.Tasks-Cloud-SDK-for-Python](https://github.com/aspose-tasks-cloud/Aspose.Tasks-Cloud-SDK-for-Python/tree/3e8beae87b/testData) (`3e8beae87b`) | MIT | `testData/testXer.xer` |
| [groupdocs-conversion/GroupDocs.Conversion-for-.NET](https://github.com/groupdocs-conversion/GroupDocs.Conversion-for-.NET/tree/b9a6733d72) (`b9a6733d72`) | MIT | `.../SampleFiles/sample.xer` |
| [idaholab/DACKAR](https://github.com/idaholab/DACKAR/tree/976af3a3b7/src/dackar/outage/P6_adapter/examples/sample_xer) (`976af3a3b7`) | Apache-2.0 | `sample_project.xer` |

Each file was run as `python -m xerlane load FILE --tenant X` and then `python -m xerlane reconcile FILE --tenant X`.

## What the first run found

Seven tables had rows set aside for one reason. A P6 export names a parent for the project's own WBS node, and that parent is an enterprise structure node the file does not carry. xerlane rejected the node, and every WBS element, task, link and assignment under it followed. On the two large files that was the whole schedule. The generator used by the tests left that parent empty, so no test saw it. The project node (`proj_node_flag` = `Y`) may now point outside the file.

## Results after the fix

RESULTS
