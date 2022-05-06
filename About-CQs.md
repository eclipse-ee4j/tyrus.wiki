[Contribution Questionnaire](https://wiki.eclipse.org/Development_Resources/Contribution_Questionnaire), or CQ, is a record that tracks the inclusion of intellectual property into a Project in Eclipse Foundation. 

* Whenever any non-eclipse code, library, the jar is to be used by Tyrus, a new CQ [needs to be filed](https://projects.eclipse.org/projects/ee4j.tyrus/cq/create) (unless piggybacked existing CQ)
* Whenever a newer version of existing non-eclipse code, library, the jar is to be used by Tyrus, a new CQ [needs to be filed](https://projects.eclipse.org/projects/ee4j.tyrus/cq/create).
* Only a committer to Eclipse Tyrus project has the rights to file a CQ for the project. 
* A pull request (PR) with a new version of a jar can be marked with **CQ Required** label. Whenever **CQ Required** label appears at the commit, a committer needs to file/piggyback the CQ at the Eclipse Foundation. Then, until the CQ is not filed and approved, the PR **must not be merged** to the Tyrus repository.

When a CQ needs to be filed:
* [Search](https://dev.eclipse.org/ipzilla/query.cgi) for a list of existing CQs. If CQ is found, a new piggyback of the CQ needs to be filed for Tyrus. If not found, the source code of the library needs to be attached to the CQ.
* Recently, the Eclipse Foundation does not require to file a CQ if there exists an approved CQ for the product of the same version, and the same CQ requirements (source/binary, modified/unmodified).
* [IPLog - List of CQs](https://projects.eclipse.org/projects/ee4j.tyrus/iplog/preview)