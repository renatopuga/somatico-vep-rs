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

### Célula 07 — Filtrar três genes de exemplo (ignorar)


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

### Anotar o VCF com ClinVar

O notebook anexado conserva o log de uma anotação bem-sucedida, mas não o comando que a produziu. A receita abaixo foi reconstruída usando a documentação do VEP-rs; confira as opções disponíveis no binário instalado (`vep --help`). Ela solicita `ALLELE_NUM` para relacionar corretamente a consequência ao ALT em registros multialélicos.

```bash
%%bash
set -e
cd /content
./vep-1.0.0-x86_64-unknown-linux-gnu-v2/vep \
    --input_file lmabrasil-hg38/liftOver_WP017_hg19ToHg38.vcf.gz \
    --output_file /content/WP017.vep.vcf \
    --format vcf --vcf --offline --json_cache hg38 \
    --species homo_sapiens --assembly GRCh38 --fasta hg38.fa \
    --symbol --hgvs --numbers --allele_number \
    --custom 'file=clinvar.vcf.gz,short_name=ClinVar,format=vcf,type=exact,coords=0,fields=CLNSIG%CLNDN%CLNREVSTAT%ONC%ONCDN%ONCREVSTAT%SCI%SCIDN%SCIREVSTAT' \
    --fork 2 --force_overwrite
```

Se já possuir o VCF anotado da execução original, pode utilizar esta alternativa **no lugar** da célula anterior:

```bash
%%bash
cp /content/lmabrasil-hg38/liftOver_WP017_hg19ToHg38.vcf.gz.vep.vcf /content/WP017.vep.vcf
```

A alternativa exige que o arquivo exista; nem todos os VCFs anteriores incluem `ALLELE_NUM`. O código da próxima etapa não atribui uma VAF individual quando o alelo não pode ser identificado com segurança.

### Conferir a anotação

```bash
%%bash
bcftools view -h /content/liftOver_WP017_hg19ToHg38.vcf.gz.vep.vcf | grep '^##INFO=<ID=CSQ,'
bcftools query -l /content/liftOver_WP017_hg19ToHg38.vcf.gz.vep.vcf
```

O campo `CSQ` contém anotações separadas por vírgula, com campos internos separados por `|`. A ordem dos campos é definida no cabeçalho. O cache construído a partir do GTF não contém todos os dados do cache Ensembl completo; campos como HGNC_ID podem ficar vazios.

## Exportar as consequências e integrar MANE

### Converter CSQ e FORMAT em uma tabela

Uma linha representa uma anotação de um alelo em um transcrito (ou uma consequência sem transcrito). `ALT` mantém a lista original do VCF; `ALT_anotado` identifica o alelo correspondente quando possível. Os campos GT, DP, AD e AF são preservados com os nomes reais WP017 e WP018.

```python
from pathlib import Path
from urllib.parse import unquote
import pandas as pd

pasta = Path('/content')
arquivo = pasta / 'WP017.vep.vcf'
caso = 'WP017'
amostras = ('WP017', 'WP018')
campos_vep = [
    'Allele', 'ALLELE_NUM', 'SYMBOL', 'Consequence', 'Feature',
    'HGVSc', 'HGVSp', 'EXON',
    'ClinVar', 'ClinVar_CLNSIG', 'ClinVar_CLNDN', 'ClinVar_CLNREVSTAT',
    'ClinVar_ONC', 'ClinVar_ONCDN', 'ClinVar_ONCREVSTAT',
    'ClinVar_SCI', 'ClinVar_SCIDN', 'ClinVar_SCIREVSTAT',
]
linhas = []
campos_csq = None
indices = None

with arquivo.open() as vcf:
    for linha in vcf:
        if linha.startswith('##INFO=<ID=CSQ,'):
            campos_csq = linha.split('Format: ', 1)[1].split('"')[0].split('|')
        if linha.startswith('#CHROM'):
            nomes = linha.rstrip('\n').split('\t')[9:]
            indices = {a: 9 + nomes.index(a) for a in amostras}
        if linha.startswith('#'):
            continue
        if campos_csq is None or indices is None:
            raise ValueError('Cabeçalho CSQ ou amostras ausentes')

        col = linha.rstrip('\n').split('\t')
        info = dict(c.split('=', 1) for c in col[7].split(';') if '=' in c)
        if not info.get('CSQ') or info['CSQ'] == '.':
            continue

        formato = col[8].split(':')
        alts = col[4].split(',')
        registro = dict(Caso=caso, CHROM=col[0], POS=col[1],
                        REF=col[3], ALT=col[4], FILTER=col[6])
        for a, indice in indices.items():
            valores = dict(zip(formato, col[indice].split(':')))
            for campo in ('GT', 'DP', 'AD', 'AF'):
                registro[f'{campo}_{a}'] = valores.get(campo, '.')

        for texto in info['CSQ'].split(','):
            efeito = dict(zip(campos_csq, texto.split('|')))
            anotacao = {c: unquote(efeito.get(c) or '.') for c in campos_vep}
            numero = anotacao['ALLELE_NUM']
            if numero.isdigit() and 1 <= int(numero) <= len(alts):
                i = int(numero)
            elif len(alts) == 1:
                i = 1
            else:
                i = None  # Não adivinhar o ALT em sítios multialélicos.
            linhas.append({**registro, **anotacao,
                           'ALT_indice': i,
                           'ALT_anotado': alts[i-1] if i is not None else '.'})

variantes = pd.DataFrame(linhas)
if variantes.empty:
    raise ValueError('Nenhuma anotação CSQ encontrada')
variantes['ALT_indice'] = variantes['ALT_indice'].astype('Int64')
variantes.to_csv(pasta / 'consequencias.tsv', sep='\t', index=False)
print('Total de anotações:', len(variantes))
display(variantes.head(8))
```

