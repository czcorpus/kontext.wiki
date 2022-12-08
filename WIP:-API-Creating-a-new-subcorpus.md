# HTTP API / Creating a new subcorpus

## Request

* URL: `/subcorpus/create?format=json`
* HTTP Method: `POST`
* content type: `application/json`

### Body

```json
{
  "form_type": "tt-sel|within|cql",
  "corpname": "syn2020",
  "subcname": "new_subcorpus_name",
  "description": "blablabla",
  "text-types": {
    "tt1": ["value11", "value12"],
    "tt2": ["value21"],
  },
  "within": [
    {
      "a": "b",
      "c": false
    },
    {
      "c": true
    }
  ],
  "cql": "[lemma=\"povědět\"]"
}
```

## Request body arguments

| name                  | required / default                  |   description                                                 |
|-----------------------|-------------------------------------|---------------------------------------------------------------|
| corpname              | :eight_spoked_asterisk:             | corpus that will be used to create new subcorpus              |
| usesubcorp            | ""                                  | TODO                                                          |
| aligned_corpora       | []                                  | TODO                                                          |
| subcname              | :eight_spoked_asterisk:             | new subcorpus name                                            |
| description           | ""                                  | new subcorpus description                                     |
| form_type             | :eight_spoked_asterisk:             | method used to create subcorpus (`tt-sel`/`within`/`cql`)     |
| text_types            | required when `form_type` = `tt-sel`| text types and their values defining new subcorpus            |
| within                | required when `form_type` = `within`| within query defining new subcorpus                           |
| cql                   | required when `form_type` = `cql`   | cql query defining new subcorpus                              |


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

