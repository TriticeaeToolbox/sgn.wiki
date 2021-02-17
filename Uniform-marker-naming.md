**Uniform Marker Naming**

1. BLAST all markers to the RefSeq v1.  Any markers we can get context sequence for, anyway.  Some legacy markers may not have that sequence.
2. GBS polymorphisms that align to the same position will be considered the same marker, even if they were scored in different genotyping trials.  If the stated nucleotide polymorphism is different between instances, we will reconsider (make a list of those: I hope there are not too many).  GBS polymorphisms that align to the same position as an Illumina SNP (there must be some of those) will be considered the same marker, again, assuming the stated nucleotide polymorphism is the same between instances.
3. All markers will receive a synonym name that includes their position on the genome and their polymorphism.  Something like TaRefSeqv1_Chr1A12345678A/T.  The first nucleotide listed will be from the reference sequence.  If the polymorphism is an indel, call it TaRefSeqv1_Chr1A12345678INDEL if the reference sequence has the insertion and TaRefSeq…DELIN if the reference sequence has the deletion.  Not sure what to do with copy number variation.
4. Assuming this process leads to the collapsing of more than one GBS marker into one GBS marker, the primary name will be the GBS marker that we first received at T3.

T3/Wheat (RefSeq map, no GBS)
1. 77% of 165K markers had good matches to RefSeq
2. 19K of 165K matched to same position

Also loaded uniform names for "2014 HapMap GBS" and "2017 Wheat CAP GBS"

On T3/Wheat Classic these uniform names are stored as synonyms
I did not look for Indels and Deletions we only have a few experiments where these where included

$alias = "TaRefSeqv1_" . $chr . $pos . "$a1/$a2";

