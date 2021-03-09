# 4. EN‐TEx ATAC‐seq data: downstream analyses

## Task 1
Move to folder ATAC-seq, and create folders to store bigBed data files and peaks analyses files. Make sure the files are organized in a consistent way as done for ChIP-seq.

```
cd ATAC-seq
mkdir analyses data annotation
mkdir analyses/peaks.analysis data/bed.files data/bigBed.files
```

## Task 2
Retrieve from a newly generated metadata file ATAC-seq peaks (bigBed narrow, pseudoreplicated peaks, assembly GRCh38) for stomach and sigmoid_colon for the same donor used in the previous sections. Hint: have a look at what we did here. Make sure your md5sum values coincide with the ones provided by ENCODE.

1. download files.txt from ENCODE (selection: DNA accessibility)
2. parse metadata

```
head -n1 files.txt
../bin/download.metadata.sh "https://www.encodeproject.org/metadata/?type=Experiment&replicates.library.biosample.donor.uuid=d370683e-81e7-473f-8475-7716d027849b&status=released&biosample_ontology.term_name=sigmoid+colon&biosample_ontology.term_name=stomach&assembly=GRCh38&assay_slims=DNA+accessibility"
```

3. download bigBed files 

```
### get file IDs

grep -F ATAC-seq metadata.tsv |\
	grep -F "bigBed_narrowPeak" |\ 
	grep -F "pseudoreplicated_peaks" |\ 
	grep -F "GRCh38" |\
	awk 'BEGIN{FS=OFS="\t"}{print $1, $10, $22}' |\ 
	sort -k2,2 -k1,1r |\
	sort -k2,2 -u > analyses/bigBed.peaks.ids.txt

### download files

cut -f1 analyses/bigBed.peaks.ids.txt | while read filename
do
	wget -P data/bigBed.files "https://www.encodeproject.org/files/$filename/@@download/$filename.bigBed"
done
```

4. check MD5 hashes

```
### retrieve hashes from metadata files

../bin/selectRows.sh <(cut -f1 analyses/bigBed.peaks.ids.txt) metadata.tsv | cut -f1,45 > data/bigBed.files/tmp`

### get hash from downloaded files

cat data/bigBed.files/tmp | while read filename original_md5sum
do 
	md5sum data/bigBed.files/"$filename".bigBed | 
	awk -v filename="$filename" -v original_md5sum="$original_md5sum" 'BEGIN{FS=" "; OFS="\t"}{print filename, original_md5sum, $1}'
done >> data/bigBed.files/md5sum.txt
rm data/bigBed.files/tmp

### check if same

awk '$2!=$3' data/bigBed.files/md5sum.txt

```

## Task 3
For each tissue, run an intersection analysis using BEDTools: report 1) the number of peaks that intersect promoter regions, 2) the number of peaks that fall outside gene coordinates (whole gene body, not just the promoter regions). Hint: have a look at what we did here and here.

1. convert bigBed to bed files 

```
cut -f1 analyses/bigBed.peaks.ids.txt | while read filename
do
	bigBedToBed data/bigBed.files/"$filename".bigBed data/bed.files/"$filename".bed
done
```

2. first intersection analysis

We want to retrieve peaks that intersect with promotor regions. Therefore I used the peaks file as query (-a) and the promotor regions file as db (-b). Additional options that were used: 
* -wa: write the original entry in A for each overlap --> write full peak from start to end
* -u: write original A entry once if any overlaps found in B --> write peak only once if a TTS is found in peak 

```
cat analyses/bigBed.peaks.ids.txt | while read filename tissue
do 
	bedtools intersect -b annotation/gencode.v24.protein.coding.non.redundant.TSS.bed -a data/bed.files/"$filename".bed -u -wa |\
		sort > analyses/peaks.analysis/peaks.at.promotor.regions."$tissue".ATAC.txt
done
```

3. second intersection analysis

We want to retrieve peaks outside gene bodies. Therefore I used the peaks file as query (-a) and genes file as db (-b). Additional options that were used: 
* -v: only report those entries in A that has no overlap with B: write peak if not in gene body

```
cat analyses/bigBed.peaks.ids.txt | while read filename tissue
do 
        bedtools intersect -v -b annotation/gencode.v24.protein.coding.gene.body.bed -a data/bed.files/"$filename".bed |\
                sort > analyses/peaks.analysis/peaks.outside.gene.body."$tissue".ATAC.txt
done
```

```
wc -l analyses/peaks.analysis/*
```

>    47404 analyses/peaks.analysis/peaks.at.promotor.regions.sigmoid_colon.ATAC.txt  
   44749 analyses/peaks.analysis/peaks.at.promotor.regions.stomach.ATAC.txt  
   28811 analyses/peaks.analysis/peaks.outside.gene.body.sigmoid_colon.ATAC.txt  
   34537 analyses/peaks.analysis/peaks.outside.gene.body.stomach.ATAC.txt

