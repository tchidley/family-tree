
<p align="center">
  <a href="https://tchidley.github.io/family-tree/">
    <img src="images/preview-image.png" alt="Tristan Chidley Family Tree" width="100%">
  </a>
</p>



# Family Tree - Tristan Chidley

An interactive pedigree family tree for Tristan Chidley, tracing the Chidley, Prout, Matthews, Barrass, Grose, Lobb, Cole, Truscott, Webb, Lakeman and related Cornish families.

Built as a single self-contained `index.html` file for GitHub Pages. No build step, no dependencies, no database.


## Live site

**[https://tchidley.github.io/family-tree/](https://tchidley.github.io/family-tree/)**

Click the image at the top of this page, or the link above, to view the interactive tree.




## How to use it

- **Hover over a name** (mouse): that person's entire lineage ignites. Every ancestor and descendant box gets a thick energy-yellow highlighted outline with a soft glow, and the connecting lines for that exact lineage light up. Everyone outside the lineage dims back against the black background.
- **Click a name**: a profile panel opens with everything known about that person, hidden behind the clean tree until clicked:
  - Birth, death and marriage dates and places
  - Occupation
  - Parents, spouse and children
  - Census transcriptions (1841, 1851, 1861, 1871, 1881, 1911 and others)
  - Notes, sources and record references (for example HO107/1908, RG9/1550, RG10/2269)
  - Photos, certificates and documents, click to view larger, where available
- **Scroll** sideways and down to follow ancestors to the right, in pedigree-chart layout: Tristan on the left, parents, grandparents, great-grandparents and earlier generations spreading right, like the original spreadsheet.
- On touch screens, tap a name to select and glow its lineage, tap again / use the profile panel for details.

## Design

- Pure black background
- White rounded-corner text boxes with thick outlines and dark, readable text
- Birth year in **bold** in every box
- Thick connecting lines so the highlighted lineage is unmistakable
- Soft energy-yellow glow on hover, strong enough to read at a glance without washing out the text
- Connector highlighting is exact: only the hovered person's true lineage lights up, with no stray line segments

## Families included

- **Paternal:** Chidley (Stratton, Kilkhampton, Camelford), Prout and Ellacott (Camelford)
- **Maternal:** Matthews and Truscott (St Ewe, Sticker, Gunnislake, St Mewan), Webb (St Ewe), Barrass and Collinson (County Durham, then Sticker)
- **Grose line:** Grose (Gorran, Veryan, St Ewe, Creed), Lobb and Snell / Matta (Kestle, St Ewe), Cole (St Austell, originally Modbury, Devon), Lakeman and Hunkin (Veryan, Mevagissey), Andrew (Gorran)

Key confirmed lines include:

- Richard Chidley (1912, Stratton) and Annie Prout (1913, Camelford), parents Richard Chidley and Rose, and Henry Prout and Annie Ellacott
- William Donald Matthews (1919, Lanjeth / St Austell) and Florence Barrass (1919, County Durham), parents William Matthews (1894-1970) and Mary Grose (1897-1980), and John Barrass and Agnes Collinson
- Mary Grose, daughter of Nicholas John Grose (1870-1957) and Ellen Lobb (1872, St Ewe)
- Nicholas John Grose, son of Walter John Grose (1845, Veryan) and Sarah Ann Cole (1849, St Austell), shown age 1 at Kestle, St Ewe in 1871
- Walter John Grose, son of Nicholas John Grose (c.1826, Gorran) and Ann Vear Lakeman (1818, Veryan)
- Nicholas John Grose, son of John Grose (c.1801, Gorran) and Agnes Andrew, at Rescassa, Gorran in 1841 and 1851
- Ellen Lobb, daughter of Joseph Lobb (bapt. 1825, St Austell, mason of Kestle) and Nancy Snell Matta, with siblings Arthur Joseph, Thomas James, Mary Snell, John and Henry
- Sarah Ann Cole, daughter of Robert Cole (c.1802, Modbury, Devon, marine stores collector) and Elizabeth Cole, at Carn Grey, St Austell in 1851
- William Matthews (1894), son of William Truscott Matthews (1868-1952) and Mary Priscilla Webb (1867-1954), back through William Matthews (1839-1902), Elizabeth Ann Truscott (1842-1910), Samuel Truscott (1817-1889), Sarah Jenkin (1820-1885), William Matthews (1815, Gunnislake) and Mary Jenkins (1812, St Mewan)

## Sources

- Family spreadsheet pedigree (`Family_Tree_1.xlsx`)
- UK census returns: 1841, 1851, 1861, 1871, 1881, 1891, 1911, including HO107/145, HO107/1907, HO107/1908, HO107/1909, RG9/1550, RG10/2269
- Cornwall Online Census Project transcriptions
- Cornwall Online Parish Clerks (OPC)
- FreeBMD and GRO birth, marriage and death indexes
- FamilySearch and WikiTree, used as leads and cross-checked against census and parish records where possible
- Family knowledge and confirmations

Probable or unproven links are marked as such in the person's profile notes. Collateral census households that may belong to the wider family are kept in notes as leads, not forced into the direct line.

## Editing the tree

All people live in one data array near the top of the script in `index.html`. Each person is an object like:

```js
{
  id: "mary-grose",
  name: "Mary Grose",
  born: "1897",
  birthPlace: "St Ewe, Cornwall, England",
  died: "1980",
  occupation: "",
  fatherId: "nicholas-john-grose-1870",
  motherId: "ellen-lobb",
  spouseId: "william-matthews-1894",
  notes: "Census details, sources and memories go here."
}
```

To add a person, copy an existing entry, give it a unique `id`, and set `fatherId` / `motherId` to their child's entry, or set those fields on the child. The layout, connectors, hover lineage glow and click-through profile are generated automatically from that data. Keep filenames lowercase, GitHub Pages is case-sensitive, and hard-refresh with `Ctrl+Shift+R` after uploading.

Photos and documents: put image files in an `images/` folder in this repo and reference them from the person's profile data, for example `images/mary-grose.jpg`. Use true transparent PNGs where a cut-out is wanted.

## Privacy

Living people are shown with limited detail. If you are a relative and want a correction, addition or removal, please open an issue or contact the repo owner.

## Roadmap

- More census, parish register, certificate and photo records behind each profile
- Rose Chidley's maiden name, Henry Prout's and Annie Ellacott's parents, Agnes Collinson's family
- Earlier Grose, Lobb, Lakeman, Truscott and Matthews generations in Cornwall and Devon


## Contact Tristan to update the tree: chidleytristan@gmail.com
