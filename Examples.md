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

[[/images/octofludb.png]]

## Routine updates and custom data

`octofludb pull` is the base command for updating the database. It may take most of a day to run the first time, since it must pull all flu data from genbank and classify all the swine data with octoFLU. However, subsequent runs are much faster.

I usually update the database once a month just before handling WGS selections. The command I use is, `octofludb pull --nmonths=2`. The command pulls the last two months of data from Genbank (more than necessary, but more doesn't hurt). It will also run octoFLU to classify all unclassified swine strains, find antigenic motifs, fill in missing subtype data, etc. It may be a good idea to clear the last two months of cached genbank data before running `octofludb pull`. This may be done by deleting the two most recent `$OCTOFLUDB_HOME/build/.gb_YEAR-MONTH.ttl` files.

## Routine reports

`octofludb report masterlist` returns a table containing all surveillance data. It is exactly the table that is used by `octoflushow` and is the initial input to the quarterly reports.

`octofludb report monthly 2022 2` will return all surveillance strains for the given year and month (February 2022 in this case). This command is used to gather the input required for monthly WGS selections.

## Troubleshooting
