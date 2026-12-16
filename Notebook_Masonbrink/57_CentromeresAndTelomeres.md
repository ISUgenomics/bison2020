#!/usr/bin/env bash
set -euo pipefail

ASSEMBLY="BuscoFixedChrs.fasta"
THREADS=36
OUT="repeat_scan"

mkdir -p "$OUT"

# ------------------------------------------------------------
# 1. Identify telomeric arrays allowing SNPs.
#
# Each 6-bp repeat may contain up to ONE substitution.
# Minimum array: 5 repeat units = 30 bp.
# Both orientations and all starting offsets are searched.
# Overlapping detections are merged.
# ALL hits are retained:
#   distal_telomere: within 200 kb of either scaffold end
#   internal_telomeric_repeat: farther from both ends
#
# Output columns:
# chromosome start end name array_length_bp
# distance_from_left_end distance_from_right_end
# ------------------------------------------------------------

python3 - "$ASSEMBLY" > "$OUT/telomeres.bed" <<'PY'
import re
import sys

minimum_copies = 5
terminal_distance = 200_000

def snp_pattern(unit):
    # Each alternative allows variation at one position.
    # All other positions must match, allowing zero or one SNP.
    alternatives = [
        unit[:i] + "[ACGT]" + unit[i + 1:]
        for i in range(len(unit))
    ]
    return "(?:" + "|".join(alternatives) + ")"

patterns = []
for motif in ["TTAGGG", "CCCTAA"]:
    for offset in range(6):
        unit = motif[offset:] + motif[:offset]
        patterns.append(
            re.compile(
                "(?:" + snp_pattern(unit) + ")"
                + "{" + str(minimum_copies) + ",}"
            )
        )

def scan(name, chunks):
    sequence = "".join(chunks).upper()
    length = len(sequence)
    hits = []

    for pattern in patterns:
        for match in pattern.finditer(sequence):
            hits.append(match.span())

    # Merge overlapping or directly adjacent detections.
    merged = []
    for start, end in sorted(hits):
        if merged and start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])

    for start, end in merged:
        left_distance = start
        right_distance = length - end

        label = (
            "distal_telomere"
            if min(left_distance, right_distance) <= terminal_distance
            else "internal_telomeric_repeat"
        )

        print(
            name, start, end, label, end - start,
            left_distance, right_distance,
            sep="\t"
        )

name = None
chunks = []

with open(sys.argv[1]) as handle:
    for line in handle:
        if line.startswith(">"):
            if name is not None:
                scan(name, chunks)
            name = line[1:].split()[0]
            chunks = []
        else:
            chunks.append(line.strip())

if name is not None:
    scan(name, chunks)
PY

# ------------------------------------------------------------
# 2. Download SAT1.715 reference — already completed.
# ------------------------------------------------------------

# curl --fail --location --retry 3 \
#     'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=J00036.1&rettype=fasta&retmode=text' \
#     -o "$OUT/SAT1.715.fasta"

grep -q '^>' "$OUT/SAT1.715.fasta" || {
    echo "ERROR: missing or invalid reference: $OUT/SAT1.715.fasta" >&2
    exit 1
}

# ------------------------------------------------------------
# 3. Build assembly BLAST database — already completed.
# ------------------------------------------------------------

# makeblastdb \
#     -in "$ASSEMBLY" \
#     -dbtype nucl \
#     -out "$OUT/assembly_db"

# ------------------------------------------------------------
# 4. Search the existing database for satellite homologs.
# ------------------------------------------------------------

blastn \
    -query "$OUT/SAT1.715.fasta" \
    -db "$OUT/assembly_db" \
    -task blastn \
    -word_size 11 \
    -dust no \
    -soft_masking false \
    -evalue 1e-10 \
    -perc_identity 70 \
    -max_target_seqs 1000000 \
    -max_hsps 1000000 \
    -num_threads "$THREADS" \
    -outfmt '6 qseqid sseqid pident length qstart qend sstart send evalue bitscore' \
    -out "$OUT/SAT1.715.blast.tsv"

# ------------------------------------------------------------
# 5. Retain satellite alignments >=100 bp and convert to BED.
#
# Output columns:
# chromosome start end name score strand identity alignment_length
# ------------------------------------------------------------

awk 'BEGIN {OFS="\t"}
    $4 >= 100 {
        start = ($7 < $8 ? $7 : $8) - 1
        end   = ($7 > $8 ? $7 : $8)
        strand = ($7 <= $8 ? "+" : "-")
        print $2, start, end, "SAT1.715", 0, strand, $3, $4
    }' "$OUT/SAT1.715.blast.tsv" \
    | LC_ALL=C sort -k1,1 -k2,2n \
    > "$OUT/SAT1.715.hits.bed"

# ------------------------------------------------------------
# 6. Group satellite hits separated by <=10 kb.
#
# Output columns:
# chromosome start end alignment_count
# ------------------------------------------------------------

