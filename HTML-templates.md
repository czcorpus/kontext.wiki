HTML templates
==============

KonText generates its HTML output using [Cheetah templating engine](http://cheetahtemplate.sourceforge.net/). Please note that approximately from the versions 0.10.x and 0.11.x the importance of templates decreased to a point where their only purpose is to generate a HTML for the layout, React mount points and JSON-encoded data for the client application.

* [Useful classes and functions](#useful_functions)


<a name="useful_functions"></a>
Useful classes and functions
----------------------------

### <a name="state_globals" href="#state_globals">#</a> $Globals

❗️ **deprecated**

Bonito-open uses a special template variable *$globals* to keep the current concordance state. The variable contains all the necessary URL parameters encoded as a string. This is OK if you don't have to manipulate the parameters. Otherwise you have to make search & replace in the string (see the function *url_sub* in original bonito-open code) which is not very convenient.

KonText provides an alternative solution - variable *$Globals* which is in fact a wrapper around a multi-value dictionary:

```html
<a href="$Globals.update('foo', $bar).to_s()">see foo for details</a>
```

### <a name="join_params" href="#join_params">#</a> $join_params

❗️ **deprecated**

In Bonito/KonText templates it is quite a common practice to update and combine sets of URL parameters to  create links. The used chunks have miscellaneous forms (lists of pairs, strings,...). Function *$join_params* provides a simple way how to create parameter strings without having to glue individual chunks manually).

```html
<a href="$join_params($Globals.items(), [('foo', 'bar'), ('foo', 'baz')], 'x1=a&amp;x2=b')">hit</a>
```

**accepted argument types**:
  * list of 2-tuples
  * dictionary
  * string (not escaped automatically)


### <a name="update_params" href="#update_params">#</a> $update_params

```html
#set $common = [('foo', 1), ('bar', 2)]
<ul>
  <li><a href="$join_params($update_params($common, [('format', 'xml')]))">save as XML</a></li>
  <li><a href="$join_params($update_params($common, [('format', 'csv')]))">save as CSV</a></li>
</ul>
```

### <a name="to_json" href="#to_json">#</a> $to_json

This is the most important function used to export action result data for the client-application.
Please note that the function is actually expected to generate only JSON-like code - a code which is a correct JavaScript code, without commands, functions etc. but not necessarily parseable as JSON.

```js
require(['${client_model_dir}/${page_model}', 'conf'], function(pageSelf, conf) {
    conf.SortIdx = $to_json($Sort_idx);
    conf.ResultShuffled = $to_json($result_shuffled);
    conf.NumLinesInGroups = $num_lines_in_groups;
    conf.LinesGroupsNumbers = $to_json($lines_groups_numbers);
    conf.SpeakerIdAttr = $to_json($speaker_id_attr);
    conf.SpeechOverlapAttr = $to_json($speech_overlap_attr);
});
```