# davisHCS

(C) 2022 Chiapas EDI Technologies, Inc., under the MIT License.

## Summary

davisHCS is a .NET 5.0 C# project aimed at creating a very simple mock managed care system - the type used by healthcare insurers to keep track of information like members, subscribers, providers, and eligibility.  Once compiled, the resulting davisHCS.exe binary accepts these command-line arguments:

## Command Line Arguments

`davisHCS.exe "<SQL Server database connection string>" INIT`

`davisHCS.exe "<SQL Server database connection string>" ELIG <# of days>`

`davisHCS.exe "<SQL Server database connection string>" ELIG <specific date in the format of YYYY-MM-DD>`

`INIT` will create the database indicated in the connection string, deleting it first if it exists.  It will then create a sample member population of 10000, some with children and spouses linked to an adult subscriber, at fictitious addresses within San Francisco, all having an eligibility starting on January 1st, 2022.  It will also generate a number of providers speaking various languages, which is used to conduct a primitive PCP auto-assignment to the member population.

`ELIG` can take two parameters.  If given a single number, davisHCS will simulate that number of days for random subscriber disenrollments, re-enrollments, and PCP changes.  If given a specific date, davisHCS will generate these changes for only that date.

## Technical Information

### Database Schema
![](https://user-images.githubusercontent.com/43393638/173683721-14191822-23df-45b5-b28d-af05067d1baa.png)

It's beyond the scope of this repo to fully define what even a skeleton of a managed care system does and how it functions.  However, by reviewing the schema and the function on some of these tables, you might be able to get an idea how this project functions and what it does.

**Member** - Mock members are generated using publicly available first and last names lists and simple rules to generate fictitious addresses in San Francisco.  If RelationMemberId is set, then the member is a treated as a child dependent/spouse under the linked member, who is the subscriber (i.e., insurance policyholder).

**Provider** - Stores either provider organizations or professional Primary Care Physicians, mocked from the same data sources as members.
MemberLOB - Member Line of Business record links an organizational provider.

**Track** - This defines a chained history track for a Member.

**MemberTrack** - Managed Care Systems are called to track many "fluid" data items for membership, including eligibility status, current Primary Care Physician, policy coverage level, etc.  This program simulates two tracks, eligibility and PCP.  MemberTrack establishes a linked chain of sequences that tracks these changes over time, allowing for previous values to be invalidated with newer information but preserving all change history.  The table contains only "EffectiveDt" - to calculate the true "From" and "To" dates of the change, the NextSeq column links to the next record in chronological order, which defines the "To" date for this change and the effective date of the next one.
TrackChange - This is a change request to the MemberTrack chains.  If a request overwrites an existing item in the MemberTrack chain, that item is invalidated and the new item is inserted.  All MemberTrack records can be regenerated from scratch just by reprocessing the TrackChange records in sequnce.

**IntegrationMemberTrack** - this is not used directly by davisHCS, but can be used by external integration systems to keep track of unprocessed MemberTrack changes.