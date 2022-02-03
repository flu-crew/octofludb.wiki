# octofludb - flu-crew data management

## Big picture

`octofludb` is designed to automatically retrieve and clean all data needed for routine IVA work and then to make it readily accessible.

`octofludb` is based on a triplestore graph database that is queriable via SPARQL. I chose this database rather than a relational database (e.g., SQL) for several reasons:
 
 * New tables of data linking strains or segments to new metadata may be easily added without modifying a schema.

 * Complex nested data, such as the data from GenBank, can be trivially loaded.

 * Data can be modularly parsed into triples.

 * SPARQL queries are simpler than SQL queries, no table joins are required.

 * SPARQL databases support the inference of new data based on simple ontologies.

I will introduce `octofludb` with a series of four sets of examples:

 * how to pull data from an up-to-date database.

 * how to update the database and load custom data.

 * what can go wrong, how to diagnose problems, and how to fix them.

 * how `octofludb` is used in monthly WGS selections, quarterly reports, `octoflushow` data prep, and offlu.

## Pulling data from an up-to-date database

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

How do we know what links are available? These can be queried.



## Routine reports

`octofludb report masterlist` returns a table containing all surveillance data. It is exactly the table that is used by `octoflushow` and is the initial input to the quarterly reports.

`octofludb report monthly 2022 2` will return all surveillance strains for the given year and month (February 2022 in this case). This command is used to gather the input required for monthly WGS selections.