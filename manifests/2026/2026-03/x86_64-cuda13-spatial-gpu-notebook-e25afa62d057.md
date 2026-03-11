# Build manifest for image: spatial-gpu-notebook:e25afa62d057

## Build Info

- Build timestamp: 2026-03-11T13:16:39Z
- Docker image: `quay.io/huchlab/spatial-gpu-notebook:e25afa62d057`
- Docker image size: 47.3GB
- Git commit SHA: [e25afa62d0572ac315a250ec8e9584ffceb8e9ef](https://github.com/huchlab/sequencing-docker-stacks/commit/e25afa62d0572ac315a250ec8e9584ffceb8e9ef)
- Git commit message:

```text
[FAST_BUILD] Bump anchore/sbom-action (#688)

Bumps [anchore/sbom-action](https://github.com/anchore/sbom-action) from 0.23.0 to 0.23.1.
- [Release notes](https://github.com/anchore/sbom-action/releases)
- [Changelog](https://github.com/anchore/sbom-action/blob/main/RELEASE.md)
- [Commits](https://github.com/anchore/sbom-action/compare/17ae1740179002c89186b61233e0f892c3118b11...57aae528053a48a3f6235f2d9461b05fbcb7366d)

---
updated-dependencies:
- dependency-name: anchore/sbom-action
  dependency-version: 0.23.1
  dependency-type: direct:production
  update-type: version-update:semver-patch
...

Signed-off-by: dependabot[bot] <support@github.com>
Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
```

## Python Packages

Python 3.13.12

`conda info`:

```text
     active environment : None
       user config file : /home/jovyan/.condarc
 populated config files : /opt/conda/.condarc
                          /home/jovyan/.condarc
          conda version : 26.1.1
    conda-build version : not installed
         python version : 3.13.12.final.0
                 solver : libmamba (default)
       virtual packages : __archspec=1=zen2
                          __conda=26.1.1=0
                          __glibc=2.39=0
                          __linux=6.14.0=0
                          __unix=0=0
       base environment : /opt/conda  (writable)
      conda av data dir : /opt/conda/etc/conda
  conda av metadata url : None
           channel URLs : https://conda.anaconda.org/conda-forge/linux-64
                          https://conda.anaconda.org/conda-forge/noarch
                          https://conda.anaconda.org/bioconda/linux-64
                          https://conda.anaconda.org/bioconda/noarch
          package cache : /opt/conda/pkgs
                          /home/jovyan/.conda/pkgs
       envs directories : /opt/conda/envs
                          /home/jovyan/.conda/envs
    temporary directory : /tmp
               platform : linux-64
             user-agent : conda/26.1.1 requests/2.32.5 CPython/3.13.12 Linux/6.14.0-1017-azure ubuntu/24.04.4 glibc/2.39 solver/libmamba conda-libmamba-solver/25.11.0 libmambapy/2.5.0
                UID:GID : 1000:100
             netrc file : None
           offline mode : False
```

`mamba info`:

```text
       libmamba version : 2.5.0
          mamba version : 2.5.0
           curl version : libcurl/8.18.0 OpenSSL/3.6.1 zlib/1.3.1 zstd/1.5.7 libssh2/1.11.1 nghttp2/1.67.0 mit-krb5/1.21.3
     libarchive version : libarchive 3.8.5 zlib/1.3.1 liblzma/5.8.2 bz2lib/1.0.8 liblz4/1.10.0 libzstd/1.5.7 liblzo2/2.10 openssl/3.5.4 libb2/bundled
       envs directories : /opt/conda/envs
          package cache : /opt/conda/pkgs
                          /home/jovyan/.mamba/pkgs
            environment : base
           env location : /opt/conda
      user config files : /home/jovyan/.mambarc
 populated config files : /home/jovyan/.condarc
                          /opt/conda/.condarc
       virtual packages : __unix=0=0
                          __linux=6.14.0=0
                          __glibc=2.39=0
                          __archspec=1=x86_64_v3
               channels : https://conda.anaconda.org/conda-forge/linux-64
                          https://conda.anaconda.org/conda-forge/noarch
                          https://conda.anaconda.org/bioconda/linux-64
                          https://conda.anaconda.org/bioconda/noarch
       base environment : /opt/conda
               platform : linux-64
```

`mamba list`:

```text
List of packages in environment: "/opt/conda"

  Name                                  Version       Build                                         Channel
─────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  FlowIO                                1.4.0         pypi_0                                        pypi
  HeapDict                              1.0.1         pypi_0                                        pypi
  PIMS                                  0.7           pypi_0                                        pypi
  Pint                                  0.25.2        pypi_0                                        pypi
  PyOpenGL                              3.1.10        pypi_0                                        pypi
  PySCIPOpt                             5.2.1         pypi_0                                        pypi
  QtPy                                  2.4.3         pypi_0                                        pypi
  Sphinx                                9.1.0         pypi_0                                        pypi
  _openmp_mutex                         4.5           7_kmp_llvm                                    conda-forge
  _python_abi3_support                  1.0           hd8ed1ab_2                                    conda-forge
  _r-mutex                              1.0.1         anacondar_1                                   conda-forge
  _x86_64-microarch-level               3             3_x86_64_v3                                   conda-forge
  absl-py                               2.4.0         pyhd8ed1ab_0                                  conda-forge
  adjusttext                            1.3.0         pyhd8ed1ab_0                                  conda-forge
  aiobotocore                           3.2.1         pypi_0                                        pypi
  aiofiles                              25.1.0        pypi_0                                        pypi
  aiohappyeyeballs                      2.6.1         pyhd8ed1ab_0                                  conda-forge
  aiohttp                               3.13.3        py313hd6074c6_0                               conda-forge
  aioitertools                          0.13.0        pypi_0                                        pypi
  aiosignal                             1.4.0         pyhd8ed1ab_0                                  conda-forge
  alabaster                             1.0.0         pypi_0                                        pypi
  alembic                               1.18.4        pyhcf101f3_0                                  conda-forge
  alsa-lib                              1.2.15.3      hb03c661_0                                    conda-forge
  altair                                6.0.0         pyhd8ed1ab_1                                  conda-forge
  ampl-asl                              1.0.0         h5888daf_2                                    conda-forge
  anndata                               0.12.10       pyhd8ed1ab_0                                  conda-forge
  anndata2ri                            2.0           pyhdfd78af_0                                  bioconda
  annotated-doc                         0.0.4         pypi_0                                        pypi
  annotated-types                       0.7.0         pyhd8ed1ab_1                                  conda-forge
  annsel                                0.1.2         pypi_0                                        pypi
  anyio                                 4.12.1        pyhcf101f3_0                                  conda-forge
  anywidget                             0.9.21        pypi_0                                        pypi
  aom                                   3.9.1         hac33072_0                                    conda-forge
  app-model                             0.4.0         pypi_0                                        pypi
  appdirs                               1.4.4         pypi_0                                        pypi
  arboreto                              0.1.6         pyh7e72e81_1                                  bioconda
  archspec                              0.2.5         pyhd8ed1ab_0                                  conda-forge
  argcomplete                           3.6.3         pyhd8ed1ab_0                                  conda-forge
  argon2-cffi                           25.1.0        pyhd8ed1ab_0                                  conda-forge
  argon2-cffi-bindings                  25.1.0        py313h07c4f96_2                               conda-forge
  arpack                                3.9.1         nompi_hf03ea27_102                            conda-forge
  array-api-compat                      1.14.0        pyhc364b38_0                                  conda-forge
  arrow                                 1.4.0         pyhcf101f3_0                                  conda-forge
  asciitree                             0.3.3         pypi_0                                        pypi
  asttokens                             3.0.1         pyhd8ed1ab_0                                  conda-forge
  async-lru                             2.2.0         pyhcf101f3_0                                  conda-forge
  attr                                  2.5.2         h39aace5_0                                    conda-forge
  attrs                                 25.4.0        pyhcf101f3_1                                  conda-forge
  aws-c-auth                            0.9.3         hef928c7_0                                    conda-forge
  aws-c-cal                             0.9.13        h2c9d079_1                                    conda-forge
  aws-c-common                          0.12.6        hb03c661_0                                    conda-forge
  aws-c-compression                     0.3.1         h8b1a151_9                                    conda-forge
  aws-c-event-stream                    0.5.7         h28f887f_1                                    conda-forge
  aws-c-http                            0.10.7        ha8fc4e3_5                                    conda-forge
  aws-c-io                              0.23.3        hdaf4b65_5                                    conda-forge
  aws-c-mqtt                            0.13.3        hc63082f_11                                   conda-forge
  aws-c-s3                              0.11.3        h06ab39a_1                                    conda-forge
  aws-c-sdkutils                        0.2.4         h8b1a151_4                                    conda-forge
  aws-checksums                         0.2.7         h8b1a151_5                                    conda-forge
  aws-crt-cpp                           0.35.4        h8824e59_0                                    conda-forge
  aws-sdk-cpp                           1.11.606      h20b40b1_10                                   conda-forge
  azure-core-cpp                        1.16.2        h206d751_0                                    conda-forge
  azure-identity-cpp                    1.13.3        hed0cdb0_1                                    conda-forge
  azure-storage-blobs-cpp               12.16.0       hdd73cc9_1                                    conda-forge
  azure-storage-common-cpp              12.12.0       ha7a2c86_1                                    conda-forge
  azure-storage-files-datalake-cpp      12.14.0       h52c5a47_1                                    conda-forge
  babel                                 2.18.0        pyhcf101f3_1                                  conda-forge
  backports.zstd                        1.3.0         py313h18e8e13_0                               conda-forge
  beautifulsoup4                        4.14.3        pyha770c72_0                                  conda-forge
  binutils_impl_linux-64                2.45.1        default_hfdba357_101                          conda-forge
  bioconductor-annotationdbi            1.68.0        r44hdfd78af_0                                 bioconda
  bioconductor-annotationfilter         1.30.0        r44hdfd78af_0                                 bioconda
  bioconductor-assorthead               1.0.0         r44hdfd78af_0                                 bioconda
  bioconductor-basilisk                 1.18.0        r44hdfd78af_0                                 bioconda
  bioconductor-basilisk.utils           1.18.0        r44hdfd78af_0                                 bioconda
  bioconductor-batchelor                1.22.0        r44he5774e6_0                                 bioconda
  bioconductor-beachmat                 2.22.0        r44he5774e6_1                                 bioconda
  bioconductor-biobase                  2.66.0        r44h3df3fcb_0                                 bioconda
  bioconductor-biocfilecache            2.14.0        r44hdfd78af_0                                 bioconda
  bioconductor-biocgenerics             0.52.0        r44hdfd78af_3                                 bioconda
  bioconductor-biocio                   1.16.0        r44hdfd78af_0                                 bioconda
  bioconductor-biocneighbors            2.0.0         r44he5774e6_1                                 bioconda
  bioconductor-biocparallel             1.40.0        r44he5774e6_1                                 bioconda
  bioconductor-biocsingular             1.22.0        r44he5774e6_1                                 bioconda
  bioconductor-biomart                  2.62.0        r44hdfd78af_0                                 bioconda
  bioconductor-biostrings               2.74.0        r44h3df3fcb_1                                 bioconda
  bioconductor-biovizbase               1.54.0        r44h3df3fcb_1                                 bioconda
  bioconductor-bluster                  1.16.0        r44he5774e6_1                                 bioconda
  bioconductor-bsgenome                 1.74.0        r44hdfd78af_0                                 bioconda
  bioconductor-ccplotr                  1.4.0         r44hdfd78af_0                                 bioconda
  bioconductor-clusterprofiler          4.14.0        r44hdfd78af_0                                 bioconda
  bioconductor-complexheatmap           2.22.0        r44hdfd78af_0                                 bioconda
  bioconductor-data-packages            20260207      hdfd78af_0                                    bioconda
  bioconductor-decoupler                2.12.0        r44hdfd78af_0                                 bioconda
  bioconductor-delayedarray             0.32.0        r44h3df3fcb_1                                 bioconda
  bioconductor-delayedmatrixstats       1.28.0        r44hdfd78af_0                                 bioconda
  bioconductor-deseq2                   1.46.0        r44he5774e6_1                                 bioconda
  bioconductor-dir.expiry               1.14.0        r44hdfd78af_0                                 bioconda
  bioconductor-dose                     4.0.0         r44hdfd78af_0                                 bioconda
  bioconductor-edger                    4.4.0         r44h3df3fcb_0                                 bioconda
  bioconductor-enrichplot               1.26.1        r44hdfd78af_0                                 bioconda
  bioconductor-ensembldb                2.30.0        r44hdfd78af_0                                 bioconda
  bioconductor-fgsea                    1.32.2        r44he5774e6_0                                 bioconda
  bioconductor-genomeinfodb             1.42.0        r44hdfd78af_2                                 bioconda
  bioconductor-genomeinfodbdata         1.2.13        r44hdfd78af_0                                 bioconda
  bioconductor-genomicalignments        1.42.0        r44h3df3fcb_1                                 bioconda
  bioconductor-genomicfeatures          1.58.0        r44hdfd78af_0                                 bioconda
  bioconductor-genomicranges            1.58.0        r44h3df3fcb_2                                 bioconda
  bioconductor-ggtree                   3.14.0        r44hdfd78af_0                                 bioconda
  bioconductor-go.db                    3.20.0        r44hdfd78af_0                                 bioconda
  bioconductor-gosemsim                 2.32.0        r44he5774e6_1                                 bioconda
  bioconductor-graph                    1.84.0        r44h3df3fcb_1                                 bioconda
  bioconductor-gviz                     1.50.0        r44hdfd78af_0                                 bioconda
  bioconductor-hdf5array                1.34.0        r44h15a9599_1                                 bioconda
  bioconductor-interactionset           1.34.0        r44he5774e6_0                                 bioconda
  bioconductor-iranges                  2.40.0        r44h3df3fcb_2                                 bioconda
  bioconductor-keggrest                 1.46.0        r44hdfd78af_0                                 bioconda
  bioconductor-limma                    3.62.1        r44h15a9599_1                                 bioconda
  bioconductor-loomexperiment           1.24.0        r44hdfd78af_0                                 bioconda
  bioconductor-mast                     1.32.0        r44hdfd78af_0                                 bioconda
  bioconductor-matrixgenerics           1.18.0        r44hdfd78af_0                                 bioconda
  bioconductor-metapod                  1.14.0        r44he5774e6_1                                 bioconda
  bioconductor-nebulosa                 1.16.0        r44hdfd78af_0                                 bioconda
  bioconductor-org.hs.eg.db             3.20.0        r44hdfd78af_0                                 bioconda
  bioconductor-org.mm.eg.db             3.20.0        r44hdfd78af_0                                 bioconda
  bioconductor-protgenerics             1.38.0        r44hdfd78af_1                                 bioconda
  bioconductor-qvalue                   2.38.0        r44hdfd78af_0                                 bioconda
  bioconductor-residualmatrix           1.16.0        r44hdfd78af_0                                 bioconda
  bioconductor-rgraphviz                2.50.0        r44he5774e6_1                                 bioconda
  bioconductor-rhdf5                    2.50.0        r44h77050f0_1                                 bioconda
  bioconductor-rhdf5filters             1.18.0        r44h77050f0_1                                 bioconda
  bioconductor-rhdf5lib                 1.28.0        r44h15a9599_0                                 bioconda
  bioconductor-rhtslib                  3.2.0         r44h15a9599_2                                 bioconda
  bioconductor-rsamtools                2.22.0        r44h77050f0_1                                 bioconda
  bioconductor-rtracklayer              1.66.0        r44h15a9599_1                                 bioconda
  bioconductor-s4arrays                 1.6.0         r44h3df3fcb_1                                 bioconda
  bioconductor-s4vectors                0.44.0        r44h3df3fcb_2                                 bioconda
  bioconductor-scaledmatrix             1.14.0        r44hdfd78af_0                                 bioconda
  bioconductor-scater                   1.34.1        r44hdfd78af_0                                 bioconda
  bioconductor-scran                    1.34.0        r44he5774e6_1                                 bioconda
  bioconductor-scuttle                  1.16.0        r44he5774e6_1                                 bioconda
  bioconductor-singlecellexperiment     1.28.0        r44hdfd78af_0                                 bioconda
  bioconductor-sparsearray              1.6.0         r44h3df3fcb_1                                 bioconda
  bioconductor-sparsematrixstats        1.18.0        r44he5774e6_1                                 bioconda
  bioconductor-summarizedexperiment     1.36.0        r44hdfd78af_0                                 bioconda
  bioconductor-topgo                    2.58.0        r44hdfd78af_0                                 bioconda
  bioconductor-trackviewer              1.42.0        r44hdfd78af_0                                 bioconda
  bioconductor-treeio                   1.30.0        r44hdfd78af_0                                 bioconda
  bioconductor-txdbmaker                1.2.0         r44hdfd78af_0                                 bioconda
  bioconductor-ucsc.utils               1.2.0         r44h9ee0642_1                                 bioconda
  bioconductor-variantannotation        1.52.0        r44h15a9599_1                                 bioconda
  bioconductor-xvector                  0.46.0        r44h15a9599_2                                 bioconda
  bioconductor-zellkonverter            1.16.0        r44hdfd78af_0                                 bioconda
  bioconductor-zlibbioc                 1.52.0        r44h3df3fcb_2                                 bioconda
  biopython                             1.86          py313h07c4f96_1                               conda-forge
  black                                 26.3.0        pypi_0                                        pypi
  blas                                  2.305         openblas                                      conda-forge
  blas-devel                            3.11.0        5_h1ea3ea9_openblas                           conda-forge
  bleach                                6.3.0         pyhcf101f3_1                                  conda-forge
  bleach-with-css                       6.3.0         hbca2aae_1                                    conda-forge
  blinker                               1.9.0         pyhff2d567_0                                  conda-forge
  blosc                                 1.21.6        he440d0b_1                                    conda-forge
  bokeh                                 3.8.2         pyhd8ed1ab_0                                  conda-forge
  boltons                               25.0.0        pyhd8ed1ab_0                                  conda-forge
  botocore                              1.42.61       pypi_0                                        pypi
  bottleneck                            1.6.0         np2py313hc18bace_3                            conda-forge
  branca                                0.8.2         pyhd8ed1ab_0                                  conda-forge
  brotli                                1.2.0         hed03a55_1                                    conda-forge
  brotli-bin                            1.2.0         hb03c661_1                                    conda-forge
  brotli-python                         1.2.0         py313hf159716_1                               conda-forge
  brunsli                               0.1           hd1e3526_2                                    conda-forge
  build                                 1.4.0         pypi_0                                        pypi
  bwidget                               1.10.1        ha770c72_1                                    conda-forge
  bzip2                                 1.0.8         hda65f42_9                                    conda-forge
  c-ares                                1.34.6        hb03c661_0                                    conda-forge
  c-blosc2                              2.23.1        hc31b594_0                                    conda-forge
  ca-certificates                       2026.2.25     hbd8a1cb_0                                    conda-forge
  cached-property                       1.5.2         hd8ed1ab_1                                    conda-forge
  cached_property                       1.5.2         pyha770c72_1                                  conda-forge
  cachetools                            7.0.5         pyhd8ed1ab_0                                  conda-forge
  cachey                                0.2.1         pypi_0                                        pypi
  cairo                                 1.18.4        he90730b_1                                    conda-forge
  cellbender                            0.3.0         pypi_0                                        pypi
  cellrank                              2.1.0         pyhac95a24_0                                  conda-forge
  celltypist                            1.7.1         pyhdfd78af_0                                  bioconda
  certifi                               2026.2.25     pyhd8ed1ab_0                                  conda-forge
  certipy                               0.2.2         pyhd8ed1ab_0                                  conda-forge
  cffi                                  2.0.0         py313hf46b229_1                               conda-forge
  charls                                2.4.3         hecca717_0                                    conda-forge
  charset-normalizer                    3.4.5         pyhd8ed1ab_0                                  conda-forge
  clarabel                              0.11.1        py313h5c7d99a_2                               conda-forge
  click                                 8.3.1         pyh8f84b5b_1                                  conda-forge
  cloudpickle                           3.1.2         pyhcf101f3_1                                  conda-forge
  colorama                              0.4.6         pyhd8ed1ab_1                                  conda-forge
  colorcet                              3.1.0         pyhd8ed1ab_1                                  conda-forge
  comm                                  0.2.3         pyhe01879c_0                                  conda-forge
  conda                                 26.1.1        py313h78bf25f_0                               conda-forge
  conda-libmamba-solver                 25.11.0       pyhd8ed1ab_1                                  conda-forge
  conda-package-handling                2.4.0         pyh7900ff3_2                                  conda-forge
  conda-package-streaming               0.12.0        pyhd8ed1ab_0                                  conda-forge
  contourpy                             1.3.3         py313hc8edb43_4                               conda-forge
  corneto                               0.9.1a6       pypi_0                                        pypi
  cpp-expected                          1.3.1         h171cf75_0                                    conda-forge
  cpython                               3.13.12       py313hd8ed1ab_100                             conda-forge
  cryptography                          46.0.5        py313heb322e3_0                               conda-forge
  cucim                                 25.12.00      cuda13_py313_251210_ghg0ea8217_gn0_phc494990  rapidsai
  cuda-bindings                         13.1.1        py313hd6fa174_1                               nvidia
  cuda-cccl_linux-64                    13.0.85       1                                             nvidia
  cuda-core                             0.3.2         py313hb1ccf29_0                               nvidia
  cuda-crt-dev_linux-64                 13.0.88       0                                             nvidia
  cuda-cudart                           13.0.96       ha533d76_1                                    nvidia
  cuda-cudart-dev                       13.0.96       h3b4bcfc_1                                    nvidia
  cuda-cudart-dev_linux-64              13.0.96       hbe36340_1                                    nvidia
  cuda-cudart-static                    13.0.96       h3b4bcfc_1                                    nvidia
  cuda-cudart-static_linux-64           13.0.96       hbe36340_1                                    nvidia
  cuda-cudart_linux-64                  13.0.96       h73695a4_1                                    nvidia
  cuda-nvrtc                            13.0.88       hb0a779f_0                                    nvidia
  cuda-nvvm-impl                        13.0.88       h3b4bcfc_0                                    nvidia
  cuda-pathfinder                       1.3.1         pyhcf101f3_0                                  nvidia
  cuda-profiler-api                     13.0.85       h6a26bb4_0                                    nvidia
  cuda-python                           13.1.1        pyhecae5ae_1                                  nvidia
  cuda-version                          13.0          3                                             nvidia
  cudf                                  25.12.00      cuda13_py313_251210_580975be                  rapidsai
  cudf-polars                           25.12.00      cuda13_py313_251210_580975be                  rapidsai
  cudf_kafka                            25.12.00      cuda13_py313_251210_580975be                  rapidsai
  cudnn                                 9.20.0.48     hf3c2b3b_0                                    nvidia
  cugraph                               25.12.02      cuda13_py313_251211_9765e20f                  rapidsai
  cuml                                  25.12.00      cuda13_py313_251211_5c22c200                  rapidsai
  cupy                                  13.6.0        py313h727d180_2                               conda-forge
  cupy-core                             13.6.0        py313h0630d88_2                               conda-forge
  curl                                  8.18.0        h4e3cde8_0                                    conda-forge
  cusparselt                            0.8.1.1       ha5d3b03_0                                    nvidia
  custreamz                             25.12.00      cuda13_py313_251210_580975be                  rapidsai
  cutensor                              2.5.0         0                                             nvidia
  cutensor-cuda-13                      2.5.0         0                                             nvidia
  cuvs                                  25.12.00      cuda13_py313_251211_fc27938b                  rapidsai
  cuxfilter                             25.12.00      cuda13_py313_251211_0e91a395                  rapidsai
  cvxpy                                 1.7.5         py313hc693397_1                               conda-forge
  cvxpy-base                            1.7.5         np2py313h73dcb5b_1                            conda-forge
  cycler                                0.12.1        pyhcf101f3_2                                  conda-forge
  cyrus-sasl                            2.1.28        hd9c7081_0                                    conda-forge
  cytetype                              0.19.3        pypi_0                                        pypi
  cython                                3.2.4         py313hc80a56d_0                               conda-forge
  cytoolz                               1.1.0         py313h07c4f96_2                               conda-forge
  dask                                  2025.9.2      pyhcf101f3_0                                  conda-forge
  dask-core                             2025.9.2      pyhcf101f3_0                                  conda-forge
  dask-cuda                             25.12.00      py313_251210_7edf2c69                         rapidsai
  dask-cudf                             25.12.00      cuda13_py313_251210_580975be                  rapidsai
  dask-expr                             0.4.0         pyhd8ed1ab_0                                  conda-forge
  dask-image                            2025.11.0     pypi_0                                        pypi
  datashader                            0.18.2        pyhd8ed1ab_0                                  conda-forge
  dav1d                                 1.2.1         hd590300_0                                    conda-forge
  dbus                                  1.16.2        h24cb091_1                                    conda-forge
  dcor                                  0.7           pyhd8ed1ab_0                                  conda-forge
  debugpy                               1.8.20        py313h5d5ffb9_0                               conda-forge
  decorator                             5.2.1         pyhd8ed1ab_0                                  conda-forge
  decoupler-py                          2.1.4         pyhd8ed1ab_0                                  conda-forge
  defusedxml                            0.7.1         pyhd8ed1ab_0                                  conda-forge
  deprecated                            1.3.1         pyhd8ed1ab_1                                  conda-forge
  dill                                  0.4.1         pyhcf101f3_0                                  conda-forge
  distributed                           2025.9.2      pyhcf101f3_0                                  conda-forge
  distributed-ucxx                      0.47.00       py_251210_5d6f0af3_hf4a1fa9                   rapidsai
  distro                                1.9.0         pyhd8ed1ab_1                                  conda-forge
  dlpack                                0.8           h59595ed_3                                    conda-forge
  docrep                                0.3.2         pyh44b312d_0                                  conda-forge
  docstring_parser                      0.17.0        pypi_0                                        pypi
  docutils                              0.22.4        pyhd8ed1ab_0                                  conda-forge
  donfig                                0.8.1.post1   pyhd8ed1ab_1                                  conda-forge
  double-conversion                     3.4.0         hecca717_0                                    conda-forge
  duckdb                                1.5.0         pypi_0                                        pypi
  entrypoints                           0.4           pyhd8ed1ab_1                                  conda-forge
  et_xmlfile                            2.0.0         pyhd8ed1ab_1                                  conda-forge
  exceptiongroup                        1.3.1         pyhd8ed1ab_0                                  conda-forge
  executing                             2.2.1         pyhd8ed1ab_0                                  conda-forge
  fa2_modified                          0.4           pypi_0                                        pypi
  fast-array-utils                      1.3.1         pyhd8ed1ab_0                                  conda-forge
  fastcluster                           1.3.0         pypi_0                                        pypi
  fasteners                             0.20          pypi_0                                        pypi
  fastrlock                             0.8.3         py313h5d5ffb9_2                               conda-forge
  fbpca                                 1.0           pyhd8ed1ab_1                                  conda-forge
  fcsparser                             0.2.8         pyhdfd78af_0                                  bioconda
  ffmpeg                                8.0.1         gpl_h43fde53_912                              conda-forge
  fftw                                  3.3.10        mpi_openmpi_h76e6d66_12                       conda-forge
  filelock                              3.25.1        pyhd8ed1ab_0                                  conda-forge
  flexcache                             0.3           pypi_0                                        pypi
  flexparser                            0.4           pypi_0                                        pypi
  fmt                                   12.1.0        hff5e90c_0                                    conda-forge
  folium                                0.20.0        pyhd8ed1ab_0                                  conda-forge
  font-ttf-dejavu-sans-mono             2.37          hab24e00_0                                    conda-forge
  font-ttf-inconsolata                  3.000         h77eed37_0                                    conda-forge
  font-ttf-source-code-pro              2.038         h77eed37_0                                    conda-forge
  font-ttf-ubuntu                       0.83          h77eed37_3                                    conda-forge
  fontconfig                            2.17.1        h27c8c51_0                                    conda-forge
  fonts-conda-ecosystem                 1             0                                             conda-forge
  fonts-conda-forge                     1             hc364b38_1                                    conda-forge
  fonttools                             4.61.1        py313h3dea7bd_0                               conda-forge
  formulaic                             1.2.1         pyhd8ed1ab_2                                  conda-forge
  formulaic-contrasts                   1.0.0         pyhdfd78af_0                                  bioconda
  fqdn                                  1.5.1         pyhd8ed1ab_1                                  conda-forge
  freeglut                              3.2.2         ha6d2627_3                                    conda-forge
  freetype                              2.14.2        ha770c72_0                                    conda-forge
  freetype-py                           2.5.1         pypi_0                                        pypi
  freexl                                2.0.0         h9dce30a_2                                    conda-forge
  fribidi                               1.0.16        hb03c661_0                                    conda-forge
  frozendict                            2.4.7         py313h07c4f96_0                               conda-forge
  frozenlist                            1.7.0         py313h6b9daa2_0                               conda-forge
  fsspec                                2026.2.0      pyhd8ed1ab_0                                  conda-forge
  future                                1.0.0         pyhd8ed1ab_2                                  conda-forge
  gcc_impl_linux-64                     15.2.0        he420e7e_18                                   conda-forge
  gdk-pixbuf                            2.44.5        h2b0a6b4_1                                    conda-forge
  gdown                                 5.2.1         pypi_0                                        pypi
  generate-tiff-offsets                 0.1.9         pypi_0                                        pypi
  geopandas                             1.1.3         pyhd8ed1ab_0                                  conda-forge
  geopandas-base                        1.1.3         pyha770c72_0                                  conda-forge
  geos                                  3.14.1        h480dda7_0                                    conda-forge
  geosketch                             1.3           pyhdfd78af_0                                  bioconda
  gflags                                2.2.2         h5888daf_1005                                 conda-forge
  gfortran_impl_linux-64                15.2.0        h281d09f_18                                   conda-forge
  giflib                                5.2.2         hd590300_0                                    conda-forge
  gitdb                                 4.0.12        pyhd8ed1ab_0                                  conda-forge
  gitpython                             3.1.46        pyhd8ed1ab_0                                  conda-forge
  glib                                  2.86.4        h5192d8d_1                                    conda-forge
  glib-tools                            2.86.4        hf516916_1                                    conda-forge
  glog                                  0.7.1         hbabe93e_0                                    conda-forge
  glpk                                  5.0           h445213a_0                                    conda-forge
  glslang                               16.2.0        h96af755_1                                    conda-forge
  gmp                                   6.3.0         hac33072_2                                    conda-forge
  gmpy2                                 2.2.1         py313h86d8783_2                               conda-forge
  google-crc32c                         1.8.0         py313h74173ec_1                               conda-forge
  graphite2                             1.3.14        hecca717_2                                    conda-forge
  greenlet                              3.3.2         py313h5d5ffb9_0                               conda-forge
  grpcio                                1.73.1        py313h2b3948d_1                               conda-forge
  gseapy                                1.1.12        pypi_0                                        pypi
  gsl                                   2.7           he838d99_0                                    conda-forge
  gst-plugins-base                      1.26.10       h0363672_0                                    conda-forge
  gstreamer                             1.26.10       h17cb667_0                                    conda-forge
  gxx_impl_linux-64                     15.2.0        hda75c37_18                                   conda-forge
  h11                                   0.16.0        pyhcf101f3_1                                  conda-forge
  h2                                    4.3.0         pyhcf101f3_0                                  conda-forge
  h5py                                  3.15.1        nompi_py313h253c126_101                       conda-forge
  harfbuzz                              12.3.2        h6083320_0                                    conda-forge
  harmonypy                             0.2.0         pyhdfd78af_0                                  bioconda
  hdf5                                  1.14.6        mpi_openmpi_h8367ee7_6                        conda-forge
  hdf5plugin                            6.0.0         pypi_0                                        pypi
  highspy                               1.13.1        pypi_0                                        pypi
  hnswlib                               0.8.0         py313hfaae9d9_1                               conda-forge
  holoviews                             1.22.1        pyhd8ed1ab_0                                  conda-forge
  hpack                                 4.1.0         pyhd8ed1ab_0                                  conda-forge
  hsluv                                 5.0.4         pypi_0                                        pypi
  html5lib                              1.1           pyhd8ed1ab_2                                  conda-forge
  httpcore                              1.0.9         pyh29332c3_0                                  conda-forge
  httpx                                 0.28.1        pyhd8ed1ab_0                                  conda-forge
  hyperframe                            6.1.0         pyhd8ed1ab_0                                  conda-forge
  hypre                                 2.32.0        mpi_openmpi_h398ea61_1                        conda-forge
  icu                                   78.2          h33c6efd_0                                    conda-forge
  idna                                  3.11          pyhd8ed1ab_0                                  conda-forge
  igraph                                1.0.1         hfe3e89f_0                                    conda-forge
  imagecodecs                           2026.3.6      py313h67fa517_1                               conda-forge
  imageio                               2.37.0        pyhfb79c49_0                                  conda-forge
  imagesize                             2.0.0         pypi_0                                        pypi
  imath                                 3.2.2         hde8ca8f_0                                    conda-forge
  importlib-metadata                    8.7.0         pyhe01879c_1                                  conda-forge
  importlib_resources                   6.5.2         pyhd8ed1ab_0                                  conda-forge
  in-n-out                              0.2.1         pypi_0                                        pypi
  inflect                               7.5.0         pypi_0                                        pypi
  intel-gmmlib                          22.9.0        hb700be7_0                                    conda-forge
  intel-media-driver                    25.3.4        hecca717_0                                    conda-forge
  interface_meta                        1.3.0         pyhd8ed1ab_1                                  conda-forge
  intervaltree                          3.1.0         pyhd8ed1ab_1                                  conda-forge
  ipopt                                 3.14.19       h0804adb_0                                    conda-forge
  ipykernel                             7.2.0         pyha191276_1                                  conda-forge
  ipympl                                0.10.0        pyhcf101f3_0                                  conda-forge
  ipython                               9.11.0        pyhecfbec7_0                                  conda-forge
  ipython_genutils                      0.2.0         pyhd8ed1ab_2                                  conda-forge
  ipython_pygments_lexers               1.1.1         pyhd8ed1ab_0                                  conda-forge
  ipywidgets                            8.1.8         pyhd8ed1ab_0                                  conda-forge
  isoduration                           20.11.0       pyhd8ed1ab_1                                  conda-forge
  jasper                                4.2.9         he3c4edf_0                                    conda-forge
  jax                                   0.7.2         pyhd8ed1ab_0                                  conda-forge
  jax-cuda12-pjrt                       0.7.2         pypi_0                                        pypi
  jax-cuda12-plugin                     0.7.2         pypi_0                                        pypi
  jaxlib                                0.7.2         cpu_py313h4c6af5e_2                           conda-forge
  jaxopt                                0.8.4         pyhd8ed1ab_0                                  conda-forge
  jedi                                  0.19.2        pyhd8ed1ab_1                                  conda-forge
  jinja2                                3.1.6         pyhcf101f3_1                                  conda-forge
  jmespath                              1.1.0         pypi_0                                        pypi
  joblib                                1.5.3         pyhd8ed1ab_0                                  conda-forge
  jq                                    1.8.1         h73b1eb8_0                                    conda-forge
  json-c                                0.18          h6688a6e_0                                    conda-forge
  json5                                 0.13.0        pyhd8ed1ab_0                                  conda-forge
  jsonpatch                             1.33          pyhd8ed1ab_1                                  conda-forge
  jsonpointer                           3.0.0         pyhcf101f3_3                                  conda-forge
  jsonschema                            4.26.0        pyhcf101f3_0                                  conda-forge
  jsonschema-specifications             2025.9.1      pyhcf101f3_0                                  conda-forge
  jsonschema-with-format-nongpl         4.26.0        hcf101f3_0                                    conda-forge
  jupyter                               1.1.1         pyhd8ed1ab_1                                  conda-forge
  jupyter-lsp                           2.3.0         pyhcf101f3_0                                  conda-forge
  jupyter-pluto-proxy                   0.1.2         pyhd8ed1ab_0                                  conda-forge
  jupyter-server-proxy                  4.4.0         pyhd8ed1ab_1                                  conda-forge
  jupyter_client                        8.8.0         pyhcf101f3_0                                  conda-forge
  jupyter_console                       6.6.3         pyhd8ed1ab_1                                  conda-forge
  jupyter_core                          5.9.1         pyhc90fa1f_0                                  conda-forge
  jupyter_events                        0.12.0        pyhe01879c_0                                  conda-forge
  jupyter_server                        2.17.0        pyhcf101f3_0                                  conda-forge
  jupyter_server_terminals              0.5.4         pyhcf101f3_0                                  conda-forge
  jupyterhub-base                       5.4.3         pyhc90fa1f_0                                  conda-forge
  jupyterhub-singleuser                 5.4.3         h22fd4b0_0                                    conda-forge
  jupyterlab                            4.5.5         pyhd8ed1ab_0                                  conda-forge
  jupyterlab-git                        0.52.0        pyhd8ed1ab_0                                  conda-forge
  jupyterlab_execute_time               3.2.0         pyhd8ed1ab_1                                  conda-forge
  jupyterlab_pygments                   0.3.0         pyhd8ed1ab_2                                  conda-forge
  jupyterlab_server                     2.28.0        pyhcf101f3_0                                  conda-forge
  jupyterlab_widgets                    3.0.16        pyhcf101f3_1                                  conda-forge
  jxrlib                                1.1           hd590300_3                                    conda-forge
  kerchunk                              0.2.7         pypi_0                                        pypi
  kernel-headers_linux-64               6.12.0        he073ed8_6                                    conda-forge
  keyutils                              1.6.3         hb9d3cd8_0                                    conda-forge
  kiwisolver                            1.4.9         py313hc8edb43_2                               conda-forge
  krb5                                  1.21.3        h659f571_0                                    conda-forge
  lame                                  3.100         h166bdaf_1003                                 conda-forge
  lark                                  1.3.1         pyhd8ed1ab_0                                  conda-forge
  lazy-loader                           0.5           pyhd8ed1ab_0                                  conda-forge
  lazy_loader                           0.5           pyhd8ed1ab_0                                  conda-forge
  lcms2                                 2.18          h0c24ade_0                                    conda-forge
  ld_impl_linux-64                      2.45.1        default_hbd61a6d_101                          conda-forge
  legacy-api-wrap                       1.5           pyhd8ed1ab_0                                  conda-forge
  legendkit                             0.3.4         pyhd8ed1ab_0                                  conda-forge
  leidenalg                             0.11.0        py313h7033f15_0                               conda-forge
  lerc                                  4.0.0         h0aef613_1                                    conda-forge
  level-zero                            1.28.2        hb700be7_0                                    conda-forge
  liana                                 1.7.1         pypi_0                                        pypi
  libabseil                             20250512.1    cxx17_hba17884_0                              conda-forge
  libaec                                1.1.5         h088129d_0                                    conda-forge
  libamd                                3.3.3         haaf9dc3_7100102                              conda-forge
  libarchive                            3.8.5         gpl_hc2c16d8_100                              conda-forge
  libarrow                              21.0.0        h40b5c2d_17_cpu                               conda-forge
  libarrow-acero                        21.0.0        h635bf11_17_cpu                               conda-forge
  libarrow-compute                      21.0.0        h8c2c5c3_17_cpu                               conda-forge
  libarrow-dataset                      21.0.0        h635bf11_17_cpu                               conda-forge
  libarrow-substrait                    21.0.0        h3f74fd7_17_cpu                               conda-forge
  libass                                0.17.4        h96ad9f0_0                                    conda-forge
  libavif16                             1.4.0         hcfa2d63_0                                    conda-forge
  libblas                               3.11.0        5_h4a7cf45_openblas                           conda-forge
  libboost                              1.88.0        hd24cca6_7                                    conda-forge
  libbrotlicommon                       1.2.0         hb03c661_1                                    conda-forge
  libbrotlidec                          1.2.0         hb03c661_1                                    conda-forge
  libbrotlienc                          1.2.0         hb03c661_1                                    conda-forge
  libbtf                                2.3.2         h32481e8_7100102                              conda-forge
  libcamd                               3.3.3         h32481e8_7100102                              conda-forge
  libcap                                2.77          h3ff7636_0                                    conda-forge
  libcblas                              3.11.0        5_h0358290_openblas                           conda-forge
  libccolamd                            3.3.4         h32481e8_7100102                              conda-forge
  libcholmod                            5.3.1         h59ddab4_7100102                              conda-forge
  libclang-cpp21.1                      21.1.8        default_h99862b1_3                            conda-forge
  libclang13                            22.1.0        default_h746c552_0                            conda-forge
  libcolamd                             3.3.4         h32481e8_7100102                              conda-forge
  libcrc32c                             1.1.2         h9c3ff4c_0                                    conda-forge
  libcublas                             13.1.0.3      hf83d1bd_0                                    nvidia
  libcublas-dev                         13.1.0.3      hf83d1bd_0                                    nvidia
  libcucim                              25.12.00      cuda13_251210_ghg0ea8217_gn0_phe835b31        rapidsai
  libcudf                               25.12.00      cuda13_251210_580975be                        rapidsai
  libcudf_kafka                         25.12.00      cuda13_251210_580975be                        rapidsai
  libcudnn                              9.20.0.48     h0c24e3a_0                                    nvidia
  libcudnn-dev                          9.20.0.48     hf3c2b3b_0                                    nvidia
  libcufft                              12.0.0.61     hf0c36ae_0                                    nvidia
  libcufile                             1.15.1.6      h2e68323_0                                    nvidia
  libcufile-dev                         1.15.1.6      h2e68323_0                                    nvidia
  libcugraph                            25.12.02      cuda13_251211_9765e20f                        rapidsai
  libcugraph_etl                        25.12.02      cuda13_251211_9765e20f                        rapidsai
  libcuml                               25.12.00      cuda13_251211_5c22c200                        rapidsai
  libcumlprims                          25.12.00      cuda13_py310_251211_7e1ef293                  rapidsai
  libcups                               2.3.3         hb8b1518_5                                    conda-forge
  libcurand                             10.4.0.35     h50d9014_0                                    nvidia
  libcurand-dev                         10.4.0.35     h50d9014_0                                    nvidia
  libcurl                               8.18.0        h4e3cde8_0                                    conda-forge
  libcusolver                           12.0.4.66     h3570045_0                                    nvidia
  libcusolver-dev                       12.0.4.66     h3570045_0                                    nvidia
  libcusparse                           12.6.3.3      h8296a5b_0                                    nvidia
  libcusparse-dev                       12.6.3.3      h8296a5b_0                                    nvidia
  libcutensor-cuda-13                   2.5.0.2       h31c2f14_0                                    nvidia
  libcutensor-dev-cuda-13               2.5.0.2       h5b25ec9_0                                    nvidia
  libcuvs                               25.12.00      cuda13_251211_fc27938b                        rapidsai
  libcuvs-headers                       25.12.00      cuda13_251211_fc27938b                        rapidsai
  libdeflate                            1.25          h17f619e_0                                    conda-forge
  libdrm                                2.4.125       hb03c661_1                                    conda-forge
  libedit                               3.1.20250104  pl5321h7949ede_0                              conda-forge
  libegl                                1.7.0         ha4b6fd6_2                                    conda-forge
  libev                                 4.33          hd590300_2                                    conda-forge
  libevent                              2.1.12        hf998b51_1                                    conda-forge
  libexpat                              2.7.4         hecca717_0                                    conda-forge
  libfabric                             2.4.0         ha770c72_1                                    conda-forge
  libfabric1                            2.4.0         h8f87c3e_1                                    conda-forge
  libffi                                3.5.2         h3435931_0                                    conda-forge
  libflac                               1.5.0         he200343_1                                    conda-forge
  libfreetype                           2.14.2        ha770c72_0                                    conda-forge
  libfreetype6                          2.14.2        h73754d4_0                                    conda-forge
  libgcc                                15.2.0        he0feb66_18                                   conda-forge
  libgcc-devel_linux-64                 15.2.0        hcc6f6b0_118                                  conda-forge
  libgcc-ng                             15.2.0        h69a702a_18                                   conda-forge
  libgdal-core                          3.12.2        h4f65170_3                                    conda-forge
  libgfortran                           15.2.0        h69a702a_18                                   conda-forge
  libgfortran-ng                        15.2.0        h69a702a_18                                   conda-forge
  libgfortran5                          15.2.0        h68bc16d_18                                   conda-forge
  libgit2                               1.9.2         hc20babb_0                                    conda-forge
  libgl                                 1.7.0         ha4b6fd6_2                                    conda-forge
  libglib                               2.86.4        h6548e54_1                                    conda-forge
  libglu                                9.0.3         h5888daf_1                                    conda-forge
  libglvnd                              1.7.0         ha4b6fd6_2                                    conda-forge
  libglx                                1.7.0         ha4b6fd6_2                                    conda-forge
  libgomp                               15.2.0        he0feb66_18                                   conda-forge
  libgoogle-cloud                       2.39.0        hdb79228_0                                    conda-forge
  libgoogle-cloud-storage               2.39.0        hdbdcf42_0                                    conda-forge
  libgrpc                               1.73.1        h3288cfb_1                                    conda-forge
  libhwloc                              2.12.1        default_hafda6a7_1003                         conda-forge
  libhwy                                1.3.0         h4c17acf_1                                    conda-forge
  libiconv                              1.18          h3b78370_2                                    conda-forge
  libjpeg-turbo                         3.1.2         hb03c661_0                                    conda-forge
  libjxl                                0.11.2        ha09017c_0                                    conda-forge
  libklu                                2.3.5         hf24d653_7100102                              conda-forge
  libkml                                1.3.0         haa4a5bd_1022                                 conda-forge
  libkvikio                             25.12.00      cuda13_251210_61297197                        rapidsai
  liblapack                             3.11.0        5_h47877c9_openblas                           conda-forge
  liblapacke                            3.11.0        5_h6ae95b6_openblas                           conda-forge
  libleidenalg                          0.12.0        hb700be7_0                                    conda-forge
  libllvm21                             21.1.8        hf7376ad_0                                    conda-forge
  libllvm22                             22.1.0        hf7376ad_0                                    conda-forge
  liblzma                               5.8.2         hb03c661_0                                    conda-forge
  libmamba                              2.5.0         hd28c85e_0                                    conda-forge
  libmamba-spdlog                       2.5.0         h12fcf84_0                                    conda-forge
  libmambapy                            2.5.0         py313h4616538_0                               conda-forge
  libmpdec                              4.0.0         hb03c661_1                                    conda-forge
  libnghttp2                            1.67.0        had1ee68_0                                    conda-forge
  libnl                                 3.11.0        hb9d3cd8_0                                    conda-forge
  libnsl                                2.0.1         hb9d3cd8_1                                    conda-forge
  libntlm                               1.8           hb9d3cd8_0                                    conda-forge
  libnuma                               2.0.18        hb03c661_3                                    conda-forge
  libnvcomp                             5.0.0.6       h7bcfba5_3                                    conda-forge
  libnvcomp-dev                         5.0.0.6       h7bcfba5_3                                    conda-forge
  libnvimgcodec                         0.6.0         hd8ed1ab_0                                    conda-forge
  libnvimgcodec0                        0.6.0         h7bcfba5_0                                    conda-forge
  libnvjitlink                          13.2.51       hb83dc92_0                                    nvidia
  libnvjpeg                             13.0.1.86     h86e7e20_0                                    nvidia
  libnvjpeg2k0                          0.9.0.43      h276d11f_1                                    conda-forge
  libnvtiff                             0.5.1.75      ha770c72_0                                    conda-forge
  libnvtiff0                            0.5.1.75      h276d11f_0                                    conda-forge
  libogg                                1.3.5         hd0c01bc_1                                    conda-forge
  libopenblas                           0.3.30        openmp_hd680484_4                             conda-forge
  libopencv                             4.13.0        qt6_py313hbb662ea_601                         conda-forge
  libopengl                             1.7.0         ha4b6fd6_2                                    conda-forge
  libopentelemetry-cpp                  1.21.0        hb9b0907_1                                    conda-forge
  libopentelemetry-cpp-headers          1.21.0        ha770c72_1                                    conda-forge
  libopenvino                           2025.4.1      hb56ce9e_1                                    conda-forge
  libopenvino-auto-batch-plugin         2025.4.1      hd85de46_1                                    conda-forge
  libopenvino-auto-plugin               2025.4.1      hd85de46_1                                    conda-forge
  libopenvino-hetero-plugin             2025.4.1      hd41364c_1                                    conda-forge
  libopenvino-intel-cpu-plugin          2025.4.1      hb56ce9e_1                                    conda-forge
  libopenvino-intel-gpu-plugin          2025.4.1      hb56ce9e_1                                    conda-forge
  libopenvino-intel-npu-plugin          2025.4.1      hb56ce9e_1                                    conda-forge
  libopenvino-ir-frontend               2025.4.1      hd41364c_1                                    conda-forge
  libopenvino-onnx-frontend             2025.4.1      h1862bb8_1                                    conda-forge
  libopenvino-paddle-frontend           2025.4.1      h1862bb8_1                                    conda-forge
  libopenvino-pytorch-frontend          2025.4.1      hecca717_1                                    conda-forge
  libopenvino-tensorflow-frontend       2025.4.1      h0767aad_1                                    conda-forge
  libopenvino-tensorflow-lite-frontend  2025.4.1      hecca717_1                                    conda-forge
  libopus                               1.6.1         h280c20c_0                                    conda-forge
  libosqp                               1.0.0         np2py312h1a77e3e_2                            conda-forge
  libparquet                            21.0.0        h7376487_17_cpu                               conda-forge
  libpciaccess                          0.18          hb9d3cd8_0                                    conda-forge
  libpmix                               5.0.8         h4bd6b51_2                                    conda-forge
  libpng                                1.6.55        h421ea60_0                                    conda-forge
  libpq                                 18.2          hb80d175_0                                    conda-forge
  libprotobuf                           6.31.1        h49aed37_4                                    conda-forge
  libptscotch                           7.0.6         h7e1c861_1                                    conda-forge
  libqdldl                              0.1.8         h3f2d84a_1                                    conda-forge
  libraft                               25.12.00      cuda13_251211_d226bc96                        rapidsai
  libraft-headers                       25.12.00      cuda13_251211_d226bc96                        rapidsai
  libraft-headers-only                  25.12.00      cuda13_251211_d226bc96                        rapidsai
  librdkafka                            2.8.0         h2e2c4f7_0                                    conda-forge
  libre2-11                             2025.11.05    h7b12aa8_0                                    conda-forge
  librmm                                25.12.00      cuda13_251210_86731e05                        rapidsai
  librsvg                               2.60.2        h61e6d4b_0                                    conda-forge
  librttopo                             1.1.0         h46dd2a8_20                                   conda-forge
  libsanitizer                          15.2.0        h90f66d4_18                                   conda-forge
  libscotch                             7.0.6         hd4c538f_1                                    conda-forge
  libsndfile                            1.2.2         hc7d488a_2                                    conda-forge
  libsodium                             1.0.20        h4ab18f5_0                                    conda-forge
  libsolv                               0.7.35        h9463b59_0                                    conda-forge
  libspatialite                         5.1.0         gpl_hab3fe16_120                              conda-forge
  libspqr                               4.3.4         h852d39f_7100102                              conda-forge
  libspral                              2025.05.20    hfabd9d1_1                                    conda-forge
  libsqlite                             3.52.0        hf4e2dac_0                                    conda-forge
  libssh2                               1.11.1        hcf80075_0                                    conda-forge
  libstdcxx                             15.2.0        h934c35e_18                                   conda-forge
  libstdcxx-devel_linux-64              15.2.0        hd446a21_118                                  conda-forge
  libstdcxx-ng                          15.2.0        hdf11a46_18                                   conda-forge
  libsuitesparseconfig                  7.10.1        h92d6892_7100102                              conda-forge
  libsystemd0                           259.3         h6569c3e_0                                    conda-forge
  libthrift                             0.22.0        h454ac66_1                                    conda-forge
  libtiff                               4.7.1         h9d88235_1                                    conda-forge
  libtorch                              2.10.0        cpu_generic_h3f66b26_1                        conda-forge
  libucxx                               0.47.00       cuda13_251210_5d6f0af3                        rapidsai
  libudev1                              259.3         h6569c3e_0                                    conda-forge
  libumfpack                            6.3.5         heb53515_7100102                              conda-forge
  libunwind                             1.8.3         h65a8314_0                                    conda-forge
  liburing                              2.14          hb700be7_0                                    conda-forge
  libusb                                1.0.29        h73b1eb8_0                                    conda-forge
  libutf8proc                           2.11.3        hfe17d71_0                                    conda-forge
  libuuid                               2.41.3        h5347b49_0                                    conda-forge
  libuv                                 1.51.0        hb03c661_1                                    conda-forge
  libva                                 2.23.0        he1eb515_0                                    conda-forge
  libvorbis                             1.3.7         h54a6638_2                                    conda-forge
  libvpl                                2.15.0        h54a6638_1                                    conda-forge
  libvpx                                1.15.2        hecca717_0                                    conda-forge
  libvulkan-loader                      1.4.341.0     h5279c79_0                                    conda-forge
  libwebp-base                          1.6.0         hd42ef1d_0                                    conda-forge
  libxcb                                1.17.0        h8a09558_0                                    conda-forge
  libxcrypt                             4.4.36        hd590300_1                                    conda-forge
  libxgboost                            3.1.2         rapidsai_h1e42af5_1                           rapidsai
  libxkbcommon                          1.13.1        hca5e8e5_0                                    conda-forge
  libxml2                               2.15.2        he237659_0                                    conda-forge
  libxml2-16                            2.15.2        hca6bf5a_0                                    conda-forge
  libxml2-devel                         2.15.2        he237659_0                                    conda-forge
  libzlib                               1.3.1         hb9d3cd8_2                                    conda-forge
  libzopfli                             1.0.3         h9c3ff4c_0                                    conda-forge
  lightning                             2.6.1         pyhcf101f3_0                                  conda-forge
  lightning-utilities                   0.15.3        pyhd8ed1ab_0                                  conda-forge
  linkify-it-py                         2.1.0         pyhcf101f3_0                                  conda-forge
  littleutils                           0.2.4         pyhd8ed1ab_1                                  conda-forge
  llvm-openmp                           22.1.0        h4922eb0_0                                    conda-forge
  llvmlite                              0.44.0        py313hfdae721_2                               conda-forge
  locket                                1.0.0         pyhd8ed1ab_0                                  conda-forge
  loguru                                0.7.3         pypi_0                                        pypi
  loompy                                3.0.8         pyhd8ed1ab_0                                  conda-forge
  lz4                                   4.4.5         py313h28739b2_1                               conda-forge
  lz4-c                                 1.10.0        h5888daf_1                                    conda-forge
  lzo                                   2.10          h280c20c_1002                                 conda-forge
  magicgui                              0.10.1        pypi_0                                        pypi
  make                                  4.4.1         hb9d3cd8_2                                    conda-forge
  mako                                  1.3.10        pyhcf101f3_1                                  conda-forge
  mamba                                 2.5.0         h9835478_0                                    conda-forge
  mapclassify                           2.10.0        pyhd8ed1ab_1                                  conda-forge
  markdown                              3.10.2        pyhcf101f3_0                                  conda-forge
  markdown-it-py                        4.0.0         pyhd8ed1ab_0                                  conda-forge
  markupsafe                            3.0.3         py313h3dea7bd_1                               conda-forge
  marsilea                              0.5.8         pyhd8ed1ab_0                                  conda-forge
  matplotlib-base                       3.10.8        py313h683a580_0                               conda-forge
  matplotlib-inline                     0.2.1         pyhd8ed1ab_0                                  conda-forge
  matplotlib-scalebar                   0.9.0         pypi_0                                        pypi
  mdit-py-plugins                       0.5.0         pyhd8ed1ab_0                                  conda-forge
  mdurl                                 0.1.2         pyhd8ed1ab_1                                  conda-forge
  mellon                                1.6.1         pyhd8ed1ab_0                                  conda-forge
  menuinst                              2.4.2         py313h78bf25f_0                               conda-forge
  metis                                 5.1.0         hd0bcaf9_1007                                 conda-forge
  minizip                               4.0.10        h05a5f5f_0                                    conda-forge
  mistune                               3.2.0         pyhcf101f3_0                                  conda-forge
  mizani                                0.14.4        pyhd8ed1ab_0                                  conda-forge
  ml-collections                        1.0.0         pyh29332c3_0                                  conda-forge
  ml_dtypes                             0.5.4         np2py313h73dcb5b_1                            conda-forge
  mlx                                   0.30.6        pypi_0                                        pypi
  mlx-cuda-12                           0.30.6        pypi_0                                        pypi
  more-itertools                        10.8.0        pypi_0                                        pypi
  mpc                                   1.3.1         h24ddda3_1                                    conda-forge
  mpfr                                  4.2.1         h90cbb55_3                                    conda-forge
  mpg123                                1.32.9        hc50e24c_0                                    conda-forge
  mpi                                   1.0.1         openmpi                                       conda-forge
  mpi4py                                4.1.1         py313h276263e_103                             conda-forge
  mpmath                                1.4.0         pyhd8ed1ab_0                                  conda-forge
  msgpack-python                        1.1.2         py313h7037e92_1                               conda-forge
  mudata                                0.3.3         pyhd8ed1ab_0                                  conda-forge
  multidict                             6.7.1         py313h3dea7bd_0                               conda-forge
  multipledispatch                      0.6.0         pyhd8ed1ab_1                                  conda-forge
  multiscale_spatial_image              2.0.3         pypi_0                                        pypi
  mumps-include                         5.7.3         ha770c72_8                                    conda-forge
  mumps-mpi                             5.7.3         hd467bba_8                                    conda-forge
  mumps-seq                             5.7.3         h2064c95_8                                    conda-forge
  munkres                               1.1.4         pyhd8ed1ab_1                                  conda-forge
  muon                                  0.1.7         pyhd8ed1ab_1                                  conda-forge
  muparser                              2.3.5         h5888daf_0                                    conda-forge
  mypy_extensions                       1.1.0         pypi_0                                        pypi
  napari                                0.6.6         pypi_0                                        pypi
  napari-console                        0.1.4         pypi_0                                        pypi
  napari-matplotlib                     3.0.2         pypi_0                                        pypi
  napari-plugin-engine                  0.2.1         pypi_0                                        pypi
  napari-spatialdata                    0.7.0         pypi_0                                        pypi
  napari-svg                            0.2.1         pypi_0                                        pypi
  narwhals                              2.17.0        pyhcf101f3_0                                  conda-forge
  natsort                               8.4.0         pyhcf101f3_2                                  conda-forge
  nbclassic                             1.3.3         pyhcf101f3_0                                  conda-forge
  nbclient                              0.10.4        pyhd8ed1ab_0                                  conda-forge
  nbconvert-core                        7.17.0        pyhcf101f3_0                                  conda-forge
  nbdime                                4.0.4         pyhcf101f3_0                                  conda-forge
  nbformat                              5.10.4        pyhd8ed1ab_1                                  conda-forge
  nccl                                  2.29.3        hf3c2b3b_1                                    nvidia
  ncurses                               6.5           h2d0b736_3                                    conda-forge
  negspy                                0.2.24        pypi_0                                        pypi
  nest-asyncio                          1.6.0         pyhd8ed1ab_1                                  conda-forge
  networkx                              3.6.1         pyhcf101f3_0                                  conda-forge
  nlohmann_json                         3.12.0        h54a6638_1                                    conda-forge
  nlohmann_json-abi                     3.12.0        h0f90c79_1                                    conda-forge
  nlopt                                 2.10.1        np2py313h73dcb5b_0                            conda-forge
  nodejs                                25.2.1        h728ac57_2                                    conda-forge
  nomkl                                 1.0           h5ca1d4c_0                                    conda-forge
  notebook                              7.5.4         pyhcf101f3_0                                  conda-forge
  notebook-shim                         0.2.4         pyhd8ed1ab_1                                  conda-forge
  npe2                                  0.8.1         pypi_0                                        pypi
  nspr                                  4.38          h29cc59b_0                                    conda-forge
  nss                                   3.118         h445c969_0                                    conda-forge
  numba                                 0.61.2        py313hd8e3f9f_2                               conda-forge
  numba-cuda                            0.19.2        py_0                                          nvidia
  numcodecs                             0.16.5        py313h08cd8bf_0                               conda-forge
  numexpr                               2.14.1        py313h24ae7f9_101                             conda-forge
  numpy                                 2.2.6         py313h17eae1a_0                               conda-forge
  numpy_groupies                        0.11.3        pyhd8ed1ab_0                                  conda-forge
  numpydoc                              1.10.0        pypi_0                                        pypi
  nvidia-cublas                         13.0.0.19     pypi_0                                        pypi
  nvidia-cublas-cu12                    12.9.1.4      pypi_0                                        pypi
  nvidia-cuda-cccl-cu12                 12.9.27       pypi_0                                        pypi
  nvidia-cuda-cupti                     13.0.48       pypi_0                                        pypi
  nvidia-cuda-cupti-cu12                12.9.79       pypi_0                                        pypi
  nvidia-cuda-nvcc-cu12                 12.9.86       pypi_0                                        pypi
  nvidia-cuda-nvrtc                     13.0.48       pypi_0                                        pypi
  nvidia-cuda-nvrtc-cu12                12.9.86       pypi_0                                        pypi
  nvidia-cuda-runtime                   13.0.48       pypi_0                                        pypi
  nvidia-cuda-runtime-cu12              12.9.79       pypi_0                                        pypi
  nvidia-cudnn-cu12                     9.20.0.48     pypi_0                                        pypi
  nvidia-cudnn-cu13                     9.13.0.50     pypi_0                                        pypi
  nvidia-cufft                          12.0.0.15     pypi_0                                        pypi
  nvidia-cufft-cu12                     11.4.1.4      pypi_0                                        pypi
  nvidia-cufile                         1.15.0.42     pypi_0                                        pypi
  nvidia-curand                         10.4.0.35     pypi_0                                        pypi
  nvidia-cusolver                       12.0.3.29     pypi_0                                        pypi
  nvidia-cusolver-cu12                  11.7.5.82     pypi_0                                        pypi
  nvidia-cusparse                       12.6.2.49     pypi_0                                        pypi
  nvidia-cusparse-cu12                  12.5.10.65    pypi_0                                        pypi
  nvidia-cusparselt-cu13                0.8.0         pypi_0                                        pypi
  nvidia-ml-py                          13.590.48     pyhd8ed1ab_0                                  conda-forge
  nvidia-nccl-cu12                      2.29.7        pypi_0                                        pypi
  nvidia-nccl-cu13                      2.27.7        pypi_0                                        pypi
  nvidia-nvjitlink                      13.0.39       pypi_0                                        pypi
  nvidia-nvjitlink-cu12                 12.9.86       pypi_0                                        pypi
  nvidia-nvshmem-cu12                   3.5.21        pypi_0                                        pypi
  nvidia-nvshmem-cu13                   3.3.24        pypi_0                                        pypi
  nvidia-nvtx                           13.0.39       pypi_0                                        pypi
  nvtx                                  0.2.14        py313h07c4f96_1                               conda-forge
  nx-cugraph                            25.12.00      py_251211_d629d07a                            rapidsai
  oauthlib                              3.3.1         pyhd8ed1ab_0                                  conda-forge
  ocl-icd                               2.3.3         hb9d3cd8_0                                    conda-forge
  ome-types                             0.6.3         pypi_0                                        pypi
  ome-zarr                              0.14.0        pypi_0                                        pypi
  omnipath                              1.0.12        pypi_0                                        pypi
  oniguruma                             6.9.10        hb9d3cd8_0                                    conda-forge
  openblas                              0.3.30        openmp_hd77311e_4                             conda-forge
  opencl-headers                        2025.06.13    h5888daf_0                                    conda-forge
  opencv                                4.13.0        qt6_py313h6537eeb_601                         conda-forge
  openexr                               3.4.6         h40f6f1d_0                                    conda-forge
  openh264                              2.6.0         hc22cd8d_0                                    conda-forge
  openjpeg                              2.5.4         h55fea9a_0                                    conda-forge
  openjph                               0.26.3        h8d634f6_0                                    conda-forge
  openldap                              2.6.10        he970967_0                                    conda-forge
  openmpi                               5.0.8         h2fe1745_110                                  conda-forge
  openpyxl                              3.1.5         py313ha4be090_3                               conda-forge
  openssl                               3.6.1         h35e630c_1                                    conda-forge
  opt_einsum                            3.4.0         pyhd8ed1ab_1                                  conda-forge
  optree                                0.19.0        py313h7037e92_0                               conda-forge
  orc                                   2.2.2         h19cb568_0                                    conda-forge
  osqp                                  1.1.1         np2py313h73dcb5b_0                            conda-forge
  outdated                              0.2.2         pyhd8ed1ab_2                                  conda-forge
  overrides                             7.7.0         pyhd8ed1ab_1                                  conda-forge
  oxc-py                                0.1.3         pypi_0                                        pypi
  packaging                             26.0          pyhcf101f3_0                                  conda-forge
  palantir                              1.4.4         pyh106432d_0                                  bioconda
  pamela                                1.2.0         pyhd8ed1ab_1                                  conda-forge
  pandas                                2.3.3         py313h08cd8bf_2                               conda-forge
  pandas-flavor                         0.8.1         pyhd8ed1ab_0                                  conda-forge
  pandoc                                3.9           ha770c72_0                                    conda-forge
  pandocfilters                         1.5.0         pyhd8ed1ab_0                                  conda-forge
  panel                                 1.8.9         pyhd8ed1ab_0                                  conda-forge
  pango                                 1.56.4        hadf4263_0                                    conda-forge
  papermill                             2.7.0         pyhd8ed1ab_0                                  conda-forge
  param                                 2.3.2         pyhc455866_0                                  conda-forge
  parmetis                              4.0.3         h3a7d728_1009                                 conda-forge
  parso                                 0.8.6         pyhcf101f3_0                                  conda-forge
  partd                                 1.4.2         pyhd8ed1ab_0                                  conda-forge
  pathlib_abc                           0.5.2         pypi_0                                        pypi
  pathspec                              1.0.4         pypi_0                                        pypi
  patsy                                 1.0.2         pyhcf101f3_0                                  conda-forge
  pcre2                                 10.47         haa7fec5_0                                    conda-forge
  petsc                                 3.23.5        real_hb1b73bf_0                               conda-forge
  petsc4py                              3.23.5        np2py313h72f38b6_0                            conda-forge
  pexpect                               4.9.0         pyhd8ed1ab_1                                  conda-forge
  pillow                                12.1.1        py313h80991f8_0                               conda-forge
  pingouin                              0.6.0         pyhd8ed1ab_0                                  conda-forge
  pip                                   26.0.1        pyh145f28c_0                                  conda-forge
  pixman                                0.46.4        h54a6638_1                                    conda-forge
  platformdirs                          4.9.2         pyhcf101f3_0                                  conda-forge
  plotly                                6.6.0         pyhd8ed1ab_0                                  conda-forge
  plotnine                              0.15.3        pyhd8ed1ab_0                                  conda-forge
  pluggy                                1.6.0         pyhf9edf01_1                                  conda-forge
  ply                                   3.11          pyhd8ed1ab_3                                  conda-forge
  polars                                1.33.1        default_h11bb3fb_1                            conda-forge
  polars-default                        1.33.1        py310h8278905_1                               conda-forge
  polars-runtime-32                     1.38.1        py310hffdcd12_0                               conda-forge
  pooch                                 1.9.0         pyhd8ed1ab_0                                  conda-forge
  progressbar2                          4.5.0         pyhd8ed1ab_1                                  conda-forge
  proj                                  9.8.0         he0df7b0_0                                    conda-forge
  prometheus-cpp                        1.3.0         ha5d0236_0                                    conda-forge
  prometheus_client                     0.24.1        pyhd8ed1ab_0                                  conda-forge
  prompt-toolkit                        3.0.52        pyha770c72_0                                  conda-forge
  prompt_toolkit                        3.0.52        hd8ed1ab_0                                    conda-forge
  propcache                             0.3.1         py313h8060acc_0                               conda-forge
  protobuf                              6.31.1        py313h8c92afc_2                               conda-forge
  psutil                                7.2.2         py313h54dd161_0                               conda-forge
  psygnal                               0.15.1        pypi_0                                        pypi
  pthread-stubs                         0.4           hb9d3cd8_1002                                 conda-forge
  ptyprocess                            0.7.0         pyhd8ed1ab_1                                  conda-forge
  pugixml                               1.15          h3f63f65_0                                    conda-forge
  pulseaudio-client                     17.0          h9a6aba3_3                                    conda-forge
  pure_eval                             0.2.3         pyhd8ed1ab_1                                  conda-forge
  py-cpuinfo                            9.0.0         pyhd8ed1ab_1                                  conda-forge
  py-opencv                             4.13.0        qt6_py313hc0a75a6_601                         conda-forge
  py-xgboost                            3.1.2         rapidsai_pyh395bae7_1                         rapidsai
  pyarrow                               21.0.0        py313h78bf25f_3                               conda-forge
  pyarrow-core                          21.0.0        py313he109ebe_3_cpu                           conda-forge
  pybind11                              3.0.2         pyh7a1b43c_0                                  conda-forge
  pybind11-abi                          11            hc364b38_1                                    conda-forge
  pybind11-global                       3.0.2         pyhc7ab6ef_0                                  conda-forge
  pybiomart                             0.2.0         pyh864c0ab_1                                  bioconda
  pyconify                              0.2.1         pypi_0                                        pypi
  pycosat                               0.6.6         py313h07c4f96_3                               conda-forge
  pycparser                             2.22          pyh29332c3_1                                  conda-forge
  pyct                                  0.6.0         pyhd8ed1ab_0                                  conda-forge
  pydantic                              2.12.5        pyhcf101f3_1                                  conda-forge
  pydantic-compat                       0.1.2         pypi_0                                        pypi
  pydantic-core                         2.41.5        py313h843e2db_1                               conda-forge
  pydantic-extra-types                  2.11.0        pypi_0                                        pypi
  pydeseq2                              0.5.4         pyhdfd78af_0                                  bioconda
  pygam                                 0.12.0        pyhd8ed1ab_0                                  conda-forge
  pygments                              2.19.2        pyhd8ed1ab_0                                  conda-forge
  pygpcca                               1.0.4         pyhd8ed1ab_2                                  conda-forge
  pyjwt                                 2.11.0        pyhd8ed1ab_0                                  conda-forge
  pylibcudf                             25.12.00      cuda13_py313_251210_580975be                  rapidsai
  pylibcugraph                          25.12.02      cuda13_py313_251211_9765e20f                  rapidsai
  pylibraft                             25.12.00      cuda13_py313_251211_d226bc96                  rapidsai
  pynndescent                           0.5.13        pyhd8ed1ab_1                                  conda-forge
  pyogrio                               0.12.1        py313hae45665_0                               conda-forge
  pyparsing                             3.3.2         pyhcf101f3_0                                  conda-forge
  pyproj                                3.7.2         py313he648cc1_4                               conda-forge
  pyproject_hooks                       1.2.0         pypi_0                                        pypi
  pyqt                                  5.15.11       py313h938ae94_2                               conda-forge
  pyqt5-sip                             12.17.0       py313h7033f15_2                               conda-forge
  pyqtgraph                             0.14.0        pypi_0                                        pypi
  pyro-api                              0.1.2         pyhd8ed1ab_0                                  conda-forge
  pyro-ppl                              1.9.1         pyhd8ed1ab_1                                  conda-forge
  pysocks                               1.7.1         pyha55dd90_7                                  conda-forge
  pytables                              3.11.1        py313h0546747_0                               conda-forge
  python                                3.13.12       hc97d973_100_cp313                            conda-forge
  python-annoy                          1.17.3        py313h7033f15_3                               conda-forge
  python-confluent-kafka                2.8.0         py313h536fd9c_0                               conda-forge
  python-dateutil                       2.9.0.post0   pyhe01879c_2                                  conda-forge
  python-dotenv                         1.2.2         pypi_0                                        pypi
  python-fastjsonschema                 2.21.2        pyhe01879c_0                                  conda-forge
  python-gil                            3.13.12       h4df99d1_100                                  conda-forge
  python-igraph                         1.0.0         py313h7033f15_0                               conda-forge
  python-json-logger                    2.0.7         pyhd8ed1ab_0                                  conda-forge
  python-tzdata                         2025.3        pyhd8ed1ab_0                                  conda-forge
  python-utils                          3.9.1         pyhff2d567_1                                  conda-forge
  python_abi                            3.13          8_cp313                                       conda-forge
  pytokens                              0.4.1         pypi_0                                        pypi
  pytorch                               2.10.0        cpu_generic_py313_hb338636_1                  conda-forge
  pytorch-lightning                     2.6.1         pyhcf101f3_0                                  conda-forge
  pytz                                  2025.2        pyhd8ed1ab_0                                  conda-forge
  pyviz_comms                           3.0.6         pyhd8ed1ab_0                                  conda-forge
  pywavelets                            1.9.0         py313h29aa505_2                               conda-forge
  pyyaml                                6.0.3         py313h3dea7bd_1                               conda-forge
  pyzmq                                 27.1.0        py312hda471dd_2                               conda-forge
  qdldl-python                          0.1.7.post5   np2py313h73dcb5b_3                            conda-forge
  qhull                                 2020.2        h434a139_5                                    conda-forge
  qt-main                               5.15.15       hc240232_7                                    conda-forge
  qt6-main                              6.10.2        hb82b983_4                                    conda-forge
  qtconsole                             5.7.1         pypi_0                                        pypi
  r-abind                               1.4_8         r44hc72bb7e_1                                 conda-forge
  r-anndata                             0.7.5.6       r44hdfd78af_1                                 bioconda
  r-ape                                 5.8_1         r44h3704496_2                                 conda-forge
  r-aplot                               0.2.9         r44hc72bb7e_1                                 conda-forge
  r-arrow                               21.0.0        r44hecca717_1                                 conda-forge
  r-askpass                             1.2.1         r44h54b55ab_1                                 conda-forge
  r-assertthat                          0.2.1         r44hc72bb7e_6                                 conda-forge
  r-backports                           1.5.0         r44h54b55ab_2                                 conda-forge
  r-base                                4.4.3         h1a7235e_8                                    conda-forge
  r-base64enc                           0.1_6         r44h54b55ab_0                                 conda-forge
  r-beeswarm                            0.4.0         r44h54b55ab_5                                 conda-forge
  r-bh                                  1.87.0_1      r44hc72bb7e_1                                 conda-forge
  r-biocmanager                         1.30.27       r44hc72bb7e_0                                 conda-forge
  r-bit                                 4.6.0         r44h54b55ab_1                                 conda-forge
  r-bit64                               4.6.0_1       r44h54b55ab_1                                 conda-forge
  r-bitops                              1.0_9         r44h54b55ab_1                                 conda-forge
  r-blob                                1.3.0         r44hc72bb7e_0                                 conda-forge
  r-boot                                1.3_32        r44hc72bb7e_1                                 conda-forge
  r-brew                                1.0_10        r44hc72bb7e_2                                 conda-forge
  r-brio                                1.1.5         r44h54b55ab_2                                 conda-forge
  r-broom                               1.0.12        r44hc72bb7e_0                                 conda-forge
  r-broom.helpers                       1.22.0        r44hc72bb7e_0                                 conda-forge
  r-bslib                               0.10.0        r44hc72bb7e_0                                 conda-forge
  r-cachem                              1.1.0         r44h54b55ab_2                                 conda-forge
  r-cairo                               1.7_0         r44h0057c2c_1                                 conda-forge
  r-callr                               3.7.6         r44hc72bb7e_2                                 conda-forge
  r-car                                 3.1_5         r44hc72bb7e_0                                 conda-forge
  r-cardata                             3.0_6         r44hc72bb7e_0                                 conda-forge
  r-cards                               0.7.1         r44hc72bb7e_0                                 conda-forge
  r-caret                               7.0_1         r44h54b55ab_0                                 conda-forge
  r-catools                             1.18.3        r44h3697838_1                                 conda-forge
  r-cellranger                          1.1.0         r44hc72bb7e_1008                              conda-forge
  r-checkmate                           2.3.3         r44h54b55ab_1                                 conda-forge
  r-circlize                            0.4.17        r44hc72bb7e_0                                 conda-forge
  r-class                               7.3_23        r44h54b55ab_1                                 conda-forge
  r-cli                                 3.6.5         r44h3697838_1                                 conda-forge
  r-clipr                               0.8.0         r44hc72bb7e_4                                 conda-forge
  r-clock                               0.7.4         r44h3697838_0                                 conda-forge
  r-clue                                0.3_67        r44h54b55ab_0                                 conda-forge
  r-cluster                             2.1.8.2       r44heaba542_0                                 conda-forge
  r-clustree                            0.5.1         r44hc72bb7e_2                                 conda-forge
  r-codetools                           0.2_20        r44hc72bb7e_2                                 conda-forge
  r-collections                         0.3.11        r44h54b55ab_0                                 conda-forge
  r-colorspace                          2.1_2         r44h54b55ab_0                                 conda-forge
  r-commonmark                          2.0.0         r44h54b55ab_1                                 conda-forge
  r-conflicted                          1.2.0         r44h785f33e_3                                 conda-forge
  r-conquer                             1.3.3         r44h3704496_5                                 conda-forge
  r-corrplot                            0.95          r44hc72bb7e_1                                 conda-forge
  r-cowplot                             1.2.0         r44hc72bb7e_2                                 conda-forge
  r-cpp11                               0.5.3         r44h785f33e_0                                 conda-forge
  r-crayon                              1.5.3         r44hc72bb7e_2                                 conda-forge
  r-credentials                         2.0.3         r44hc72bb7e_1                                 conda-forge
  r-crosstalk                           1.2.2         r44hc72bb7e_1                                 conda-forge
  r-crul                                1.6.0         r44hc72bb7e_1                                 conda-forge
  r-curl                                7.0.0         r44h10955f1_1                                 conda-forge
  r-cyclocomp                           1.1.1         r44hc72bb7e_2                                 conda-forge
  r-data.table                          1.17.8        r44h1c8cec4_1                                 conda-forge
  r-dbi                                 1.3.0         r44hc72bb7e_0                                 conda-forge
  r-dbplyr                              2.5.2         r44hc72bb7e_0                                 conda-forge
  r-deldir                              2.0_4         r44heaba542_2                                 conda-forge
  r-deriv                               4.2.0         r44hc72bb7e_1                                 conda-forge
  r-desc                                1.4.3         r44hc72bb7e_2                                 conda-forge
  r-devtools                            2.4.6         r44hc72bb7e_0                                 conda-forge
  r-diagram                             1.6.5         r44ha770c72_4                                 conda-forge
  r-dials                               1.4.2         r44hc72bb7e_1                                 conda-forge
  r-dicedesign                          1.10          r44h54b55ab_2                                 conda-forge
  r-dichromat                           2.0_0.1       r44ha770c72_4                                 conda-forge
  r-diffobj                             0.3.6         r44h54b55ab_1                                 conda-forge
  r-digest                              0.6.39        r44h3697838_0                                 conda-forge
  r-doby                                4.7.1         r44hc72bb7e_0                                 conda-forge
  r-doparallel                          1.0.17        r44hc72bb7e_4                                 conda-forge
  r-dotcall64                           1.2           r44heaba542_1                                 conda-forge
  r-downlit                             0.4.5         r44hc72bb7e_0                                 conda-forge
  r-dplyr                               1.2.0         r44h3697838_0                                 conda-forge
  r-dqrng                               0.3.2         r44h3697838_2                                 conda-forge
  r-dtplyr                              1.3.3         r44hc72bb7e_0                                 conda-forge
  r-e1071                               1.7_17        r44h3697838_0                                 conda-forge
  r-ellipsis                            0.3.2         r44h54b55ab_4                                 conda-forge
  r-evaluate                            1.0.5         r44hc72bb7e_1                                 conda-forge
  r-fansi                               1.0.7         r44h54b55ab_0                                 conda-forge
  r-farver                              2.1.2         r44h3697838_2                                 conda-forge
  r-fastcluster                         1.3.0         r44h3697838_1                                 conda-forge
  r-fastdummies                         1.7.5         r44hc72bb7e_1                                 conda-forge
  r-fastmap                             1.2.0         r44h3697838_2                                 conda-forge
  r-fastmatch                           1.1_8         r44h54b55ab_0                                 conda-forge
  r-feather                             0.4.0         r44h3697838_0                                 conda-forge
  r-filelock                            1.0.3         r44h54b55ab_2                                 conda-forge
  r-fitdistrplus                        1.2_6         r44hc72bb7e_0                                 conda-forge
  r-fnn                                 1.1.4.1       r44h3697838_2                                 conda-forge
  r-fontawesome                         0.5.3         r44hc72bb7e_1                                 conda-forge
  r-fontbitstreamvera                   0.1.1         r44hc72bb7e_1007                              conda-forge
  r-fontliberation                      0.1.0         r44hc72bb7e_1007                              conda-forge
  r-fontquiver                          0.2.1         r44hc72bb7e_1007                              conda-forge
  r-forcats                             1.0.1         r44hc72bb7e_0                                 conda-forge
  r-foreach                             1.5.2         r44hc72bb7e_4                                 conda-forge
  r-forecast                            9.0.1         r44hf1899b2_0                                 conda-forge
  r-foreign                             0.8_91        r44h54b55ab_0                                 conda-forge
  r-formatr                             1.14          r44hc72bb7e_3                                 conda-forge
  r-formula                             1.2_5         r44hc72bb7e_3                                 conda-forge
  r-fracdiff                            1.5_3         r44h7b2432b_2                                 conda-forge
  r-fs                                  1.6.6         r44h3697838_1                                 conda-forge
  r-furrr                               0.3.1         r44hc72bb7e_4                                 conda-forge
  r-futile.logger                       1.4.9         r44hc72bb7e_0                                 conda-forge
  r-futile.options                      1.0.1         r44hc72bb7e_1006                              conda-forge
  r-future                              1.69.0        r44h785f33e_0                                 conda-forge
  r-future.apply                        1.20.2        r44hc72bb7e_0                                 conda-forge
  r-gargle                              1.6.1         r44h785f33e_0                                 conda-forge
  r-gbrd                                0.4.12        r44hc72bb7e_2                                 conda-forge
  r-gdtools                             0.5.0         r44ha0c56d8_0                                 conda-forge
  r-generics                            0.1.4         r44hc72bb7e_1                                 conda-forge
  r-gert                                2.3.1         r44h5e22a44_0                                 conda-forge
  r-getoptlong                          1.1.0         r44hc72bb7e_0                                 conda-forge
  r-gfonts                              0.2.0         r44hc72bb7e_3                                 conda-forge
  r-ggally                              2.4.0         r44hc72bb7e_1                                 conda-forge
  r-ggbeeswarm                          0.7.3         r44hc72bb7e_0                                 conda-forge
  r-ggbump                              0.1.0         r44hc72bb7e_5                                 conda-forge
  r-ggforce                             0.5.0         r44h3697838_1                                 conda-forge
  r-ggfun                               0.2.0         r44hc72bb7e_1                                 conda-forge
  r-ggh4x                               0.3.1         r44hc72bb7e_1                                 conda-forge
  r-ggiraph                             0.9.5         r44h8ff94db_0                                 conda-forge
  r-ggnewscale                          0.5.2         r44hc72bb7e_1                                 conda-forge
  r-ggplot2                             4.0.2         r44h785f33e_0                                 conda-forge
  r-ggplotify                           0.1.3         r44hc72bb7e_1                                 conda-forge
  r-ggpubr                              0.6.3         r44hc72bb7e_0                                 conda-forge
  r-ggraph                              2.2.2         r44h3697838_0                                 conda-forge
  r-ggrastr                             1.0.2         r44hc72bb7e_3                                 conda-forge
  r-ggrepel                             0.9.6         r44h3697838_2                                 conda-forge
  r-ggridges                            0.5.7         r44hc72bb7e_1                                 conda-forge
  r-ggsci                               4.2.0         r44hc72bb7e_0                                 conda-forge
  r-ggsignif                            0.6.4         r44hc72bb7e_3                                 conda-forge
  r-ggstats                             0.13.0        r44hc72bb7e_0                                 conda-forge
  r-ggtangle                            0.1.1         r44hc72bb7e_0                                 conda-forge
  r-ggtext                              0.1.2         r44hc72bb7e_4                                 conda-forge
  r-ggthemes                            5.2.0         r44hc72bb7e_0                                 conda-forge
  r-ggupset                             0.4.1         r44hc72bb7e_1                                 conda-forge
  r-ggvenn                              0.1.19        r44hc72bb7e_0                                 conda-forge
  r-gh                                  1.5.0         r44hc72bb7e_1                                 conda-forge
  r-gitcreds                            0.1.2         r44hc72bb7e_4                                 conda-forge
  r-globaloptions                       0.1.3         r44ha770c72_0                                 conda-forge
  r-globals                             0.19.0        r44hc72bb7e_0                                 conda-forge
  r-glue                                1.8.0         r44h54b55ab_1                                 conda-forge
  r-goftest                             1.2_3         r44h54b55ab_4                                 conda-forge
  r-googledrive                         2.1.2         r44hc72bb7e_1                                 conda-forge
  r-googlesheets4                       1.1.2         r44h785f33e_1                                 conda-forge
  r-gower                               1.0.2         r44h54b55ab_0                                 conda-forge
  r-gpfit                               1.0_9         r44hc72bb7e_1                                 conda-forge
  r-gplots                              3.3.0         r44hc72bb7e_0                                 conda-forge
  r-graphlayouts                        1.2.3         r44h3697838_0                                 conda-forge
  r-gridextra                           2.3           r44hc72bb7e_1007                              conda-forge
  r-gridgraphics                        0.5_1         r44hc72bb7e_4                                 conda-forge
  r-gridtext                            0.1.6         r44h3697838_0                                 conda-forge
  r-grimport                            0.9_7         r44hc72bb7e_3                                 conda-forge
  r-gson                                0.1.0         r44hc72bb7e_3                                 conda-forge
  r-gtable                              0.3.6         r44hc72bb7e_1                                 conda-forge
  r-gtools                              3.9.5         r44h54b55ab_2                                 conda-forge
  r-hardhat                             1.4.2         r44hc72bb7e_1                                 conda-forge
  r-harmony                             1.2.4         r44h3704496_0                                 conda-forge
  r-haven                               2.5.5         r44h6d565e7_1                                 conda-forge
  r-here                                1.0.2         r44hc72bb7e_0                                 conda-forge
  r-hexbin                              1.28.5        r44heaba542_1                                 conda-forge
  r-highr                               0.12          r44hc72bb7e_0                                 conda-forge
  r-hmisc                               5.2_5         r44heaba542_0                                 conda-forge
  r-hms                                 1.1.4         r44hc72bb7e_0                                 conda-forge
  r-htmltable                           2.4.3         r44hc72bb7e_1                                 conda-forge
  r-htmltools                           0.5.9         r44h3697838_0                                 conda-forge
  r-htmlwidgets                         1.6.4         r44h785f33e_4                                 conda-forge
  r-httpcode                            0.3.0         r44ha770c72_5                                 conda-forge
  r-httpuv                              1.6.16        r44h6d565e7_1                                 conda-forge
  r-httr                                1.4.8         r44hc72bb7e_0                                 conda-forge
  r-httr2                               1.2.2         r44hc72bb7e_0                                 conda-forge
  r-ica                                 1.0_3         r44hc72bb7e_4                                 conda-forge
  r-ids                                 1.0.1         r44hc72bb7e_5                                 conda-forge
  r-igraph                              2.1.4         r44hf411e2a_2                                 conda-forge
  r-infer                               1.1.0         r44hc72bb7e_0                                 conda-forge
  r-ini                                 0.3.1         r44hc72bb7e_1007                              conda-forge
  r-interp                              1.1_6         r44ha36cffa_3                                 conda-forge
  r-ipred                               0.9_15        r44h54b55ab_2                                 conda-forge
  r-irdisplay                           1.1           r44hd8ed1ab_4                                 conda-forge
  r-irkernel                            1.3.2         r44h785f33e_3                                 conda-forge
  r-irlba                               2.3.7         r44h0e4624f_0                                 conda-forge
  r-isoband                             0.3.0         r44h3697838_0                                 conda-forge
  r-iterators                           1.0.14        r44hc72bb7e_4                                 conda-forge
  r-janitor                             2.2.1         r44hc72bb7e_1                                 conda-forge
  r-jpeg                                0.1_11        r44hd0206f1_1                                 conda-forge
  r-jquerylib                           0.1.4         r44hc72bb7e_4                                 conda-forge
  r-jsonlite                            2.0.0         r44h54b55ab_1                                 conda-forge
  r-kernlab                             0.9_33        r44h3704496_2                                 conda-forge
  r-kernsmooth                          2.23_26       r44ha0a88a1_1                                 conda-forge
  r-knitr                               1.51          r44hc72bb7e_0                                 conda-forge
  r-ks                                  1.15.1        r44h54b55ab_1                                 conda-forge
  r-labeling                            0.4.3         r44hc72bb7e_2                                 conda-forge
  r-labelled                            2.16.0        r44hc72bb7e_0                                 conda-forge
  r-lambda.r                            1.2.4         r44hc72bb7e_5                                 conda-forge
  r-languageserver                      0.3.17        r44h54b55ab_0                                 conda-forge
  r-later                               1.4.8         r44h3697838_0                                 conda-forge
  r-lattice                             0.22_9        r44h54b55ab_0                                 conda-forge
  r-latticeextra                        0.6_31        r44hc72bb7e_0                                 conda-forge
  r-lava                                1.8.2         r44hc72bb7e_0                                 conda-forge
  r-lazyeval                            0.2.2         r44h54b55ab_6                                 conda-forge
  r-leidenbase                          0.1.36        r44ha11a66c_0                                 conda-forge
  r-lhs                                 1.2.1         r44h3697838_0                                 conda-forge
  r-lifecycle                           1.0.5         r44hc72bb7e_0                                 conda-forge
  r-lintr                               3.3.0_1       r44hc72bb7e_0                                 conda-forge
  r-listenv                             0.10.1        r44hc72bb7e_0                                 conda-forge
  r-litedown                            0.9           r44hc72bb7e_0                                 conda-forge
  r-lme4                                1.1_38        r44h3697838_0                                 conda-forge
  r-lmtest                              0.9_40        r44heaba542_4                                 conda-forge
  r-locfit                              1.5_9.12      r44h54b55ab_1                                 conda-forge
  r-lubridate                           1.9.5         r44h54b55ab_0                                 conda-forge
  r-magrittr                            2.0.4         r44h54b55ab_0                                 conda-forge
  r-markdown                            2.0           r44hc72bb7e_1                                 conda-forge
  r-mass                                7.3_65        r44h54b55ab_0                                 conda-forge
  r-matrix                              1.7_4         r44h0e4624f_1                                 conda-forge
  r-matrixmodels                        0.5_4         r44hc72bb7e_1                                 conda-forge
  r-matrixstats                         1.5.0         r44h54b55ab_1                                 conda-forge
  r-mclust                              6.1.2         r44h11cdb10_0                                 conda-forge
  r-memoise                             2.0.1         r44hc72bb7e_4                                 conda-forge
  r-mgcv                                1.9_4         r44h0e4624f_0                                 conda-forge
  r-microbenchmark                      1.5.0         r44h54b55ab_1                                 conda-forge
  r-mime                                0.13          r44h54b55ab_1                                 conda-forge
  r-miniui                              0.1.2         r44hc72bb7e_1                                 conda-forge
  r-minqa                               1.2.8         r44ha36cffa_2                                 conda-forge
  r-misc3d                              0.9_2         r44hc72bb7e_0                                 conda-forge
  r-modeldata                           1.5.1         r44hc72bb7e_1                                 conda-forge
  r-modelenv                            0.2.0         r44hc72bb7e_1                                 conda-forge
  r-modelmetrics                        1.2.2.2       r44h3697838_5                                 conda-forge
  r-modelr                              0.1.11        r44hc72bb7e_3                                 conda-forge
  r-multicool                           1.0.1         r44h3697838_2                                 conda-forge
  r-munsell                             0.5.1         r44hc72bb7e_2                                 conda-forge
  r-mvtnorm                             1.3_3         r44h11cdb10_1                                 conda-forge
  r-nlme                                3.1_168       r44heaba542_1                                 conda-forge
  r-nloptr                              2.2.1         r44h8ae9fae_1                                 conda-forge
  r-nnet                                7.3_20        r44h54b55ab_1                                 conda-forge
  r-numderiv                            2016.8_1.1    r44hc72bb7e_7                                 conda-forge
  r-nycflights13                        1.0.2         r44h785f33e_5                                 conda-forge
  r-openssl                             2.3.5         r44h68c19f5_0                                 conda-forge
  r-openxlsx                            4.2.8.1       r44h3697838_0                                 conda-forge
  r-otel                                0.2.0         r44hc72bb7e_1                                 conda-forge
  r-paletteer                           1.7.0         r44h785f33e_0                                 conda-forge
  r-paralleldist                        0.2.7         r44h3704496_1                                 conda-forge
  r-parallelly                          1.46.1        r44h54b55ab_0                                 conda-forge
  r-parsnip                             1.4.1         r44hc72bb7e_0                                 conda-forge
  r-patchwork                           1.3.2         r44hc72bb7e_1                                 conda-forge
  r-pbapply                             1.7_4         r44hc72bb7e_1                                 conda-forge
  r-pbdzmq                              0.3_14        r44hded8526_1                                 conda-forge
  r-pbkrtest                            0.5.5         r44hc72bb7e_1                                 conda-forge
  r-pheatmap                            1.0.13        r44hc72bb7e_1                                 conda-forge
  r-pillar                              1.11.1        r44hc72bb7e_0                                 conda-forge
  r-pkgbuild                            1.4.8         r44hc72bb7e_1                                 conda-forge
  r-pkgconfig                           2.0.3         r44hc72bb7e_5                                 conda-forge
  r-pkgdown                             2.2.0         r44hc72bb7e_0                                 conda-forge
  r-pkgload                             1.5.0         r44hc72bb7e_0                                 conda-forge
  r-plogr                               0.2.0         r44hc72bb7e_1007                              conda-forge
  r-plot3d                              1.4.2         r44hc72bb7e_1                                 conda-forge
  r-plotly                              4.12.0        r44hc72bb7e_0                                 conda-forge
  r-plyr                                1.8.9         r44h3697838_3                                 conda-forge
  r-png                                 0.1_8         r44h6b2d295_3                                 conda-forge
  r-polyclip                            1.10_7        r44h3697838_1                                 conda-forge
  r-polynom                             1.4_1         r44hc72bb7e_4                                 conda-forge
  r-pracma                              2.4.6         r44hc72bb7e_0                                 conda-forge
  r-praise                              1.0.0         r44hc72bb7e_1009                              conda-forge
  r-presto                              1.0.0         r44h503566f_4                                 bioconda
  r-prettyunits                         1.2.0         r44hc72bb7e_2                                 conda-forge
  r-prismatic                           1.1.2         r44hc72bb7e_2                                 conda-forge
  r-proc                                1.19.0.1      r44h3697838_1                                 conda-forge
  r-processx                            3.8.6         r44h54b55ab_1                                 conda-forge
  r-prodlim                             2025.04.28    r44h3697838_1                                 conda-forge
  r-profvis                             0.4.0         r44h54b55ab_1                                 conda-forge
  r-progress                            1.2.3         r44hc72bb7e_2                                 conda-forge
  r-progressr                           0.18.0        r44hc72bb7e_0                                 conda-forge
  r-promises                            1.5.0         r44hc72bb7e_1                                 conda-forge
  r-proxy                               0.4_29        r44h54b55ab_0                                 conda-forge
  r-ps                                  1.9.1         r44h54b55ab_1                                 conda-forge
  r-purrr                               1.2.1         r44h54b55ab_0                                 conda-forge
  r-quadprog                            1.5_8         r44ha0a88a1_7                                 conda-forge
  r-quantmod                            0.4.28        r44hc72bb7e_1                                 conda-forge
  r-quantreg                            6.1           r44h11cdb10_1                                 conda-forge
  r-r.cache                             0.17.0        r44hc72bb7e_1                                 conda-forge
  r-r.methodss3                         1.8.2         r44hc72bb7e_4                                 conda-forge
  r-r.oo                                1.27.1        r44hc72bb7e_1                                 conda-forge
  r-r.utils                             2.13.0        r44hc72bb7e_1                                 conda-forge
  r-r6                                  2.6.1         r44hc72bb7e_1                                 conda-forge
  r-ragg                                1.5.1         r44h9f1dc4d_0                                 conda-forge
  r-randomforest                        4.7_1.2       r44heaba542_1                                 conda-forge
  r-rann                                2.6.2         r44h3697838_2                                 conda-forge
  r-rappdirs                            0.3.4         r44h54b55ab_0                                 conda-forge
  r-rbibutils                           2.4.1         r44h54b55ab_0                                 conda-forge
  r-rcmdcheck                           1.4.0         r44h785f33e_4                                 conda-forge
  r-rcolorbrewer                        1.1_3         r44h785f33e_4                                 conda-forge
  r-rcpp                                1.1.1         r44h3697838_0                                 conda-forge
  r-rcppannoy                           0.0.23        r44h3697838_0                                 conda-forge
  r-rcpparmadillo                       15.2.3_1      r44h3704496_0                                 conda-forge
  r-rcppeigen                           0.3.4.0.2     r44h3704496_1                                 conda-forge
  r-rcpphnsw                            0.6.0         r44h3697838_2                                 conda-forge
  r-rcppml                              0.3.7         r44h3697838_4                                 conda-forge
  r-rcppparallel                        5.1.11_2      r44h0d96847_0                                 conda-forge
  r-rcppprogress                        0.4.2         r44hc72bb7e_5                                 conda-forge
  r-rcpptoml                            0.2.3         r44h3697838_1                                 conda-forge
  r-rcurl                               1.98_1.17     r44h46721d4_2                                 conda-forge
  r-rdpack                              2.6.6         r44hc72bb7e_0                                 conda-forge
  r-readr                               2.2.0         r44h3697838_0                                 conda-forge
  r-readxl                              1.4.5         r44h10e25cc_1                                 conda-forge
  r-recipes                             1.3.1         r44hc72bb7e_1                                 conda-forge
  r-reformulas                          0.4.4         r44hc72bb7e_0                                 conda-forge
  r-rematch                             2.0.0         r44hc72bb7e_2                                 conda-forge
  r-rematch2                            2.1.2         r44hc72bb7e_5                                 conda-forge
  r-remotes                             2.5.0         r44hc72bb7e_2                                 conda-forge
  r-repr                                1.1.7         r44h785f33e_2                                 conda-forge
  r-reprex                              2.1.1         r44hc72bb7e_2                                 conda-forge
  r-reshape2                            1.4.5         r44h3697838_0                                 conda-forge
  r-restfulr                            0.0.16        r44h5ef9028_0                                 bioconda
  r-reticulate                          1.45.0        r44h3697838_0                                 conda-forge
  r-rex                                 1.2.1         r44hc72bb7e_4                                 conda-forge
  r-rhpcblasctl                         0.23_42       r44h54b55ab_4                                 conda-forge
  r-rjson                               0.2.23        r44h3697838_1                                 conda-forge
  r-rlang                               1.1.7         r44h3697838_0                                 conda-forge
  r-rmarkdown                           2.30          r44hc72bb7e_0                                 conda-forge
  r-rocr                                1.0_12        r44hc72bb7e_0                                 conda-forge
  r-rodbc                               1.3_26.1      r44h54b55ab_0                                 conda-forge
  r-roxygen2                            7.3.3         r44h3697838_1                                 conda-forge
  r-rpart                               4.1.24        r44h54b55ab_1                                 conda-forge
  r-rprojroot                           2.1.1         r44hc72bb7e_1                                 conda-forge
  r-rsample                             1.3.2         r44hc72bb7e_0                                 conda-forge
  r-rspectra                            0.16_2        r44h3704496_2                                 conda-forge
  r-rsqlite                             2.4.6         r44h3697838_0                                 conda-forge
  r-rstatix                             0.7.3         r44hc72bb7e_0                                 conda-forge
  r-rstudioapi                          0.18.0        r44hc72bb7e_0                                 conda-forge
  r-rsvd                                1.0.5         r44hc72bb7e_3                                 conda-forge
  r-rtsne                               0.17          r44hf1899b2_3                                 conda-forge
  r-rversions                           3.0.0         r44hc72bb7e_0                                 conda-forge
  r-rvest                               1.0.5         r44hc72bb7e_1                                 conda-forge
  r-s7                                  0.2.1         r44h54b55ab_0                                 conda-forge
  r-sass                                0.4.10        r44h3697838_1                                 conda-forge
  r-scales                              1.4.0         r44hc72bb7e_1                                 conda-forge
  r-scattermore                         1.2           r44h3697838_5                                 conda-forge
  r-scatterpie                          0.2.6         r44hc72bb7e_1                                 conda-forge
  r-sctransform                         0.4.3         r44h3704496_0                                 conda-forge
  r-selectr                             0.5_1         r44hc72bb7e_0                                 conda-forge
  r-sessioninfo                         1.2.3         r44hc72bb7e_1                                 conda-forge
  r-seurat                              5.4.0         r44h3697838_0                                 conda-forge
  r-seuratobject                        5.3.0         r44h3697838_0                                 conda-forge
  r-sfd                                 0.1.0         r44hc72bb7e_2                                 conda-forge
  r-shadowtext                          0.1.6         r44hc72bb7e_1                                 conda-forge
  r-shape                               1.4.6.1       r44ha770c72_2                                 conda-forge
  r-shiny                               1.13.0        r44h785f33e_0                                 conda-forge
  r-sitmo                               2.0.2         r44h3697838_4                                 conda-forge
  r-slam                                0.1_55        r44h7b2432b_1                                 conda-forge
  r-slider                              0.3.3         r44h3697838_0                                 conda-forge
  r-snakecase                           0.11.1        r44hc72bb7e_2                                 conda-forge
  r-snow                                0.4_4         r44hc72bb7e_4                                 conda-forge
  r-sourcetools                         0.1.7_1       r44h3697838_3                                 conda-forge
  r-sp                                  2.2_1         r44h54b55ab_0                                 conda-forge
  r-spam                                2.11_3        r44h2ddecb4_0                                 conda-forge
  r-sparsem                             1.84_2        r44heaba542_1                                 conda-forge
  r-sparsevctrs                         0.3.5         r44h54b55ab_0                                 conda-forge
  r-spatstat.data                       3.1_9         r44hc72bb7e_0                                 conda-forge
  r-spatstat.explore                    3.7_0         r44h54b55ab_0                                 conda-forge
  r-spatstat.geom                       3.7_0         r44h54b55ab_0                                 conda-forge
  r-spatstat.random                     3.4_4         r44h3697838_0                                 conda-forge
  r-spatstat.sparse                     3.1_0         r44h54b55ab_2                                 conda-forge
  r-spatstat.univar                     3.1_6         r44h54b55ab_0                                 conda-forge
  r-spatstat.utils                      3.2_1         r44h54b55ab_0                                 conda-forge
  r-squarem                             2021.1        r44hc72bb7e_4                                 conda-forge
  r-statmod                             1.5.1         r44hb1d0f04_0                                 conda-forge
  r-strawr                              0.0.92        r44h09def59_3                                 conda-forge
  r-stringi                             1.8.7         r44h3d52c89_2                                 conda-forge
  r-stringr                             1.6.0         r44h785f33e_0                                 conda-forge
  r-styler                              1.11.0        r44hc72bb7e_0                                 conda-forge
  r-survival                            3.8_6         r44h54b55ab_0                                 conda-forge
  r-svglite                             2.2.2         r44h8ff94db_0                                 conda-forge
  r-sys                                 3.4.3         r44h54b55ab_1                                 conda-forge
  r-systemfonts                         1.3.2         r44h74f4acd_0                                 conda-forge
  r-tailor                              0.1.0         r44hc72bb7e_1                                 conda-forge
  r-tensor                              1.5.1         r44hc72bb7e_1                                 conda-forge
  r-testthat                            3.3.2         r44h3697838_0                                 conda-forge
  r-textshape                           1.7.5         r44hc72bb7e_2                                 conda-forge
  r-textshaping                         1.0.5         r44h74f4acd_0                                 conda-forge
  r-tibble                              3.3.1         r44h54b55ab_0                                 conda-forge
  r-tidygraph                           1.3.0         r44h3697838_2                                 conda-forge
  r-tidymodels                          1.4.1         r44h785f33e_1                                 conda-forge
  r-tidyr                               1.3.2         r44h3697838_0                                 conda-forge
  r-tidyselect                          1.2.1         r44hc72bb7e_2                                 conda-forge
  r-tidytree                            0.4.7         r44hc72bb7e_0                                 conda-forge
  r-tidyverse                           2.0.0         r44h785f33e_3                                 conda-forge
  r-timechange                          0.4.0         r44h3697838_0                                 conda-forge
  r-timedate                            4052.112      r44hc72bb7e_0                                 conda-forge
  r-tinytex                             0.58          r44hc72bb7e_0                                 conda-forge
  r-triebeard                           0.4.1         r44h3697838_4                                 conda-forge
  r-tseries                             0.10_60       r44ha0a88a1_0                                 conda-forge
  r-ttr                                 0.24.4        r44h54b55ab_2                                 conda-forge
  r-tune                                2.0.1         r44hc72bb7e_0                                 conda-forge
  r-tweenr                              2.0.3         r44h3697838_2                                 conda-forge
  r-tzdb                                0.5.0         r44h3697838_2                                 conda-forge
  r-urca                                1.3_4         r44heaba542_2                                 conda-forge
  r-urlchecker                          1.0.1         r44hc72bb7e_4                                 conda-forge
  r-urltools                            1.7.3.1       r44h3697838_1                                 conda-forge
  r-usethis                             3.2.1         r44hc72bb7e_1                                 conda-forge
  r-utf8                                1.2.6         r44h54b55ab_1                                 conda-forge
  r-uuid                                1.2_2         r44h54b55ab_0                                 conda-forge
  r-uwot                                0.2.4         r44h3697838_0                                 conda-forge
  r-vctrs                               0.7.1         r44h3697838_0                                 conda-forge
  r-vipor                               0.4.7         r44hc72bb7e_2                                 conda-forge
  r-viridis                             0.6.5         r44hc72bb7e_2                                 conda-forge
  r-viridislite                         0.4.3         r44hc72bb7e_0                                 conda-forge
  r-vroom                               1.6.7         r44h3697838_0                                 conda-forge
  r-waldo                               0.6.2         r44hc72bb7e_1                                 conda-forge
  r-warp                                0.2.3         r44h54b55ab_0                                 conda-forge
  r-wesanderson                         0.3.7         r44hc72bb7e_2                                 conda-forge
  r-whisker                             0.4.1         r44hc72bb7e_3                                 conda-forge
  r-withr                               3.0.2         r44hc72bb7e_1                                 conda-forge
  r-workflows                           1.3.0         r44hc72bb7e_1                                 conda-forge
  r-workflowsets                        1.1.1         r44h785f33e_1                                 conda-forge
  r-writexl                             1.5.4         r44h1c8cec4_1                                 conda-forge
  r-xfun                                0.56          r44h3697838_0                                 conda-forge
  r-xml                                 3.99_0.22     r44hf705907_0                                 conda-forge
  r-xml2                                1.5.2         r44he78afff_0                                 conda-forge
  r-xmlparsedata                        1.0.5         r44hc72bb7e_4                                 conda-forge
  r-xopen                               1.0.1         r44hc72bb7e_2                                 conda-forge
  r-xtable                              1.8_8         r44hc72bb7e_0                                 conda-forge
  r-xts                                 0.14.2        r44h54b55ab_0                                 conda-forge
  r-yaml                                2.3.12        r44h54b55ab_0                                 conda-forge
  r-yardstick                           1.3.2         r44h54b55ab_1                                 conda-forge
  r-yulab.utils                         0.2.4         r44hc72bb7e_0                                 conda-forge
  r-zip                                 2.3.3         r44h54b55ab_1                                 conda-forge
  r-zoo                                 1.8_14        r44h54b55ab_1                                 conda-forge
  raft-dask                             25.12.00      cuda13_py313_251211_d226bc96                  rapidsai
  rangehttpserver                       1.4.0         pypi_0                                        pypi
  rapids                                25.12.00      cuda13_251211_be953127                        rapidsai
  rapids-dask-dependency                25.12.01      260129_b6b375b0                               rapidsai
  rapids-logger                         0.2.3         h98325ef_0                                    rapidsai
  rapids-xgboost                        25.12.00      cuda13_251211_be953127                        rapidsai
  rapids_singlecell                     0.14.1        pypi_0                                        pypi
  rav1e                                 0.8.1         h1fbca29_0                                    conda-forge
  rdma-core                             61.0          h192683f_0                                    conda-forge
  re2                                   2025.11.05    h5301d42_0                                    conda-forge
  readfcs                               2.1.0         pypi_0                                        pypi
  readline                              8.3           h853b02a_0                                    conda-forge
  referencing                           0.37.0        pyhcf101f3_0                                  conda-forge
  reproc                                14.2.5.post0  hb9d3cd8_0                                    conda-forge
  reproc-cpp                            14.2.5.post0  h5888daf_0                                    conda-forge
  requests                              2.32.5        pyhcf101f3_1                                  conda-forge
  requests-cache                        0.4.13        pypi_0                                        pypi
  requests_cache                        0.4.13        py_0                                          conda-forge
  rfc3339-validator                     0.1.4         pyhd8ed1ab_1                                  conda-forge
  rfc3986-validator                     0.1.1         pyh9f0ad1d_0                                  conda-forge
  rfc3987-syntax                        1.1.0         pyhe01879c_1                                  conda-forge
  rich                                  14.3.3        pyhcf101f3_0                                  conda-forge
  rmm                                   25.12.00      cuda13_py313_251210_86731e05                  rapidsai
  roman-numerals                        4.1.0         pypi_0                                        pypi
  rpds-py                               0.30.0        py313h843e2db_0                               conda-forge
  rpy2                                  3.6.5         py313r44h269ec90_0                            conda-forge
  ruamel.yaml                           0.18.17       py313h54dd161_2                               conda-forge
  ruamel.yaml.clib                      0.2.15        py313h54dd161_1                               conda-forge
  s2n                                   1.6.2         he8a4886_1                                    conda-forge
  s3fs                                  2026.2.0      pypi_0                                        pypi
  scalapack                             2.2.0         h606478a_6                                    conda-forge
  scanorama                             1.7.4         pyhdfd78af_0                                  bioconda
  scanpy                                1.12          pyhd8ed1ab_0                                  conda-forge
  scikit-image                          0.24.0        py313ha87cce1_3                               conda-forge
  scikit-learn                          1.8.0         np2py313h16d504d_1                            conda-forge
  scikit-misc                           0.5.2         py313h9cc49e9_0                               conda-forge
  scip                                  10.0.1        h9ad9960_1                                    conda-forge
  scipy                                 1.16.3        py313h4b8bb8b_2                               conda-forge
  scrublet                              0.2.3         pyh5e36f6f_1                                  bioconda
  scs                                   3.2.11        default_py313h25de6bc_0                       conda-forge
  scvelo                                0.3.4         pyhd8ed1ab_0                                  conda-forge
  scvi-tools                            1.4.2         pyhd8ed1ab_0                                  conda-forge
  sdl2                                  2.32.56       h54a6638_0                                    conda-forge
  sdl3                                  3.4.2         hdeec2a5_0                                    conda-forge
  seaborn                               0.13.2        hd8ed1ab_3                                    conda-forge
  seaborn-base                          0.13.2        pyhd8ed1ab_3                                  conda-forge
  sed                                   4.9           h6688a6e_0                                    conda-forge
  send2trash                            2.1.0         pyha191276_1                                  conda-forge
  session-info                          1.0.0         pyhd8ed1ab_0                                  conda-forge
  session-info2                         0.4           pyhd8ed1ab_0                                  conda-forge
  session_info                          1.0.1         pypi_0                                        pypi
  setuptools                            81.0.0        pyh332efcf_0                                  conda-forge
  shaderc                               2025.5        h718be3e_1                                    conda-forge
  shapely                               2.1.2         py313had47c43_2                               conda-forge
  shellingham                           1.5.4         pypi_0                                        pypi
  simdjson                              4.2.4         hb700be7_0                                    conda-forge
  simpervisor                           1.0.0         pyhd8ed1ab_1                                  conda-forge
  sip                                   6.10.0        py313h7033f15_1                               conda-forge
  six                                   1.17.0        pyhe01879c_1                                  conda-forge
  sleef                                 3.9.0         ha0421bc_0                                    conda-forge
  slepc                                 3.23.2        real_h5d6ed6e_1                               conda-forge
  slepc4py                              3.23.2        np2py313h2e52796_1                            conda-forge
  slicerator                            1.1.0         pypi_0                                        pypi
  smmap                                 5.0.2         pyhd8ed1ab_0                                  conda-forge
  snappy                                1.2.2         h03e3b7b_1                                    conda-forge
  sniffio                               1.3.1         pyhd8ed1ab_2                                  conda-forge
  snowballstemmer                       3.0.1         pypi_0                                        pypi
  sortedcontainers                      2.4.0         pyhd8ed1ab_1                                  conda-forge
  soupsieve                             2.8.3         pyhd8ed1ab_0                                  conda-forge
  sparse                                0.18.0        pyhcf101f3_0                                  conda-forge
  spatial-image                         1.2.3         pyhd8ed1ab_1                                  conda-forge
  spatialdata                           0.7.2         pypi_0                                        pypi
  spatialdata-io                        0.6.0         pypi_0                                        pypi
  spatialdata-plot                      0.2.14        pypi_0                                        pypi
  spdlog                                1.17.0        hab81395_1                                    conda-forge
  sphinxcontrib-applehelp               2.0.0         pypi_0                                        pypi
  sphinxcontrib-devhelp                 2.0.0         pypi_0                                        pypi
  sphinxcontrib-htmlhelp                2.1.0         pypi_0                                        pypi
  sphinxcontrib-jsmath                  1.0.1         pypi_0                                        pypi
  sphinxcontrib-qthelp                  2.0.0         pypi_0                                        pypi
  sphinxcontrib-serializinghtml         2.0.0         pypi_0                                        pypi
  spirv-tools                           2026.1        hb700be7_0                                    conda-forge
  sqlalchemy                            2.0.48        py313h54dd161_0                               conda-forge
  sqlite                                3.52.0        h04a0ce9_0                                    conda-forge
  squidpy                               1.8.1         pypi_0                                        pypi
  stack_data                            0.6.3         pyhd8ed1ab_1                                  conda-forge
  starlette                             0.52.1        pypi_0                                        pypi
  statsmodels                           0.14.6        py313h29aa505_0                               conda-forge
  stdlib-list                           0.12.0        pyhd8ed1ab_0                                  conda-forge
  streamz                               0.6.5         pyh332efcf_0                                  conda-forge
  superlu                               7.0.1         h8f6e6c4_0                                    conda-forge
  superlu_dist                          9.1.0         h3349319_0                                    conda-forge
  superqt                               0.8.0         pypi_0                                        pypi
  svt-av1                               4.0.1         hecca717_0                                    conda-forge
  sympy                                 1.14.0        pyh2585a3b_106                                conda-forge
  sysroot_linux-64                      2.39          hc4b9eeb_6                                    conda-forge
  tabulate                              0.10.0        pyhcf101f3_0                                  conda-forge
  tangram-sc                            1.0.4         pypi_0                                        pypi
  tbb                                   2022.3.0      h8d10470_1                                    conda-forge
  tbb-devel                             2022.3.0      h74b38a2_1                                    conda-forge
  tblib                                 3.2.2         pyhcf101f3_0                                  conda-forge
  tenacity                              9.1.4         pyhcf101f3_0                                  conda-forge
  tensorboard                           2.20.0        pyhe01879c_0                                  conda-forge
  tensorboard-data-server               0.7.0         py313h3c54b1c_4                               conda-forge
  terminado                             0.18.1        pyhc90fa1f_1                                  conda-forge
  texttable                             1.7.0         pyhd8ed1ab_1                                  conda-forge
  threadpoolctl                         3.6.0         pyhecae5ae_0                                  conda-forge
  tifffile                              2026.3.3      pyhd8ed1ab_0                                  conda-forge
  tinycss2                              1.4.0         pyhd8ed1ab_0                                  conda-forge
  tk                                    8.6.13        noxft_h366c992_103                            conda-forge
  tktable                               2.10          h8d826fa_7                                    conda-forge
  toml                                  0.10.2        pyhcf101f3_3                                  conda-forge
  tomli                                 2.4.0         pyhcf101f3_0                                  conda-forge
  tomli_w                               1.2.0         pypi_0                                        pypi
  tomlkit                               0.14.0        pyha770c72_0                                  conda-forge
  toolz                                 1.1.0         pyhd8ed1ab_1                                  conda-forge
  torch                                 2.9.1+cu130   pypi_0                                        pypi
  torchaudio                            2.9.1         pypi_0                                        pypi
  torchmetrics                          1.8.2         pyhd8ed1ab_0                                  conda-forge
  torchvision                           0.24.1+cu130  pypi_0                                        pypi
  tornado                               6.5.4         py313hd02dea0_0                               conda-forge
  tqdm                                  4.67.3        pyh8f84b5b_0                                  conda-forge
  trackhub                              1.0           pyh7cba7a3_0                                  bioconda
  traitlets                             5.14.3        pyhd8ed1ab_1                                  conda-forge
  treelite                              4.7.0         py313ha381a76_0                               conda-forge
  triton                                3.5.1         pypi_0                                        pypi
  truststore                            0.10.4        pyhcf101f3_0                                  conda-forge
  typeguard                             4.5.1         pypi_0                                        pypi
  typer                                 0.24.1        pypi_0                                        pypi
  typing-extensions                     4.15.0        h396c80c_0                                    conda-forge
  typing-inspection                     0.4.2         pyhd8ed1ab_1                                  conda-forge
  typing_extensions                     4.15.0        pyhcf101f3_0                                  conda-forge
  typing_utils                          0.1.0         pyhd8ed1ab_1                                  conda-forge
  tzdata                                2025c         hc9c84f9_1                                    conda-forge
  tzlocal                               5.3.1         pyh8f84b5b_0                                  conda-forge
  uc-micro-py                           2.0.0         pyhcf101f3_0                                  conda-forge
  ucc                                   1.6.0         h433704b_1                                    conda-forge
  ucx                                   1.19.1        h567e125_0                                    conda-forge
  ucxx                                  0.47.00       cuda13_py313_251210_5d6f0af3                  rapidsai
  ujson                                 5.11.0        pypi_0                                        pypi
  umap-learn                            0.5.11        py313h78bf25f_0                               conda-forge
  universal_pathlib                     0.3.10        pypi_0                                        pypi
  unixodbc                              2.3.14        h69e2008_0                                    conda-forge
  uri-template                          1.3.0         pyhd8ed1ab_1                                  conda-forge
  uriparser                             0.9.8         hac33072_0                                    conda-forge
  urllib3                               2.6.3         pyhd8ed1ab_0                                  conda-forge
  uv                                    0.10.9        h6dd6661_0                                    conda-forge
  uvicorn                               0.41.0        pypi_0                                        pypi
  validators                            0.35.0        pypi_0                                        pypi
  vispy                                 0.15.2        pypi_0                                        pypi
  vitessce                              3.8.2         pypi_0                                        pypi
  wayland                               1.24.0        hd6090a7_1                                    conda-forge
  wayland-protocols                     1.47          hd8ed1ab_0                                    conda-forge
  wcwidth                               0.6.0         pyhd8ed1ab_0                                  conda-forge
  webcolors                             25.10.0       pyhd8ed1ab_0                                  conda-forge
  webencodings                          0.5.1         pyhd8ed1ab_3                                  conda-forge
  websocket-client                      1.9.0         pyhd8ed1ab_0                                  conda-forge
  werkzeug                              3.1.6         pyhcf101f3_0                                  conda-forge
  wget                                  3.2           pypi_0                                        pypi
  widgetsnbextension                    4.0.15        pyhd8ed1ab_0                                  conda-forge
  wrapt                                 2.1.2         py313h07c4f96_0                               conda-forge
  x264                                  1!164.3095    h166bdaf_2                                    conda-forge
  x265                                  3.5           h924138e_3                                    conda-forge
  xarray                                2026.2.0      pyhcf101f3_0                                  conda-forge
  xarray-dataclass                      3.0.0         pyhd8ed1ab_1                                  conda-forge
  xarray-datatree                       0.0.14        pypi_0                                        pypi
  xarray-spatial                        0.9.1         pypi_0                                        pypi
  xcb-util                              0.4.1         h4f16b4b_2                                    conda-forge
  xcb-util-cursor                       0.1.6         hb03c661_0                                    conda-forge
  xcb-util-image                        0.4.0         hb711507_2                                    conda-forge
  xcb-util-keysyms                      0.4.1         hb711507_0                                    conda-forge
  xcb-util-renderutil                   0.3.10        hb711507_0                                    conda-forge
  xcb-util-wm                           0.4.2         hb711507_0                                    conda-forge
  xerces-c                              3.3.0         hd9031aa_1                                    conda-forge
  xgboost                               3.1.2         rapidsai_pyh3432f66_1                         rapidsai
  xkeyboard-config                      2.47          hb03c661_0                                    conda-forge
  xlrd                                  2.0.2         pyhd8ed1ab_0                                  conda-forge
  xlsxwriter                            3.2.9         pyhd8ed1ab_0                                  conda-forge
  xmltodict                             1.0.4         pyhcf101f3_0                                  conda-forge
  xorg-libice                           1.1.2         hb9d3cd8_0                                    conda-forge
  xorg-libsm                            1.2.6         he73a12e_0                                    conda-forge
  xorg-libx11                           1.8.13        he1eb515_0                                    conda-forge
  xorg-libxau                           1.0.12        hb03c661_1                                    conda-forge
  xorg-libxcomposite                    0.4.7         hb03c661_0                                    conda-forge
  xorg-libxcursor                       1.2.3         hb9d3cd8_0                                    conda-forge
  xorg-libxdamage                       1.1.6         hb9d3cd8_0                                    conda-forge
  xorg-libxdmcp                         1.1.5         hb03c661_1                                    conda-forge
  xorg-libxext                          1.3.7         hb03c661_0                                    conda-forge
  xorg-libxfixes                        6.0.2         hb03c661_0                                    conda-forge
  xorg-libxi                            1.8.2         hb9d3cd8_0                                    conda-forge
  xorg-libxrandr                        1.5.5         hb03c661_0                                    conda-forge
  xorg-libxrender                       0.9.12        hb9d3cd8_0                                    conda-forge
  xorg-libxscrnsaver                    1.2.4         hb9d3cd8_0                                    conda-forge
  xorg-libxshmfence                     1.3.3         hb9d3cd8_0                                    conda-forge
  xorg-libxt                            1.3.1         hb9d3cd8_0                                    conda-forge
  xorg-libxtst                          1.2.5         hb9d3cd8_3                                    conda-forge
  xorg-libxxf86vm                       1.1.7         hb03c661_0                                    conda-forge
  xorg-xextproto                        7.3.0         hb9d3cd8_1004                                 conda-forge
  xsdata                                26.2          pypi_0                                        pypi
  xyzservices                           2025.11.0     pyhd8ed1ab_0                                  conda-forge
  yaml                                  0.2.5         h280c20c_3                                    conda-forge
  yaml-cpp                              0.8.0         h3f2d84a_0                                    conda-forge
  yarl                                  1.23.0        py313h3dea7bd_0                               conda-forge
  yq                                    3.4.3         pyhe01879c_2                                  conda-forge
  zarr                                  3.1.5         pyhcf101f3_0                                  conda-forge
  zeromq                                4.3.5         h387f397_9                                    conda-forge
  zfp                                   1.0.1         h909a3a2_5                                    conda-forge
  zict                                  3.0.0         pyhd8ed1ab_1                                  conda-forge
  zipp                                  3.23.0        pyhcf101f3_1                                  conda-forge
  zlib                                  1.3.1         hb9d3cd8_2                                    conda-forge
  zlib-ng                               2.3.3         hceb46e0_1                                    conda-forge
  zstandard                             0.25.0        py313h54dd161_1                               conda-forge
  zstd                                  1.5.7         hb78ec9c_6                                    conda-forge
```

## Apt Packages

`apt list --installed`:

```text
WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

Listing...
adduser/now 3.137ubuntu1 all [installed,local]
apt/now 2.8.3 amd64 [installed,local]
base-files/now 13ubuntu10.4 amd64 [installed,local]
base-passwd/now 3.6.3build1 amd64 [installed,local]
bash/now 5.2.21-2ubuntu4 amd64 [installed,local]
binutils-common/now 2.42-4ubuntu2.8 amd64 [installed,local]
binutils-x86-64-linux-gnu/now 2.42-4ubuntu2.8 amd64 [installed,local]
binutils/now 2.42-4ubuntu2.8 amd64 [installed,local]
bsdutils/now 1:2.39.3-9ubuntu6.4 amd64 [installed,local]
build-essential/now 12.10ubuntu1 amd64 [installed,local]
bzip2/now 1.0.8-5.1build0.1 amd64 [installed,local]
ca-certificates/now 20240203 all [installed,local]
cm-super-minimal/now 0.3.4-17 all [installed,local]
cm-super/now 0.3.4-17 all [installed,local]
coreutils/now 9.4-3ubuntu6.1 amd64 [installed,local]
cpp-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
cpp-13/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
cpp-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
cpp/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
curl/now 8.5.0-2ubuntu10.7 amd64 [installed,local]
dash/now 0.5.12-6ubuntu5 amd64 [installed,local]
debconf/now 1.5.86ubuntu1 all [installed,local]
debianutils/now 5.17build1 amd64 [installed,local]
diffutils/now 1:3.10-1build1 amd64 [installed,local]
dpkg-dev/now 1.22.6ubuntu6.5 all [installed,local]
dpkg/now 1.22.6ubuntu6.5 amd64 [installed,local]
dvipng/now 1.15-1.1 amd64 [installed,local]
e2fsprogs/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
ffmpeg/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
findutils/now 4.9.0-5build1 amd64 [installed,local]
fontconfig-config/now 2.15.0-1.1ubuntu2 amd64 [installed,local]
fontconfig/now 2.15.0-1.1ubuntu2 amd64 [installed,local]
fonts-dejavu-core/now 2.37-8 all [installed,local]
fonts-dejavu-extra/now 2.37-8 all [installed,local]
fonts-dejavu-mono/now 2.37-8 all [installed,local]
fonts-dejavu/now 2.37-8 all [installed,local]
fonts-liberation/now 1:2.1.5-3 all [installed,local]
fonts-lmodern/now 2.005-1 all [installed,local]
fonts-urw-base35/now 20200910-8 all [installed,local]
g++-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
g++-13/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
g++-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
g++/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gcc-13-base/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gcc-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gcc-13/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gcc-14-base/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
gcc-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gcc/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gfortran-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gfortran-13/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gfortran-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gfortran/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
ghostscript/now 10.02.1~dfsg1-0ubuntu7.8 amd64 [installed,local]
git-lfs/now 3.4.1-1ubuntu0.3 amd64 [installed,local]
git-man/now 1:2.43.0-1ubuntu7.3 all [installed,local]
git/now 1:2.43.0-1ubuntu7.3 amd64 [installed,local]
gpgv/now 2.4.4-2ubuntu17.4 amd64 [installed,local]
grep/now 3.11-4build1 amd64 [installed,local]
gzip/now 1.12-1ubuntu3.1 amd64 [installed,local]
hostname/now 3.23+nmu2ubuntu2 amd64 [installed,local]
init-system-helpers/now 1.66ubuntu1 all [installed,local]
less/now 590-2ubuntu2.1 amd64 [installed,local]
libacl1/now 2.3.2-1build1.1 amd64 [installed,local]
libaom3/now 3.8.2-2ubuntu0.1 amd64 [installed,local]
libapache-pom-java/now 29-2 all [installed,local]
libapparmor1/now 4.0.1really4.0.1-0ubuntu0.24.04.5 amd64 [installed,local]
libapt-pkg6.0t64/now 2.8.3 amd64 [installed,local]
libasan8/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libasound2-data/now 1.2.11-1ubuntu0.2 all [installed,local]
libasound2t64/now 1.2.11-1ubuntu0.2 amd64 [installed,local]
libass9/now 1:0.17.1-2build1 amd64 [installed,local]
libassuan0/now 2.5.6-1build1 amd64 [installed,local]
libasyncns0/now 0.8-6build4 amd64 [installed,local]
libatomic1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libattr1/now 1:2.5.2-1build1.1 amd64 [installed,local]
libaudit-common/now 1:3.1.2-2.1build1.1 all [installed,local]
libaudit1/now 1:3.1.2-2.1build1.1 amd64 [installed,local]
libavahi-client3/now 0.8-13ubuntu6.1 amd64 [installed,local]
libavahi-common-data/now 0.8-13ubuntu6.1 amd64 [installed,local]
libavahi-common3/now 0.8-13ubuntu6.1 amd64 [installed,local]
libavc1394-0/now 0.5.4-5build3 amd64 [installed,local]
libavcodec60/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavdevice60/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavfilter9/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavformat60/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavutil58/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libbinutils/now 2.42-4ubuntu2.8 amd64 [installed,local]
libblas3/now 3.12.0-3build1.1 amd64 [installed,local]
libblkid1/now 2.39.3-9ubuntu6.4 amd64 [installed,local]
libbluray2/now 1:1.3.4-1build1 amd64 [installed,local]
libbrotli1/now 1.1.0-2build2 amd64 [installed,local]
libbs2b0/now 3.1.0+dfsg-7build1 amd64 [installed,local]
libbsd0/now 0.12.1-1build1.1 amd64 [installed,local]
libbz2-1.0/now 1.0.8-5.1build0.1 amd64 [installed,local]
libc-bin/now 2.39-0ubuntu8.7 amd64 [installed,local]
libc-dev-bin/now 2.39-0ubuntu8.7 amd64 [installed,local]
libc6-dev/now 2.39-0ubuntu8.7 amd64 [installed,local]
libc6/now 2.39-0ubuntu8.7 amd64 [installed,local]
libcaca0/now 0.99.beta20-4ubuntu0.1 amd64 [installed,local]
libcairo-gobject2/now 1.18.0-3build1 amd64 [installed,local]
libcairo2/now 1.18.0-3build1 amd64 [installed,local]
libcap-ng0/now 0.8.4-2build2 amd64 [installed,local]
libcap2/now 1:2.66-5ubuntu2.2 amd64 [installed,local]
libcbor0.10/now 0.10.2-1.2ubuntu2 amd64 [installed,local]
libcc1-0/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libcdio-cdda2t64/now 10.2+2.0.1-1.1build2 amd64 [installed,local]
libcdio-paranoia2t64/now 10.2+2.0.1-1.1build2 amd64 [installed,local]
libcdio19t64/now 2.1.0-4.1ubuntu1.2 amd64 [installed,local]
libchromaprint1/now 1.5.1-5 amd64 [installed,local]
libcjson1/now 1.7.17-1 amd64 [installed,local]
libcodec2-1.2/now 1.2.0-2build1 amd64 [installed,local]
libcom-err2/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
libcommons-logging-java/now 1.3.0-1ubuntu1 all [installed,local]
libcommons-parent-java/now 56-1 all [installed,local]
libcrypt-dev/now 1:4.4.36-4build1 amd64 [installed,local]
libcrypt1/now 1:4.4.36-4build1 amd64 [installed,local]
libctf-nobfd0/now 2.42-4ubuntu2.8 amd64 [installed,local]
libctf0/now 2.42-4ubuntu2.8 amd64 [installed,local]
libcups2t64/now 2.4.7-1.2ubuntu7.9 amd64 [installed,local]
libcurl3t64-gnutls/now 8.5.0-2ubuntu10.7 amd64 [installed,local]
libcurl4t64/now 8.5.0-2ubuntu10.7 amd64 [installed,local]
libdatrie1/now 0.2.13-3build1 amd64 [installed,local]
libdav1d7/now 1.4.1-1build1 amd64 [installed,local]
libdb5.3t64/now 5.3.28+dfsg2-7 amd64 [installed,local]
libdbus-1-3/now 1.14.10-4ubuntu4.1 amd64 [installed,local]
libdc1394-25/now 2.2.6-4build1 amd64 [installed,local]
libde265-0/now 1.0.15-1build3 amd64 [installed,local]
libdebconfclient0/now 0.271ubuntu3 amd64 [installed,local]
libdecor-0-0/now 0.2.2-1build2 amd64 [installed,local]
libdeflate0/now 1.19-1build1.1 amd64 [installed,local]
libdpkg-perl/now 1.22.6ubuntu6.5 all [installed,local]
libdrm-amdgpu1/now 2.4.125-1ubuntu0.1~24.04.1 amd64 [installed,local]
libdrm-common/now 2.4.125-1ubuntu0.1~24.04.1 all [installed,local]
libdrm-intel1/now 2.4.125-1ubuntu0.1~24.04.1 amd64 [installed,local]
libdrm2/now 2.4.125-1ubuntu0.1~24.04.1 amd64 [installed,local]
libedit2/now 3.1-20230828-1build1 amd64 [installed,local]
libelf1t64/now 0.190-1.1ubuntu0.1 amd64 [installed,local]
liberror-perl/now 0.17029-2 all [installed,local]
libexpat1/now 2.6.1-2ubuntu0.4 amd64 [installed,local]
libext2fs2t64/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
libffi8/now 3.4.6-1build1 amd64 [installed,local]
libfftw3-double3/now 3.3.10-1ubuntu3 amd64 [installed,local]
libfido2-1/now 1.14.0-1build3 amd64 [installed,local]
libflac12t64/now 1.4.3+ds-2.1ubuntu2 amd64 [installed,local]
libflite1/now 2.2-6build3 amd64 [installed,local]
libfontbox-java/now 1:1.8.16-5 all [installed,local]
libfontconfig1/now 2.15.0-1.1ubuntu2 amd64 [installed,local]
libfontenc1/now 1:1.1.8-1build1 amd64 [installed,local]
libfreetype6/now 2.13.2+dfsg-1build3 amd64 [installed,local]
libfribidi0/now 1.0.13-3build1 amd64 [installed,local]
libgbm1/now 25.2.8-0ubuntu0.24.04.1 amd64 [installed,local]
libgcc-13-dev/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
libgcc-s1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libgcrypt20/now 1.10.3-2build1 amd64 [installed,local]
libgd3/now 2.3.3-9ubuntu5 amd64 [installed,local]
libgdbm-compat4t64/now 1.23-5.1build1 amd64 [installed,local]
libgdbm6t64/now 1.23-5.1build1 amd64 [installed,local]
libgdk-pixbuf-2.0-0/now 2.42.10+dfsg-3ubuntu3.2 amd64 [installed,local]
libgdk-pixbuf2.0-common/now 2.42.10+dfsg-3ubuntu3.2 all [installed,local]
libgfortran-13-dev/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
libgfortran5/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libgl1-mesa-dri/now 25.2.8-0ubuntu0.24.04.1 amd64 [installed,local]
libgl1/now 1.7.0-1build1 amd64 [installed,local]
libglib2.0-0t64/now 2.80.0-6ubuntu3.8 amd64 [installed,local]
libglvnd0/now 1.7.0-1build1 amd64 [installed,local]
libglx-mesa0/now 25.2.8-0ubuntu0.24.04.1 amd64 [installed,local]
libglx0/now 1.7.0-1build1 amd64 [installed,local]
libgme0/now 0.6.3-7build1 amd64 [installed,local]
libgmp10/now 2:6.3.0+dfsg-2ubuntu6.1 amd64 [installed,local]
libgnutls30t64/now 3.8.3-1.1ubuntu3.5 amd64 [installed,local]
libgomp1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libgpg-error0/now 1.47-3build2.1 amd64 [installed,local]
libgprofng0/now 2.42-4ubuntu2.8 amd64 [installed,local]
libgraphite2-3/now 1.3.14-2build1 amd64 [installed,local]
libgs-common/now 10.02.1~dfsg1-0ubuntu7.8 all [installed,local]
libgs10-common/now 10.02.1~dfsg1-0ubuntu7.8 all [installed,local]
libgs10/now 10.02.1~dfsg1-0ubuntu7.8 amd64 [installed,local]
libgsm1/now 1.0.22-1build1 amd64 [installed,local]
libgssapi-krb5-2/now 1.20.1-6ubuntu2.6 amd64 [installed,local]
libharfbuzz0b/now 8.3.0-2build2 amd64 [installed,local]
libheif-plugin-aomdec/now 1.17.6-1ubuntu4.2 amd64 [installed,local]
libheif-plugin-libde265/now 1.17.6-1ubuntu4.2 amd64 [installed,local]
libheif1/now 1.17.6-1ubuntu4.2 amd64 [installed,local]
libhogweed6t64/now 3.9.1-2.2build1.1 amd64 [installed,local]
libhwasan0/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libhwy1t64/now 1.0.7-8.1build1 amd64 [installed,local]
libice6/now 2:1.0.10-1build3 amd64 [installed,local]
libicu74/now 74.2-1ubuntu3.1 amd64 [installed,local]
libidn12/now 1.42-1build1 amd64 [installed,local]
libidn2-0/now 2.3.7-2build1.1 amd64 [installed,local]
libiec61883-0/now 1.2.0-6build1 amd64 [installed,local]
libijs-0.35/now 0.35-15.1build1 amd64 [installed,local]
libisl23/now 0.26-3build1.1 amd64 [installed,local]
libitm1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libjack-jackd2-0/now 1.9.21~dfsg-3ubuntu3 amd64 [installed,local]
libjansson4/now 2.14-2build2 amd64 [installed,local]
libjbig0/now 2.1-6.1ubuntu2 amd64 [installed,local]
libjbig2dec0/now 0.20-1build3 amd64 [installed,local]
libjpeg-turbo8/now 2.1.5-2ubuntu2 amd64 [installed,local]
libjpeg8/now 8c-2ubuntu11 amd64 [installed,local]
libjxl0.7/now 0.7.0-10.2ubuntu6.1 amd64 [installed,local]
libk5crypto3/now 1.20.1-6ubuntu2.6 amd64 [installed,local]
libkeyutils1/now 1.6.3-3build1 amd64 [installed,local]
libkpathsea6/now 2023.20230311.66589-9build3 amd64 [installed,local]
libkrb5-3/now 1.20.1-6ubuntu2.6 amd64 [installed,local]
libkrb5support0/now 1.20.1-6ubuntu2.6 amd64 [installed,local]
liblapack3/now 3.12.0-3build1.1 amd64 [installed,local]
liblcms2-2/now 2.14-2build1 amd64 [installed,local]
libldap2/now 2.6.10+dfsg-0ubuntu0.24.04.1 amd64 [installed,local]
liblerc4/now 4.0.0+ds-4ubuntu2 amd64 [installed,local]
liblilv-0-0/now 0.24.22-1build1 amd64 [installed,local]
libllvm20/now 1:20.1.2-0ubuntu1~24.04.2 amd64 [installed,local]
liblsan0/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
liblua5.4-0/now 5.4.6-3build2 amd64 [installed,local]
liblz4-1/now 1.9.4-1build1.1 amd64 [installed,local]
liblzma5/now 5.6.1+really5.4.5-1ubuntu0.2 amd64 [installed,local]
libmbedcrypto7t64/now 2.28.8-1 amd64 [installed,local]
libmd0/now 1.1.0-2build1.1 amd64 [installed,local]
libmount1/now 2.39.3-9ubuntu6.4 amd64 [installed,local]
libmp3lame0/now 3.100-6build1 amd64 [installed,local]
libmpc3/now 1.3.1-1build1.1 amd64 [installed,local]
libmpfr6/now 4.2.1-1build1.1 amd64 [installed,local]
libmpg123-0t64/now 1.32.5-1ubuntu1.1 amd64 [installed,local]
libmysofa1/now 1.3.2+dfsg-2ubuntu2 amd64 [installed,local]
libncursesw6/now 6.4+20240113-1ubuntu2 amd64 [installed,local]
libnettle8t64/now 3.9.1-2.2build1.1 amd64 [installed,local]
libnghttp2-14/now 1.59.0-1ubuntu0.2 amd64 [installed,local]
libnorm1t64/now 1.5.9+dfsg-3.1build1 amd64 [installed,local]
libnpth0t64/now 1.6-3.1build1 amd64 [installed,local]
libnuma1/now 2.0.18-1ubuntu0.24.04.1 amd64 [installed,local]
libogg0/now 1.3.5-3build1 amd64 [installed,local]
libopenal-data/now 1:1.23.1-4build1 all [installed,local]
libopenal1/now 1:1.23.1-4build1 amd64 [installed,local]
libopenjp2-7/now 2.5.0-2ubuntu0.4 amd64 [installed,local]
libopenmpt0t64/now 0.7.3-1.1build3 amd64 [installed,local]
libopus0/now 1.4-1build1 amd64 [installed,local]
libp11-kit0/now 0.25.3-4ubuntu2.1 amd64 [installed,local]
libpam-modules-bin/now 1.5.3-5ubuntu5.5 amd64 [installed,local]
libpam-modules/now 1.5.3-5ubuntu5.5 amd64 [installed,local]
libpam-runtime/now 1.5.3-5ubuntu5.5 all [installed,local]
libpam0g/now 1.5.3-5ubuntu5.5 amd64 [installed,local]
libpango-1.0-0/now 1.52.1+ds-1build1 amd64 [installed,local]
libpangocairo-1.0-0/now 1.52.1+ds-1build1 amd64 [installed,local]
libpangoft2-1.0-0/now 1.52.1+ds-1build1 amd64 [installed,local]
libpaper-utils/now 1.1.29build1 amd64 [installed,local]
libpaper1/now 1.1.29build1 amd64 [installed,local]
libpciaccess0/now 0.17-3ubuntu0.24.04.2 amd64 [installed,local]
libpcre2-8-0/now 10.42-4ubuntu2.1 amd64 [installed,local]
libpdfbox-java/now 1:1.8.16-5 all [installed,local]
libperl5.38t64/now 5.38.2-3.2ubuntu0.2 amd64 [installed,local]
libpgm-5.3-0t64/now 5.3.128~dfsg-2.1build1 amd64 [installed,local]
libpixman-1-0/now 0.42.2-1build1 amd64 [installed,local]
libplacebo338/now 6.338.2-2build1 amd64 [installed,local]
libpng16-16t64/now 1.6.43-5ubuntu0.5 amd64 [installed,local]
libpocketsphinx3/now 0.8.0+real5prealpha+1-15ubuntu5 amd64 [installed,local]
libpostproc57/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libpotrace0/now 1.16-2build1 amd64 [installed,local]
libproc2-0/now 2:4.0.4-4ubuntu3.2 amd64 [installed,local]
libpsl5t64/now 0.21.2-1.1build1 amd64 [installed,local]
libptexenc1/now 2023.20230311.66589-9build3 amd64 [installed,local]
libpulse0/now 1:16.1+dfsg1-2ubuntu10.1 amd64 [installed,local]
libpython3-stdlib/now 3.12.3-0ubuntu2.1 amd64 [installed,local]
libpython3.12-minimal/now 3.12.3-1ubuntu0.12 amd64 [installed,local]
libpython3.12-stdlib/now 3.12.3-1ubuntu0.12 amd64 [installed,local]
libquadmath0/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
librabbitmq4/now 0.11.0-1build2 amd64 [installed,local]
librav1e0/now 0.7.1-2 amd64 [installed,local]
libraw1394-11/now 2.1.2-2build3 amd64 [installed,local]
libreadline8t64/now 8.2-4build1 amd64 [installed,local]
librist4/now 0.2.10+dfsg-2 amd64 [installed,local]
librsvg2-2/now 2.58.0+dfsg-1build1 amd64 [installed,local]
librtmp1/now 2.4+20151223.gitfa8646d.1-2build7 amd64 [installed,local]
librubberband2/now 3.3.0+dfsg-2build1 amd64 [installed,local]
libsamplerate0/now 0.2.2-4build1 amd64 [installed,local]
libsasl2-2/now 2.1.28+dfsg1-5ubuntu3.1 amd64 [installed,local]
libsasl2-modules-db/now 2.1.28+dfsg1-5ubuntu3.1 amd64 [installed,local]
libsdl2-2.0-0/now 2.30.0+dfsg-1ubuntu3.1 amd64 [installed,local]
libseccomp2/now 2.5.5-1ubuntu3.1 amd64 [installed,local]
libselinux1/now 3.5-2ubuntu2.1 amd64 [installed,local]
libsemanage-common/now 3.5-1build5 all [installed,local]
libsemanage2/now 3.5-1build5 amd64 [installed,local]
libsensors-config/now 1:3.6.0-9build1 all [installed,local]
libsensors5/now 1:3.6.0-9build1 amd64 [installed,local]
libsepol2/now 3.5-2build1 amd64 [installed,local]
libserd-0-0/now 0.32.2-1 amd64 [installed,local]
libsframe1/now 2.42-4ubuntu2.8 amd64 [installed,local]
libsharpyuv0/now 1.3.2-0.4build3 amd64 [installed,local]
libshine3/now 3.1.1-2build1 amd64 [installed,local]
libslang2/now 2.3.3-3build2 amd64 [installed,local]
libsm6/now 2:1.2.3-1build3 amd64 [installed,local]
libsmartcols1/now 2.39.3-9ubuntu6.4 amd64 [installed,local]
libsnappy1v5/now 1.1.10-1build1 amd64 [installed,local]
libsndfile1/now 1.2.2-1ubuntu5.24.04.1 amd64 [installed,local]
libsndio7.0/now 1.9.0-0.3build3 amd64 [installed,local]
libsodium23/now 1.0.18-1ubuntu0.24.04.1 amd64 [installed,local]
libsord-0-0/now 0.16.16-2build1 amd64 [installed,local]
libsoxr0/now 0.1.3-4build3 amd64 [installed,local]
libspeex1/now 1.2.1-2ubuntu2.24.04.1 amd64 [installed,local]
libsphinxbase3t64/now 0.8+5prealpha+1-17build2 amd64 [installed,local]
libsqlite3-0/now 3.45.1-1ubuntu2.5 amd64 [installed,local]
libsratom-0-0/now 0.6.16-1build1 amd64 [installed,local]
libsrt1.5-gnutls/now 1.5.3-1build2 amd64 [installed,local]
libss2/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
libssh-4/now 0.10.6-2ubuntu0.3 amd64 [installed,local]
libssh-gcrypt-4/now 0.10.6-2ubuntu0.3 amd64 [installed,local]
libssl3t64/now 3.0.13-0ubuntu3.7 amd64 [installed,local]
libstdc++-13-dev/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
libstdc++6/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libsvtav1enc1d1/now 1.7.0+dfsg-2build1 amd64 [installed,local]
libswresample4/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libswscale7/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libsynctex2/now 2023.20230311.66589-9build3 amd64 [installed,local]
libsystemd0/now 255.4-1ubuntu8.12 amd64 [installed,local]
libtasn1-6/now 4.19.0-3ubuntu0.24.04.2 amd64 [installed,local]
libteckit0/now 2.5.12+ds1-1 amd64 [installed,local]
libtexlua53-5/now 2023.20230311.66589-9build3 amd64 [installed,local]
libthai-data/now 0.1.29-2build1 all [installed,local]
libthai0/now 0.1.29-2build1 amd64 [installed,local]
libtheora0/now 1.1.1+dfsg.1-16.1build3 amd64 [installed,local]
libtiff6/now 4.5.1+git230720-4ubuntu2.4 amd64 [installed,local]
libtinfo6/now 6.4+20240113-1ubuntu2 amd64 [installed,local]
libtsan2/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libtwolame0/now 0.4.0-2build3 amd64 [installed,local]
libubsan1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libudev1/now 255.4-1ubuntu8.12 amd64 [installed,local]
libudfread0/now 1.1.2-1build1 amd64 [installed,local]
libunibreak5/now 5.1-2build1 amd64 [installed,local]
libunistring5/now 1.1-2build1.1 amd64 [installed,local]
libusb-1.0-0/now 2:1.0.27-1 amd64 [installed,local]
libuuid1/now 2.39.3-9ubuntu6.4 amd64 [installed,local]
libva-drm2/now 2.20.0-2ubuntu0.1 amd64 [installed,local]
libva-x11-2/now 2.20.0-2ubuntu0.1 amd64 [installed,local]
libva2/now 2.20.0-2ubuntu0.1 amd64 [installed,local]
libvdpau1/now 1.5-2build1 amd64 [installed,local]
libvidstab1.1/now 1.1.0-2build1 amd64 [installed,local]
libvorbis0a/now 1.3.7-1build3 amd64 [installed,local]
libvorbisenc2/now 1.3.7-1build3 amd64 [installed,local]
libvorbisfile3/now 1.3.7-1build3 amd64 [installed,local]
libvpl2/now 2023.3.0-1build1 amd64 [installed,local]
libvpx9/now 1.14.0-1ubuntu2.3 amd64 [installed,local]
libvulkan1/now 1.3.275.0-1build1 amd64 [installed,local]
libwayland-client0/now 1.22.0-2.1build1 amd64 [installed,local]
libwayland-cursor0/now 1.22.0-2.1build1 amd64 [installed,local]
libwayland-egl1/now 1.22.0-2.1build1 amd64 [installed,local]
libwebp7/now 1.3.2-0.4build3 amd64 [installed,local]
libwebpmux3/now 1.3.2-0.4build3 amd64 [installed,local]
libx11-6/now 2:1.8.7-1build1 amd64 [installed,local]
libx11-data/now 2:1.8.7-1build1 all [installed,local]
libx11-xcb1/now 2:1.8.7-1build1 amd64 [installed,local]
libx264-164/now 2:0.164.3108+git31e19f9-1 amd64 [installed,local]
libx265-199/now 3.5-2build1 amd64 [installed,local]
libxau6/now 1:1.0.9-1build6 amd64 [installed,local]
libxaw7/now 2:1.0.14-1build2 amd64 [installed,local]
libxcb-dri3-0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-glx0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-present0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-randr0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-render0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-shape0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-shm0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-sync1/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-xfixes0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb1/now 1.15-1ubuntu2 amd64 [installed,local]
libxcursor1/now 1:1.2.1-1build1 amd64 [installed,local]
libxdmcp6/now 1:1.1.3-0ubuntu6 amd64 [installed,local]
libxext6/now 2:1.3.4-1build2 amd64 [installed,local]
libxfixes3/now 1:6.0.0-2build1 amd64 [installed,local]
libxi6/now 2:1.8.1-1build1 amd64 [installed,local]
libxkbcommon0/now 1.6.0-1build1 amd64 [installed,local]
libxml2/now 2.9.14+dfsg-1.3ubuntu3.7 amd64 [installed,local]
libxmu6/now 2:1.1.3-3build2 amd64 [installed,local]
libxpm4/now 1:3.5.17-1build2 amd64 [installed,local]
libxrandr2/now 2:1.5.2-2build1 amd64 [installed,local]
libxrender1/now 1:0.9.10-1.1build1 amd64 [installed,local]
libxshmfence1/now 1.3-1build5 amd64 [installed,local]
libxss1/now 1:1.2.3-1build3 amd64 [installed,local]
libxt6t64/now 1:1.2.1-1.2build1 amd64 [installed,local]
libxv1/now 2:1.0.11-1.1build1 amd64 [installed,local]
libxvidcore4/now 2:1.3.7-1build1 amd64 [installed,local]
libxxf86vm1/now 1:1.1.4-1build4 amd64 [installed,local]
libxxhash0/now 0.8.2-2build1 amd64 [installed,local]
libyaml-0-2/now 0.2.5-1build1 amd64 [installed,local]
libzimg2/now 3.0.5+ds1-1build1 amd64 [installed,local]
libzix-0-0/now 0.4.2-2build1 amd64 [installed,local]
libzmq5/now 4.3.5-1build2 amd64 [installed,local]
libzstd1/now 1.5.5+dfsg2-2build1.1 amd64 [installed,local]
libzvbi-common/now 0.2.42-2 all [installed,local]
libzvbi0t64/now 0.2.42-2 amd64 [installed,local]
libzzip-0-13t64/now 0.13.72+dfsg.1-1.2build1 amd64 [installed,local]
linux-libc-dev/now 6.8.0-101.101 amd64 [installed,local]
locales/now 2.39-0ubuntu8.7 all [installed,local]
login/now 1:4.13+dfsg1-4ubuntu3.2 amd64 [installed,local]
logsave/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
lto-disabled-list/now 47 all [installed,local]
make/now 4.3-4.1build2 amd64 [installed,local]
mawk/now 1.3.4.20240123-1build1 amd64 [installed,local]
media-types/now 10.1.0 all [installed,local]
mesa-libgallium/now 25.2.8-0ubuntu0.24.04.1 amd64 [installed,local]
mount/now 2.39.3-9ubuntu6.4 amd64 [installed,local]
nano-tiny/now 7.2-2ubuntu0.1 amd64 [installed,local]
ncurses-base/now 6.4+20240113-1ubuntu2 all [installed,local]
ncurses-bin/now 6.4+20240113-1ubuntu2 amd64 [installed,local]
netbase/now 6.4 all [installed,local]
ocl-icd-libopencl1/now 2.3.2-1build1 amd64 [installed,local]
openssh-client/now 1:9.6p1-3ubuntu13.14 amd64 [installed,local]
openssl/now 3.0.13-0ubuntu3.7 amd64 [installed,local]
pandoc-data/now 3.1.3-1 all [installed,local]
pandoc/now 3.1.3+ds-2 amd64 [installed,local]
passwd/now 1:4.13+dfsg1-4ubuntu3.2 amd64 [installed,local]
patch/now 2.7.6-7build3 amd64 [installed,local]
perl-base/now 5.38.2-3.2ubuntu0.2 amd64 [installed,local]
perl-modules-5.38/now 5.38.2-3.2ubuntu0.2 all [installed,local]
perl/now 5.38.2-3.2ubuntu0.2 amd64 [installed,local]
pfb2t1c2pfb/now 0.3-11build1 amd64 [installed,local]
poppler-data/now 0.4.12-1 all [installed,local]
preview-latex-style/now 13.2-1 all [installed,local]
procps/now 2:4.0.4-4ubuntu3.2 amd64 [installed,local]
python3-minimal/now 3.12.3-0ubuntu2.1 amd64 [installed,local]
python3.12-minimal/now 3.12.3-1ubuntu0.12 amd64 [installed,local]
python3.12/now 3.12.3-1ubuntu0.12 amd64 [installed,local]
python3/now 3.12.3-0ubuntu2.1 amd64 [installed,local]
readline-common/now 8.2-4build1 all [installed,local]
rpcsvc-proto/now 1.4.2-0ubuntu7 amd64 [installed,local]
run-one/now 1.17-0ubuntu2 all [installed,local]
sed/now 4.9-2build1 amd64 [installed,local]
sensible-utils/now 0.0.22 all [installed,local]
shared-mime-info/now 2.4-4 amd64 [installed,local]
sudo/now 1.9.15p5-3ubuntu5.24.04.1 amd64 [installed,local]
sysvinit-utils/now 3.08-6ubuntu3 amd64 [installed,local]
t1utils/now 1.41-4build3 amd64 [installed,local]
tar/now 1.35+dfsg-3build1 amd64 [installed,local]
teckit/now 2.5.12+ds1-1 amd64 [installed,local]
tex-common/now 6.18 all [installed,local]
texlive-base/now 2023.20240207-1 all [installed,local]
texlive-binaries/now 2023.20230311.66589-9build3 amd64 [installed,local]
texlive-fonts-recommended/now 2023.20240207-1 all [installed,local]
texlive-latex-base/now 2023.20240207-1 all [installed,local]
texlive-latex-extra/now 2023.20240207-1 all [installed,local]
texlive-latex-recommended/now 2023.20240207-1 all [installed,local]
texlive-pictures/now 2023.20240207-1 all [installed,local]
texlive-plain-generic/now 2023.20240207-1 all [installed,local]
texlive-xetex/now 2023.20240207-1 all [installed,local]
tini/now 0.19.0-1 amd64 [installed,local]
tipa/now 2:1.3-21 all [installed,local]
tzdata/now 2025b-0ubuntu0.24.04.1 all [installed,local]
ubuntu-keyring/now 2023.11.28.1 all [installed,local]
ucf/now 3.0043+nmu1 all [installed,local]
unminimize/now 0.2.1 amd64 [installed,local]
unzip/now 6.0-28ubuntu4.1 amd64 [installed,local]
util-linux/now 2.39.3-9ubuntu6.4 amd64 [installed,local]
vim-common/now 2:9.1.0016-1ubuntu7.9 all [installed,local]
vim-tiny/now 2:9.1.0016-1ubuntu7.9 amd64 [installed,local]
wget/now 1.21.4-1ubuntu4.1 amd64 [installed,local]
x11-common/now 1:7.7+23ubuntu3 all [installed,local]
xclip/now 0.13-3 amd64 [installed,local]
xdg-utils/now 1.1.3-4.1ubuntu3 all [installed,local]
xfonts-encodings/now 1:1.0.5-0ubuntu2 all [installed,local]
xfonts-utils/now 1:7.7+6build3 amd64 [installed,local]
xkb-data/now 2.41-2ubuntu1.1 all [installed,local]
xz-utils/now 5.6.1+really5.4.5-1ubuntu0.2 amd64 [installed,local]
zlib1g/now 1:1.3.dfsg-3.1ubuntu2.1 amd64 [installed,local]
```

## R Packages

`R --version`:

```text
R version 4.4.3 (2025-02-28) -- "Trophy Case"
Copyright (C) 2025 The R Foundation for Statistical Computing
Platform: x86_64-conda-linux-gnu

R is free software and comes with ABSOLUTELY NO WARRANTY.
You are welcome to redistribute it under the terms of the
GNU General Public License versions 2 or 3.
For more information about these matters see
https://www.gnu.org/licenses/.
```

`R --silent -e 'installed.packages(.Library)[, c(1,3)]'`:

```text
> installed.packages(.Library)[, c(1,3)]
                     Package                Version
abind                "abind"                "1.4-8"
anndata              "anndata"              "0.7.5.6"
AnnotationDbi        "AnnotationDbi"        "1.68.0"
AnnotationFilter     "AnnotationFilter"     "1.30.0"
ape                  "ape"                  "5.8-1"
aplot                "aplot"                "0.2.9"
arrow                "arrow"                "21.0.0"
askpass              "askpass"              "1.2.1"
assertthat           "assertthat"           "0.2.1"
assorthead           "assorthead"           "1.0.0"
backports            "backports"            "1.5.0"
base                 "base"                 "4.4.3"
base64enc            "base64enc"            "0.1-6"
basilisk             "basilisk"             "1.18.0"
basilisk.utils       "basilisk.utils"       "1.18.0"
batchelor            "batchelor"            "1.22.0"
beachmat             "beachmat"             "2.22.0"
beeswarm             "beeswarm"             "0.4.0"
BH                   "BH"                   "1.87.0-1"
Biobase              "Biobase"              "2.66.0"
BiocFileCache        "BiocFileCache"        "2.14.0"
BiocGenerics         "BiocGenerics"         "0.52.0"
BiocIO               "BiocIO"               "1.16.0"
BiocManager          "BiocManager"          "1.30.27"
BiocNeighbors        "BiocNeighbors"        "2.0.0"
BiocParallel         "BiocParallel"         "1.40.0"
BiocSingular         "BiocSingular"         "1.22.0"
biomaRt              "biomaRt"              "2.62.0"
Biostrings           "Biostrings"           "2.74.0"
biovizBase           "biovizBase"           "1.54.0"
bit                  "bit"                  "4.6.0"
bit64                "bit64"                "4.6.0-1"
bitops               "bitops"               "1.0-9"
blob                 "blob"                 "1.3.0"
bluster              "bluster"              "1.16.0"
boot                 "boot"                 "1.3-32"
brew                 "brew"                 "1.0-10"
brio                 "brio"                 "1.1.5"
broom                "broom"                "1.0.12"
broom.helpers        "broom.helpers"        "1.22.0"
BSgenome             "BSgenome"             "1.74.0"
bslib                "bslib"                "0.10.0"
cachem               "cachem"               "1.1.0"
Cairo                "Cairo"                "1.7-0"
callr                "callr"                "3.7.6"
car                  "car"                  "3.1-5"
carData              "carData"              "3.0-6"
cards                "cards"                "0.7.1"
caret                "caret"                "7.0-1"
caTools              "caTools"              "1.18.3"
CCPlotR              "CCPlotR"              "1.4.0"
cellranger           "cellranger"           "1.1.0"
checkmate            "checkmate"            "2.3.3"
circlize             "circlize"             "0.4.17"
class                "class"                "7.3-23"
cli                  "cli"                  "3.6.5"
clipr                "clipr"                "0.8.0"
clock                "clock"                "0.7.4"
clue                 "clue"                 "0.3-67"
cluster              "cluster"              "2.1.8.2"
clusterProfiler      "clusterProfiler"      "4.14.0"
clustree             "clustree"             "0.5.1"
codetools            "codetools"            "0.2-20"
collections          "collections"          "0.3.11"
colorspace           "colorspace"           "2.1-2"
commonmark           "commonmark"           "2.0.0"
compiler             "compiler"             "4.4.3"
ComplexHeatmap       "ComplexHeatmap"       "2.22.0"
conflicted           "conflicted"           "1.2.0"
conquer              "conquer"              "1.3.3"
corrplot             "corrplot"             "0.95"
cowplot              "cowplot"              "1.2.0"
cpp11                "cpp11"                "0.5.3"
crayon               "crayon"               "1.5.3"
credentials          "credentials"          "2.0.3"
crosstalk            "crosstalk"            "1.2.2"
crul                 "crul"                 "1.6.0"
curl                 "curl"                 "7.0.0"
cyclocomp            "cyclocomp"            "1.1.1"
data.table           "data.table"           "1.17.8"
datasets             "datasets"             "4.4.3"
DBI                  "DBI"                  "1.3.0"
dbplyr               "dbplyr"               "2.5.2"
decoupleR            "decoupleR"            "2.12.0"
DelayedArray         "DelayedArray"         "0.32.0"
DelayedMatrixStats   "DelayedMatrixStats"   "1.28.0"
deldir               "deldir"               "2.0-4"
Deriv                "Deriv"                "4.2.0"
desc                 "desc"                 "1.4.3"
DESeq2               "DESeq2"               "1.46.0"
devtools             "devtools"             "2.4.6"
diagram              "diagram"              "1.6.5"
dials                "dials"                "1.4.2"
DiceDesign           "DiceDesign"           "1.10"
dichromat            "dichromat"            "2.0-0.1"
diffobj              "diffobj"              "0.3.6"
digest               "digest"               "0.6.39"
dir.expiry           "dir.expiry"           "1.14.0"
doBy                 "doBy"                 "4.7.1"
doParallel           "doParallel"           "1.0.17"
DOSE                 "DOSE"                 "4.0.0"
dotCall64            "dotCall64"            "1.2"
downlit              "downlit"              "0.4.5"
dplyr                "dplyr"                "1.2.0"
dqrng                "dqrng"                "0.3.2"
dtplyr               "dtplyr"               "1.3.3"
e1071                "e1071"                "1.7-17"
edgeR                "edgeR"                "4.4.0"
ellipsis             "ellipsis"             "0.3.2"
enrichplot           "enrichplot"           "1.26.1"
ensembldb            "ensembldb"            "2.30.0"
evaluate             "evaluate"             "1.0.5"
fansi                "fansi"                "1.0.7"
farver               "farver"               "2.1.2"
fastcluster          "fastcluster"          "1.3.0"
fastDummies          "fastDummies"          "1.7.5"
fastmap              "fastmap"              "1.2.0"
fastmatch            "fastmatch"            "1.1-8"
feather              "feather"              "0.4.0"
fgsea                "fgsea"                "1.32.2"
filelock             "filelock"             "1.0.3"
fitdistrplus         "fitdistrplus"         "1.2-6"
FNN                  "FNN"                  "1.1.4.1"
fontawesome          "fontawesome"          "0.5.3"
fontBitstreamVera    "fontBitstreamVera"    "0.1.1"
fontLiberation       "fontLiberation"       "0.1.0"
fontquiver           "fontquiver"           "0.2.1"
forcats              "forcats"              "1.0.1"
foreach              "foreach"              "1.5.2"
forecast             "forecast"             "9.0.1"
foreign              "foreign"              "0.8-91"
formatR              "formatR"              "1.14"
Formula              "Formula"              "1.2-5"
fracdiff             "fracdiff"             "1.5-3"
fs                   "fs"                   "1.6.6"
furrr                "furrr"                "0.3.1"
futile.logger        "futile.logger"        "1.4.9"
futile.options       "futile.options"       "1.0.1"
future               "future"               "1.69.0"
future.apply         "future.apply"         "1.20.2"
gargle               "gargle"               "1.6.1"
gbRd                 "gbRd"                 "0.4.12"
gdtools              "gdtools"              "0.5.0"
generics             "generics"             "0.1.4"
GenomeInfoDb         "GenomeInfoDb"         "1.42.0"
GenomeInfoDbData     "GenomeInfoDbData"     "1.2.13"
GenomicAlignments    "GenomicAlignments"    "1.42.0"
GenomicFeatures      "GenomicFeatures"      "1.58.0"
GenomicRanges        "GenomicRanges"        "1.58.0"
gert                 "gert"                 "2.3.1"
GetoptLong           "GetoptLong"           "1.1.0"
gfonts               "gfonts"               "0.2.0"
GGally               "GGally"               "2.4.0"
ggbeeswarm           "ggbeeswarm"           "0.7.3"
ggbump               "ggbump"               "0.1.0"
ggforce              "ggforce"              "0.5.0"
ggfun                "ggfun"                "0.2.0"
ggh4x                "ggh4x"                "0.3.1"
ggiraph              "ggiraph"              "0.9.5"
ggnewscale           "ggnewscale"           "0.5.2"
ggplot2              "ggplot2"              "4.0.2"
ggplotify            "ggplotify"            "0.1.3"
ggpubr               "ggpubr"               "0.6.3"
ggraph               "ggraph"               "2.2.2"
ggrastr              "ggrastr"              "1.0.2"
ggrepel              "ggrepel"              "0.9.6"
ggridges             "ggridges"             "0.5.7"
ggsci                "ggsci"                "4.2.0"
ggsignif             "ggsignif"             "0.6.4"
ggstats              "ggstats"              "0.13.0"
ggtangle             "ggtangle"             "0.1.1"
ggtext               "ggtext"               "0.1.2"
ggthemes             "ggthemes"             "5.2.0"
ggtree               "ggtree"               "3.14.0"
ggupset              "ggupset"              "0.4.1"
ggvenn               "ggvenn"               "0.1.19"
gh                   "gh"                   "1.5.0"
gitcreds             "gitcreds"             "0.1.2"
GlobalOptions        "GlobalOptions"        "0.1.3"
globals              "globals"              "0.19.0"
glue                 "glue"                 "1.8.0"
GO.db                "GO.db"                "3.20.0"
goftest              "goftest"              "1.2-3"
googledrive          "googledrive"          "2.1.2"
googlesheets4        "googlesheets4"        "1.1.2"
GOSemSim             "GOSemSim"             "2.32.0"
gower                "gower"                "1.0.2"
GPfit                "GPfit"                "1.0-9"
gplots               "gplots"               "3.3.0"
graph                "graph"                "1.84.0"
graphics             "graphics"             "4.4.3"
graphlayouts         "graphlayouts"         "1.2.3"
grDevices            "grDevices"            "4.4.3"
grid                 "grid"                 "4.4.3"
gridExtra            "gridExtra"            "2.3"
gridGraphics         "gridGraphics"         "0.5-1"
gridtext             "gridtext"             "0.1.6"
grImport             "grImport"             "0.9-7"
gson                 "gson"                 "0.1.0"
gtable               "gtable"               "0.3.6"
gtools               "gtools"               "3.9.5"
Gviz                 "Gviz"                 "1.50.0"
hardhat              "hardhat"              "1.4.2"
harmony              "harmony"              "1.2.4"
haven                "haven"                "2.5.5"
HDF5Array            "HDF5Array"            "1.34.0"
here                 "here"                 "1.0.2"
hexbin               "hexbin"               "1.28.5"
highr                "highr"                "0.12"
Hmisc                "Hmisc"                "5.2-5"
hms                  "hms"                  "1.1.4"
htmlTable            "htmlTable"            "2.4.3"
htmltools            "htmltools"            "0.5.9"
htmlwidgets          "htmlwidgets"          "1.6.4"
httpcode             "httpcode"             "0.3.0"
httpuv               "httpuv"               "1.6.16"
httr                 "httr"                 "1.4.8"
httr2                "httr2"                "1.2.2"
ica                  "ica"                  "1.0-3"
ids                  "ids"                  "1.0.1"
igraph               "igraph"               "2.1.4"
infer                "infer"                "1.1.0"
ini                  "ini"                  "0.3.1"
InteractionSet       "InteractionSet"       "1.34.0"
interp               "interp"               "1.1-6"
ipred                "ipred"                "0.9-15"
IRanges              "IRanges"              "2.40.0"
IRdisplay            "IRdisplay"            "1.1"
IRkernel             "IRkernel"             "1.3.2"
irlba                "irlba"                "2.3.7"
isoband              "isoband"              "0.3.0"
iterators            "iterators"            "1.0.14"
janitor              "janitor"              "2.2.1"
jpeg                 "jpeg"                 "0.1-11"
jquerylib            "jquerylib"            "0.1.4"
jsonlite             "jsonlite"             "2.0.0"
KEGGREST             "KEGGREST"             "1.46.0"
kernlab              "kernlab"              "0.9-33"
KernSmooth           "KernSmooth"           "2.23-26"
knitr                "knitr"                "1.51"
ks                   "ks"                   "1.15.1"
labeling             "labeling"             "0.4.3"
labelled             "labelled"             "2.16.0"
lambda.r             "lambda.r"             "1.2.4"
languageserver       "languageserver"       "0.3.17"
later                "later"                "1.4.8"
lattice              "lattice"              "0.22-9"
latticeExtra         "latticeExtra"         "0.6-31"
lava                 "lava"                 "1.8.2"
lazyeval             "lazyeval"             "0.2.2"
leidenbase           "leidenbase"           "0.1.36"
lhs                  "lhs"                  "1.2.1"
lifecycle            "lifecycle"            "1.0.5"
limma                "limma"                "3.62.1"
lintr                "lintr"                "3.3.0-1"
listenv              "listenv"              "0.10.1"
litedown             "litedown"             "0.9"
lme4                 "lme4"                 "1.1-38"
lmtest               "lmtest"               "0.9-40"
locfit               "locfit"               "1.5-9.12"
LoomExperiment       "LoomExperiment"       "1.24.0"
lubridate            "lubridate"            "1.9.5"
magrittr             "magrittr"             "2.0.4"
markdown             "markdown"             "2.0"
MASS                 "MASS"                 "7.3-65"
MAST                 "MAST"                 "1.32.0"
Matrix               "Matrix"               "1.7-4"
MatrixGenerics       "MatrixGenerics"       "1.18.0"
MatrixModels         "MatrixModels"         "0.5-4"
matrixStats          "matrixStats"          "1.5.0"
mclust               "mclust"               "6.1.2"
memoise              "memoise"              "2.0.1"
metapod              "metapod"              "1.14.0"
methods              "methods"              "4.4.3"
mgcv                 "mgcv"                 "1.9-4"
microbenchmark       "microbenchmark"       "1.5.0"
mime                 "mime"                 "0.13"
miniUI               "miniUI"               "0.1.2"
minqa                "minqa"                "1.2.8"
misc3d               "misc3d"               "0.9-2"
modeldata            "modeldata"            "1.5.1"
modelenv             "modelenv"             "0.2.0"
ModelMetrics         "ModelMetrics"         "1.2.2.2"
modelr               "modelr"               "0.1.11"
multicool            "multicool"            "1.0.1"
munsell              "munsell"              "0.5.1"
mvtnorm              "mvtnorm"              "1.3-3"
Nebulosa             "Nebulosa"             "1.16.0"
nlme                 "nlme"                 "3.1-168"
nloptr               "nloptr"               "2.2.1"
nnet                 "nnet"                 "7.3-20"
numDeriv             "numDeriv"             "2016.8-1.1"
nycflights13         "nycflights13"         "1.0.2"
openssl              "openssl"              "2.3.5"
openxlsx             "openxlsx"             "4.2.8.1"
org.Hs.eg.db         "org.Hs.eg.db"         "3.20.0"
org.Mm.eg.db         "org.Mm.eg.db"         "3.20.0"
otel                 "otel"                 "0.2.0"
paletteer            "paletteer"            "1.7.0"
parallel             "parallel"             "4.4.3"
parallelDist         "parallelDist"         "0.2.7"
parallelly           "parallelly"           "1.46.1"
parsnip              "parsnip"              "1.4.1"
patchwork            "patchwork"            "1.3.2"
pbapply              "pbapply"              "1.7-4"
pbdZMQ               "pbdZMQ"               "0.3-14"
pbkrtest             "pbkrtest"             "0.5.5"
pheatmap             "pheatmap"             "1.0.13"
pillar               "pillar"               "1.11.1"
pkgbuild             "pkgbuild"             "1.4.8"
pkgconfig            "pkgconfig"            "2.0.3"
pkgdown              "pkgdown"              "2.2.0"
pkgload              "pkgload"              "1.5.0"
plogr                "plogr"                "0.2.0"
plot3D               "plot3D"               "1.4.2"
plotly               "plotly"               "4.12.0"
plyr                 "plyr"                 "1.8.9"
png                  "png"                  "0.1-8"
polyclip             "polyclip"             "1.10-7"
polynom              "polynom"              "1.4-1"
pracma               "pracma"               "2.4.6"
praise               "praise"               "1.0.0"
presto               "presto"               "1.0.0"
prettyunits          "prettyunits"          "1.2.0"
prismatic            "prismatic"            "1.1.2"
pROC                 "pROC"                 "1.19.0.1"
processx             "processx"             "3.8.6"
prodlim              "prodlim"              "2025.04.28"
profvis              "profvis"              "0.4.0"
progress             "progress"             "1.2.3"
progressr            "progressr"            "0.18.0"
promises             "promises"             "1.5.0"
ProtGenerics         "ProtGenerics"         "1.38.0"
proxy                "proxy"                "0.4-29"
ps                   "ps"                   "1.9.1"
purrr                "purrr"                "1.2.1"
quadprog             "quadprog"             "1.5-8"
quantmod             "quantmod"             "0.4.28"
quantreg             "quantreg"             "6.1"
qvalue               "qvalue"               "2.38.0"
R.cache              "R.cache"              "0.17.0"
R.methodsS3          "R.methodsS3"          "1.8.2"
R.oo                 "R.oo"                 "1.27.1"
R.utils              "R.utils"              "2.13.0"
R6                   "R6"                   "2.6.1"
ragg                 "ragg"                 "1.5.1"
randomForest         "randomForest"         "4.7-1.2"
RANN                 "RANN"                 "2.6.2"
rappdirs             "rappdirs"             "0.3.4"
rbibutils            "rbibutils"            "2.4.1"
rcmdcheck            "rcmdcheck"            "1.4.0"
RColorBrewer         "RColorBrewer"         "1.1-3"
Rcpp                 "Rcpp"                 "1.1.1"
RcppAnnoy            "RcppAnnoy"            "0.0.23"
RcppArmadillo        "RcppArmadillo"        "15.2.3-1"
RcppEigen            "RcppEigen"            "0.3.4.0.2"
RcppHNSW             "RcppHNSW"             "0.6.0"
RcppML               "RcppML"               "0.3.7"
RcppParallel         "RcppParallel"         "5.1.11-2"
RcppProgress         "RcppProgress"         "0.4.2"
RcppTOML             "RcppTOML"             "0.2.3"
RCurl                "RCurl"                "1.98-1.17"
Rdpack               "Rdpack"               "2.6.6"
readr                "readr"                "2.2.0"
readxl               "readxl"               "1.4.5"
recipes              "recipes"              "1.3.1"
reformulas           "reformulas"           "0.4.4"
rematch              "rematch"              "2.0.0"
rematch2             "rematch2"             "2.1.2"
remotes              "remotes"              "2.5.0"
repr                 "repr"                 "1.1.7"
reprex               "reprex"               "2.1.1"
reshape2             "reshape2"             "1.4.5"
ResidualMatrix       "ResidualMatrix"       "1.16.0"
restfulr             "restfulr"             "0.0.16"
reticulate           "reticulate"           "1.45.0"
rex                  "rex"                  "1.2.1"
Rgraphviz            "Rgraphviz"            "2.50.0"
rhdf5                "rhdf5"                "2.50.0"
rhdf5filters         "rhdf5filters"         "1.18.0"
Rhdf5lib             "Rhdf5lib"             "1.28.0"
RhpcBLASctl          "RhpcBLASctl"          "0.23-42"
Rhtslib              "Rhtslib"              "3.2.0"
rjson                "rjson"                "0.2.23"
rlang                "rlang"                "1.1.7"
rmarkdown            "rmarkdown"            "2.30"
ROCR                 "ROCR"                 "1.0-12"
RODBC                "RODBC"                "1.3-26.1"
roxygen2             "roxygen2"             "7.3.3"
rpart                "rpart"                "4.1.24"
rprojroot            "rprojroot"            "2.1.1"
rsample              "rsample"              "1.3.2"
Rsamtools            "Rsamtools"            "2.22.0"
RSpectra             "RSpectra"             "0.16-2"
RSQLite              "RSQLite"              "2.4.6"
rstatix              "rstatix"              "0.7.3"
rstudioapi           "rstudioapi"           "0.18.0"
rsvd                 "rsvd"                 "1.0.5"
rtracklayer          "rtracklayer"          "1.66.0"
Rtsne                "Rtsne"                "0.17"
rversions            "rversions"            "3.0.0"
rvest                "rvest"                "1.0.5"
S4Arrays             "S4Arrays"             "1.6.0"
S4Vectors            "S4Vectors"            "0.44.0"
S7                   "S7"                   "0.2.1"
sass                 "sass"                 "0.4.10"
ScaledMatrix         "ScaledMatrix"         "1.14.0"
scales               "scales"               "1.4.0"
scater               "scater"               "1.34.1"
scattermore          "scattermore"          "1.2"
scatterpie           "scatterpie"           "0.2.6"
scran                "scran"                "1.34.0"
sctransform          "sctransform"          "0.4.3"
scuttle              "scuttle"              "1.16.0"
selectr              "selectr"              "0.5-1"
sessioninfo          "sessioninfo"          "1.2.3"
Seurat               "Seurat"               "5.4.0"
SeuratObject         "SeuratObject"         "5.3.0"
sfd                  "sfd"                  "0.1.0"
shadowtext           "shadowtext"           "0.1.6"
shape                "shape"                "1.4.6.1"
shiny                "shiny"                "1.13.0"
SingleCellExperiment "SingleCellExperiment" "1.28.0"
sitmo                "sitmo"                "2.0.2"
slam                 "slam"                 "0.1-55"
slider               "slider"               "0.3.3"
snakecase            "snakecase"            "0.11.1"
snow                 "snow"                 "0.4-4"
sourcetools          "sourcetools"          "0.1.7-1"
sp                   "sp"                   "2.2-1"
spam                 "spam"                 "2.11-3"
SparseArray          "SparseArray"          "1.6.0"
SparseM              "SparseM"              "1.84-2"
sparseMatrixStats    "sparseMatrixStats"    "1.18.0"
sparsevctrs          "sparsevctrs"          "0.3.5"
spatstat.data        "spatstat.data"        "3.1-9"
spatstat.explore     "spatstat.explore"     "3.7-0"
spatstat.geom        "spatstat.geom"        "3.7-0"
spatstat.random      "spatstat.random"      "3.4-4"
spatstat.sparse      "spatstat.sparse"      "3.1-0"
spatstat.univar      "spatstat.univar"      "3.1-6"
spatstat.utils       "spatstat.utils"       "3.2-1"
splines              "splines"              "4.4.3"
SQUAREM              "SQUAREM"              "2021.1"
statmod              "statmod"              "1.5.1"
stats                "stats"                "4.4.3"
stats4               "stats4"               "4.4.3"
strawr               "strawr"               "0.0.92"
stringi              "stringi"              "1.8.7"
stringr              "stringr"              "1.6.0"
styler               "styler"               "1.11.0"
SummarizedExperiment "SummarizedExperiment" "1.36.0"
survival             "survival"             "3.8-6"
svglite              "svglite"              "2.2.2"
sys                  "sys"                  "3.4.3"
systemfonts          "systemfonts"          "1.3.2"
tailor               "tailor"               "0.1.0"
tcltk                "tcltk"                "4.4.3"
tensor               "tensor"               "1.5.1"
testthat             "testthat"             "3.3.2"
textshape            "textshape"            "1.7.5"
textshaping          "textshaping"          "1.0.5"
tibble               "tibble"               "3.3.1"
tidygraph            "tidygraph"            "1.3.0"
tidymodels           "tidymodels"           "1.4.1"
tidyr                "tidyr"                "1.3.2"
tidyselect           "tidyselect"           "1.2.1"
tidytree             "tidytree"             "0.4.7"
tidyverse            "tidyverse"            "2.0.0"
timechange           "timechange"           "0.4.0"
timeDate             "timeDate"             "4052.112"
tinytex              "tinytex"              "0.58"
tools                "tools"                "4.4.3"
topGO                "topGO"                "2.58.0"
trackViewer          "trackViewer"          "1.42.0"
treeio               "treeio"               "1.30.0"
triebeard            "triebeard"            "0.4.1"
tseries              "tseries"              "0.10-60"
TTR                  "TTR"                  "0.24.4"
tune                 "tune"                 "2.0.1"
tweenr               "tweenr"               "2.0.3"
txdbmaker            "txdbmaker"            "1.2.0"
tzdb                 "tzdb"                 "0.5.0"
UCSC.utils           "UCSC.utils"           "1.2.0"
urca                 "urca"                 "1.3-4"
urlchecker           "urlchecker"           "1.0.1"
urltools             "urltools"             "1.7.3.1"
usethis              "usethis"              "3.2.1"
utf8                 "utf8"                 "1.2.6"
utils                "utils"                "4.4.3"
uuid                 "uuid"                 "1.2-2"
uwot                 "uwot"                 "0.2.4"
VariantAnnotation    "VariantAnnotation"    "1.52.0"
vctrs                "vctrs"                "0.7.1"
vipor                "vipor"                "0.4.7"
viridis              "viridis"              "0.6.5"
viridisLite          "viridisLite"          "0.4.3"
vroom                "vroom"                "1.6.7"
waldo                "waldo"                "0.6.2"
warp                 "warp"                 "0.2.3"
wesanderson          "wesanderson"          "0.3.7"
whisker              "whisker"              "0.4.1"
withr                "withr"                "3.0.2"
workflows            "workflows"            "1.3.0"
workflowsets         "workflowsets"         "1.1.1"
writexl              "writexl"              "1.5.4"
xfun                 "xfun"                 "0.56"
XML                  "XML"                  "3.99-0.22"
xml2                 "xml2"                 "1.5.2"
xmlparsedata         "xmlparsedata"         "1.0.5"
xopen                "xopen"                "1.0.1"
xtable               "xtable"               "1.8-8"
xts                  "xts"                  "0.14.2"
XVector              "XVector"              "0.46.0"
yaml                 "yaml"                 "2.3.12"
yardstick            "yardstick"            "1.3.2"
yulab.utils          "yulab.utils"          "0.2.4"
zellkonverter        "zellkonverter"        "1.16.0"
zip                  "zip"                  "2.3.3"
zlibbioc             "zlibbioc"             "1.52.0"
zoo                  "zoo"                  "1.8-14"
>
>
```

## Julia Packages

`julia -E 'using InteractiveUtils; versioninfo()'`:

```text
Julia Version 1.12.5
Commit 5fe89b8ddc1 (2026-02-09 16:05 UTC)
Build Info:
  Official https://julialang.org release
Platform Info:
  OS: Linux (x86_64-linux-gnu)
  CPU: 4 × AMD EPYC 7763 64-Core Processor
  WORD_SIZE: 64
  LLVM: libLLVM-18.1.7 (ORCJIT, znver3)
  GC: Built with stock GC
Threads: 1 default, 1 interactive, 1 GC (on 4 virtual cores)
Environment:
  JULIA_DEPOT_PATH = /opt/julia
  JULIA_PKGDIR = /opt/julia
  LD_LIBRARY_PATH = :/usr/local/nvidia/lib64
nothing
```

`julia -E 'import Pkg; Pkg.status()'`:

```text
Status `/opt/julia/environments/v1.12/Project.toml`
  [f67ccb44] HDF5 v0.17.2
  [7073ff75] IJulia v1.34.4
  [c3e4b0f8] Pluto v0.20.23
nothing
```
