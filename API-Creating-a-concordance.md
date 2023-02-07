# HTTP API / Creating a concordance

While it is possible to use both *simple* and *advanced* query types, it is **strongly advised to use the advanced query variant** when dealing with the API as the query is much easier to encode. The *simple* variant is meant to be simple for web interface users which is paid off by query's complex internal structure and evaluation.

## Request

* URL: `/query_submit?format=json`
* HTTP Method: `POST`
* content type: `application/json`

### Body (all properties)

```json
{
  "type": "concQueryArgs",
  "maincorp": "syn2020",
  "usesubcorp": null,
  "viewmode": "kwic",
  "pagesize": 40,
  "attrs": ["word","tag"],
  "attr_vmode": "visible-kwic",
  "base_viewattr": "word",
  "ctxattrs": [],
  "structs": ["text","p","g"],
  "refs": [],
  "fromp": 0,
  "shuffle": 0,
  "queries": [
    {
      "qtype": "advanced",
      "corpname": "syn2020",
      "query": "[word=\"celou\"] [lemma=\"pravda\"]",
      "pcq_pos_neg": "pos",
      "include_empty": false,
      "default_attr":"word"
    }
  ],
  "text_types": {
    "doc.txtype_group": ["FIC: beletrie", "NMG: publicistika"]
  },
  "context":
  {
    "fc_lemword_wsize": [-5, 5],
    "fc_lemword": "",
    "fc_lemword_type": "all",
    "fc_pos_wsize": [-5, 5],
    "fc_pos": [],
    "fc_pos_type": "all"
  },
  "async": false
}
```

### Body (minimal version)

```json
{
  "type": "concQueryArgs", 
  "queries": [
    {
      "qtype": "advanced",
      "corpname":"syn2020",
      "query": "[word=\"celou\"] [lemma=\"pravda\"]"
    }
  ]
}
```

## Request body arguments

| name                  | required / default |   description                                                 |
|-----------------------|---------|---------------------------------------------------------------|
| type                  |  :eight_spoked_asterisk:   | this is always a constant `concQueryArgs`                          |
| usesubcorp            | `null`    | `null` or name of user's subcorpus                                 |
| viewmode              | `kwic`    | `kwic\|sen\|align` (`align` applies only for parallel corpora)           |
| pagesize              |  `40`   | a positive number specifying size of the resulting page            |
| attrs                 |  `word`   | a list of KWIC's positional attributes to be retrieved                |
| ctxattrs              |  `word`   | a list of non-KWIC positional attributes to be retrieved          |
| attr_vmode            |  `visible-kwic`   | `visible-all\|visible-kwic\|visible-multiline\|mouseover` - this is useful mostly for GUI clients  |
| base_viewattr         |  `word`   | the main attribute the flow of text will be based on               |
| structs               |  `null`   | a list (possibly empty) of structural attributes to be shown       |
| refs                  | `null`    | a list (possibly empty) of additional metadata attached to each row |
| fromp                 |  `0`   | a number specifying a starting page                                |
| shuffle               | `0`    | `0\|1`, if `1` the the lines will be shuffled (this negatively affects performance) |
| queries               | :eight_spoked_asterisk:    | a list of objects, each for active corpus (normally 1 item, for aligned corpora > 1) |
| queries[].qtype         | :eight_spoked_asterisk:    | `advanced` (strongly advised, see introduction of the section) |
| queries[].corpname      | :eight_spoked_asterisk:    | a corpus identifier |
| queries[].query         | :eight_spoked_asterisk:    | A JSON-encoded CQL query (e.g. `[word=\"their\"] [lemma=\"truth\"]`)            |
| queries[].pcq_pos_neg   | `pos`    | applies for aligned corpora queries                                |
| queries[].include_empty | `false`    | `true\|false`                                                       |
| queries[].default_attr  | `word`    | a positional attribute applied for simplied CQL expressions (e.g. with default attribute `word` one can write `"foo"` instead of `[word="foo"]`)        |                                                               |
| text_types              | `{}`  | an object to restrict search to specified structural attributes and their respective values |

## Response

* HTTP status: `201 Created` (if without errors)
* content type: `application/json`

```json
{
  "size": 110,
  "finished": true,
  "conc_args": {
    "maincorp": "syn2020",
    "viewmode": "kwic",
    "pagesize": 40,
    "attrs": "word,tag",
    "attr_vmode": "visible-kwic",
    "base_viewattr": "word",
    "structs": "text,p,g"
  },
  "query_overview": {
  },
  "Q": [ "~gUgICee6K2ka" ],
  "conc_persistence_op_id": "gUgICee6K2ka"
}
```

### Important entries

| name                   | description                                                           |
|------------------------|-----------------------------------------------------------------------|
| size                   | size of the resulting concordance (in tokens)                         |
| finished               | if querie's `async` is set to `true` (which is recommended for API clients) then this is always `true`                |
| conc_persistence_op_id | a public ID of the resulting concordance                              |
| conc_args              | additional parameters affecting how the concordance is displayed      |

