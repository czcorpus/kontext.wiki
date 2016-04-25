# [Plug-ins](Plug-in-API#kontext_extensions_modifications) / [user_items]

:warning: the API is fresh and is likely to change

interface: **plugins.abstract.user_items.AbstractUserItems**
type: **required**

This plug-in allows users to "bookmark" items (e.g. current corpus+subcorpus, aligned corpora etc.).

In general this can be omitted as some *corparch* plug-in implementations may provide sufficient functionality to select any corpus/subcorpus. The current implementation is not finished yet.


<a name="user_items.from_dict" href="#user_items.from_dict">#</a> AbstractUserItems.<b>from_dict(data)</b>

According to provided data it returns a proper implementation of **plugins.abstract.user_items.GeneralItem**.

**arguments:**

* data -- a dict

<a name="user_items.to_json" href="#user_items.to_json">#</a> AbstractUserItems.<b>to_json(obj)</b>

Exports a GeneralItem instance or a list of GeneralItem instances (both variants must be supported) to JSON

<a name="user_items.get_user_items" href="#user_items.get_user_items">#</a> AbstractUserItems.<b>get_user_items(user_id)</b>

Returns a list of user items (GeneralItem implementations)

**arguments:**

* user_id -- a database ID of a user

**returns:**

* a list or a compatible structure containing GeneralItem objects


<a name="user_items.add_user_item" href="#user_items.add_user_item">#</a> AbstractUserItems.<b>add_user_item(user_id, item)</b>

Adds (persistently) an item to user's list.

**arguments:**

* user_id -- a database ID of a user
* item -- an instance of GeneralItem implementation

<a name="user_items.delete_user_item" href="#user_items.delete_user_item">#</a> AbstractUserItems.<b>delete_user_item(user_id, item_id)</b>

Removes (in a persistent way) an item from user's list.

**arguments:**

* user_id -- a databse ID of a user
* item_id -- an ID of GeneralItem instance

<a name="user_items.infer_item_key" href="#user_items.infer_item_key">#</a> AbstractUserItems.<b>infer_item_key(corpname, usesubcorp, aligned_corpora)</b>

Infers a user_item key (~ id) from provided parameters (e.g. if usesubcorp is empty and so is aligned_corpora we know
for sure that the unknown item is 'corpus' and the respective key will consist only from corpname.

This is used to extract information about currently used (sub)corpus/aligned corpus.

**arguments:**

* corpname -- a canonical corpus name
* usesubcorp -- a subcorpus name
* aligned_corpora -- a list of canonical corpora names

**returns:**

* a string identifier of guessed object type