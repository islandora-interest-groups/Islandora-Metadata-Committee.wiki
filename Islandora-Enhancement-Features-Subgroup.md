### Scope
Review, document and help develop existing or proposed Islandora-based tools/features for metadata creation, enhancement, remediation, etc. These are tools that exist in the Islandora platform - for working on existing external tools for metadata work, see [[this subgroup|Metadata Tools Subgroup]]

### Communication
To be decided. For now, post all feedback for this group to the [Islandora Google Group](https://groups.google.com/forum/#!forum/islandora).

### Members
_Open To Everyone, just add your name and contribute_
- Christina Harlow, charlow@utk.edu
- Mike Nason, michael.nason@gmail.com
- Jennifer Eustis, jennifer.eustis@uconn.edu
- Michael Bolam, mrbst20@pitt.edu
- Jordan Fields, jfields@gcpld.org
- Sandy Rodriguez, rodriguezsan@umkc.edu
- Amanda Lehman, amandarl@uwyo.edu

### Deliverables
- Review Microdata existing work - expand with commits, use cases, documentation (see below)
- Review XML Forms. Decide how this group can/will contribute.

### Use Cases/User Stories
_Use the [Use Case format provided here](https://github.com/Islandora/Islandora-Fedora4-Interest-Group/wiki/Use-Case-template)_

### Documentation
_Any other general subgroup documentation should go here._

#### Microdata/RDFa

##### schema.org

The following solution packs have very basic schema.org integration:

* [Solution Pack Audio](https://github.com/Islandora/islandora_solution_pack_audio/blob/30b1000ac307132f9dfb99ddb3fc1f88fcfdac41/theme/islandora-audio.tpl.php#L11) - `typeof="AudioObject"`
* [Solution Pack Image](https://github.com/Islandora/islandora_solution_pack_image/blob/a33048f36d5f1325204b85de904ffcb7c44fcba2/theme/islandora-basic-image.tpl.php#L11) - `typeof="ImageObject"`
* [Solution Pack Large Image](https://github.com/Islandora/islandora_solution_pack_large_image/blob/b2f0aadb20fba578fd37da1e4f9c09b03a6f0298/theme/islandora-large-image.tpl.php#L24) - `typeof="ImageObject"`
* [Solution Pack PDF](https://github.com/Islandora/islandora_solution_pack_pdf/blob/1d9f6bf77dd58e5b10771a8d3f692fc9453fafa8/theme/islandora-pdf.tpl.php#L11) - `typeof="Article"`
* [Solution Pack Video](https://github.com/Islandora/islandora_solution_pack_video/blob/2c7c9daefecaf998915a378437b5f29465dbac67/theme/islandora-video.tpl.php#L21) - `typeof="VideoObject"`

The basic integration consists of providing `typeof`.

##### dcterms

Islandora provides two different ways to display descriptive metadata; Dublin Core, and [Solr Metadata](https://github.com/Islandora/islandora_solr_metadata). The default is to display the DC datastream (Dublin Core) elements. This display embeds dcterms RDFa in the object display via [this](https://github.com/Islandora/islandora/blob/3de5b8608f3631d09a251289a6bf0bfff15ec6b5/includes/dublin_core.inc#L139) line. If Solr Metadata is used, you lose the dcterms RDFa. That said, there is an [improvement ticket](https://jira.duraspace.org/browse/ISLANDORA-980) that seeks to resolve this, and allow a repository admin to specify an RDFa element for a given Solr Metadata element.

**Sample dcterms output**

```html
<div class="fieldset-wrapper">
    <dl xmlns:dcterms="http://purl.org/dc/terms/" class="islandora-inline-metadata islandora-metadata-fields islandora-object-fields">
                    <dt property="dcterms:title" content="Animals : Chimps Owned by Kurt Petzoldt" class="dc-title first">
          Title        </dt>
        <dd class="dc-title first">
          Animals : Chimps Owned by Kurt Petzoldt        </dd>
                      <dt property="dcterms:creator" content="" class="dc-creator">
          Creator        </dt>
        <dd class="dc-creator">
                  </dd>
                      <dt property="dcterms:subject" content="Toronto Telegram--Animals--Chimpanzees" class="dc-subject">
          Subject        </dt>
        <dd class="dc-subject">
          Toronto Telegram--Animals--Chimpanzees        </dd>
                      <dt property="dcterms:description" content="Image of a man smoking and pushing a carriage containing two chimpanzees. The man is looking down at the chimps. A large group of people follow behind., One negative (4A-5) scanned out of 3 in assignment., ASC10311" class="dc-description">
          Description        </dt>
        <dd class="dc-description">
          Image of a man smoking and pushing a carriage containing two chimpanzees. The man is looking down at the chimps. A large group of people follow behind., One negative (4A-5) scanned out of 3 in assignment., ASC10311        </dd>
                      <dt property="dcterms:publisher" content="Toronto Telegram" class="dc-publisher">
          Publisher        </dt>
        <dd class="dc-publisher">
          Toronto Telegram        </dd>
                      <dt property="dcterms:contributor" content="[Fred] Klus (Photographer), Toronto Telegram (Publisher)" class="dc-contributor">
          Contributor        </dt>
        <dd class="dc-contributor">
          [Fred] Klus (Photographer), Toronto Telegram (Publisher)        </dd>
                      <dt property="dcterms:date" content="" class="dc-date">
          Date        </dt>
        <dd class="dc-date">
                  </dd>
                      <dt property="dcterms:type" content="StillImage, Documentary Photography" class="dc-type">
          Type        </dt>
        <dd class="dc-type">
          StillImage, Documentary Photography        </dd>
                      <dt property="dcterms:format" content="1 photograph : b&amp;amp;w negative ; 35 mm, nonprojected graphic" class="dc-format">
          Format        </dt>
        <dd class="dc-format">
          1 photograph : b&amp;w negative ; 35 mm, nonprojected graphic        </dd>
                      <dt property="dcterms:identifier" content="yul:92668, ASC10314, http://hdl.handle.net/10315/7379" class="dc-identifier">
          Identifier        </dt>
        <dd class="dc-identifier">
          yul:92668, ASC10314, http://hdl.handle.net/10315/7379        </dd>
                      <dt property="dcterms:source" content="" class="dc-source">
          Source        </dt>
        <dd class="dc-source">
                  </dd>
                      <dt property="dcterms:language" content="eng" class="dc-language">
          Language        </dt>
        <dd class="dc-language">
          eng        </dd>
                      <dt property="dcterms:relation" content="Toronto Telegram fonds, F0433" class="dc-relation">
          Relation        </dt>
        <dd class="dc-relation">
          Toronto Telegram fonds, F0433        </dd>
                      <dt property="dcterms:coverage" content="" class="dc-coverage">
          Coverage        </dt>
        <dd class="dc-coverage">
                  </dd>
                      <dt property="dcterms:rights" content="For further copyright information contact : ascproj@yorku.ca" class="dc-rights">
          Rights        </dt>
        <dd class="dc-rights">
          For further copyright information contact : ascproj@yorku.ca        </dd>
                  </dl>
  </div>
</fieldset>
```