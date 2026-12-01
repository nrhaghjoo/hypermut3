# Extensions in this fork

This fork of [Hypermut 3](https://github.com/MolEvolEpid/hypermut3) (Los Alamos
National Laboratory, BSD-3) adds two entry points. The original `hypermut.py`
is unchanged.

## `hypermut_bam.py` – reads from a BAM file

Runs the Hypermut 3 test on every read of a BAM file mapped to a reference,
instead of on sequences of a FASTA alignment. Each read is rebuilt as a pairwise
alignment against the reference from its aligned pairs (insertions removed), and
then scored as in `hypermut.py`.

```bash
python hypermut_bam.py sample.sorted.bam reference.fasta G A -d RD -p results/sample_
```

Arguments are the same as for `hypermut.py`, except that the first two are the
BAM file and the reference FASTA. Needs `pysam`.

## `hypermut_consensus.py` – consensus as the reference

Uses the majority consensus of the alignment (gaps kept; a base needs at least
5 supporting sequences and `--consensus-threshold`, default 0.6) as the
reference instead of the first sequence. Useful for clusters of sequences from
one individual where no ancestral sequence is available.

```bash
python hypermut_consensus.py cluster_aligned.fasta G A -d RD -p results/cluster1_ --consensus-threshold 0.6
```

Both write the same `summary.csv`, `positions.csv` and `args.csv` files as `hypermut.py`.
