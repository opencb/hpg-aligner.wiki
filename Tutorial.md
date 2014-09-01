# Tutorial

HPG Aligner provides two commands to build index files for the reference genome. HPG Aligner is the fastest tool creating index, we use multicore to speed up this process. Depending on the size of reference genome, the index creation may need a lot of memory. The commands to build the index are:

  * _**build-bwt-index**_ command: to create the index based on the Burrows-Wheeler Tranform (BWT)
  * _**build-sa-index**_ command: to create the index based on suffix arrays (SA)
  
and two commmands to align reads into the reference genome depending on the input sequences:

  * _**dna**_ command: to map DNA sequences
  * _**rna**_ command: to map RNA-seq

The following sections describe the parameters used by each command.

### The _build-bwt-index_ command

`./hpg-aligner build-bwt-index`

The command line options for the _build-bwt-index_ command are:
  
    -g, --ref-genome=<file>       Reference genome
    -i, --bwt-index=<directory>   BWT directory name
    -r, --index-ratio=<int>       BWT index ratio of compression

### The _build-sa-index_ command

`./hpg-aligner build-sa-index`

The command line options for the _build-sa-index_ command are:
  
    -g, --ref-genome=<file>       Reference genome
    -i, --bwt-index=<directory>   SA directory name

### The _dna_ command

For alignment of DNA sequences:

`./hpg-aligner dna `
  
General options:
  
`-f, --fq, --fastq=<file>                                Reads file input`

`-i, --bwt-index=<file>                                  BWT directory name`

`-o, --outdir=<file>                                     Output directory`

`--prefix=<string>                                       File prefix name`
  
Pair mode options:
  
`--fq2, --fastq2=<file>                                  Reads file input #2 (for paired mode)`

`--paired-mode=<int>                                     Pair mode: 0 = single-end, 1 = paired-end, 2 = mate-pair [Default 0]`

`--paired-min-distance=<int>                             Minimum distance between pairs`

`--paired-max-distance=<int>                             Maximum distance between pairs`

Report options:
  
    `--report-all                                            Report all alignments`
`--report-n-best=<int>                                   Report the <n> best alignments`
`--report-n-hits=<int>                                   Report <n> hits`
`--report-only-paired                                    Report only proper paired alignments`
`--report-best                                           Report all alignments with the best score`
`-l, --log-level=<int>                                   Log debug level`
`-t, --time                                              Timming mode active`
`-s, --stats                                             Statistics mode active`
`-h, --help                                              Help option`

Seeding options:
  
--seed-size=<int>                                       Number of nucleotides in a seed
--min-seed-size=<int>                                   Minimum number of nucleotides in a seed
--num-seeds=<int>                                       Number of seeds per read
--min-num-seeds=<int>                                   Minimum number of seeds to create a CAL (if -1, the maximum will be taken)
--max-num-seeds=<int>                                   Maximum number of seeds per read
--min-cal-size=<int>                                    Minimum CAL size
--cal-flank-size=<int>                                  Flank length for CALs

Smith-Waterman options for the gap alignments:
  
  --sw-match=<double>                                     Match value for Smith-Waterman algorithm
  --sw-mismatch=<double>                                  Mismatch value for Smith-Waterman algorithm
  --sw-gap-open=<double>                                  Gap open penalty for Smith-Waterman algorithm
  --sw-gap-extend=<double>                                Gap extend penalty for Smith-Waterman algorithm
  --sw-min-score=<double>                                 Minimum score for valid   mappings
  
Architecture options:
  
  --cpu-threads=<int>                                     Number of CPU threads
  --read-batch-size=<int>                                 Batch size for reading
  


===== The 'rna' command =====

For alignment of RNA sequences:

  ./hpg-aligner rna 
  
General options:
  
  -f, --fq, --fastq=<file>                                Reads file input
  -i, --bwt-index=<file>                                  BWT directory name
  -o, --outdir=<file>                                     Output directory
  -e, --ext=<file>                                        File extend name
  
RNA-seq specific options:
  
  --max-intron-size=<int>                                 Maximum intron size
  --min-intron-size=<int>                                 Minimum intron size

Pair mode options:
  
  --fq2, --fastq2=<file>                                  Reads file input #2 (for paired mode)
  --paired-mode=<int>                                     Pair mode: 0 = single-end, 1 = paired-end, 2 = mate-pair [Default 0]
  --paired-min-distance=<int>                             Minimum distance between pairs
  --paired-max-distance=<int>                             Maximum distance between pairs

Report options:
  
  --report-all                                            Report all alignments
  --report-n-best=<int>                                   Report the <n> best alignments
  --report-n-hits=<int>                                   Report <n> hits
  --report-only-paired                                    Report only proper paired alignments
  --report-best                                           Report all alignments with the best score
  -l, --log-level=<int>                                   Log debug level
  -t, --time                                              Timming mode active
  -s, --stats                                             Statistics mode active
  -h, --help                                              Help option

Seeding options:
  
  --seed-size=<int>                                       Number of nucleotides in a seed
  --min-seed-size=<int>                                   Minimum number of nucleotides in a seed
  --num-seeds=<int>                                       Number of seeds per read
  --min-num-seeds=<int>                                   Minimum number of seeds to create a CAL (if -1, the maximum will be taken)
  --max-num-seeds=<int>                                   Maximum number of seeds per read
  --min-cal-size=<int>                                    Minimum CAL size
  --cal-flank-size=<int>                                  Flank length for CALs

Smith-Waterman options for the gap alignments:
  
  --sw-match=<double>                                     Match value for Smith-Waterman algorithm
  --sw-mismatch=<double>                                  Mismatch value for Smith-Waterman algorithm
  --sw-gap-open=<double>                                  Gap open penalty for Smith-Waterman algorithm
  --sw-gap-extend=<double>                                Gap extend penalty for Smith-Waterman algorithm
  --sw-min-score=<double>                                 Minimum score for valid   mappings
  
Architecture options:
  
  --cpu-threads=<int>                                     Number of CPU threads
  --read-batch-size=<int>                                 Batch size for reading
  --write-batch-size=<int>                                Batch size for writing