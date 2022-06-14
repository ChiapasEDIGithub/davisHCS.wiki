# davisHCS

(C) 2022 Chiapas EDI Technologies, Inc., under the MIT License.

## Summary

davisHCS is a .NET 5.0 C# project aimed at creating a very simple mock managed care system - the type used by healthcare insurers to keep track of information like members, subscribers, providers, and eligibility.  Once compiled, the resulting davisHCS.exe binary accepts these command-line arguments:

## Command Line Arguments

davisHCS.exe "<SQL Server database connection string>" INIT
davisHCS.exe "<SQL Server database connection string>" ELIG <# of days>
davisHCS.exe "<SQL Server database connection string>" ELIG <specific date in the format of YYYY-MM-DD>

"INIT" will create the database indicated in the connection string, deleting it first if it exists.  It will then create a sample member population of 10000, some with children and spouses linked to an adult subscriber, at fictitious addresses within San Francisco, all having an eligibility starting on January 1st, 2022.  It will also generate a number of providers speaking various languages, which is used to conduct a primitive PCP auto-assignment to the member population.

"ELIG" can take two parameters.  If given a single number, davisHCS will simulate that number of days for random subscriber disenrollments, re-enrollments, and PCP changes.  If given a specific date, davisHCS will generate these changes for only that date.

## Technical Information
![](https://user-images.githubusercontent.com/43393638/173683721-14191822-23df-45b5-b28d-af05067d1baa.png)