if [[ -s "$OUT/SAT1.715.hits.bed" ]]; then
    bedtools merge \
        -i "$OUT/SAT1.715.hits.bed" \
        -d 10000 \
        -c 4 \
        -o count \
        > "$OUT/SAT1.715.clusters.bed"
else
    : > "$OUT/SAT1.715.clusters.bed"
fi

echo "Finished. Results are in: $OUT"




## Reduce noise to find likely centromeric regions
```
less repeat_scan/SAT1.715.clusters.bed |awk '$4>20' |less


Chromosome_01_pilon     1411222 1512866 71
Chromosome_01_pilon     1551411 1605317 41
Chromosome_02_pilon     218541  351639  114
Chromosome_03_pilon     120817330       120850711       22
Chromosome_03_pilon     121948891       121996514       37
Chromosome_03_pilon     122008191       122866455       628
Chromosome_03_pilon     122882055       122974231       63
Chromosome_03_pilon     123148504       123282250       101
Chromosome_03_pilon     123305587       123583608       202
Chromosome_03_pilon     123671207       124359415       499
Chromosome_03_pilon     125149950       125452556       220
Chromosome_05_pilon     119679115       119746357       52
Chromosome_05_pilon     119756948       119795914       29
Chromosome_10_pilon     104249815       104301804       41
Chromosome_11_pilon     101233612       101273955       39
Chromosome_12_pilon     206754  250205  43
Chromosome_12_pilon     70534772        70596061        44
Chromosome_13_pilon     68652199        68679945        21
Chromosome_13_pilon     69038977        69096364        37
Chromosome_13_pilon     69235017        69274178        29
Chromosome_13_pilon     84039926        84126152        65
Chromosome_14_pilon     210392  237062  25
Chromosome_14_pilon     248154  339021  91
Chromosome_15_pilon     35633   82330   42
Chromosome_16_pilon     80595698        80788111        186
Chromosome_19_pilon     647665  729342  61
Chromosome_19_pilon     844458  920570  58
Chromosome_22_pilon     62293440        62316484        24
Chromosome_22_pilon     62330609        62367681        39
Chromosome_24_pilon     51997485        52096559        103
Chromosome_24_pilon     59181605        59460282        203
Chromosome_24_pilon     59473329        59604608        96
Chromosome_24_pilon     59625142        59852037        151
Chromosome_25_pilon     770722  851604  59
Chromosome_25_pilon     2016126 2125846 80
Chromosome_25_pilon     2224967 2285851 44
Chromosome_25_pilon     38199149        38253173        34
Chromosome_25_pilon     50260667        50287968        23
Chromosome_27_pilon     49070510        49154483        62
```

### Reduce noise to find highly likely telomere arrays
```
less repeat_scan/telomeres.bed  |awk '$5>100' |bedtools merge -i - -d 10000 |less
Chromosome_07_pilon     113595074       113596459
Chromosome_11_pilon     265     12746
Chromosome_17_pilon     0       26839
Chromosome_21_pilon     6087768 6108313
Chromosome_27_pilon     69397   76998
Chromosome_X_pilon      62160260        62160388
Chromosome_Y_pilon      14055248        14084547
```

### Chromosome lengths
```
bioawk -c fastx '{print $name,length($seq)}' BuscoFixedChrs.fasta
Chromosome_01_pilon     155747151
Chromosome_02_pilon     136850036
Chromosome_03_pilon     126217367
Chromosome_04_pilon     120392562
Chromosome_05_pilon     119795915
Chromosome_06_pilon     118655299
Chromosome_07_pilon     113609523
Chromosome_08_pilon     111241595
Chromosome_09_pilon     106538969
Chromosome_10_pilon     106174151
Chromosome_11_pilon     102785458
Chromosome_12_pilon     89641249
Chromosome_13_pilon     84509367
Chromosome_14_pilon     84375913
Chromosome_15_pilon     84229609
Chromosome_16_pilon     80875150
Chromosome_17_pilon     72915436
Chromosome_18_pilon     71690494
Chromosome_19_pilon     71515021
Chromosome_20_pilon     68434409
Chromosome_21_pilon     65689941
Chromosome_22_pilon     62457239
Chromosome_23_pilon     61466417
Chromosome_24_pilon     60889234
Chromosome_25_pilon     50295377
Chromosome_26_pilon     51962208
Chromosome_27_pilon     49163217
Chromosome_28_pilon     45917253
Chromosome_29_pilon     42525014
Chromosome_X_pilon      120399874
Chromosome_Y_pilon      31042096

```


## Methods

Telomeric repeat detections were filtered to retain arrays with at least 5 telomere repeats, and merged when overlapping or separated by no more than 10 kb. Merged intervals within 200 kb of either pseudomolecule end were classified as distal; all remaining intervals were classified as internal. SAT1.715 clusters were merged when overlapping or separated by no more than 1 Mb. Coordinates were retained in zero-based BED format.

