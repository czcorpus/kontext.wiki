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
}
```

## Request body arguments

| name                  | required / default                  |   description                                                 |
|-----------------------|-------------------------------------|---------------------------------------------------------------|
| corpname              | :eight_spoked_asterisk:             | `null` or name of user's subcorpus                            |
| usesubcorp            | ""                                  | a positive number specifying size of the resulting page       |
| aligned_corpora       | []                                  | a positive number specifying size of the resulting page       |
| subcname              | :eight_spoked_asterisk:             | `kwic\|sen\|align` (`align` applies only for parallel corpora)|
| description           | ""                                  | a positive number specifying size of the resulting page       |
| form_type             | :eight_spoked_asterisk:             | valid values are "tt-sel"/"within"/"cql"                      |
| text_types            | required when `form_type` = `tt-sel`| a positive number specifying size of the resulting page       |
| within                | required when `form_type` = `within`| a positive number specifying size of the resulting page       |
| cql                   | required when `form_type` = `cql`   | a positive number specifying size of the resulting page       |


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

