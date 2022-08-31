## Overview

The key to sequencing random fragments of DNA is by the addition of short nucleotide sequences which allow any DNA fragment to:

- Bind to a flow cell for next generation sequencing
- Allow for PCR enrichment (amplifying or capturing target sequences) of adapter‐ligated DNA fragments only
- Allow for indexing or “barcoding” of samples so multiple DNA libraries can be mixed together into 1 sequencing lane (known as multiplexing)

## Adapters vs Indexes

From Matt:

A typical adapter used for Illumina sequencing is a designed sequence that contains several things including indexes.  The adapter is ligated to the specific DNA/RNA that you are interested in sequencing and contains the sequencing primers (R1, R2), index sequencing primers and index sequences (i7, i5).
 
Here is an adapter that contains indexes.

![image001](https://user-images.githubusercontent.com/91081406/180834182-b5da0ae9-3b49-42c7-8b70-3ab0fcfe920e.png)

Library kits may contain adapters unique to that kit.  Meaning you would have a library kit that is compatible with Illumina sequencing (P5 and P7) along with unique indexes in that adapter that are unique to the kit (i5 and i7).  We use these at MGI along with libraries that come in through direct to seq.  We also have a large list of adapters that were synthesized specifically for MGI (CLE, DNA prep and RNA prep each have a set of 384 that are unique to their labs).  Those adapters are all common in that they are compatible with Illumina sequencing (P5 and P7) yet they all contain unique dual indexes within the adapters (i5 and i7) to identify the insert.

To take that a step further, some library kits allow you to use your own adapters (as I described with the sets we had synthesized unique to the labs), while others require you to use the adapters provided in the library kit.  Obviously, we try to use our unique indexes as much as possible, but we are still forced to use library kit adapters at times.

---

## Meeting notes

![IMG_0026](https://user-images.githubusercontent.com/91081406/164469940-c3f8fbb4-90aa-437c-a569-51f22c2f0e26.jpeg)

i5 and i7 indexes are paired (dual-indexed) 8bp vs 10bp, old stuff has 8bp so 2bp are added (AC) to handle sequencing downstream. 

There are also random sequence indexes that are needed. Need to be able to sequence libraries with different combination of indexes. There should be some error checking on indexes before they are sequenced, and compatibility analysis, perhaps automatically adding 2bp where needed. 
indexes are assigned per lab, to somewhat prevent index collision.

Need a dashboard / db view of all the indexes, ownership, and their statuses. 

---

## Notes from Jen Doias

- need index assigning in library construction
- we convert 8bp to 10bp currently (virtual indexes)
- BCL2FASTQ will check for index collisions
- some customers use all the same i5 indexes
- we may need to allow overrides if there are dupe indexes
- indexes can be either customer-supplied or come from our internal list
- can be dual-index (most likely) or single-index
- there can be 8bp vs 10bp overlap
- indexes could be added as part of the ingest process for direct to seq
- index names could be assigned to plate wells for that could be barcoded for easier access (for DNA)
- need to check for index collision at library construction and library pooling
- how should the UI work for selecting indexes? selecting from a list / typeahead is not desirable. maybe have indexes auto-assigned to wells in well-plates that can be barcoded, or break up the list by lab name or kit name
- collisions are most likely to happen in library pooling from multiple labs


- most libraries are dual-indexed
- added to a cDNA fragment
    1. primers - complementary to targets, known sequences (ligation and adapters)
    2. i7 = index 1, i5 = index 2
    3. p5 oligo, p7 oligo - used to stick the fragment to the flowcell
- UMI - unique molecular identifier - random 9bp sequence, used to trace a segment back to a particular gene, helps against PCR duplication issues. quantitative check, especially for RNA, for which genes are being expressed.
- some primers are read in one direction, others in the other (workflow A vs workflow B), which can cause problems when sequencing from the i5 index side.
- LIMS should keep track of what is single-indexed, and what is dual-indexed. single-indexes are usually handled elsewhere, and then brought back to MGI for analysis. this should all be tracked.
- minimum hamming distance - each index has at least a difference of 3
- duplicate indexes need to be checked before flowcells are filled.

---

## Additional Notes

#### Reverse compliments

Forward reads:
`5' -> 3'`
`CGAT`

Reverse reads:
`3' -> 5'`
`GCTA`

---

![indexes](https://user-images.githubusercontent.com/91081406/165575603-e2315a6d-ca94-4cc8-b707-584bea688051.jpeg)

<img width="1018" alt="Screen Shot 2022-04-28 at 11 30 15 AM" src="https://user-images.githubusercontent.com/91081406/165800577-4e060f1b-5041-4dd3-a788-439565f186be.png">


![indexes](https://user-images.githubusercontent.com/91081406/180810277-0d389c23-0161-4e61-bdf5-03d3e997a03c.jpg)

![paired-end](https://user-images.githubusercontent.com/91081406/184653395-0d6d26aa-3869-476f-b01f-827fee019380.jpg)

