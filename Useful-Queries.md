here you find a collection of useful queries, organized as question and answer, optionally with some comments about it.

## select based on identification

### accession where species.sp = 'sp'

this query selects all accessions for which the precise species is not (yet) known.

> in bauble 1.0, accessions are always associated to species, so when your accession is only identified at rank genus or family, you have to fake a species. common practice is to add an authorless 'sp' species in the genus and associate the accession to this species.

### accession where species.sp like 'sp%'

same as above but more relaxed, selects all objects where the species epithet starts with 'sp'.

> if your user inserted species with epithet 'sp.' (including the .), or 'species', or you defined different but unknown species as 'sp.1', 'sp.2'. The like and % syntax is standard SQL.

### plant where accession.species.sp = 'sp'

similar as above, but selects plants instead of accessions.

> note the difference with the previous query. the field on which the `where` part is based is one step further: you have to get the accession of the plant before you can get the species of the accession.

### accession where species.genus.genus like 'zzz%'

select accessions which have not been identified further than the rank of family. 

> this is a practice we have chosen at the Quito Botanical Garden. if your accession has not (yet) been identified at rank lower than family, you insert a fictive genus in the family, name it as 'Zzz-&lt;family_epithet without the trailing e&gt;', a 'sp' species in this fictive genus, and associate the accession to this species.

### accession where species.sp like 'sp%' && ! species.genus.genus like 'zzz%'

select accessions for which the genus is known, but the species is not.

## select based on timestamp

###  