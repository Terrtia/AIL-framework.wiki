![logo](https://raw.githubusercontent.com/CIRCL/AIL-framework/master/doc/logo/logo.png "AIL-Framework")

# Tagging system

Tagging is a simple way to identify and classify all types of informations on a paste and allow one or multiples tags search.

AIL used [MISP Galaxy](https://github.com/MISP/misp-galaxy) and [MISP Taxonomies](https://github.com/MISP/misp-taxonomies) tags.

AIL modules tag pastes with the [infoleak Taxonomie](https://github.com/MISP/misp-taxonomies/blob/master/infoleak/machinetag.json) tags.

## Search Paste by tags

![Tags](https://raw.githubusercontent.com/CIRCL/AIL-framework/tags/doc/screenshots/tags.png "AIL framework tags")

Search result:

![Tags](https://raw.githubusercontent.com/CIRCL/AIL-framework/tags/doc/screenshots/tags2.png "AIL framework tags")

Auto-complete search:

![Tags](https://raw.githubusercontent.com/CIRCL/AIL-framework/tags/doc/screenshots/tags_search.png "AIL framework tags")

## Pastes Tagging

When a leak is detected on a paste, he is tagged as `infoleak:automatic-detection="value"`

This tag can be confirmed and changed into an `infoleak:analyst-detection="value"` by clicking on the confirm button.

![Tags](https://raw.githubusercontent.com/CIRCL/AIL-framework/tags/doc/screenshots/tag_delete_confirm.png "AIL framework confirm and delete tags")

A paste can also be tagged manually using the MISP Taxonomies and Galaxy tags.
**Only enabled tags can be added on a paste**.

![Tags](https://raw.githubusercontent.com/CIRCL/AIL-framework/tags/doc/screenshots/paste_tags_edit.png "AIL framework add tags")

## Edit Galaxies and Taxonomies Tags

Galaxies and Taxonomies Tags can be enabled using the edit Galaxies or Taxonomies List:

![Tags](https://raw.githubusercontent.com/CIRCL/AIL-framework/tags/doc/screenshots/galaxies_list.png "AIL framework Galaxies")

Specific Tags can also be enabled:

![Tags](https://raw.githubusercontent.com/CIRCL/AIL-framework/tags/doc/screenshots/galaxy_tag_edit.png "AIL framework tags edit Galaxies")

## Updating MISP taxonomies and Galaxies

To update AIL taxonomies and Galaxies lists, the update third-party script need to be launch:
[var/www/update_thirdparty.sh](https://github.com/CIRCL/AIL-framework/blob/master/var/www/update_thirdparty.sh)
(can also be launch with [bin/LAUNCH.sh](https://github.com/CIRCL/AIL-framework/blob/master/bin/LAUNCH.sh))