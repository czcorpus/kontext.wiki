HTML templates
==============

In recent KonText versions, HTML templates are used to dump data required by client-side application and to define a basic page layout. The rest is generated on client-side using React.

To dump a specific value to client, use method *$to_json*. Please note that the function is actually expected to generate only JSON-like code - a code which is a correct JavaScript code, without commands, functions etc. but not necessarily parseable as JSON.

```js
require(['${client_model_dir}/${page_model}', 'conf'], function(pageSelf, conf) {
    conf.SortIdx = $to_json($Sort_idx);
    conf.ResultShuffled = $to_json($result_shuffled);
    conf.LinesGroupsNumbers = $to_json($lines_groups_numbers);
    conf.SpeakerIdAttr = $to_json($speaker_id_attr);
    conf.SpeechOverlapAttr = $to_json($speech_overlap_attr);
});
```