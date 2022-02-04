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

How do we know what links are available? See the [[Schema]] page.

SPARQL queries do not have the table join operations that are so common in relational databases. Instead, data is accessed by specifying links between nodes.

```sparql
PREFIX f: <https://flu-crew.org/term/>

SELECT DISTINCT
    ?strain
    ?gl_clade
    ?date
WHERE {
    # only strain nodes have a "host" edge, that is, the domain of host is strain
    ?sid f:host "swine" .
    ?sid f:strain_name ?strain .
    ?sid f:date ?date .

    # link from strain node to segment node
    ?sid f:has_segment ?gid .

    # get the global clade
    ?gid f:gl_clade ?gl_clade .
}
LIMIT 10
```

This returns:

```
A/swine/Indiana/A01812319/2021  1A.1.1  2021-12-04
A/swine/Iowa/A02246903/2021     3.2010.1        2021-12-14
A/swine/Iowa/A02246905/2021     1A.3.3.3        2021-12-21
A/swine/Iowa/A02246996/2021     1A.3.3.3        2021-11-18
A/swine/Iowa/A02248046/2021     3.1990.4.1      2021-12-01
A/swine/Kansas/A02246904/2021   1A.1.1  2021-12-22
A/swine/Kansas/A02246997/2021   1A.1.1  2021-11-17
A/swine/Michigan/A02246908/2021 3.1990.4.1      2021-12-30
A/swine/Minnesota/A02246901/2021        1B.2.1  2021-12-07
A/swine/Minnesota/A02246902/2021        3.2010.1        2021-12-15
```

If you look at the [[Schema]] diagram, you can find that the properties `genbank_id` and `epi_id` are both sub-properties of `seqid`. Similarly `collection_date` is a sub-property of `date`. Also, both `country` and `state` are sub-properties of `LocatedIn`.

The sub-property relationship is specified with the rdfs:subPropertyOf link between the two properties. The meaning of the relationship can be described as follows:

If p relates A to B, and if p is a subPropertyOf q, then q also relates A to B. This may be written as a logical rule (where premises are above the line and the conclusions are under the line):

```
 ?A ?p ?B
 ?p rdfs:subPropertyOf ?q
 ----------------------
 ?A ?q ?B
```

Substituting in concrete values, we can say:

```
 strain_A f:genbank_id "OM123456"
 f:genbank_id rdfs:subPropertyOf f:seqid
 ----------------------------------------
 strain_A f:seqid "OM123456"
```

Since both genbank and epiflu ids are sub-properties of `seqid`, then we can simply query for the seqid edge and get both. This allows us to search against both genbank and gisaid data at the same time.

```sparql
PREFIX f: <https://flu-crew.org/term/>

SELECT DISTINCT
    ?strain
    ?seqid  # either genbank OR epiflu ids
    ?date
WHERE {
    ?sid f:host "swine" .
    ?sid f:strain_name ?strain .
    ?sid f:date ?date .
    ?sid f:has_segment ?gid .
    ?gid f:seqid ?seqid .
}
LIMIT 10
```

A more advanced usage of subproperties and the `owl:TransitiveProperty` type is shown below:

```sparql
PREFIX f: <https://flu-crew.org/term/>
PREFIX world: <https://flu-crew.org/geo/country/>

SELECT DISTINCT
    ?strain
    ?country_code
    ?country_name
WHERE {
    ?sid f:strain_name ?strain .
    ?sid f:country ?country .
    ?sid f:locatedIn world:EasternAfrica .
    ?country f:name ?country_name .
    ?country f:code ?country_code .
}
```

This pulls all strains that are from African countries. Note that the raw data never says the particular strains are from Eastern Africa, rather we have only the country names. The `geography.ttl` file stored in the `octofludb` package (`/octofludb/data/geography.ttl`) assigns the `world:locatedIn` relationship between each country and its region. For example, Uganda is located in Eastern Africa and Eastern African is located in Africa and Africa is located on Earth. Adding county or city level data would only require mapping the country or city to the nearest level up in the geography hierarchy.

**aggregates**

**filter**

**regex**

**fasta**

## Routine updates and custom data

`octofludb pull` is the base command for updating the database. It may take most of a day to run the first time, since it must pull all flu data from genbank and classify all the swine data with octoFLU. However, subsequent runs are much faster.

I usually update the database once a month just before handling WGS selections. The command I use is, `octofludb pull --nmonths=2`. The command pulls the last two months of data from Genbank (more than necessary, but more doesn't hurt). It will also run octoFLU to classify all unclassified swine strains, find antigenic motifs, fill in missing subtype data, etc. It may be a good idea to clear the last two months of cached genbank data before running `octofludb pull`. This may be done by deleting the two most recent `$OCTOFLUDB_HOME/build/.gb_YEAR-MONTH.ttl` files.

## Routine reports

`octofludb report masterlist` returns a table containing all surveillance data. It is exactly the table that is used by `octoflushow` and is the initial input to the quarterly reports.

`octofludb report monthly 2022 2` will return all surveillance strains for the given year and month (February 2022 in this case). This command is used to gather the input required for monthly WGS selections.

## Troubleshooting

All data that is uploaded to the database is stored in the `$OCTOFLUDB_HOME/build` folder as a `*.ttl` file. You can grep these files to see where specific info came from. This is a poor substitute for real provenance handling, but I leave the implementation of that as an exercise for the reader.