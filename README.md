This is the README file

# Environment

This project was developed using micromamba.

## Create the environment

```bash
micromamba create -f IT_evol.yml
micromamba activate IT_evol 
```

## Additional software

### FASTA36 (ssearch36)

`ssearch36` is not currently available via Bioconda for macOS arm64 (and some other OSs) and must be compiled manually.

#### Clone the source

```bash
git clone https://github.com/wrpearson/fasta36.git
```

#### Compile

```bash
cd fasta36/make
make -f Makefile.os_x_arm64
```

#### Install into the active environment

```bash
cp ../bin/ssearch36 $CONDA_PREFIX/bin/
```

#### Verify

```bash
which ssearch36
ssearch36 -h
```