# Anotação de variantes com VEP-rs

Tutorial prático para anotação de variantes genômicas em GRCh38 (hg38), utilizando VEP-rs, Ensembl 116 e ClinVar, com foco em genes associados à hematopoiese clonal.

## Como executar

Abra o [Google Colab](https://colab.research.google.com/), crie um notebook e copie cada bloco abaixo para uma célula de código, mantendo a ordem. Alternativamente, abra o notebook [`vep_rs.ipynb`](vep_rs.ipynb) deste repositório. Execute todas as células no mesmo ambiente.

## Passo a passo

### Célula 01 — Atualizar os pacotes

Atualize a lista de pacotes do ambiente.

```bash
%%bash
apt-get update
```

### Célula 02 — Instalar as ferramentas

Instale SAMtools, BCFtools e Tabix.

```bash
%%bash
apt-get install -y samtools bcftools tabix
```

### Célula 03 — Baixar o genoma de referência

Baixe o FASTA hg38 do UCSC.

```bash
%%bash
wget -c https://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.fa.gz
```

### Célula 04 — Descompactar o FASTA

```bash
%%bash
gunzip hg38.fa.gz
```

### Célula 05 — Indexar o FASTA

```bash
%%bash
samtools faidx hg38.fa
```

### Célula 06 — Baixar o GTF do Ensembl 116

```bash
%%bash
wget -c https://ftp.ensembl.org/pub/release-116/gtf/homo_sapiens/Homo_sapiens.GRCh38.116.gtf.gz
```

### Célula 07 — Filtrar três genes de exemplo

Esta célula demonstra a seleção de CALR, JAK2 e TP53. A célula 9 substitui este GTF pela lista ampliada.

```bash
%%bash
gzip -dc Homo_sapiens.GRCh38.116.gtf.gz |
    awk -F '\t' '/^#/ || ($1 ~ /^(9|17|19)$/ && $9 ~ /gene_name "(CALR|JAK2|TP53)";/)' \
    > ensembl116.genes.gtf
```

### Célula 08 — Baixar a lista de genes de hematopoiese clonal

```bash
%%bash
wget -c https://raw.githubusercontent.com/renatopuga/lmabrasil-hg38/main/hpo/Clonal_Hematopoiesis_driver_genes.txt
```

### Célula 09 — Filtrar o GTF pela lista de genes

Inclui também MRTFA, conforme o notebook.

```bash
%%bash
zgrep -E "^#|[[:space:]]gene_name \"($(paste -sd '|' Clonal_Hematopoiesis_driver_genes.txt)|MRTFA)\";" \
    Homo_sapiens.GRCh38.116.gtf.gz > ensembl116.genes.gtf
```

### Célula 10 — Conferir o GTF filtrado

```python
!head ensembl116.genes.gtf
```

### Célula 11 — Baixar o ClinVar

A versão disponível no momento da execução será baixada.

```bash
%%bash
wget -c https://ftp.ncbi.nlm.nih.gov/pub/clinvar/vcf_GRCh38/clinvar.vcf.gz
```

### Célula 12 — Conferir e indexar o ClinVar

```bash
%%bash
bcftools view -h clinvar.vcf.gz |
    awk '/^##fileDate=|^##INFO=<ID=(CLNSIG|ONC|SCI),/'

tabix -f -p vcf clinvar.vcf.gz
ls -lh clinvar.vcf.gz.tbi
```

> O notebook original reserva uma etapa para normalização de variantes, mas não contém um comando implementado. A anotação abaixo utiliza o VCF de exemplo diretamente.

### Célula 13 — Baixar o MANE (opcional)

Recurso adicional, ainda não integrado à anotação abaixo.

```bash
%%bash
wget -c https://ftp.ncbi.nlm.nih.gov/refseq/MANE/MANE_human/release_1.5/MANE.GRCh38.v1.5.summary.txt.gz
gunzip MANE.GRCh38.v1.5.summary.txt.gz
```

### Célula 14 — Baixar o CIViC (opcional)

Recurso adicional, ainda não integrado à anotação abaixo.

```bash
%%bash
wget -c https://civicdb.org/downloads/nightly/nightly-ClinicalEvidenceSummaries.tsv
```

### Célula 15 — Baixar o VCF de exemplo

Clone o repositório LMA Brasil.

```bash
%%bash
git clone https://github.com/renatopuga/lmabrasil-hg38.git
```

### Célula 16 — Instalar o VEP-rs v1.0.0

```bash
%%bash
wget -c https://github.com/natera-open-source/vep-rs/releases/download/v1.0.0/vep-1.0.0-x86_64-unknown-linux-gnu-v2.tar.gz
tar -xvzf vep-1.0.0-x86_64-unknown-linux-gnu-v2.tar.gz
```

### Célula 17 — Conferir os arquivos

```python
!ls
```

### Célula 18 — Construir o cache local

O cache será construído apenas para os genes selecionados no GTF.

```bash
%%bash
./vep-1.0.0-x86_64-unknown-linux-gnu-v2/vep-cache-builder --species homo_sapiens \
    --assembly GRCh38 --release 116 \
    --gtf ensembl116.genes.gtf \
    --genome-fasta hg38.fa \
    --output-dir hg38
```

### Célula 19 — Anotar o VCF com VEP-rs e ClinVar

Os campos incluem classificação germinativa (CLNSIG), oncogenicidade (ONC) e impacto clínico somático (SCI).

```bash
%%bash

clinvar=clinvar.vcf.gz
campos=CLNSIG%CLNREVSTAT%CLNDN%ONC%ONCREVSTAT%ONCDN%SCI%SCIREVSTAT%SCIDN
sample="lmabrasil-hg38/liftOver_WP017_hg19ToHg38.vcf.gz"

./vep-1.0.0-x86_64-unknown-linux-gnu-v2/vep --offline --assembly GRCh38 \
        --json_cache hg38 --fasta hg38.fa --check_ref \
        --vcf --hgvs --allele_number --fork 2 --no_stats --force_overwrite \
        --custom "file=$clinvar,short_name=ClinVar,format=vcf,type=exact,coords=0,fields=$campos" \
        -i "$sample" -o "$sample.vep.vcf"

ls -lh "$sample.vep.vcf"
```

### Célula 20 — Conferir os arquivos VCF

```python
!file lmabrasil-hg38/liftOver_WP017_hg19ToHg38.vcf.gz
!bcftools view -h lmabrasil-hg38/liftOver_WP017_hg19ToHg38.vcf.gz.vep.vcf | grep "ID=CSQ"
```

## Resultado

O arquivo anotado será gerado em:

```text
lmabrasil-hg38/liftOver_WP017_hg19ToHg38.vcf.gz.vep.vcf
```

O VCF contém anotações de consequências moleculares, HGVS e correspondências exatas com ClinVar, quando disponíveis.

**Limitações:** o cache é restrito aos genes selecionados, não equivale ao cache completo do Ensembl e não inclui os metadados que dependem de core table dumps. Variantes em contigs não reconhecidos podem ser ignoradas. MANE e CIViC são apenas baixados nesta versão. Este tutorial é destinado ao ensino e à pesquisa, não à classificação clínica automatizada.

## Referências

- [VEP-rs](https://github.com/natera-open-source/vep-rs)
- [Ensembl](https://www.ensembl.org/)
- [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/)
- [LMA Brasil — dados de exemplo](https://github.com/renatopuga/lmabrasil-hg38)
