For a flexible rendering, we support replacing texts in the predefined
text strings for the renderer. This is available to every renderer as a
special class (PartKeepr\\Printing\\Utils\\Placeholder) for Plugin
developers. For users this has the advantage to alwayse have the same
codewords which will be replaced. However the surrounding is dependent
on the plugin. For e.g. for the DefaultPDFRenderer these surrounding is
a \!\! , so a replacement looks like \!\!id\!\!.

## Additional formatting of data

The data returned by the replacement can be configured to use a
sprintf() [1](http://php.net/manual/en/function.sprintf.php) format
string. This format string is appended with a ',' to the field name. For
e.g. if you need a 6 digit wide 0 padded id, use \!\!id,%06d\!\!.

## Replacements for Parts

<table>
<thead>
<tr class="header">
<th><p>Codeword</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>id</p></td>
<td><p>The internal id of the database. E.g. 5</p></td>
</tr>
<tr class="even">
<td><p>barcodeId</p></td>
<td><p>This id should be used for barcodes to get an easy to map and PartKeepr wide unique id for your object. For the moment, the format of this id is: ObjectId * 10 + ObjectType. ObjectId is the system wide unique id for the object (the same like the id above). The additional offset ObjectType will be used to determine the type of the object. For the moment the following assignments are used:</p>
<ul>
<li>1 for Parts</li>
<li>2 for StorageLocations</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>name</p></td>
<td><p>The name of the part.</p></td>
</tr>
<tr class="even">
<td><p>internalNumber</p></td>
<td><p>The internal part number field.</p></td>
</tr>
<tr class="odd">
<td><p>description</p></td>
<td><p>The description for the part.</p></td>
</tr>
<tr class="even">
<td><p>categoryFull</p></td>
<td><p>The category including its path as you can see it in the parts list.</p></td>
</tr>
<tr class="odd">
<td><p>categoryLast</p></td>
<td><p>Only the last (right) part of the category.</p></td>
</tr>
<tr class="even">
<td><p>footprintName</p></td>
<td><p>The name of the footprint</p></td>
</tr>
<tr class="odd">
<td><p>storageLocationName</p></td>
<td><p>The name of the storage location</p></td>
</tr>
</tbody>
</table>

## Replacement for Storage Locations

<table>
<thead>
<tr class="header">
<th><p>Codeword</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>id</p></td>
<td><p>The internal id of the database. E.g. 5</p></td>
</tr>
<tr class="even">
<td><p>barcodeId</p></td>
<td><p>This id should be used for barcodes to get an easy to map and PartKeepr wide unique id for your object. For the moment, the format of this id is: ObjectId * 10 + ObjectType. ObjectId is the system wide unique id for the object (the same like the id above). The additional offset ObjectType will be used to determine the type of the object. For the moment the following assignments are used:</p>
<ul>
<li>1 for Parts</li>
<li>2 for StorageLocations</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>name</p></td>
<td><p>The name of the storage location.</p></td>
</tr>
</tbody>
</table>

[Category:Printing](Category:Printing "wikilink")---
title: Printing Text Definitions
permalink: /Printing_Text_Definitions/
---

