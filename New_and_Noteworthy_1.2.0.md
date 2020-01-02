# GUI Changes

## Advanced Part Parameters

Part Parameters are re-implemented. It is now possible to add min/max
values and string values.

![Parameter List](1.2.0_Advanced_Part_Parameters_1.png)
![Editing Numeric Values](1.2.0_Advanced_Part_Parameters_2.png)
![Editing String Values](1.2.0_Advanced_Part_Parameters_3.png)
![Displaying parameters in the part details](1.2.0_Advanced_Part_Parameters_4.png)

## Generic Filtering

It's now possible to filter any grid for any field and with any
operator. You're not limited to what PartKeepr provides as default
filters.

![Add Filter Button](1.2.0_Generic_Filter_1.png)
![Filter Expression Window](1.2.0_Generic_Filter_4.png)
![Selecting an entity field](1.2.0_Generic_Filter_2.png)
![Operator List](1.2.0_Generic_Filter_3.png)

## OctoPart Integration

PartKeepr finally gets the [OctoPart](https://www.octopart.com)
integration, which allows you to retrieve data like datasheets, part
parameters and distributors.

![OctoPart Query Window](1.2.0_Octopart.png)
![Importing data](1.2.0_Octopart_2.png)

## Importer

PartKeepr can now import almost any data from CSV files into any
PartKeepr data structure.

![Basic Object Property assignment](1.2.0_Importer_1.png)
![Matching existing sub-objects](1.2.0_Importer_2.png)

## Meta Parts

Meta-Parts consist of a query against other matching parts. For example,
if you have **10k 0805 1%** and **10k 0805 5%** resistors in your
database, and you have a project where it doesn't matter if you use 1%
or 5% resistors, you can simply create a meta-part to cover those:

![Creating a meta-part](1.2.0_Meta-Parts_1.png)
![Creating a restriction](1.2.0_Meta-Parts_2.png)
![Operator Choices](1.2.0_Meta-Parts_3.png)
![Assigning parts for a meta-part](1.2.0_Meta-Parts_4.png)

In the project reports, you can pick which specific part(s) you want to
use.

## Experimental Theme Support

PartKeepr now has theme support. Note that this is experimental and that
some layouts used in PartKeepr might not work well.

![Crisp Theme](1.2.0_Theme_Crisp.png)
![Gray Theme](1.2.0_Theme_Gray.png)
![Neptune Theme](1.2.0_Theme_Neptune.png)
![Triton Theme](1.2.0_Theme_Triton.png)
![Aria Theme (for visually impaired)](1.2.0_Theme_Aria.png)

## Batch Jobs

It's now possible to create batch jobs, which can be run either once or
on specific actions.

![Defining a batch job](1.2.0_Batch_Job_1.png)
![Executing a batch job when parts are removed by a project report](1.2.0_Batch_Job_1.png)

## Project Runs

Whenever you click on "Remove Parts from Stock" in a project report, a
project run entry is created, which reflects which parts you have used
for a project at which point in time.

## Project Overages

You can now define project overages, which are considered whenever you
remove parts from a project report. This is useful if you use a pick and
place machine and you "lose" a certain amount of parts.

## Custom exporter enhancements

You can now export m:n relations, for example, you can export
distributors for a part, which was previously not possible.

## Other features & bugfixes

For a complete list of Bugfixes refer to [the GitHub 1.2
Milestone](https://github.com/partkeepr/PartKeepr/issues?q=milestone%3A1.2)
