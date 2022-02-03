I will introduce `octofludb` with a series of four sets of examples:

 * how to write queries to access data in an up-to-date database.

 * how to update the database and load custom data.

 * how `octofludb` is used in monthly WGS selections, quarterly reports, `octoflushow` data prep, and offlu.

 * what can go wrong, how to diagnose problems, and how to fix them.

## Writing queries

I will introduce a series of progressively more complicated queries and explain how they work and the expected output.

```sparql
PREFIX f: <https://flu-crew.org/term/>

SELECT DISTINCT
    ?strain
    ?date
WHERE {
    ?sid f:host "swine" .
    ?sid f:strain_name ?strain .
    ?sid f:date ?date .
}
LIMIT 10
```

This SPARQL query can be run as follows:
```
$ octofludb query 101.rq
A/pigeon/Hubei/S265/2017        2017-11-06
A/swine/Denmark/18-13002-73_HA/2018     2018-09-20
A/swine/Denmark/18-13002-73_M/2018      2018-09-20
A/swine/Denmark/18-13002-73_NA/2018     2018-09-20
A/swine/Denmark/18-13002-73_NP/2018     2018-09-20
A/swine/Denmark/18-13002-73_NS/2018     2018-09-20
A/swine/Denmark/18-13002-73_PA/2018     2018-09-20
A/swine/Denmark/18-13002-73_PB1/2018    2018-09-20
A/swine/Denmark/18-13002-73_PB2/2018    2018-09-20
A/swine/Denmark/18-13002-80_HA/2018     2018-09-20
```

How do we know what links are available? See the [[Exploring links]] page.

<div style="width: 640px; height: 1024px; margin: 10px; position: relative;"><iframe allowfullscreen frameborder="0" style="width:640px; height:1024px" src="https://lucid.app/documents/embeddedchart/6485a976-248a-4d92-ac83-0590e66cde9a" id="VRdQUgok-Lm-"></iframe></div>

## Routine updates and custom data

## Routine reports

`octofludb report masterlist` returns a table containing all surveillance data. It is exactly the table that is used by `octoflushow` and is the initial input to the quarterly reports.

`octofludb report monthly 2022 2` will return all surveillance strains for the given year and month (February 2022 in this case). This command is used to gather the input required for monthly WGS selections.

## Troubleshooting