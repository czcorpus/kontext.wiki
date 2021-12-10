# KonText HTTP API

## Creating a query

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
      "qtype": "simple",
      "corpname": "syn2020",
      "query": "celou pravdu",
      "queryParsed": [
        [
          [
            [
              [
                "lemma",
                "sublemma",
                "word"
              ],
              "celou"
            ]
          ],
          false
        ],
        [
          [
            [
              [
                "lemma",
                "sublemma",
                "word"
              ],
              "pravdu"
            ]
          ],
          false
        ]
      ],
      "qmcase": false,
      "pcq_pos_neg": "pos",
      "include_empty": false,
      "default_attr": "",
      "use_regexp": false
    }
  ],
  "text_types": {},
  "context": {
    "fc_lemword_wsize": [-5, 5],
    "fc_lemword": "",
    "fc_lemword_type": "all" ,
    "fc_pos_wsize": [-5, 5],
    "fc_pos": [],
    "fc_pos_type": "all"
  },
  "async": false
}
```