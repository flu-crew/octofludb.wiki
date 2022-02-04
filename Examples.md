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

Next I will walk through a big example

```sparql
PREFIX onto: <http://www.ontotext.com/>
PREFIX f: <https://flu-crew.org/term/>

SELECT DISTINCT
  (GROUP_CONCAT(DISTINCT ?seqid; separator="+") as ?seqids)
  ?strain
  # The subtypes should only be different if the samples are mixed
  (GROUP_CONCAT(DISTINCT ?subtype; separator="+") as ?subtypes)
  # These host and country shouldn't differ between samples, but stranger things happen
  (GROUP_CONCAT(DISTINCT ?host; separator="+") as ?hosts)
  (GROUP_CONCAT(DISTINCT ?country; separator="+") as ?countrys)
  # The clades should also only differ in mixed samples
  (GROUP_CONCAT(DISTINCT ?clade; separator="+") as ?clades)
  (GROUP_CONCAT(DISTINCT ?wgs; separator="+") as ?wgss)
  # This is the collection date, not the deposit date, so the earliest sequence
  # is the relevant one. Later dates may appear if the original sample is
  # resequenced.
  (MIN (?date) as ?earliest_date)
  ?seq
FROM onto:disable-sameAs
WHERE {
  ?sid f:strain_name ?strain .
  ?sid f:host ?host .
  # The country code is the ISO standard 3-letter code
  ?sid f:country/f:code ?country .
  ?sid f:date ?date .
  ?sid f:subtype ?subtype .

  FILTER(?host = "swine") .

  # Get the date the sequence was deposited. Genbank and GISAID store the data
  # in different fields, so take the union of the two.
  {
    ?gid f:create_date ?subdate .
  } UNION {
    ?sid f:submission_date ?subdate .
  }

  FILTER(
    # keep data in the 6 month range
    # The last offlu season ended in 2021-07-01, so that is where the new range starts
    (?subdate > "2021-07-01"^^xsd:date && ?subdate < "2021-12-15"^^xsd:date)
  ) .

  ?sid f:has_segment ?gid .
  ?gid f:segment_name "HA" .
  # Get the global clade (e.g, H3.1990.1 or 1A.1.1) as determined by octoFLU
  OPTIONAL { ?gid f:gl_clade ?clade . }
  ?gid f:seqid ?seqid .
  ?gid f:dnaseq ?seq .

  OPTIONAL {
    ?sid f:has_segment ?pb2 .
    ?pb2 f:segment_name "PB2" .

    ?sid f:has_segment ?pb1 .
    ?pb1 f:segment_name "PB1" .

    ?sid f:has_segment ?pa .
    ?pa f:segment_name "PA" .

    ?sid f:has_segment ?np .
    ?np f:segment_name "NP" .

    ?sid f:has_segment ?m .
    ?m f:segment_name "M" .

    ?sid f:has_segment ?ns .
    ?ns f:segment_name "NS" .
  }

  BIND (IF(BOUND(?pb2) && BOUND($pb1) && BOUND(?pa) && BOUND(?np) && BOUND(?m) && BOUND(?ns), "WGS", "") AS ?wgs)
}
GROUP BY ?strain ?seq
```

There is a lot to unwrap here. First, the final column returned is DNA sequence. `octofludb` a special option, `--fasta`, for taking the final column and interpreting it as sequence in a FASTA file:

```
$ octofludb query --fasta 106.rq | smof clean -t n -drux | head
>OL672708|A/swine/Indiana/A01812318/2021|H1N1|swine|USA|1A.3.3.3||2021-10-20
CTAGTTCGAACAATGGGACGTGTTACCCAGGAGATTTCATCAATTATGAAGAGCTAAGAGAACAGTTAAGCTCAGTGTCT
TCATTTGAAAAATTTGAGATATTCCCCAAGACTAGTTCATGGCCCAAACATGAAACAAACAAAGGTGTAACGGCAGCATG
CCCACATGCTGGGAAAAACAGCTTCTACAAAAATTTAATATGGCTGGTCAAAAAGGAGAATTCATATCCAAAGATCAACA
TATCCTACACTAACAATAAAGGGAAGGAAGTTCTTGTGCTATGGGCCATTCACCATCCACCTACCAGCACCGATCAACAA
AGTCTCTACCAAAATGCAAATTCCTATGTTTTTGTGGGGTCACCAAAATACAGCAGGAAGTTCGAGCCAGAAATAGCAAC
```

I used `smof` here to clean up the FASTA file.

To avoid duplicate sequences, we *aggregate* on the fields `strain` and `seq`. This guarantees that every column has a unique `strain`/`seq` pair. For every other field, some aggregation function must be specified in the SELECT clause. The `GROUP_CONCAT` function concatenates repeated terms. The `MIN` function takes the smallest value (in the case above, this is the earliest date).

This example also introduces the `OPTIONAL` term. As the name suggests, `OPTIONAL` is used to wrap links that may not be defined. It is usually a good idea to wrap anything that could conceivably be missing in `OPTIONAL`. Above, I wrap the global clade. If this is missing for any strain, then I know that I need to add in missing clade information. If I did not wrap it in `OPTIONAL`, the entries with missing global clades would not even appear in the returned FASTA file and I would likely not notice their absence. Silently missing data in this way is one of the main sources of errors in a query.

The `FILTER` keyword is used to (surprise) filter the rows. In the query above, I filter by submission date and host.

The `UNION` keyword is used to match against alternative patterns. In this example, gisaid stores submission dates as `submission_date` and genbank stores it as `create_date`, so I accept either. A better solution might be to set `create_date` as a sub-property of `submission_date` and vice versa. This would allow either term to be used. Yet another alternative would be to munge `create_date` from genbank to `submission_date` in the Python preprocessing done within the `octofludb` package.

## Routine updates and custom data

`octofludb pull` is the base command for updating the database. It may take most of a day to run the first time, since it must pull all flu data from genbank and classify all the swine data with octoFLU. However, subsequent runs are much faster.

I usually update the database once a month just before handling WGS selections. The command I use is, `octofludb pull --nmonths=2`. The command pulls the last two months of data from Genbank (more than necessary, but more doesn't hurt). It will also run octoFLU to classify all unclassified swine strains, find antigenic motifs, fill in missing subtype data, etc. It may be a good idea to clear the last two months of cached genbank data before running `octofludb pull`. This may be done by deleting the two most recent `$OCTOFLUDB_HOME/build/.gb_YEAR-MONTH.ttl` files.

## Routine reports

`octofludb report masterlist` returns a table containing all surveillance data. It is exactly the table that is used by `octoflushow` and is the initial input to the quarterly reports.

`octofludb report monthly 2022 2` will return all surveillance strains for the given year and month (February 2022 in this case). This command is used to gather the input required for monthly WGS selections.

## Troubleshooting

All data that is uploaded to the database is stored in the `$OCTOFLUDB_HOME/build` folder as a `*.ttl` file. You can grep these files to see where specific info came from. This is a poor substitute for real provenance handling, but I leave the implementation of that as an exercise for the reader.