HTML templates
==============

* [Filters](#filters)
* [Useful classes and functions](#useful_functions)


<a name="filters"></a>
Filters
-------

Filters are located in module **templating/filters**. To use these filters a template must import them. E.g.:

```
#from templating.filters import *
```

### <a name="filter_shortener" href="#filter_shortener">#</a> $Shortener

Cuts a string to a given length.

**arguments**:
  * length -- max. (if nice=True) or exact (if nice=False) length of the output string
  * nice -- if True then the filter tries to preserve words and makes the final length at most equal to the *length* argument; default is *False*
  * suffix -- a string appended to the output string to indicate that the original has been trimmed; default is *...*

```html
<label>
#filter $Shortener#${idx.label, length=20, nice=True, suffix='...'}#end filter#
</label>
```

### <a name="filter_jsonize" href="#filter_jsonize">#</a> $Jsonize

Dumps a Python *dict* into a JSON-encoded object.

```html
<script type="text/javascript">
var data = #filter $Jsonize#$server_data#end filter#;
</script>
```

### <a name="filter_datetime" href="#filter_datetime">#</a> $Datetime

Converts a Python *datetime* object into a localized string.

```html
<li>created: #filter $Datetime#$a_datetime_object#end filter#</li>
```

<a name="useful_functions"></a>
Useful classes and functions
----------------------------

### <a name="state_globals" href="#state_globals">#</a> $Globals

Bonito-open uses a special template variable *$globals* to keep the current concordance state. The variable contains all the necessary URL parameters encoded as a string. This is OK if you don't have to manipulate the parameters. Otherwise you have to make search & replace in the string (see the function *url_sub* in original bonito-open code) which is not very convenient.

KonText provides an alternative solution - variable *$Globals* which is in fact a wrapper around a multi-value dictionary:

```html
<a href="$Globals.update('foo', $bar).to_s()">see foo for details</a>
```

### <a name="join_params" href="#join_params">#</a> $join_params

In Bonito/KonText templates it is quite a common practice to update and combine sets of URL parameters to  create links. The used chunks have miscellaneous forms (lists of pairs, strings,...). Function *$join_params* provides a simple way how to create parameter strings without having to glue individual chunks manually).

```html
<a href="$join_params($Globals.items(), [('foo', 'bar'), ('foo', 'baz')], 'x1=a&amp;x2=b')">hit</a>
```

**accepted argument types**:
  * list of 2-tuples
  * dictionary
  * string (not escaped automatically :exclamation:)


### <a name="update_params" href="#update_params">#</a> $update_params

```html
#set $common = [('foo', 1), ('bar', 2)]
<ul>
  <li><a href="$join_params($update_params($common, [('format', 'xml')]))">save as XML</a></li>
  <li><a href="$join_params($update_params($common, [('format', 'csv')]))">save as CSV</a></li>
</ul>
```