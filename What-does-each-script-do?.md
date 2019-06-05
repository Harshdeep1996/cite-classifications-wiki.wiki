The dataset we are working in this repository is based on the Wikipedia XML dump.

An example of this can be something like this:

```
<page>
  <title>Talk:Page title</title>
  <id>686</id>
  <revision>
    <timestamp>2001-01-15T14:03:00Z</timestamp>
    <contributor><ip>10.0.0.2</ip></contributor>
    <comment>hey</comment>
    <text>i was editing [citation1] and they were writing [citation2]</text>
    <id>0420</id>
    <parentid>0421</parentid>
  </revision>
  </page>
</mediawiki>
```

### What does `get_data.py` do?

This script takes the raw XML wiki file as input and then outputs a parquet file which contains the `id`, `title`, `revision's id and parent id`. We are interested in the revision id and parent id since it has been used by previous datasets such as `Citation Identifiers` and we would like to check it against this.

On the `text's content`, we run the `get_citations` methods from `helpers.py` which looks for wiki templates matching the citation names like cite web, cite news etc.

One of the output rows would look like this:

| id    | title             | citations              | r_id | r_parentid |
|-------|-------------------|------------------------|------|------------|
| 686   | Talk:Page Title   | citation1              |0420  | 0421       |
| 686   | Talk:Page Title   | citation2              |0420  | 0421       |

### What does `get_generic_tmpl.py` do?

One of the problems we are trying to address with this project is to map 2 different citation templates to a generic template.

For example for the citations:

```
{{cite template name |author=Harshdeep  |url=http://en.wikipedia.org/ |access-date=February 17, 2006}},
{{cite template name |creator=Harshdeep |url=http://en.wikipedia.org/ |access-date=February 17, 2006}}
```

`author` and `creator` should be mapped both to `author`. The script leads to a dictionary output with similar sections for each of the citation template:

```
{'author': 'Harshdeep', 'URL': 'http://en.wikipedia.org/', 'accessdate': 'February 17, 2006'}
```
So each of the citations in wikicode are translated into dictionary structure with keys which are similar for all citation templates.

### What does `get_citation_keys.py` do?

This script breaks the dictionary structure shown above into different columns. So, for the above dictionary, the table will have separate columns for `author`, `URL` and `accessdate`. This is done so that it is easier to do analysis on the dataset which can be used for further future publication.

The script also converts the parquet file into csv file so that one can use Pandas to experiment on the dataset.

### The notebook which sanitizes our work:

- The description of this notebook will be `updated soon`.


### How do you run the test harness?

**To run existing code:**

1. To run the tests: `python -m unittest tests.<name_of_the_test_script>`
2. All the constant values would be contained in `scripts/const.py` and all the helper functions in `scripts/helpers.py`