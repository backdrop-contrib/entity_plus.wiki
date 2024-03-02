* This module introduces a unique place for metadata about entity properties:
  `hook_entity_property_info()`, whereas `hook_entity_property_info()` may be
  placed in your module's `{YOUR_MODULE}.info.inc` include file. For details
  have a look at the API documentation, i.e. `hook_entity_property_info()` and
  at http://drupal.org/node/878876.

* The information about entity properties contains the data type and callbacks
  for how to get and set the data of the property. That way the data of an
  entity can be easily re-used, e.g. to export it into other data formats like
  XML.

* For making use of this information (metadata) the module provides some
  wrapper classes which ease getting and setting values. The wrapper supports
  chained usage for retrieving wrappers of entity properties, e.g. to get a
  node author's mail address one could use:

```
  $wrapper = entity_metadata_wrapper('node', $node);
  $wrapper->author->mail->value();
```

  To update the user's mail address one could use

  `$wrapper->author->mail->set('sepp@example.com');`

  or

  `$wrapper->author->mail = 'sepp@example.com';`

  The wrappers always return the data as described in the property
  information, which may be retrieved directly via entity_plus_get_property_info()
  or from the wrapper:

  `$mail_info = $wrapper->author->mail->info();`

  In order to force getting a textual value sanitized for output one can use,
  e.g.

     `$wrapper->title->value(array('sanitize' => TRUE));`

  to get the sanitized node title. When a property is already returned
  sanitized by default, like the node body, one possibly wants to get the
  not-sanitized data as it would appear in a browser for other use-cases.
  To do so one can enable the 'decode' option, which ensures for any sanitized
  data the tags are stripped and HTML entities are decoded before the property
  is returned:

     `$wrapper->body->value->value(array('decode' => TRUE));`

  That way one always gets the data as shown to the user. However if you
  really want to get the raw, unprocessed value, even for sanitized textual
  data, you can do so via:

    `$wrapper->body->value->raw();`

## Additional examples of usage
This is a copy-paste of a [forum question and answer](https://forum.backdropcms.org/forum/entity-metadata-wrappers-usage-questions).



<blockquote>1. What does it return if a field value isn't set?</blockquote>

<p>Running <code class="php">$wrapper-&gt;field_my_field-&gt;value()</code> returns empty if the field has cardinality == 1, or an empty array if the cardinality &gt; 1 or unlimited.&nbsp;</p>

<p>If you try to run&nbsp;<code class="php">$wrapper-&gt;field_my_field-&gt;value()</code> and the field doesn't exist in the node or entity, then you get a fatal error. So, if you are not sure if the field exists, it's a good idea to do <code class="php">if(isset($wrapper-&gt;field_my_field)) {}</code>&nbsp;isset will check if the field exists in the entity.</p>

<blockquote>2. How to set values for multivalued fields? Looking at the return value for such a field (as an array) I am wondering if I can just assign the array value to it, like this: <code>$wrapper-&gt;field_name = $my_array;</code></blockquote>

<p>Yes, you can do that. The array contains the values for each item of a multivalue field. Or you can do this:</p>

<p><code>$wrapper-&gt;field_name[$delta] = $my_value;</code></p>

<p>Where $delta is the delta of the multivalue field. BTW, to get the value you can also do&nbsp;<code>$wrapper-&gt;field_name[$delta]-&gt;value()</code> and you'll get the value stored in that delta.</p>

<blockquote>3. How about for entity reference (taxonomy) fields? In this case, would I be assigning to something like this: <code>$wrapper-&gt;field_name-&gt;tid = $my_value;</code></blockquote>

<p>No. The beauty of EMW is that you don't need to worry about the column name (tid), so the right way is:</p>

<p><code>$wrapper-&gt;field_term_reference = $my_value;</code></p>

<p>Where <code>$my_value&nbsp;</code>is the TID (numerical). But you can also assign a fully loaded term! So this would work too:</p>

<pre class="php">
$term = taxonomy_term_load(2);
$wrapper-&gt;field_term_reference = $term;</pre>

<p>Same thing for entity reference fields.</p>

<blockquote>4. And what if the entity reference field in #3 can have multiple values?</blockquote>

<p>If it's a multivalue entity reference, you can do, for example:</p>

<pre class="php">
$target_ids = array(2, 4, 8);
$wrapper-&gt;field_entity_references = $target_ids;</pre>

<p>OR</p>

<pre class="php">
$wrapper-&gt;field_entity_references[0] = 2;
$wrapper-&gt;field_entity_references[1] = 4;
$wrapper-&gt;field_entity_references[2] = 8;</pre>

<p>Or even assign a fully loaded array of entities instead of the entity IDs.</p>

<blockquote>Plus, do I need to check that the new value is not a duplicate?</blockquote>

<p>Yes, you do. I often do this</p>

<pre class="php">
$target_ids = $wrapper-&gt;field_entity_references-&gt;raw(); // the method "raw()" will give me an array of target IDs, rather than an array of fully loaded entities
$target_ids[] = $my_new_value;
$target_ids = array_unique($target_ids); // This will assure there are no duplicate ids.
$wrapper-&gt;field_entity_references = $target_ids;</pre>

<p>&nbsp;</p>
