OpenContent works with ActiveMQ in order to queue renditions. The below table outlines a high level breakdown of how those different priorities can be assigned:

priority
- 1 - adhoc
- 2 - nightly/bulk migrated documents
- 3 - oc events
- 4 - rolling migrated documents (rest)
- 5 - rolling migrated documents (next 25)
- 6 - rolling migrated documents (first 25)
- 7 - OCMS Uploaded Documents
- 8 - Direct Launch into a particular document
- 9 - On-Demand View (View me NOW!)