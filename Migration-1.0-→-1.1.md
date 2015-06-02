# database structure 1.1

## pictures
pictures are now stored in notes, category '<picture>'

they should go in their own field.

## CITES
pictures are now stored in notes, category 'CITES'.

taxa have a 'cites' property that is computed from the 'CITES' note of itself, or the nearest ancestor taxon.
it should become a database field.

on creation of a taxon, the cites field is initialized from the value in the parent taxon, the user can override this.

## provenance
provenance becomes a new table. it is initialized with the currently hard coded content, from `accession.prov_type_values`.

for wild plants, there is a further specifying option contained in `accession.wild_prov_status_values`. both tables are hard coded and for both we want to allow the user to specify other options.

## 

# migration