### Relacionar Ensembl e RefSeq por MANE

O cruzamento utiliza o identificador Ensembl versionado presente em HGVSc, tal como no notebook. A junção interna exclui consequências sem correspondência exata com MANE. Não equivale a selecionar exclusivamente MANE Select: se disponível, `MANE_status` permite distinguir Select e Plus Clinical.

```python
mane = pd.read_csv('/content/MANE.GRCh38.v1.5.summary.txt', sep='\t', dtype=str)
variantes['Ensembl_nuc'] = variantes['HGVSc'].str.split(':', n=1).str[0]
colunas_mane = ['Ensembl_nuc', 'RefSeq_nuc']
if 'MANE_status' in mane.columns:
    colunas_mane.append('MANE_status')
resumo = variantes.merge(mane[colunas_mane], on='Ensembl_nuc', how='inner',
                          validate='many_to_one')
print('Anotações com correspondência MANE:', len(resumo))
display(resumo[['Caso', 'SYMBOL', 'RefSeq_nuc', 'HGVSc', 'Consequence', 'FILTER']])
```

## Frequência alélica observada (VAF)

### VAF acumulada e por alelo

`AD` contém a profundidade para REF seguida das profundidades para cada ALT, na ordem do VCF. Para calcular a VAF observada, usamos a soma de AD como denominador; ela pode diferir de DP. O AF do Mutect2 é preservado sem alteração.

```python
def profundidades(ad):
    if pd.isna(ad) or ad in ('', '.'):
        return None
    try:
        valores = [int(x) for x in str(ad).split(',')]
    except ValueError:
        return None
    if len(valores) < 2 or min(valores) < 0 or sum(valores) == 0:
        return None
    return valores


def vaf_observada(ad):
    valores = profundidades(ad)
    if valores is None:
        return None
    return round(100 * sum(valores[1:]) / sum(valores), 1)


def vaf_por_alt(ad):
    valores = profundidades(ad)
    if valores is None:
        return None
    return ','.join(f'{100*x/sum(valores):.1f}' for x in valores[1:])


def vaf_alelo(ad, indice, alt):
    valores = profundidades(ad)
    if valores is None or pd.isna(indice):
        return None
    i = int(indice)
    if len(valores) != len(alt.split(',')) + 1 or not 1 <= i < len(valores):
        return None
    return round(100 * valores[i] / sum(valores), 1)


for a in ('WP017', 'WP018'):
    resumo[f'VAF_{a}_pct'] = resumo[f'AD_{a}'].map(vaf_observada)
    resumo[f'VAF_{a}_por_ALT_pct'] = resumo[f'AD_{a}'].map(vaf_por_alt)
    resumo[f'VAF_{a}_alelo_pct'] = resumo.apply(
        lambda r: vaf_alelo(r[f'AD_{a}'], r['ALT_indice'], r['ALT']), axis=1)

resumo.to_csv('/content/resumo_mane.tsv', sep='\t', index=False)
display(resumo[['Caso', 'SYMBOL', 'REF', 'ALT', 'ALT_anotado',
                'AD_WP017', 'AF_WP017', 'VAF_WP017_pct', 'VAF_WP017_alelo_pct',
                'AD_WP018', 'AF_WP018', 'VAF_WP018_pct', 'VAF_WP018_alelo_pct']])
```

Exemplo multialélico observado no notebook: MDM4, `REF=GT`, `ALT=G,GTT`, `AD_WP017=35,8,21`. Total = 64 reads; VAF ALT1 = 12,5%; VAF ALT2 = 32,8%; VAF acumulada = 45,3%. Não atribua 45,3% a cada alelo individualmente. Se o `ALLELE_NUM` estiver ausente, o campo individual fica vazio nos sítios multialélicos, mas as VAFs de todos os ALT permanecem disponíveis na ordem do VCF.

### Selecionar variantes PASS para revisão

O TSV completo mantém inclusive variantes não PASS para discussão didática. A tabela abaixo seleciona somente registros com `FILTER=PASS`; isso não demonstra por si só que a variante seja somática ou clinicamente relevante.

```python
pass_mane = resumo.loc[resumo['FILTER'].eq('PASS')].copy()
pass_mane.to_csv('/content/resumo_mane_pass.tsv', sep='\t', index=False)
print('Anotações MANE PASS:', len(pass_mane))
display(pass_mane.head(10))
```

## Evidências clínicas

### Inspecionar o ClinVar

```python
display(resumo[['SYMBOL', 'HGVSc', 'ClinVar', 'ClinVar_CLNSIG',
                'ClinVar_CLNREVSTAT', 'ClinVar_ONC', 'ClinVar_ONCREVSTAT',
                'ClinVar_SCI', 'ClinVar_SCIDN', 'ClinVar_SCIREVSTAT']])
```

| Campo | Interpretação |
|---|---|
| CLNSIG | Classificação germinativa agregada |
| ONC | Classificação de oncogenicidade |
| SCI | Impacto clínico somático |
| CLNDN / ONCDN / SCIDN | Condições associadas às respectivas categorias |
| CLNREVSTAT / ONCREVSTAT / SCIREVSTAT | Status de revisão das respectivas classificações |

Ausência de anotação não significa benignidade. Uma classificação germinativa patogênica não equivale a ação terapêutica somática. Avalie evidências, contexto tumoral e qualidade da chamada separadamente.
