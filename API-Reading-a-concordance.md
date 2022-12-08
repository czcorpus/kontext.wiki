# HTTP API / Reading a concordance

To view a concordance, one must have a concordance ID (see `conc_persistence_op_id` argument in the [previous section](API-Creating-a-concordance)).

## Request

* URL: `/view`
* HTTP Method: `GET`

## URL query arguments

| name       |  description                                                     |
|------------|------------------------------------------------------------------------|
| q          | concordance persistence ID; the value must have a `~` prefix to distinct fully stored queries from legacy/NoSkE ones |
| format     | for API use, `json` is required (without it, an HTML page is returned  |

## Response

(only a subset of the most important entries is shown below)

```json5
{
  "kwiclen": 2,
  "Lines": [
    {
      "Left": [],  // see the following section for the description
      "Kwic": [],  // ditto
      "Right": []  // ditto
    },
    {
      "Left": ["..."],
      "Kwic": ["..."],
      "Right": ["..."]
    }
  ],
  "conc_persistence_op_id": "RSiw4GIgW08s",
  "concsize": 115,
  "result_arf": 51.31,
  "result_relative_freq": 0.94
}
```

The format of `Left`, `Kwic`, `Right` entries is as follows:

```json5
[
  {
    "str": "setměním", 
    "class": "", 
    "tail_posattrs": ["setmění", "NNNS7-----A----"]
  }
  // other items/positions
]
```

| attribute | description                                                                                                     |
|---------------|-------------------------------------------------------------------------------------------------------------|
| str           | value of the token (or structure - e.g. `<p>`)                                                              |
| class         | type of the value - empty string (normal token), `col0 coll` (for KWIC), `strc` (structure)                 |
| tail_posattrs | additional positional attributes for the position (e.g. tag, lemma,...) - based on `attrs`, `structattrs` and `attr_vmode` |
