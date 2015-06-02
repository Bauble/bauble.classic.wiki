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
## 

# migration