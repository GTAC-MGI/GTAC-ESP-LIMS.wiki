![dna](https://github.com/user-attachments/assets/312d403a-6882-45d0-ac06-0df847f9b9ea)

The terms "i5" and "i7 indexes" are related to next-generation sequencing (NGS) technologies, particularly in the context of Illumina sequencing platforms. These indexes are used in the process of multiplexing, which allows multiple samples to be sequenced in the same run, thereby increasing throughput and reducing costs. Here's a detailed explanation:

### 1. **Overview of Indexes in Sequencing**
   - **Indexes**: In NGS, an "index" is a short sequence of nucleotides (usually 6-12 base pairs long) that is added to each DNA fragment during library preparation. Indexes act as unique molecular barcodes that identify which sample a particular DNA fragment belongs to. After sequencing, the sequences are demultiplexed based on these indexes.

### 2. **i5 and i7 Indexes**
   - **i5 Index**: The i5 index is also known as the "P5 index" or the "Read 2 Index". It is the sequence attached to the 5' end of the DNA fragment (near the beginning of the molecule). During paired-end sequencing, this index is read after the first read (Read 1) and before the second read (Read 2).
   - **i7 Index**: The i7 index, also referred to as the "P7 index" or the "Read 1 Index", is the sequence attached to the 3' end of the DNA fragment (near the end of the molecule). It is read after the second read (Read 2) and is used to demultiplex the samples along with the i5 index.

### 3. **Dual Indexing**
   - **Dual Indexing**: Many sequencing platforms, like those from Illumina, use a method called dual indexing, where both i5 and i7 indexes are used. This approach increases the accuracy of sample identification and reduces the chances of index hopping (a phenomenon where indexes get misassigned, leading to incorrect sample identification).
   - **Index Pairs**: In dual indexing, a combination of i5 and i7 indexes creates a unique identifier for each sample. For example, Sample 1 might use i5-001 and i7-001, while Sample 2 might use i5-002 and i7-002. These unique pairs ensure that even if one index were to misassign, the likelihood of two indexes being incorrectly paired to a different sample is significantly reduced.

### 4. **Practical Application**
   - **Library Preparation**: During library preparation, adapters containing the i5 and i7 indexes are ligated to the DNA fragments. This process can be done using pre-designed indexing kits, which provide a wide variety of index combinations.
   - **Sequencing and Demultiplexing**: During sequencing, the sequencer reads the i5 and i7 indexes in addition to the actual DNA sequence of interest. After sequencing is complete, bioinformatics tools use these index sequences to demultiplex (separate) the data, assigning each read to its corresponding sample based on the indexes.

### 5. **Importance of i5 and i7 Indexes**
   - **Cost Efficiency**: By using indexes, researchers can sequence multiple samples in a single run, reducing the overall cost of sequencing.
   - **Increased Throughput**: Indexing enables high-throughput sequencing, allowing large numbers of samples to be processed simultaneously.
   - **Data Integrity**: The use of both i5 and i7 indexes in a dual indexing scheme enhances data integrity by minimizing errors in sample assignment.

### 6. **Common Issues**
   - **Index Hopping**: This is when sequences from one sample are incorrectly assigned to another due to misidentification of indexes. Dual indexing helps mitigate this issue.
   - **Index Misreads**: Sequencing errors can occur when reading the indexes, leading to incorrect sample identification. Using indexes with sufficient base diversity can help minimize these errors.

### Summary
The i5 and i7 indexes are critical components in NGS, particularly in Illumina sequencing workflows. They allow for the multiplexing of samples by assigning unique molecular barcodes to each sample, which are then used to correctly identify and separate sequences during the analysis. Dual indexing, involving both i5 and i7 indexes, is a common practice that enhances the accuracy and reliability of this process.

This detailed understanding is essential for anyone working with NGS data, especially in fields like genomics, where precise sample identification is crucial.

---

### Indexes in Practice

The key to sequencing random fragments of DNA is by the addition of short nucleotide sequences which allow any DNA fragment to:

- Bind to a flow cell for next generation sequencing
- Allow for PCR enrichment (amplifying or capturing target sequences) of adapter‐ligated DNA fragments only
- Allow for indexing or “barcoding” of samples so multiple DNA libraries can be mixed together into 1 sequencing lane (known as multiplexing)

https://www.youtube.com/watch?v=0cn8Q6RMINI

---

![image001](https://user-images.githubusercontent.com/91081406/180834182-b5da0ae9-3b49-42c7-8b70-3ab0fcfe920e.png)

- Adapters - added to a cDNA fragment
    - p5 oligo, p7 oligo - used to stick the fragment to the flowcell
    - indexes - i7/index 1 & i5/index 2 (optional)
    - sequencing primers - complementary to targets, known sequences (ligation and adapters)

---

A typical adapter used for Illumina sequencing is a designed sequence that contains several things including indexes.  The adapter is ligated to the specific DNA/RNA that you are interested in sequencing and contains the sequencing primers (R1, R2), index sequencing primers and index sequences (i7, i5).

Library kits may contain adapters unique to that kit.  Meaning you would have a library kit that is compatible with Illumina sequencing (P5 and P7) along with unique indexes in that adapter that are unique to the kit (i5 and i7).  We use these at MGI along with libraries that come in through direct to seq.  We also have a large list of adapters that were synthesized specifically for MGI (CLE, DNA prep and RNA prep each have a set of 384 that are unique to their labs).  Those adapters are all common in that they are compatible with Illumina sequencing (P5 and P7) yet they all contain unique dual indexes within the adapters (i5 and i7) to identify the insert.

To take that a step further, some library kits allow you to use your own adapters (as I described with the sets we had synthesized unique to the labs), while others require you to use the adapters provided in the library kit.  Obviously, we try to use our unique indexes as much as possible, but we are still forced to use library kit adapters at times.

i5 and i7 indexes are paired (dual-indexed) 8bp vs 10bp, old stuff has 8bp so 2bp are added (AC) to handle sequencing downstream. 

---

- we convert 8bp to 10bp currently (virtual indexes)
- BCL2FASTQ will check for index collisions
- some customers use all the same i5 indexes
- can be dual-index (most likely) or single-index
- there can be 8bp vs 10bp overlap
- collisions are most likely to happen in library pooling from multiple labs
- most libraries are dual-indexed
- UMI - unique molecular identifier - random 9bp sequence, used to trace a segment back to a particular gene, helps against PCR duplication issues. quantitative check, especially for RNA, for which genes are being expressed.
- some primers are read in one direction, others in the other (workflow A vs workflow B), which can cause problems when sequencing from the i5 index side.

---

Reverse compliments

Forward reads:
`5' -> 3'`
`CGAT`

Reverse reads:
`3' -> 5'`
`GCTA`

---

![indexes](https://user-images.githubusercontent.com/91081406/165575603-e2315a6d-ca94-4cc8-b707-584bea688051.jpeg)

![paired-end](https://user-images.githubusercontent.com/91081406/184653395-0d6d26aa-3869-476f-b01f-827fee019380.jpg)
