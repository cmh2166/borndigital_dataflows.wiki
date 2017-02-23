# Welcome to the borndigital_dataflows wiki!

**Goal:** Test dataflows around born digital materials between local processing systems, ArchivesSpace, archivematica, long-term preservation storage, and delivery/access storage. Can we use a dataflows/ETL tool such as Nifi to manage these relationships and serve up reporting and workflow provenance to some sort of management interface.

## Steps for testing:

1. Testing delivery of metadata & binaries to Box with hook to dataflow to ArchivesSpace.
2. Trigger for delivery of new binaries & metadata from ArchivesSpace to Archivematica processing which results in an AIP and a DIP stored in two different "staging" locations.
3. Logging of transfer of resources (binaries & metadata) through these flows, feeding these logs into management system for querying & review. 
4. Testing that generated AIPs and DIPs in "staging" locations are represented + linked to appropriately back in ArchivesSpace.
5. See if https://github.com/RockefellerArchiveCenter/dm_log could work for some sort of logging interface.

## Out of scope:

1. Pushing AIPs & DIPs from "staging" to preservation or delivery storage.
2. At first, only minimal level modeling for dataflows tests will be done for ArchivesSpace.
3. Archivematica depth of testing?

## Specs for testing:

1. Shared VM or docker container for the following? Otherwise, indicate versions:
2. Nifi install / XML for Nifi procedure
3. ArchivesSpace install (get latest release)
4. Archivematica & Archivematica python scripts/tools
5. Storage will be local storage at this point
6. Looking at Rails application for https://github.com/RockefellerArchiveCenter/dm_log

White board vision planning/high level sketch doc: https://drive.google.com/file/d/0B74oOQcTdnHjVnBNNnNXc3VYcXc/view?usp=sharing