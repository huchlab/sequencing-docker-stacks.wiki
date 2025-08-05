# Build manifest for image: spatial-notebook:2fe24267777c

## Build Info

- Build timestamp: 2025-08-05T09:21:07Z
- Docker image: `quay.io/huchlab/spatial-notebook:2fe24267777c`
- Docker image size: 13.1GB
- Git commit SHA: [2fe24267777c70313b57b8f287ce8cfcec68af1e](https://github.com/huchlab/sequencing-docker-stacks/commit/2fe24267777c70313b57b8f287ce8cfcec68af1e)
- Git commit message:

```text
Revert "use github access token for devtools:install_github"

This reverts commit 7a075755569a9f876ed45bc838678a7326abd466.
```

## Python Packages

Python 3.12.11

`conda info`:

```text
     active environment : None
       user config file : /home/jovyan/.condarc
 populated config files : /opt/conda/.condarc
                          /home/jovyan/.condarc
          conda version : 25.5.1
    conda-build version : not installed
         python version : 3.12.11.final.0
                 solver : libmamba (default)
       virtual packages : __archspec=1=neoverse_n2
                          __conda=25.5.1=0
                          __glibc=2.39=0
                          __linux=6.11.0=0
                          __unix=0=0
       base environment : /opt/conda  (writable)
      conda av data dir : /opt/conda/etc/conda
  conda av metadata url : None
           channel URLs : https://conda.anaconda.org/conda-forge/linux-aarch64
                          https://conda.anaconda.org/conda-forge/noarch
                          https://conda.anaconda.org/bioconda/linux-aarch64
                          https://conda.anaconda.org/bioconda/noarch
          package cache : /opt/conda/pkgs
                          /home/jovyan/.conda/pkgs
       envs directories : /opt/conda/envs
                          /home/jovyan/.conda/envs
               platform : linux-aarch64
             user-agent : conda/25.5.1 requests/2.32.4 CPython/3.12.11 Linux/6.11.0-1015-azure ubuntu/24.04.2 glibc/2.39 solver/libmamba conda-libmamba-solver/25.4.0 libmambapy/2.2.0
                UID:GID : 1000:100
             netrc file : None
           offline mode : False
```

`mamba info`:

```text
       libmamba version : 2.2.0
          mamba version : 2.2.0
           curl version : libcurl/8.14.1 OpenSSL/3.5.1 zlib/1.3.1 zstd/1.5.7 libssh2/1.11.1 nghttp2/1.64.0
     libarchive version : libarchive 3.7.7 zlib/1.3.1 liblzma/5.8.1 bz2lib/1.0.8 liblz4/1.10.0 libzstd/1.5.7
       envs directories : /opt/conda/envs
          package cache : /opt/conda/pkgs
                          /home/jovyan/.mamba/pkgs
            environment : base
           env location : /opt/conda
      user config files : /home/jovyan/.mambarc
 populated config files : /home/jovyan/.condarc
                          /opt/conda/.condarc
       virtual packages : __unix=0=0
                          __linux=6.11.0=0
                          __glibc=2.39=0
                          __archspec=1=aarch64
               channels : https://conda.anaconda.org/conda-forge/linux-aarch64
                          https://conda.anaconda.org/conda-forge/noarch
                          https://conda.anaconda.org/bioconda/linux-aarch64
                          https://conda.anaconda.org/bioconda/noarch
       base environment : /opt/conda
               platform : linux-aarch64
```

`mamba list`:

```text
List of packages in environment: "/opt/conda"

  Name                                  Version         Build                         Channel
───────────────────────────────────────────────────────────────────────────────────────────────────
  _openmp_mutex                         4.5             3_kmp_llvm                    conda-forge
  _r-mutex                              1.0.1           anacondar_1                   conda-forge
  absl-py                               2.3.1           pyhd8ed1ab_0                  conda-forge
  adjusttext                            1.3.0           pyhd8ed1ab_0                  conda-forge
  aiobotocore                           2.23.2          pypi_0                        pypi
  aiohappyeyeballs                      2.6.1           pyhd8ed1ab_0                  conda-forge
  aiohttp                               3.12.15         py312ha4530ae_0               conda-forge
  aioitertools                          0.12.0          pypi_0                        pypi
  aiosignal                             1.4.0           pyhd8ed1ab_0                  conda-forge
  alabaster                             1.0.0           pyhd8ed1ab_1                  conda-forge
  alembic                               1.16.4          pyhd8ed1ab_0                  conda-forge
  alsa-lib                              1.2.14          h86ecc28_0                    conda-forge
  altair                                5.5.0           pyhd8ed1ab_1                  conda-forge
  anndata                               0.12.0          pyhd8ed1ab_0                  conda-forge
  anndata2ri                            1.3.2           pyhdfd78af_0                  bioconda
  annotated-types                       0.7.0           pyhd8ed1ab_1                  conda-forge
  anyio                                 4.9.0           pyh29332c3_0                  conda-forge
  aom                                   3.9.1           hcccb83c_0                    conda-forge
  app-model                             0.3.0           pyhd8ed1ab_0                  conda-forge
  appdirs                               1.4.4           pyhd8ed1ab_1                  conda-forge
  arboreto                              0.1.6           pyh3252c3a_0                  bioconda
  archspec                              0.2.5           pyhd8ed1ab_0                  conda-forge
  argcomplete                           3.6.2           pyhd8ed1ab_0                  conda-forge
  argon2-cffi                           25.1.0          pyhd8ed1ab_0                  conda-forge
  argon2-cffi-bindings                  25.1.0          py312hcd1a082_0               conda-forge
  arpack                                3.9.1           nompi_h6fc4d3a_102            conda-forge
  array-api-compat                      1.12.0          pyhe01879c_0                  conda-forge
  arrow                                 1.3.0           pyhd8ed1ab_1                  conda-forge
  asciitree                             0.3.3           py_2                          conda-forge
  astor                                 0.8.1           pyhd8ed1ab_1                  conda-forge
  asttokens                             3.0.0           pyhd8ed1ab_1                  conda-forge
  async-lru                             2.0.5           pyh29332c3_0                  conda-forge
  async_generator                       1.10            pyhd8ed1ab_2                  conda-forge
  attr                                  2.5.1           h4e544f5_1                    conda-forge
  attrs                                 25.3.0          pyh71513ae_0                  conda-forge
  aws-c-auth                            0.8.6           hf8a5aa9_0                    conda-forge
  aws-c-cal                             0.8.5           h3583d12_1                    conda-forge
  aws-c-common                          0.11.2          h86ecc28_0                    conda-forge
  aws-c-compression                     0.3.1           hae313e4_0                    conda-forge
  aws-c-event-stream                    0.5.4           h02c3c25_0                    conda-forge
  aws-c-http                            0.9.3           hb558799_0                    conda-forge
  aws-c-io                              0.17.0          hb2794f0_0                    conda-forge
  aws-c-mqtt                            0.12.2          hec06524_0                    conda-forge
  aws-c-s3                              0.7.12          h6a3d84c_0                    conda-forge
  aws-c-sdkutils                        0.2.3           hae313e4_0                    conda-forge
  aws-checksums                         0.2.3           hae313e4_0                    conda-forge
  aws-crt-cpp                           0.31.0          h9424f02_0                    conda-forge
  aws-sdk-cpp                           1.11.510        h389870a_1                    conda-forge
  azure-core-cpp                        1.14.0          h1887c18_0                    conda-forge
  azure-identity-cpp                    1.10.0          h47b0b28_0                    conda-forge
  azure-storage-blobs-cpp               12.13.0         h185ecfd_1                    conda-forge
  azure-storage-common-cpp              12.8.0          h1b94036_1                    conda-forge
  azure-storage-files-datalake-cpp      12.12.0         h37d6d07_1                    conda-forge
  babel                                 2.17.0          pyhd8ed1ab_0                  conda-forge
  bbknn                                 1.6.0           py312h187bc89_4               bioconda
  beautifulsoup4                        4.13.4          pyha770c72_0                  conda-forge
  binutils_impl_linux-aarch64           2.44            h4c662bb_1                    conda-forge
  bioconductor-apeglm                   1.24.0          r43h7d2ed04_1                 bioconda
  bioconductor-basilisk                 1.14.1          r43hdfd78af_0                 bioconda
  bioconductor-basilisk.utils           1.14.1          r43hdfd78af_0                 bioconda
  bioconductor-beachmat                 2.18.0          r43h7d2ed04_1                 bioconda
  bioconductor-biobase                  2.62.0          r43h1184a65_3                 bioconda
  bioconductor-biocgenerics             0.48.1          r43hdfd78af_2                 bioconda
  bioconductor-biocio                   1.12.0          r43hdfd78af_0                 bioconda
  bioconductor-biocneighbors            1.20.0          r43h7d2ed04_1                 bioconda
  bioconductor-biocparallel             1.36.0          r43h7d2ed04_2                 bioconda
  bioconductor-biocsingular             1.18.0          r43h7d2ed04_1                 bioconda
  bioconductor-biocviews                1.70.0          r43hdfd78af_0                 bioconda
  bioconductor-bluster                  1.12.0          r43h7d2ed04_1                 bioconda
  bioconductor-complexheatmap           2.18.0          r43hdfd78af_0                 bioconda
  bioconductor-data-packages            20250625        hdfd78af_0                    bioconda
  bioconductor-delayedarray             0.28.0          r43h1184a65_2                 bioconda
  bioconductor-delayedmatrixstats       1.24.0          r43hdfd78af_0                 bioconda
  bioconductor-deseq2                   1.42.0          r43h7d2ed04_2                 bioconda
  bioconductor-dir.expiry               1.10.0          r43hdfd78af_0                 bioconda
  bioconductor-edger                    4.0.16          r43h7d2ed04_1                 bioconda
  bioconductor-fgsea                    1.28.0          r43h7d2ed04_1                 bioconda
  bioconductor-genomeinfodb             1.38.1          r43hdfd78af_1                 bioconda
  bioconductor-genomeinfodbdata         1.2.11          r43hdfd78af_1                 bioconda
  bioconductor-genomicranges            1.54.1          r43h1184a65_2                 bioconda
  bioconductor-graph                    1.80.0          r43h1184a65_1                 bioconda
  bioconductor-hdf5array                1.30.0          r43h1184a65_1                 bioconda
  bioconductor-hsmmsinglecell           1.22.0          r43hdfd78af_0                 bioconda
  bioconductor-iranges                  2.36.0          r43h1184a65_2                 bioconda
  bioconductor-limma                    3.58.1          r43h1184a65_1                 bioconda
  bioconductor-loomexperiment           1.20.0          r43hdfd78af_0                 bioconda
  bioconductor-mast                     1.28.0          r43hdfd78af_0                 bioconda
  bioconductor-matrixgenerics           1.14.0          r43hdfd78af_3                 bioconda
  bioconductor-metapod                  1.10.0          r43h7d2ed04_3                 bioconda
  bioconductor-milor                    1.10.0          r43hdfd78af_0                 bioconda
  bioconductor-monocle                  2.30.0          r43h7d2ed04_1                 bioconda
  bioconductor-rbgl                     1.78.0          r43h7d2ed04_1                 bioconda
  bioconductor-rhdf5                    2.46.1          r43h7d2ed04_1                 bioconda
  bioconductor-rhdf5filters             1.14.1          r43h7d2ed04_1                 bioconda
  bioconductor-rhdf5lib                 1.24.0          r43h1184a65_2                 bioconda
  bioconductor-s4arrays                 1.2.0           r43h1184a65_2                 bioconda
  bioconductor-s4vectors                0.40.2          r43h1184a65_2                 bioconda
  bioconductor-scaledmatrix             1.10.0          r43hdfd78af_0                 bioconda
  bioconductor-scater                   1.30.1          r43hdfd78af_0                 bioconda
  bioconductor-scran                    1.30.0          r43h7d2ed04_1                 bioconda
  bioconductor-scuttle                  1.12.0          r43h7d2ed04_1                 bioconda
  bioconductor-singlecellexperiment     1.24.0          r43hdfd78af_0                 bioconda
  bioconductor-sparsearray              1.2.2           r43h1184a65_2                 bioconda
  bioconductor-sparsematrixstats        1.14.0          r43h7d2ed04_1                 bioconda
  bioconductor-summarizedexperiment     1.32.0          r43hdfd78af_0                 bioconda
  bioconductor-xvector                  0.42.0          r43h1184a65_2                 bioconda
  bioconductor-zellkonverter            1.12.1          r43hdfd78af_0                 bioconda
  bioconductor-zlibbioc                 1.48.0          r43h1184a65_2                 bioconda
  biopython                             1.85            py312hb2c0f52_1               conda-forge
  blas                                  2.132           openblas                      conda-forge
  blas-devel                            3.9.0           32_h9678261_openblas          conda-forge
  blast                                 2.16.0          h6a93c2d_5                    bioconda
  bleach                                6.2.0           pyh29332c3_4                  conda-forge
  bleach-with-css                       6.2.0           h82add2a_4                    conda-forge
  blinker                               1.9.0           pyhff2d567_0                  conda-forge
  blosc                                 1.21.6          hb4dfabd_1                    conda-forge
  bokeh                                 3.7.3           pyhd8ed1ab_0                  conda-forge
  boltons                               25.0.0          pyhd8ed1ab_0                  conda-forge
  botocore                              1.39.8          pypi_0                        pypi
  bottleneck                            1.5.0           py312h681ec18_0               conda-forge
  branca                                0.8.1           pyhd8ed1ab_0                  conda-forge
  brotli                                1.1.0           h86ecc28_3                    conda-forge
  brotli-bin                            1.1.0           h86ecc28_3                    conda-forge
  brotli-python                         1.1.0           py312h6f74592_3               conda-forge
  brunsli                               0.1             h01db608_0                    conda-forge
  bwidget                               1.10.1          h8af1aa0_1                    conda-forge
  bzip2                                 1.0.8           h68df207_7                    conda-forge
  c-ares                                1.34.5          h86ecc28_0                    conda-forge
  c-blosc2                              2.15.2          h6221edb_1                    conda-forge
  ca-certificates                       2025.8.3        hbd8a1cb_0                    conda-forge
  cached-property                       1.5.2           hd8ed1ab_1                    conda-forge
  cached_property                       1.5.2           pyha770c72_1                  conda-forge
  cachey                                0.2.1           pyh9f0ad1d_0                  conda-forge
  cairo                                 1.18.4          h83712da_0                    conda-forge
  cellbender                            0.3.0           pypi_0                        pypi
  cellrank                              2.0.7           pyhd8ed1ab_0                  conda-forge
  celltypist                            1.7.1           pyhdfd78af_0                  bioconda
  certifi                               2025.8.3        pyhd8ed1ab_0                  conda-forge
  certipy                               0.2.2           pyhd8ed1ab_0                  conda-forge
  cffi                                  1.17.1          py312hac81daf_0               conda-forge
  charls                                2.4.2           h2f0025b_0                    conda-forge
  charset-normalizer                    3.4.2           pyhd8ed1ab_0                  conda-forge
  chex                                  0.1.90          pyhd8ed1ab_0                  conda-forge
  click                                 8.2.2           pyh707e725_0                  conda-forge
  click-default-group                   1.2.4           pyhd8ed1ab_1                  conda-forge
  cloudpickle                           3.1.1           pyhd8ed1ab_0                  conda-forge
  colorama                              0.4.6           pyhd8ed1ab_1                  conda-forge
  colorcet                              3.1.0           pyhd8ed1ab_1                  conda-forge
  comm                                  0.2.3           pyhe01879c_0                  conda-forge
  conda                                 25.5.1          py312h996f985_0               conda-forge
  conda-libmamba-solver                 25.4.0          pyhd8ed1ab_0                  conda-forge
  conda-package-handling                2.4.0           pyh7900ff3_2                  conda-forge
  conda-package-streaming               0.12.0          pyhd8ed1ab_0                  conda-forge
  contourpy                             1.3.3           py312h4f740d2_1               conda-forge
  cpp-expected                          1.1.0           h17cf362_1                    conda-forge
  cpython                               3.12.11         py312hd8ed1ab_0               conda-forge
  crc32c                                2.7.1           py312hb2c0f52_1               conda-forge
  cryptography                          45.0.5          py312he723553_0               conda-forge
  curl                                  8.14.1          h6702fde_0                    conda-forge
  cycler                                0.12.1          pyhd8ed1ab_1                  conda-forge
  cyrus-sasl                            2.1.28          h6c5dea3_0                    conda-forge
  cython                                3.1.2           py312hb75641d_2               conda-forge
  cytoolz                               1.0.1           py312h52516f5_0               conda-forge
  dask                                  2024.11.2       pyhff2d567_1                  conda-forge
  dask-core                             2024.11.2       pyhff2d567_1                  conda-forge
  dask-expr                             1.1.19          pyhd8ed1ab_0                  conda-forge
  dask-image                            2024.5.3        pyhd8ed1ab_0                  conda-forge
  datashader                            0.18.1          pyhd8ed1ab_0                  conda-forge
  dav1d                                 1.2.1           h31becfc_0                    conda-forge
  dbus                                  1.13.6          h12b9eeb_3                    conda-forge
  dcor                                  0.6             pyhd8ed1ab_1                  conda-forge
  debugpy                               1.8.15          py312hf55c4e8_0               conda-forge
  decorator                             5.2.1           pyhd8ed1ab_0                  conda-forge
  decoupler-py                          2.1.1           pyhd8ed1ab_0                  conda-forge
  defusedxml                            0.7.1           pyhd8ed1ab_0                  conda-forge
  deprecated                            1.2.18          pyhd8ed1ab_0                  conda-forge
  dill                                  0.4.0           pyhd8ed1ab_0                  conda-forge
  distributed                           2024.11.2       pyhff2d567_1                  conda-forge
  distro                                1.9.0           pyhd8ed1ab_1                  conda-forge
  docformatter                          1.7.7           pyhd8ed1ab_0                  conda-forge
  docrep                                0.3.2           pyh44b312d_0                  conda-forge
  docstring_parser                      0.17.0          pyhd8ed1ab_0                  conda-forge
  docutils                              0.21.2          pyhd8ed1ab_1                  conda-forge
  donfig                                0.8.1.post1     pyhd8ed1ab_1                  conda-forge
  dunamai                               1.25.0          pyhd8ed1ab_0                  conda-forge
  entrez-direct                         22.4            h8865c2f_0                    bioconda
  et_xmlfile                            2.0.0           pyhd8ed1ab_1                  conda-forge
  etils                                 1.12.2          pyhd8ed1ab_0                  conda-forge
  exceptiongroup                        1.3.0           pyhd8ed1ab_0                  conda-forge
  executing                             2.2.0           pyhd8ed1ab_0                  conda-forge
  expat                                 2.7.1           hfae3067_0                    conda-forge
  fastcluster                           1.3.0           pypi_0                        pypi
  fasteners                             0.19            pyhd8ed1ab_1                  conda-forge
  fbpca                                 1.0             pyhd8ed1ab_1                  conda-forge
  fcsparser                             0.2.8           pyhdfd78af_0                  bioconda
  ffmpeg                                7.1.1           gpl_h30b7fc1_906              conda-forge
  fftw                                  3.3.10          mpi_mpich_ha2ec572_10         conda-forge
  filelock                              3.18.0          pyhd8ed1ab_0                  conda-forge
  flax                                  0.10.2          pyhd8ed1ab_0                  conda-forge
  flexcache                             0.3             pyhd8ed1ab_1                  conda-forge
  flexparser                            0.4             pyhd8ed1ab_1                  conda-forge
  fmt                                   11.1.4          h97e1849_1                    conda-forge
  folium                                0.20.0          pyhd8ed1ab_0                  conda-forge
  font-ttf-dejavu-sans-mono             2.37            hab24e00_0                    conda-forge
  font-ttf-inconsolata                  3.000           h77eed37_0                    conda-forge
  font-ttf-source-code-pro              2.038           h77eed37_0                    conda-forge
  font-ttf-ubuntu                       0.83            h77eed37_3                    conda-forge
  fontconfig                            2.15.0          h8dda3cd_1                    conda-forge
  fonts-conda-ecosystem                 1               0                             conda-forge
  fonts-conda-forge                     1               0                             conda-forge
  fonttools                             4.59.0          py312ha4530ae_0               conda-forge
  formulaic                             1.1.1           pyhd8ed1ab_0                  conda-forge
  formulaic-contrasts                   1.0.0           pyhdfd78af_0                  bioconda
  fqdn                                  1.5.1           pyhd8ed1ab_1                  conda-forge
  freeglut                              3.2.2           h5eeb66e_3                    conda-forge
  freetype                              2.13.3          h8af1aa0_1                    conda-forge
  freetype-py                           2.5.1           pyhd8ed1ab_1                  conda-forge
  freexl                                2.0.0           h82fd2cb_2                    conda-forge
  fribidi                               1.0.10          hb9de7d4_0                    conda-forge
  frozendict                            2.4.6           py312hb2c0f52_0               conda-forge
  frozenlist                            1.7.0           py312hb10c72c_0               conda-forge
  fsspec                                2025.7.0        pyhd8ed1ab_0                  conda-forge
  future                                1.0.0           pyhd8ed1ab_2                  conda-forge
  gcc_impl_linux-aarch64                15.1.0          hed31cfe_4                    conda-forge
  gdk-pixbuf                            2.42.12         ha61d561_0                    conda-forge
  geopandas                             1.1.1           pyhd8ed1ab_0                  conda-forge
  geopandas-base                        1.1.1           pyha770c72_0                  conda-forge
  geos                                  3.13.1          hbcf326e_0                    conda-forge
  geosketch                             1.3             pyhdfd78af_0                  bioconda
  geotiff                               1.7.4           hcc3869d_2                    conda-forge
  get_version                           3.5.5           pyhd8ed1ab_1                  conda-forge
  gettext                               0.25.1          h5ad3122_0                    conda-forge
  gettext-tools                         0.25.1          h5ad3122_0                    conda-forge
  gflags                                2.2.2           h5ad3122_1005                 conda-forge
  gfortran_impl_linux-aarch64           15.1.0          h1fb5afe_4                    conda-forge
  giflib                                5.2.2           h31becfc_0                    conda-forge
  git                                   2.49.0          pl5321h0e2bd52_0              conda-forge
  gitdb                                 4.0.12          pyhd8ed1ab_0                  conda-forge
  gitpython                             3.1.45          pyhff2d567_0                  conda-forge
  glib                                  2.84.1          h09e00fb_0                    conda-forge
  glib-tools                            2.84.1          h78ca943_0                    conda-forge
  glog                                  0.7.1           h468a4a4_0                    conda-forge
  glpk                                  5.0             h66325d0_0                    conda-forge
  gmp                                   6.3.0           h0a1ffab_2                    conda-forge
  gmpy2                                 2.2.1           py312he9d48ea_0               conda-forge
  graphite2                             1.3.14          hfae3067_1                    conda-forge
  graphlib-backport                     1.0.3           pyhd8ed1ab_0                  conda-forge
  greenlet                              3.2.3           py312h6f74592_0               conda-forge
  grpcio                                1.71.0          py312h04af888_1               conda-forge
  gseapy                                1.1.9           py312h981cfc2_0               bioconda
  gsl                                   2.7             h294027d_0                    conda-forge
  gst-plugins-base                      1.24.11         h83ffb7f_0                    conda-forge
  gstreamer                             1.24.11         h17c303d_0                    conda-forge
  gxx_impl_linux-aarch64                15.1.0          h2c3c454_4                    conda-forge
  h11                                   0.16.0          pyhd8ed1ab_0                  conda-forge
  h2                                    4.2.0           pyhd8ed1ab_0                  conda-forge
  h5py                                  3.13.0          nompi_py312h9a738b8_100       conda-forge
  harfbuzz                              11.2.1          h405b6a2_0                    conda-forge
  harmonypy                             0.0.10          pyhdfd78af_0                  bioconda
  hdf5                                  1.14.3          mpi_mpich_ha39df4e_9          conda-forge
  heapdict                              1.0.1           pyhd8ed1ab_2                  conda-forge
  hnswlib                               0.8.0           py312h4f0fe26_0               conda-forge
  hpack                                 4.1.0           pyhd8ed1ab_0                  conda-forge
  hsluv                                 5.0.4           pyhd8ed1ab_2                  conda-forge
  httpcore                              1.0.9           pyh29332c3_0                  conda-forge
  httpx                                 0.28.1          pyhd8ed1ab_0                  conda-forge
  humanize                              4.12.3          pyhd8ed1ab_0                  conda-forge
  hyperframe                            6.1.0           pyhd8ed1ab_0                  conda-forge
  hypre                                 2.31.0          mpi_mpich_h7127828_1          conda-forge
  icu                                   75.1            hf9b3779_0                    conda-forge
  idna                                  3.10            pyhd8ed1ab_1                  conda-forge
  igraph                                0.10.16         hf4881d6_0                    conda-forge
  imagecodecs                           2024.12.30      py312he24593b_0               conda-forge
  imageio                               2.37.0          pyhfb79c49_0                  conda-forge
  imagesize                             1.4.1           pyhd8ed1ab_0                  conda-forge
  imath                                 3.1.12          hf428078_0                    conda-forge
  importlib-metadata                    8.7.0           pyhe01879c_1                  conda-forge
  importlib_resources                   6.5.2           pyhd8ed1ab_0                  conda-forge
  in-n-out                              0.2.1           pyhd8ed1ab_1                  conda-forge
  inflect                               7.5.0           pyhd8ed1ab_0                  conda-forge
  interface_meta                        1.3.0           pyhd8ed1ab_1                  conda-forge
  intervaltree                          3.1.0           pyhd8ed1ab_1                  conda-forge
  ipykernel                             6.30.0          pyh82676e8_0                  conda-forge
  ipympl                                0.9.7           pyhd8ed1ab_1                  conda-forge
  ipython                               9.4.0           pyhfa0c392_0                  conda-forge
  ipython_genutils                      0.2.0           pyhd8ed1ab_2                  conda-forge
  ipython_pygments_lexers               1.1.1           pyhd8ed1ab_0                  conda-forge
  ipywidgets                            8.1.7           pyhd8ed1ab_0                  conda-forge
  isoduration                           20.11.0         pyhd8ed1ab_1                  conda-forge
  jasper                                4.2.7           h27a9ab5_0                    conda-forge
  jax                                   0.5.2           pyhd8ed1ab_0                  conda-forge
  jaxlib                                0.5.2           cpu_py312hb2fd215_2           conda-forge
  jaxopt                                0.8.4           pyhd8ed1ab_0                  conda-forge
  jedi                                  0.19.2          pyhd8ed1ab_1                  conda-forge
  jinja2                                3.1.6           pyhd8ed1ab_0                  conda-forge
  jmespath                              1.0.1           pypi_0                        pypi
  joblib                                1.5.1           pyhd8ed1ab_0                  conda-forge
  jq                                    1.8.1           h06eaf92_0                    conda-forge
  json-c                                0.18            hd4cd8d4_0                    conda-forge
  json5                                 0.12.0          pyhd8ed1ab_0                  conda-forge
  jsonpatch                             1.33            pyhd8ed1ab_1                  conda-forge
  jsonpointer                           3.0.0           py312h996f985_1               conda-forge
  jsonschema                            4.25.0          pyhe01879c_0                  conda-forge
  jsonschema-specifications             2025.4.1        pyh29332c3_0                  conda-forge
  jsonschema-with-format-nongpl         4.25.0          he01879c_0                    conda-forge
  jupyter                               1.1.1           pyhd8ed1ab_1                  conda-forge
  jupyter-lsp                           2.2.6           pyhe01879c_0                  conda-forge
  jupyter-pluto-proxy                   0.1.2           pyhd8ed1ab_0                  conda-forge
  jupyter-server-mathjax                0.2.6           pyhbbac1ac_2                  conda-forge
  jupyter-server-proxy                  4.4.0           pyhd8ed1ab_1                  conda-forge
  jupyter_client                        8.6.3           pyhd8ed1ab_1                  conda-forge
  jupyter_console                       6.6.3           pyhd8ed1ab_1                  conda-forge
  jupyter_core                          5.8.1           pyh31011fe_0                  conda-forge
  jupyter_events                        0.12.0          pyh29332c3_0                  conda-forge
  jupyter_server                        2.16.0          pyhe01879c_0                  conda-forge
  jupyter_server_terminals              0.5.3           pyhd8ed1ab_1                  conda-forge
  jupyterhub-base                       5.3.0           pyhda7c55b_0                  conda-forge
  jupyterhub-singleuser                 5.3.0           h4422900_0                    conda-forge
  jupyterlab                            4.4.5           pyhd8ed1ab_0                  conda-forge
  jupyterlab-git                        0.51.2          pyhd8ed1ab_0                  conda-forge
  jupyterlab_execute_time               3.2.0           pyhd8ed1ab_1                  conda-forge
  jupyterlab_pygments                   0.3.0           pyhd8ed1ab_2                  conda-forge
  jupyterlab_server                     2.27.3          pyhd8ed1ab_1                  conda-forge
  jupyterlab_widgets                    3.0.15          pyhd8ed1ab_0                  conda-forge
  jxrlib                                1.1             h31becfc_3                    conda-forge
  kernel-headers_linux-aarch64          5.14.0          h05a177a_2                    conda-forge
  keyutils                              1.6.1           h4e544f5_0                    conda-forge
  kiwisolver                            1.4.8           py312h88dc405_1               conda-forge
  krb5                                  1.21.3          h50a48e9_0                    conda-forge
  lame                                  3.100           h4e544f5_1003                 conda-forge
  lamin_utils                           0.15.0          pyhd8ed1ab_0                  conda-forge
  lark                                  1.2.2           pyhd8ed1ab_1                  conda-forge
  lazy-loader                           0.4             pyhd8ed1ab_2                  conda-forge
  lazy_loader                           0.4             pyhd8ed1ab_2                  conda-forge
  lcms2                                 2.17            hc88f144_0                    conda-forge
  ld_impl_linux-aarch64                 2.44            h5e2c951_1                    conda-forge
  legacy-api-wrap                       1.4.1           pyhd8ed1ab_0                  conda-forge
  legendkit                             0.3.4           pyhd8ed1ab_0                  conda-forge
  leidenalg                             0.10.2          py312h2aa54b4_0               conda-forge
  lerc                                  4.0.0           hfdc4d58_1                    conda-forge
  liana                                 1.6.0           pypi_0                        pypi
  libabseil                             20250127.1      cxx17_h18dbdb1_0              conda-forge
  libaec                                1.1.4           h1e66f74_0                    conda-forge
  libamd                                3.3.3           ss783_h2014b18                conda-forge
  libarchive                            3.7.7           h91b5310_4                    conda-forge
  libarrow                              18.1.0          hdbe3882_20_cpu               conda-forge
  libarrow-acero                        18.1.0          h3b568fd_20_cpu               conda-forge
  libarrow-dataset                      18.1.0          h3b568fd_20_cpu               conda-forge
  libarrow-substrait                    18.1.0          hcd5cee9_20_cpu               conda-forge
  libasprintf                           0.25.1          h5e0f5ae_0                    conda-forge
  libasprintf-devel                     0.25.1          h5e0f5ae_0                    conda-forge
  libass                                0.17.3          h3c9f632_2                    conda-forge
  libavif16                             1.3.0           hb72faec_0                    conda-forge
  libblas                               3.9.0           32_h1a9f1db_openblas          conda-forge
  libbrotlicommon                       1.1.0           h86ecc28_3                    conda-forge
  libbrotlidec                          1.1.0           h86ecc28_3                    conda-forge
  libbrotlienc                          1.1.0           h86ecc28_3                    conda-forge
  libbtf                                2.3.2           ss783_h1d14f1e                conda-forge
  libcamd                               3.3.3           ss783_h1d14f1e                conda-forge
  libcap                                2.75            h51d75a7_0                    conda-forge
  libcblas                              3.9.0           32_hab92f65_openblas          conda-forge
  libccolamd                            3.3.4           ss783_h1d14f1e                conda-forge
  libcholmod                            5.3.0           ss783_h9d02955                conda-forge
  libclang-cpp20.1                      20.1.8          default_hf07bfb7_0            conda-forge
  libclang13                            20.1.8          default_h173080d_0            conda-forge
  libcolamd                             3.3.4           ss783_h1d14f1e                conda-forge
  libcrc32c                             1.1.2           h01db608_0                    conda-forge
  libcups                               2.3.3           h5cdc715_5                    conda-forge
  libcurl                               8.14.1          h6702fde_0                    conda-forge
  libcxsparse                           4.4.1           ss783_h1d14f1e                conda-forge
  libdeflate                            1.23            he377734_0                    conda-forge
  libdrm                                2.4.125         h86ecc28_0                    conda-forge
  libedit                               3.1.20250104    pl5321h976ea20_0              conda-forge
  libegl                                1.7.0           hd24410f_2                    conda-forge
  libev                                 4.33            h31becfc_2                    conda-forge
  libevent                              2.1.12          h4ba1bb4_1                    conda-forge
  libexpat                              2.7.1           hfae3067_0                    conda-forge
  libfabric                             2.2.0           h8af1aa0_1                    conda-forge
  libfabric1                            2.2.0           heea37c6_1                    conda-forge
  libffi                                3.4.6           he21f813_1                    conda-forge
  libflac                               1.4.3           h2f0025b_0                    conda-forge
  libfreetype                           2.13.3          h8af1aa0_1                    conda-forge
  libfreetype6                          2.13.3          he93130f_1                    conda-forge
  libgcc                                15.1.0          he277a41_4                    conda-forge
  libgcc-devel_linux-aarch64            15.1.0          hd0aa34e_104                  conda-forge
  libgcc-ng                             15.1.0          he9431aa_4                    conda-forge
  libgcrypt-lib                         1.11.1          h86ecc28_0                    conda-forge
  libgdal-core                          3.10.3          hbba5f12_5                    conda-forge
  libgettextpo                          0.25.1          h5ad3122_0                    conda-forge
  libgettextpo-devel                    0.25.1          h5ad3122_0                    conda-forge
  libgfortran                           15.1.0          he9431aa_4                    conda-forge
  libgfortran-ng                        15.1.0          he9431aa_4                    conda-forge
  libgfortran5                          15.1.0          hbc25352_4                    conda-forge
  libgit2                               1.8.4           h9e21705_1                    conda-forge
  libgl                                 1.7.0           hd24410f_2                    conda-forge
  libglib                               2.84.1          hc486b8e_0                    conda-forge
  libglu                                9.0.3           h5ad3122_1                    conda-forge
  libglvnd                              1.7.0           hd24410f_2                    conda-forge
  libglx                                1.7.0           hd24410f_2                    conda-forge
  libgomp                               15.1.0          he277a41_4                    conda-forge
  libgoogle-cloud                       2.36.0          h1c497bb_1                    conda-forge
  libgoogle-cloud-storage               2.36.0          hb9b2b65_1                    conda-forge
  libgpg-error                          1.55            h5ad3122_0                    conda-forge
  libgrpc                               1.71.0          h107bb78_1                    conda-forge
  libhwloc                              2.12.1          default_h6f258fa_1000         conda-forge
  libhwy                                1.2.0           had1c3c2_0                    conda-forge
  libiconv                              1.18            hc99b53d_1                    conda-forge
  libidn2                               2.3.8           h53e0a65_0                    conda-forge
  libjpeg-turbo                         3.1.0           h86ecc28_0                    conda-forge
  libjxl                                0.11.1          h20636d9_2                    conda-forge
  libklu                                2.3.5           ss783_hb00a7ed                conda-forge
  libkml                                1.3.0           h62bc5a7_1021                 conda-forge
  liblapack                             3.9.0           32_h411afd4_openblas          conda-forge
  liblapacke                            3.9.0           32_hc659ca5_openblas          conda-forge
  libldl                                3.3.2           ss783_h1d14f1e                conda-forge
  libleidenalg                          0.11.1          h2a328a1_0                    conda-forge
  libllvm20                             20.1.8          h2b567e5_0                    conda-forge
  liblzma                               5.8.1           h86ecc28_2                    conda-forge
  liblzma-devel                         5.8.1           h86ecc28_2                    conda-forge
  libmamba                              2.2.0           hbddd253_0                    conda-forge
  libmambapy                            2.2.0           py312hbe0727f_0               conda-forge
  libnghttp2                            1.64.0          hc8609a4_0                    conda-forge
  libnl                                 3.11.0          h86ecc28_0                    conda-forge
  libnsl                                2.0.1           h86ecc28_1                    conda-forge
  libntlm                               1.4             hf897c2e_1002                 conda-forge
  libogg                                1.3.5           h86ecc28_1                    conda-forge
  libopenblas                           0.3.30          openmp_h1a8b088_1             conda-forge
  libopencv                             4.11.0          headless_py312h2933d84_5      conda-forge
  libopengl                             1.7.0           hd24410f_2                    conda-forge
  libopentelemetry-cpp                  1.21.0          h77ebfab_0                    conda-forge
  libopentelemetry-cpp-headers          1.21.0          h8af1aa0_0                    conda-forge
  libopenvino                           2025.0.0        hd63d6c0_3                    conda-forge
  libopenvino-arm-cpu-plugin            2025.0.0        hd63d6c0_3                    conda-forge
  libopenvino-auto-batch-plugin         2025.0.0        hf15766e_3                    conda-forge
  libopenvino-auto-plugin               2025.0.0        hf15766e_3                    conda-forge
  libopenvino-hetero-plugin             2025.0.0        ha8e9e04_3                    conda-forge
  libopenvino-ir-frontend               2025.0.0        ha8e9e04_3                    conda-forge
  libopenvino-onnx-frontend             2025.0.0        hd8f0270_3                    conda-forge
  libopenvino-paddle-frontend           2025.0.0        hd8f0270_3                    conda-forge
  libopenvino-pytorch-frontend          2025.0.0        h5ad3122_3                    conda-forge
  libopenvino-tensorflow-frontend       2025.0.0        h33e842c_3                    conda-forge
  libopenvino-tensorflow-lite-frontend  2025.0.0        h5ad3122_3                    conda-forge
  libopus                               1.5.2           h86ecc28_0                    conda-forge
  libparquet                            18.1.0          hfc78867_20_cpu               conda-forge
  libparu                               1.0.0           ss783_h7ba4194                conda-forge
  libpciaccess                          0.18            h86ecc28_0                    conda-forge
  libpng                                1.6.50          h1abf092_1                    conda-forge
  libpq                                 17.5            hf590da8_0                    conda-forge
  libprotobuf                           5.29.3          h9267e96_2                    conda-forge
  libptscotch                           7.0.4           hc90fb80_5                    conda-forge
  librbio                               4.3.4           ss783_h1d14f1e                conda-forge
  libre2-11                             2025.06.26      h201e9ed_0                    conda-forge
  librsvg                               2.58.4          h3ac5bce_3                    conda-forge
  librttopo                             1.1.0           h241eb50_18                   conda-forge
  libsanitizer                          15.1.0          hfec4e15_4                    conda-forge
  libscotch                             7.0.4           h3d0a9e8_5                    conda-forge
  libsndfile                            1.2.2           h79657aa_1                    conda-forge
  libsodium                             1.0.20          h68df207_0                    conda-forge
  libsolv                               0.7.34          hdda61c4_0                    conda-forge
  libspatialite                         5.1.0           h77514fb_14                   conda-forge
  libspex                               3.2.1           ss783_h4e54ed5                conda-forge
  libspqr                               4.3.4           ss783_h8a9d8c6                conda-forge
  libsqlite                             3.50.4          h022381a_0                    conda-forge
  libssh2                               1.11.1          h18c354c_0                    conda-forge
  libstdcxx                             15.1.0          h3f4de04_4                    conda-forge
  libstdcxx-devel_linux-aarch64         15.1.0          hd0aa34e_104                  conda-forge
  libstdcxx-ng                          15.1.0          hf1166c9_4                    conda-forge
  libsuitesparseconfig                  7.8.3           ss783_h5a9b22e                conda-forge
  libsystemd0                           257.7           h2bb824b_0                    conda-forge
  libthrift                             0.21.0          h154c74f_0                    conda-forge
  libtiff                               4.7.0           h88f7998_4                    conda-forge
  libtorch                              2.7.1           cpu_generic_h1028f2b_2        conda-forge
  libudev1                              257.7           h7b9e449_0                    conda-forge
  libumfpack                            6.3.5           ss783_h0875ab6                conda-forge
  libunistring                          0.9.10          hf897c2e_0                    conda-forge
  libunwind                             1.6.2           h01db608_0                    conda-forge
  liburing                              2.9             h17cf362_0                    conda-forge
  libusb                                1.0.29          h06eaf92_0                    conda-forge
  libutf8proc                           2.10.0          hb15dbc2_0                    conda-forge
  libuuid                               2.38.1          hb4cce97_0                    conda-forge
  libuv                                 1.51.0          he30d5cf_1                    conda-forge
  libvorbis                             1.3.7           h7ac5ae9_2                    conda-forge
  libvpx                                1.14.1          h0a1ffab_0                    conda-forge
  libwebp-base                          1.6.0           ha2e29f5_0                    conda-forge
  libxcb                                1.17.0          h262b8f6_0                    conda-forge
  libxcrypt                             4.4.36          h31becfc_1                    conda-forge
  libxgboost                            3.0.3           cpu_hb699d04_0                conda-forge
  libxkbcommon                          1.10.0          hbab7b08_0                    conda-forge
  libxml2                               2.13.8          he060846_0                    conda-forge
  libxslt                               1.1.43          h4552c8e_0                    conda-forge
  libzlib                               1.3.1           h86ecc28_2                    conda-forge
  libzopfli                             1.0.3           h01db608_0                    conda-forge
  lightning                             2.5.2           pyhd8ed1ab_0                  conda-forge
  lightning-utilities                   0.15.0          pyhd8ed1ab_0                  conda-forge
  llvm-openmp                           20.1.8          he40846f_1                    conda-forge
  llvmlite                              0.44.0          py312h5c0e79f_1               conda-forge
  locket                                1.0.0           pyhd8ed1ab_0                  conda-forge
  loguru                                0.7.3           pyh707e725_0                  conda-forge
  loompy                                3.0.6           py_0                          conda-forge
  louvain                               0.8.2           py312h3178705_1               conda-forge
  lxml                                  6.0.0           py312haa63388_0               conda-forge
  lz4                                   4.4.4           py312h7dcfcaa_0               conda-forge
  lz4-c                                 1.10.0          h5ad3122_1                    conda-forge
  lzo                                   2.10            h80f16a2_1002                 conda-forge
  magicgui                              0.10.1          pyhd8ed1ab_0                  conda-forge
  make                                  4.4.1           h2a6d0cb_2                    conda-forge
  mako                                  1.3.10          pyhd8ed1ab_0                  conda-forge
  mamba                                 2.2.0           h98989f4_0                    conda-forge
  mapclassify                           2.10.0          pyhd8ed1ab_1                  conda-forge
  markdown                              3.8.2           pyhd8ed1ab_0                  conda-forge
  markdown-it-py                        3.0.0           pyhd8ed1ab_1                  conda-forge
  markupsafe                            3.0.2           py312h74ce7d3_1               conda-forge
  marsilea                              0.5.4           pyhd8ed1ab_0                  conda-forge
  matplotlib-base                       3.10.5          py312h9d0c5ba_0               conda-forge
  matplotlib-inline                     0.1.7           pyhd8ed1ab_1                  conda-forge
  matplotlib-scalebar                   0.9.0           pyhd8ed1ab_0                  conda-forge
  mdurl                                 0.1.2           pyhd8ed1ab_1                  conda-forge
  mellon                                1.6.1           pyhd8ed1ab_0                  conda-forge
  menuinst                              2.3.1           py312h996f985_0               conda-forge
  metis                                 5.1.0           h670dfbf_1007                 conda-forge
  minizip                               4.0.10          he2fa2e2_0                    conda-forge
  mistune                               3.1.3           pyh29332c3_0                  conda-forge
  mizani                                0.14.2          pyhd8ed1ab_0                  conda-forge
  ml-collections                        1.0.0           pyh29332c3_0                  conda-forge
  ml_dtypes                             0.5.1           py312ha2895bd_0               conda-forge
  more-itertools                        10.7.0          pyhd8ed1ab_0                  conda-forge
  mpc                                   1.3.1           h783934e_1                    conda-forge
  mpfr                                  4.2.1           h2305555_3                    conda-forge
  mpg123                                1.32.9          h65af167_0                    conda-forge
  mpi                                   1.0.1           mpich                         conda-forge
  mpi4py                                4.1.0           py312h8f01332_100             conda-forge
  mpich                                 4.3.1           hddf7797_102                  conda-forge
  mpmath                                1.3.0           pyhd8ed1ab_1                  conda-forge
  msgpack-python                        1.1.1           py312h451a7dd_0               conda-forge
  mudata                                0.3.1           pyhd8ed1ab_1                  conda-forge
  multidict                             6.6.3           py312hcc812fe_0               conda-forge
  multipledispatch                      0.6.0           pyhd8ed1ab_1                  conda-forge
  multiscale-spatial-image              2.0.2           pyhd8ed1ab_0                  conda-forge
  mumps-include                         5.7.3           h8af1aa0_0                    conda-forge
  mumps-mpi                             5.7.3           ha0eea18_0                    conda-forge
  munkres                               1.1.4           pyhd8ed1ab_1                  conda-forge
  muon                                  0.1.6           pyhd8ed1ab_0                  conda-forge
  muscle                                5.3             h163da20_3                    bioconda
  napari                                0.5.5           hd8ed1ab_0                    conda-forge
  napari-base                           0.5.5           pyh9208f05_0                  conda-forge
  napari-console                        0.1.3           pyh73487a3_0                  conda-forge
  napari-matplotlib                     3.0.0           pyh73487a3_0                  conda-forge
  napari-plugin-engine                  0.2.0           pyha07c04f_3                  conda-forge
  napari-plugin-manager                 0.1.6           pyha07c04f_0                  conda-forge
  napari-spatialdata                    0.5.6           pyh73487a3_0                  conda-forge
  napari-svg                            0.2.1           pyha07c04f_0                  conda-forge
  narwhals                              2.0.1           pyhe01879c_0                  conda-forge
  natsort                               8.4.0           pyh29332c3_1                  conda-forge
  nbclassic                             1.3.1           pyhe01879c_0                  conda-forge
  nbclient                              0.10.2          pyhd8ed1ab_0                  conda-forge
  nbconvert-core                        7.16.6          pyh29332c3_0                  conda-forge
  nbdime                                4.0.2           pyhd8ed1ab_1                  conda-forge
  nbformat                              5.10.4          pyhd8ed1ab_1                  conda-forge
  ncbi-vdb                              3.2.1           h163da20_0                    bioconda
  ncurses                               6.5             ha32ae93_3                    conda-forge
  nest-asyncio                          1.6.0           pyhd8ed1ab_1                  conda-forge
  networkx                              3.5             pyhe01879c_0                  conda-forge
  nlohmann_json                         3.11.3          h0a1ffab_1                    conda-forge
  nlopt                                 2.9.0           py312h328d45f_0               conda-forge
  nomkl                                 1.0             h5ca1d4c_0                    conda-forge
  notebook                              7.4.4           pyhd8ed1ab_0                  conda-forge
  notebook-shim                         0.2.4           pyhd8ed1ab_1                  conda-forge
  npe2                                  0.7.9           pyhd8ed1ab_0                  conda-forge
  nspr                                  4.37            h3ad9384_0                    conda-forge
  nss                                   3.114           h85c1b32_0                    conda-forge
  numba                                 0.61.2          py312h70cafd4_1               conda-forge
  numcodecs                             0.15.1          py312ha2895bd_0               conda-forge
  numexpr                               2.10.2          py312h4c002e7_0               conda-forge
  numpy                                 2.2.6           py312hce01fe4_0               conda-forge
  numpy_groupies                        0.11.3          pyhd8ed1ab_0                  conda-forge
  numpydoc                              1.9.0           pyhe01879c_1                  conda-forge
  numpyro                               0.18.0          pyhd8ed1ab_0                  conda-forge
  oauthlib                              3.3.1           pyhd8ed1ab_0                  conda-forge
  ome-types                             0.6.0           pyhd8ed1ab_0                  conda-forge
  ome-zarr                              0.10.2          pyhd8ed1ab_0                  conda-forge
  omnipath                              1.0.8           pyhd8ed1ab_0                  conda-forge
  oniguruma                             6.9.10          h86ecc28_0                    conda-forge
  openblas                              0.3.30          openmp_hb2b1217_1             conda-forge
  opencv                                4.11.0          headless_py312hd9bd78d_5      conda-forge
  openexr                               3.3.3           h2d73ac1_0                    conda-forge
  openh264                              2.6.0           h0564a2a_0                    conda-forge
  openjpeg                              2.5.3           h3f56577_0                    conda-forge
  openldap                              2.6.10          h30c48ee_0                    conda-forge
  openpyxl                              3.1.5           py312h15dac0a_1               conda-forge
  openssl                               3.5.1           hd08dc88_0                    conda-forge
  opt_einsum                            3.4.0           pyhd8ed1ab_1                  conda-forge
  optax                                 0.2.4           pyhd8ed1ab_1                  conda-forge
  optree                                0.17.0          py312h4f740d2_0               conda-forge
  orbax-checkpoint                      0.8.0           pyhd8ed1ab_1                  conda-forge
  orc                                   2.1.1           h38030b9_1                    conda-forge
  overrides                             7.7.0           pyhd8ed1ab_1                  conda-forge
  packaging                             25.0            pyh29332c3_1                  conda-forge
  palantir                              1.4.1           pyh7e72e81_0                  bioconda
  pamela                                1.2.0           pyhd8ed1ab_1                  conda-forge
  pandas                                2.3.1           py312hdc0efb6_0               conda-forge
  pandoc                                3.7.0.2         h8af1aa0_0                    conda-forge
  pandocfilters                         1.5.0           pyhd8ed1ab_0                  conda-forge
  pango                                 1.56.3          h1e6a6fd_1                    conda-forge
  param                                 2.2.1           pyhd8ed1ab_0                  conda-forge
  parmetis                              4.0.3           h17124c3_1007                 conda-forge
  parso                                 0.8.4           pyhd8ed1ab_1                  conda-forge
  partd                                 1.4.2           pyhd8ed1ab_0                  conda-forge
  patsy                                 1.0.1           pyhd8ed1ab_1                  conda-forge
  pcre2                                 10.44           hf4ec17f_2                    conda-forge
  perl                                  5.32.1          7_h31becfc_perl5              conda-forge
  perl-archive-tar                      3.04            pl5321hdfd78af_0              bioconda
  perl-carp                             1.50            pl5321hd8ed1ab_0              conda-forge
  perl-common-sense                     3.75            pl5321hd8ed1ab_0              conda-forge
  perl-compress-raw-bzip2               2.201           pl5321h615827e_1              conda-forge
  perl-compress-raw-zlib                2.202           pl5321hc4a20ef_0              conda-forge
  perl-encode                           3.21            pl5321h86ecc28_1              conda-forge
  perl-exporter                         5.74            pl5321hd8ed1ab_0              conda-forge
  perl-exporter-tiny                    1.002002        pl5321hd8ed1ab_0              conda-forge
  perl-extutils-makemaker               7.70            pl5321hd8ed1ab_0              conda-forge
  perl-io-compress                      2.201           pl5321h80f0ee0_5              bioconda
  perl-io-zlib                          1.15            pl5321hdfd78af_1              bioconda
  perl-json                             4.10            pl5321hdfd78af_1              bioconda
  perl-json-xs                          4.03            pl5321h163da20_4              bioconda
  perl-list-moreutils                   0.430           pl5321hdfd78af_0              bioconda
  perl-list-moreutils-xs                0.430           pl5321h661a7b0_5              bioconda
  perl-parent                           0.243           pl5321hd8ed1ab_0              conda-forge
  perl-pathtools                        3.75            pl5321h86ecc28_2              conda-forge
  perl-scalar-list-utils                1.70            pl5321he30d5cf_0              conda-forge
  perl-storable                         3.15            pl5321h86ecc28_2              conda-forge
  perl-types-serialiser                 1.01            pl5321hdfd78af_0              bioconda
  petsc                                 3.21.5          real_hf9512f2_101             conda-forge
  petsc4py                              3.21.5          py312h4a43d19_1               conda-forge
  pexpect                               4.9.0           pyhd8ed1ab_1                  conda-forge
  pickleshare                           0.7.5           pyhd8ed1ab_1004               conda-forge
  pillow                                11.3.0          py312h719f0cf_0               conda-forge
  pims                                  0.7             pyhd8ed1ab_1                  conda-forge
  pint                                  0.24.4          pyhe01879c_2                  conda-forge
  pip                                   25.2            pyh8b19718_0                  conda-forge
  pixman                                0.46.4          h3945e86_0                    conda-forge
  platformdirs                          4.3.8           pyhe01879c_0                  conda-forge
  plotnine                              0.15.0          pyhd8ed1ab_0                  conda-forge
  pluggy                                1.6.0           pyhd8ed1ab_0                  conda-forge
  ply                                   3.11            pyhd8ed1ab_3                  conda-forge
  pooch                                 1.8.2           pyhd8ed1ab_1                  conda-forge
  presto                                0.7.5           pyhdfd78af_0                  bioconda
  progressbar2                          4.5.0           pyhd8ed1ab_1                  conda-forge
  proj                                  9.6.2           h561be74_1                    conda-forge
  prometheus-cpp                        1.3.0           h7938499_0                    conda-forge
  prometheus_client                     0.22.1          pyhd8ed1ab_0                  conda-forge
  prompt-toolkit                        3.0.51          pyha770c72_0                  conda-forge
  prompt_toolkit                        3.0.51          hd8ed1ab_0                    conda-forge
  propcache                             0.3.1           py312hcc812fe_0               conda-forge
  protobuf                              5.29.3          py312h7a6194e_0               conda-forge
  psutil                                7.0.0           py312hb2c0f52_0               conda-forge
  psygnal                               0.13.0          pyhd8ed1ab_0                  conda-forge
  pthread-stubs                         0.4             h86ecc28_1002                 conda-forge
  ptyprocess                            0.7.0           pyhd8ed1ab_1                  conda-forge
  pugixml                               1.15            h6ef32b0_0                    conda-forge
  pulseaudio-client                     17.0            h2f84921_1                    conda-forge
  pure_eval                             0.2.3           pyhd8ed1ab_1                  conda-forge
  py-cpuinfo                            9.0.0           pyhd8ed1ab_1                  conda-forge
  py-opencv                             4.11.0          headless_py312h139a588_5      conda-forge
  py-xgboost                            3.0.3           cpu_pyh718b53a_0              conda-forge
  pyarrow                               18.1.0          py312h8025657_0               conda-forge
  pyarrow-core                          18.1.0          py312h66f7834_0_cpu           conda-forge
  pybind11                              2.13.6          pyhc790b64_3                  conda-forge
  pybind11-abi                          4               hd8ed1ab_3                    conda-forge
  pybind11-global                       2.13.6          pyh217bc35_3                  conda-forge
  pybiomart                             0.2.0           pyh864c0ab_1                  bioconda
  pyconify                              0.2.1           pyhd8ed1ab_0                  conda-forge
  pycosat                               0.6.6           py312hb2c0f52_2               conda-forge
  pycparser                             2.22            pyh29332c3_1                  conda-forge
  pyct                                  0.5.0           pyhd8ed1ab_1                  conda-forge
  pydantic                              2.11.7          pyh3cfb1c2_0                  conda-forge
  pydantic-compat                       0.1.2           pyhd8ed1ab_0                  conda-forge
  pydantic-core                         2.33.2          py312h1c19210_0               conda-forge
  pydantic-extra-types                  2.10.5          pyh3cfb1c2_0                  conda-forge
  pydeseq2                              0.5.2           pyhdfd78af_0                  bioconda
  pygam                                 0.9.1           pyhd8ed1ab_1                  conda-forge
  pygments                              2.19.2          pyhd8ed1ab_0                  conda-forge
  pygpcca                               1.0.4           pyhd8ed1ab_2                  conda-forge
  pyjwt                                 2.10.1          pyhd8ed1ab_0                  conda-forge
  pynndescent                           0.5.13          pyhd8ed1ab_1                  conda-forge
  pyogrio                               0.11.0          py312hfe461d8_0               conda-forge
  pyopengl                              3.1.9           pyhd8ed1ab_0                  conda-forge
  pyparsing                             3.2.3           pyhe01879c_2                  conda-forge
  pyproj                                3.7.1           py312h486d20f_1               conda-forge
  pyproject_hooks                       1.2.0           pyhd8ed1ab_1                  conda-forge
  pyqt                                  5.15.11         py312ha0e9214_0               conda-forge
  pyqt5-sip                             12.17.0         py312h6f74592_0               conda-forge
  pyqtgraph                             0.13.7          pyhd8ed1ab_1                  conda-forge
  pyro-api                              0.1.2           pyhd8ed1ab_0                  conda-forge
  pyro-ppl                              1.9.1           pyhd8ed1ab_1                  conda-forge
  pysocks                               1.7.1           pyha55dd90_7                  conda-forge
  pytables                              3.10.2          py312h4eede01_0               conda-forge
  python                                3.12.11         h1683364_0_cpython            conda-forge
  python-annoy                          1.17.3          py312h6f74592_2               conda-forge
  python-build                          1.3.0           pyhff2d567_0                  conda-forge
  python-dateutil                       2.9.0.post0     pyhe01879c_2                  conda-forge
  python-dotenv                         1.1.1           pyhe01879c_0                  conda-forge
  python-fastjsonschema                 2.21.1          pyhd8ed1ab_0                  conda-forge
  python-igraph                         0.11.9          py312h1bacc62_0               conda-forge
  python-json-logger                    2.0.7           pyhd8ed1ab_0                  conda-forge
  python-tzdata                         2025.2          pyhd8ed1ab_0                  conda-forge
  python-utils                          3.9.1           pyhff2d567_1                  conda-forge
  python_abi                            3.12            8_cp312                       conda-forge
  pytorch                               2.7.1           cpu_generic_py312_h4ee1c5e_2  conda-forge
  pytorch-lightning                     2.5.2           pyh2a12c56_0                  conda-forge
  pytz                                  2025.2          pyhd8ed1ab_0                  conda-forge
  pywavelets                            1.8.0           py312h681ec18_0               conda-forge
  pyyaml                                6.0.2           py312hcc812fe_2               conda-forge
  pyzmq                                 27.0.1          py312h5c1d9af_0               conda-forge
  qhull                                 2020.2          h70be974_5                    conda-forge
  qt-main                               5.15.15         hf34aa0b_4                    conda-forge
  qtconsole-base                        5.6.1           pyha770c72_2                  conda-forge
  qtpy                                  2.4.3           pyhd8ed1ab_1                  conda-forge
  r-abind                               1.4_5           r43hc72bb7e_1006              conda-forge
  r-anndata                             0.7.5.6         r43hdfd78af_0                 bioconda
  r-ashr                                2.2_63          r43h9d76b47_2                 conda-forge
  r-askpass                             1.2.1           r43hdd76399_0                 conda-forge
  r-assertthat                          0.2.1           r43hc72bb7e_5                 conda-forge
  r-backports                           1.5.0           r43hc1cf72c_1                 conda-forge
  r-base                                4.3.3           h6d8da81_16                   conda-forge
  r-base64enc                           0.1_3           r43hc1cf72c_1007              conda-forge
  r-bbmle                               1.0.25.1        r43hc72bb7e_1                 conda-forge
  r-bdsmatrix                           1.3_7           r43habd023f_2                 conda-forge
  r-beeswarm                            0.4.0           r43habd023f_4                 conda-forge
  r-bh                                  1.87.0_1        r43hc72bb7e_0                 conda-forge
  r-biocmanager                         1.30.26         r43hc72bb7e_0                 conda-forge
  r-bit                                 4.6.0           r43hdd76399_0                 conda-forge
  r-bit64                               4.6.0_1         r43hdd76399_0                 conda-forge
  r-bitops                              1.0_9           r43hdd76399_0                 conda-forge
  r-blob                                1.2.4           r43hc72bb7e_2                 conda-forge
  r-boot                                1.3_31          r43hc72bb7e_0                 conda-forge
  r-brew                                1.0_10          r43hc72bb7e_1                 conda-forge
  r-brio                                1.1.5           r43hc1cf72c_1                 conda-forge
  r-broom                               1.0.9           r43hc72bb7e_0                 conda-forge
  r-broom.helpers                       1.21.0          r43hc72bb7e_0                 conda-forge
  r-bslib                               0.9.0           r43hc72bb7e_0                 conda-forge
  r-cachem                              1.1.0           r43hc1cf72c_1                 conda-forge
  r-cairo                               1.6_2           r43hd84aef2_3                 conda-forge
  r-callr                               3.7.6           r43hc72bb7e_1                 conda-forge
  r-car                                 3.1_3           r43hc72bb7e_0                 conda-forge
  r-cardata                             3.0_5           r43hc72bb7e_3                 conda-forge
  r-cards                               0.6.1           r43hc72bb7e_0                 conda-forge
  r-caret                               6.0_94          r43hc1cf72c_2                 conda-forge
  r-catools                             1.18.3          r43h21d2c02_0                 conda-forge
  r-cellranger                          1.1.0           r43hc72bb7e_1007              conda-forge
  r-circlize                            0.4.16          r43hc72bb7e_1                 conda-forge
  r-class                               7.3_23          r43hdd76399_0                 conda-forge
  r-cli                                 3.6.5           r43h21d2c02_0                 conda-forge
  r-clipr                               0.8.0           r43hc72bb7e_3                 conda-forge
  r-clock                               0.7.3           r43h21d2c02_0                 conda-forge
  r-clue                                0.3_66          r43hdd76399_0                 conda-forge
  r-cluster                             2.1.8.1         r43h6e524ba_0                 conda-forge
  r-coda                                0.19_4.1        r43hc72bb7e_1                 conda-forge
  r-codetools                           0.2_20          r43hc72bb7e_1                 conda-forge
  r-collections                         0.3.8           r43hdd76399_0                 conda-forge
  r-colorspace                          2.1_1           r43hc1cf72c_0                 conda-forge
  r-combinat                            0.0_8           r43hc72bb7e_1006              conda-forge
  r-commonmark                          2.0.0           r43hdd76399_0                 conda-forge
  r-conflicted                          1.2.0           r43h785f33e_2                 conda-forge
  r-conquer                             1.3.3           r43h5da6ed8_4                 conda-forge
  r-corrplot                            0.95            r43hc72bb7e_0                 conda-forge
  r-cowplot                             1.2.0           r43hc72bb7e_1                 conda-forge
  r-cpp11                               0.5.2           r43h785f33e_1                 conda-forge
  r-crayon                              1.5.3           r43hc72bb7e_1                 conda-forge
  r-credentials                         2.0.2           r43hc72bb7e_0                 conda-forge
  r-crosstalk                           1.2.1           r43hc72bb7e_1                 conda-forge
  r-curl                                6.4.0           r43hd8a8d9c_1                 conda-forge
  r-cyclocomp                           1.1.1           r43hc72bb7e_1                 conda-forge
  r-data.table                          1.17.8          r43hf793dc1_0                 conda-forge
  r-dbi                                 1.2.3           r43hc72bb7e_1                 conda-forge
  r-dbplyr                              2.5.0           r43hc72bb7e_1                 conda-forge
  r-ddrtree                             0.1.5           r43h7d3bd7d_1007              conda-forge
  r-deldir                              2.0_4           r43h5b510ea_1                 conda-forge
  r-deriv                               4.2.0           r43hc72bb7e_0                 conda-forge
  r-desc                                1.4.3           r43hc72bb7e_1                 conda-forge
  r-devtools                            2.4.5           r43hc72bb7e_3                 conda-forge
  r-diagram                             1.6.5           r43ha770c72_3                 conda-forge
  r-dials                               1.4.1           r43hc72bb7e_0                 conda-forge
  r-dicedesign                          1.10            r43hc1cf72c_1                 conda-forge
  r-dichromat                           2.0_0.1         r43ha770c72_3                 conda-forge
  r-diffobj                             0.3.6           r43hdd76399_0                 conda-forge
  r-digest                              0.6.37          r43h6170684_0                 conda-forge
  r-doby                                4.7.0           r43hc72bb7e_0                 conda-forge
  r-docopt                              0.7.2           r43hc72bb7e_0                 conda-forge
  r-dofuture                            1.1.2           r43hc72bb7e_0                 conda-forge
  r-doparallel                          1.0.17          r43hc72bb7e_3                 conda-forge
  r-dotcall64                           1.2             r43h6e524ba_0                 conda-forge
  r-downlit                             0.4.4           r43hc72bb7e_1                 conda-forge
  r-dplyr                               1.1.4           r43h6170684_1                 conda-forge
  r-dqrng                               0.3.2           r43h6170684_1                 conda-forge
  r-dtplyr                              1.3.1           r43hc72bb7e_2                 conda-forge
  r-e1071                               1.7_16          r43h21d2c02_0                 conda-forge
  r-ellipsis                            0.3.2           r43hc1cf72c_3                 conda-forge
  r-emdbook                             1.3.14          r43hc72bb7e_0                 conda-forge
  r-etrunct                             0.1             r43hc72bb7e_1006              conda-forge
  r-evaluate                            1.0.4           r43hc72bb7e_0                 conda-forge
  r-fansi                               1.0.6           r43hc1cf72c_1                 conda-forge
  r-farver                              2.1.2           r43h6170684_1                 conda-forge
  r-fastcluster                         1.3.0           r43h5ad3122_0                 conda-forge
  r-fastdummies                         1.7.5           r43hc72bb7e_0                 conda-forge
  r-fastica                             1.2_7           r43h309c413_1                 conda-forge
  r-fastmap                             1.2.0           r43h6170684_1                 conda-forge
  r-fastmatch                           1.1_6           r43hdd76399_0                 conda-forge
  r-filelock                            1.0.3           r43hc1cf72c_1                 conda-forge
  r-fitdistrplus                        1.2_4           r43hc72bb7e_0                 conda-forge
  r-fnn                                 1.1.4.1         r43h08b74da_1                 conda-forge
  r-fontawesome                         0.5.3           r43hc72bb7e_0                 conda-forge
  r-forcats                             1.0.0           r43hc72bb7e_2                 conda-forge
  r-foreach                             1.5.2           r43hc72bb7e_3                 conda-forge
  r-forecast                            8.24.0          r43headdeea_0                 conda-forge
  r-formatr                             1.14            r43hc72bb7e_2                 conda-forge
  r-formula                             1.2_5           r43hc72bb7e_2                 conda-forge
  r-fracdiff                            1.5_3           r43h7ec8b4a_1                 conda-forge
  r-fs                                  1.6.6           r43h21d2c02_0                 conda-forge
  r-furrr                               0.3.1           r43hc72bb7e_3                 conda-forge
  r-futile.logger                       1.4.3           r43hc72bb7e_1006              conda-forge
  r-futile.options                      1.0.1           r43hc72bb7e_1005              conda-forge
  r-future                              1.67.0          r43h785f33e_0                 conda-forge
  r-future.apply                        1.20.0          r43hc72bb7e_0                 conda-forge
  r-gameofthrones                       1.0.2           r43hc72bb7e_4                 conda-forge
  r-gargle                              1.5.2           r43h785f33e_1                 conda-forge
  r-gbrd                                0.4.12          r43hc72bb7e_1                 conda-forge
  r-generics                            0.1.4           r43hc72bb7e_0                 conda-forge
  r-gert                                2.1.4           r43hd9c74a6_0                 conda-forge
  r-getoptlong                          1.0.5           r43hc72bb7e_3                 conda-forge
  r-ggally                              2.3.0           r43hc72bb7e_0                 conda-forge
  r-ggbeeswarm                          0.7.2           r43hc72bb7e_2                 conda-forge
  r-ggforce                             0.5.0           r43h21d2c02_0                 conda-forge
  r-ggplot2                             3.5.2           r43hc72bb7e_0                 conda-forge
  r-ggpubr                              0.6.1           r43hc72bb7e_0                 conda-forge
  r-ggraph                              2.2.1           r43h21d2c02_1                 conda-forge
  r-ggrastr                             1.0.2           r43hc72bb7e_2                 conda-forge
  r-ggrepel                             0.9.6           r43h21d2c02_0                 conda-forge
  r-ggridges                            0.5.6           r43hc72bb7e_1                 conda-forge
  r-ggsci                               3.2.0           r43hc72bb7e_1                 conda-forge
  r-ggsignif                            0.6.4           r43hc72bb7e_2                 conda-forge
  r-ggstats                             0.10.0          r43hc72bb7e_0                 conda-forge
  r-ggthemes                            5.1.0           r43hc72bb7e_1                 conda-forge
  r-gh                                  1.5.0           r43hc72bb7e_0                 conda-forge
  r-gitcreds                            0.1.2           r43hc72bb7e_3                 conda-forge
  r-globaloptions                       0.1.2           r43ha770c72_3                 conda-forge
  r-globals                             0.18.0          r43hc72bb7e_0                 conda-forge
  r-glue                                1.8.0           r43hdd76399_0                 conda-forge
  r-goftest                             1.2_3           r43hc1cf72c_3                 conda-forge
  r-googledrive                         2.1.1           r43hc72bb7e_2                 conda-forge
  r-googlesheets4                       1.1.1           r43h785f33e_2                 conda-forge
  r-gower                               1.0.1           r43hc1cf72c_2                 conda-forge
  r-gpfit                               1.0_9           r43hc72bb7e_0                 conda-forge
  r-gplots                              3.2.0           r43hc72bb7e_0                 conda-forge
  r-graphlayouts                        1.2.2           r43h9d76b47_0                 conda-forge
  r-gridextra                           2.3             r43hc72bb7e_1006              conda-forge
  r-gtable                              0.3.6           r43hc72bb7e_0                 conda-forge
  r-gtools                              3.9.5           r43hc1cf72c_1                 conda-forge
  r-hardhat                             1.4.1           r43hc72bb7e_0                 conda-forge
  r-harrypotter                         2.1.1           r43hc72bb7e_4                 conda-forge
  r-haven                               2.5.5           r43hb62f08c_0                 conda-forge
  r-here                                1.0.1           r43hc72bb7e_3                 conda-forge
  r-hexbin                              1.28.5          r43h6e524ba_0                 conda-forge
  r-highr                               0.11            r43hc72bb7e_1                 conda-forge
  r-hms                                 1.1.3           r43hc72bb7e_2                 conda-forge
  r-htmltools                           0.5.8.1         r43h6170684_1                 conda-forge
  r-htmlwidgets                         1.6.4           r43h785f33e_3                 conda-forge
  r-httpuv                              1.6.15          r43h6170684_1                 conda-forge
  r-httr                                1.4.7           r43hc72bb7e_1                 conda-forge
  r-httr2                               1.2.1           r43hc72bb7e_0                 conda-forge
  r-ica                                 1.0_3           r43hc72bb7e_3                 conda-forge
  r-ids                                 1.0.1           r43hc72bb7e_4                 conda-forge
  r-igraph                              2.0.3           r43hab644cc_1                 conda-forge
  r-infer                               1.0.9           r43hc72bb7e_0                 conda-forge
  r-ini                                 0.3.1           r43hc72bb7e_1006              conda-forge
  r-invgamma                            1.2             r43hc72bb7e_0                 conda-forge
  r-ipred                               0.9_15          r43hc1cf72c_1                 conda-forge
  r-irdisplay                           1.1             r43hd8ed1ab_3                 conda-forge
  r-irkernel                            1.3.2           r43h785f33e_2                 conda-forge
  r-irlba                               2.3.5.1         r43h4469540_3                 conda-forge
  r-isoband                             0.2.7           r43h6170684_3                 conda-forge
  r-iterators                           1.0.14          r43hc72bb7e_3                 conda-forge
  r-jcolors                             0.0.5           r43hc72bb7e_1                 conda-forge
  r-jquerylib                           0.1.4           r43hc72bb7e_3                 conda-forge
  r-jsonlite                            2.0.0           r43hdd76399_0                 conda-forge
  r-kernsmooth                          2.23_26         r43h65a6711_0                 conda-forge
  r-knitr                               1.50            r43hc72bb7e_0                 conda-forge
  r-labeling                            0.4.3           r43hc72bb7e_1                 conda-forge
  r-labelled                            2.14.1          r43hc72bb7e_0                 conda-forge
  r-lambda.r                            1.2.4           r43hc72bb7e_4                 conda-forge
  r-languageserver                      0.3.16          r43hc1cf72c_1                 conda-forge
  r-later                               1.4.2           r43h08b74da_1                 conda-forge
  r-lattice                             0.22_7          r43hdd76399_0                 conda-forge
  r-lava                                1.8.1           r43hc72bb7e_0                 conda-forge
  r-lazyeval                            0.2.2           r43hc1cf72c_5                 conda-forge
  r-leidenbase                          0.1.32          r43h2f3616c_0                 conda-forge
  r-lhs                                 1.2.0           r43h6170684_0                 conda-forge
  r-lifecycle                           1.0.4           r43hc72bb7e_1                 conda-forge
  r-lintr                               3.2.0           r43hc72bb7e_0                 conda-forge
  r-listenv                             0.9.1           r43hc72bb7e_1                 conda-forge
  r-lme4                                1.1_37          r43h21d2c02_0                 conda-forge
  r-lmtest                              0.9_40          r43h5b510ea_3                 conda-forge
  r-locfit                              1.5_9.12        r43habd023f_0                 conda-forge
  r-lubridate                           1.9.4           r43hdd76399_0                 conda-forge
  r-magrittr                            2.0.3           r43hc1cf72c_3                 conda-forge
  r-mapproj                             1.2.12          r43habd023f_0                 conda-forge
  r-maps                                3.4.3           r43hdd76399_0                 conda-forge
  r-mass                                7.3_60.0.1      r43hc1cf72c_1                 conda-forge
  r-matrix                              1.6_5           r43h4469540_1                 conda-forge
  r-matrixmodels                        0.5_4           r43hc72bb7e_0                 conda-forge
  r-matrixstats                         1.5.0           r43hdd76399_0                 conda-forge
  r-memoise                             2.0.1           r43hc72bb7e_3                 conda-forge
  r-mgcv                                1.9_3           r43h309c413_0                 conda-forge
  r-microbenchmark                      1.5.0           r43hdd76399_0                 conda-forge
  r-mime                                0.13            r43hdd76399_0                 conda-forge
  r-miniui                              0.1.2           r43hc72bb7e_0                 conda-forge
  r-minqa                               1.2.8           r43h80bb91a_0                 conda-forge
  r-mixsqp                              0.3_54          r43h0760086_3                 conda-forge
  r-modeldata                           1.5.0           r43hc72bb7e_0                 conda-forge
  r-modelenv                            0.2.0           r43hc72bb7e_0                 conda-forge
  r-modelmetrics                        1.2.2.2         r43h6170684_4                 conda-forge
  r-modelr                              0.1.11          r43hc72bb7e_2                 conda-forge
  r-munsell                             0.5.1           r43hc72bb7e_1                 conda-forge
  r-mvtnorm                             1.3_3           r43hbd95984_0                 conda-forge
  r-nlme                                3.1_168         r43h6e524ba_0                 conda-forge
  r-nloptr                              2.2.1           r43h691c767_0                 conda-forge
  r-nnet                                7.3_20          r43hdd76399_0                 conda-forge
  r-numderiv                            2016.8_1.1      r43hc72bb7e_6                 conda-forge
  r-nycflights13                        1.0.2           r43h785f33e_4                 conda-forge
  r-oompabase                           3.2.9           r43hc72bb7e_4                 conda-forge
  r-openssl                             2.3.3           r43hdd99bf7_0                 conda-forge
  r-paletteer                           1.6.0           r43hc72bb7e_1                 conda-forge
  r-palr                                0.4.0           r43hc72bb7e_1                 conda-forge
  r-pals                                1.10            r43hc72bb7e_0                 conda-forge
  r-paralleldist                        0.2.6           r43h9eb5c89_3                 conda-forge
  r-parallelly                          1.45.1          r43h0557e7b_0                 conda-forge
  r-parsnip                             1.3.2           r43hc72bb7e_0                 conda-forge
  r-patchwork                           1.3.1           r43hc72bb7e_0                 conda-forge
  r-pbapply                             1.7_4           r43hc72bb7e_0                 conda-forge
  r-pbdzmq                              0.3_14          r43h96295fe_0                 conda-forge
  r-pbkrtest                            0.5.5           r43hc72bb7e_0                 conda-forge
  r-pheatmap                            1.0.13          r43hc72bb7e_0                 conda-forge
  r-pillar                              1.11.0          r43hc72bb7e_0                 conda-forge
  r-pkgbuild                            1.4.8           r43hc72bb7e_0                 conda-forge
  r-pkgconfig                           2.0.3           r43hc72bb7e_4                 conda-forge
  r-pkgdown                             2.1.3           r43hc72bb7e_0                 conda-forge
  r-pkgload                             1.4.0           r43hc72bb7e_0                 conda-forge
  r-plogr                               0.2.0           r43hc72bb7e_1006              conda-forge
  r-plotly                              4.11.0          r43hc72bb7e_0                 conda-forge
  r-plyr                                1.8.9           r43h08b74da_2                 conda-forge
  r-png                                 0.1_8           r43hb81c312_2                 conda-forge
  r-polyclip                            1.10_7          r43h6170684_0                 conda-forge
  r-polynom                             1.4_1           r43hc72bb7e_3                 conda-forge
  r-praise                              1.0.0           r43hc72bb7e_1008              conda-forge
  r-prettyunits                         1.2.0           r43hc72bb7e_1                 conda-forge
  r-prismatic                           1.1.2           r43hc72bb7e_1                 conda-forge
  r-proc                                1.19.0.1        r43h08b74da_0                 conda-forge
  r-processx                            3.8.6           r43hdd76399_0                 conda-forge
  r-prodlim                             2025.04.28      r43h21d2c02_0                 conda-forge
  r-profvis                             0.4.0           r43hdd76399_0                 conda-forge
  r-progress                            1.2.3           r43hc72bb7e_1                 conda-forge
  r-progressr                           0.15.1          r43hc72bb7e_0                 conda-forge
  r-promises                            1.3.2           r43h21d2c02_0                 conda-forge
  r-proxy                               0.4_27          r43hc1cf72c_3                 conda-forge
  r-ps                                  1.9.1           r43hdd76399_0                 conda-forge
  r-purrr                               1.1.0           r43h0557e7b_0                 conda-forge
  r-qlcmatrix                           0.9.9           r43hc72bb7e_0                 conda-forge
  r-quadprog                            1.5_8           r43h34e7ce4_6                 conda-forge
  r-quantmod                            0.4.28          r43hc72bb7e_0                 conda-forge
  r-quantreg                            6.1             r43h80d6815_0                 conda-forge
  r-r.cache                             0.17.0          r43hc72bb7e_0                 conda-forge
  r-r.methodss3                         1.8.2           r43hc72bb7e_3                 conda-forge
  r-r.oo                                1.27.1          r43hc72bb7e_0                 conda-forge
  r-r.utils                             2.13.0          r43hc72bb7e_0                 conda-forge
  r-r6                                  2.6.1           r43hc72bb7e_0                 conda-forge
  r-ragg                                1.4.0           r43h2f297d8_0                 conda-forge
  r-randomforest                        4.7_1.2         r43h6e524ba_0                 conda-forge
  r-rann                                2.6.2           r43h21d2c02_0                 conda-forge
  r-rappdirs                            0.3.3           r43hc1cf72c_3                 conda-forge
  r-rbibutils                           2.3             r43hdd76399_0                 conda-forge
  r-rcmdcheck                           1.4.0           r43h785f33e_3                 conda-forge
  r-rcolorbrewer                        1.1_3           r43h785f33e_3                 conda-forge
  r-rcpp                                1.1.0           r43h21d2c02_0                 conda-forge
  r-rcppannoy                           0.0.22          r43h6170684_1                 conda-forge
  r-rcpparmadillo                       14.6.0_1        r43h9e3ff46_0                 conda-forge
  r-rcppeigen                           0.3.4.0.2       r43h9eb5c89_0                 conda-forge
  r-rcpphnsw                            0.6.0           r43h6170684_1                 conda-forge
  r-rcppml                              0.3.7           r43h9d76b47_3                 conda-forge
  r-rcppnumerical                       0.6_0           r43h6170684_1                 conda-forge
  r-rcppparallel                        5.1.9           r43h21d2c02_0                 conda-forge
  r-rcppprogress                        0.4.2           r43hc72bb7e_4                 conda-forge
  r-rcpptoml                            0.2.3           r43h9d76b47_0                 conda-forge
  r-rcurl                               1.98_1.16       r43ha5cee84_1                 conda-forge
  r-rdpack                              2.6.4           r43hc72bb7e_0                 conda-forge
  r-readr                               2.1.5           r43h6170684_1                 conda-forge
  r-readxl                              1.4.5           r43h1bf9921_0                 conda-forge
  r-recipes                             1.3.1           r43hc72bb7e_0                 conda-forge
  r-reformulas                          0.4.1           r43hc72bb7e_0                 conda-forge
  r-rematch                             2.0.0           r43hc72bb7e_1                 conda-forge
  r-rematch2                            2.1.2           r43hc72bb7e_4                 conda-forge
  r-remotes                             2.5.0           r43hc72bb7e_1                 conda-forge
  r-repr                                1.1.7           r43h785f33e_1                 conda-forge
  r-reprex                              2.1.1           r43hc72bb7e_1                 conda-forge
  r-reshape2                            1.4.4           r43h6170684_4                 conda-forge
  r-reticulate                          1.43.0          r43h08b74da_0                 conda-forge
  r-rex                                 1.2.1           r43hc72bb7e_3                 conda-forge
  r-rgl                                 1.3.24          r43hb630428_0                 conda-forge
  r-rjson                               0.2.23          r43h9d76b47_0                 conda-forge
  r-rlang                               1.1.6           r43h21d2c02_0                 conda-forge
  r-rmarkdown                           2.29            r43hc72bb7e_0                 conda-forge
  r-rocr                                1.0_11          r43h4571c7f_4                 conda-forge
  r-rodbc                               1.3_26          r43hf488e41_0                 conda-forge
  r-roxygen2                            7.3.2           r43h6170684_1                 conda-forge
  r-rpart                               4.1.24          r43hdd76399_0                 conda-forge
  r-rprojroot                           2.1.0           r43hc72bb7e_0                 conda-forge
  r-rsample                             1.3.1           r43hc72bb7e_0                 conda-forge
  r-rspectra                            0.16_2          r43h9e3ff46_1                 conda-forge
  r-rsqlite                             2.4.2           r43h08b74da_0                 conda-forge
  r-rstatix                             0.7.2           r43hc72bb7e_2                 conda-forge
  r-rstudioapi                          0.17.1          r43hc72bb7e_0                 conda-forge
  r-rsvd                                1.0.5           r43hc72bb7e_2                 conda-forge
  r-rtsne                               0.17            r43h459e73b_2                 conda-forge
  r-runit                               0.4.33.1        r43hc72bb7e_0                 conda-forge
  r-rversions                           2.1.2           r43hc72bb7e_3                 conda-forge
  r-rvest                               1.0.4           r43hc72bb7e_1                 conda-forge
  r-s7                                  0.2.0           r43hf488e41_0                 conda-forge
  r-sass                                0.4.10          r43h21d2c02_0                 conda-forge
  r-scales                              1.4.0           r43hc72bb7e_0                 conda-forge
  r-scattermore                         1.2             r43h6170684_3                 conda-forge
  r-scico                               1.5.0           r43hc72bb7e_1                 conda-forge
  r-sctransform                         0.4.2           r43h36ba1ed_0                 conda-forge
  r-selectr                             0.4_2           r43hc72bb7e_4                 conda-forge
  r-sessioninfo                         1.2.3           r43hc72bb7e_0                 conda-forge
  r-seurat                              5.3.0           r43h21d2c02_0                 conda-forge
  r-seuratobject                        5.1.0           r43h21d2c02_0                 conda-forge
  r-sfd                                 0.1.0           r43hc72bb7e_1                 conda-forge
  r-shape                               1.4.6.1         r43ha770c72_1                 conda-forge
  r-shiny                               1.11.1          r43h785f33e_0                 conda-forge
  r-sitmo                               2.0.2           r43h6170684_3                 conda-forge
  r-slam                                0.1_55          r43hb34c024_0                 conda-forge
  r-slider                              0.3.2           r43h21d2c02_0                 conda-forge
  r-snow                                0.4_4           r43hc72bb7e_3                 conda-forge
  r-sourcetools                         0.1.7_1         r43h6170684_2                 conda-forge
  r-sp                                  2.2_0           r43hdd76399_0                 conda-forge
  r-spam                                2.11_1          r43hc079609_0                 conda-forge
  r-sparsem                             1.84_2          r43h5b510ea_0                 conda-forge
  r-sparsesvd                           0.2_2           r43hf571b26_2                 conda-forge
  r-sparsevctrs                         0.3.4           r43hdd76399_0                 conda-forge
  r-spatstat.data                       3.1_6           r43hc72bb7e_0                 conda-forge
  r-spatstat.explore                    3.5_2           r43h0557e7b_0                 conda-forge
  r-spatstat.geom                       3.5_0           r43h0557e7b_0                 conda-forge
  r-spatstat.random                     3.4_1           r43h21d2c02_0                 conda-forge
  r-spatstat.sparse                     3.1_0           r43hc1cf72c_1                 conda-forge
  r-spatstat.univar                     3.1_4           r43h0557e7b_0                 conda-forge
  r-spatstat.utils                      3.1_5           r43h0557e7b_0                 conda-forge
  r-squarem                             2021.1          r43hc72bb7e_3                 conda-forge
  r-statmod                             1.5.0           r43h41730c0_2                 conda-forge
  r-stringi                             1.8.7           r43h3606096_0                 conda-forge
  r-stringr                             1.5.1           r43h785f33e_1                 conda-forge
  r-styler                              1.10.3          r43hc72bb7e_1                 conda-forge
  r-survival                            3.8_3           r43hdd76399_0                 conda-forge
  r-sys                                 3.4.3           r43hdd76399_0                 conda-forge
  r-systemfonts                         1.2.3           r43h8cf6c7d_0                 conda-forge
  r-tensor                              1.5.1           r43hc72bb7e_0                 conda-forge
  r-testthat                            3.2.3           r43h08b74da_1                 conda-forge
  r-textshaping                         1.0.1           r43h8f250d8_0                 conda-forge
  r-tibble                              3.3.0           r43hdd76399_0                 conda-forge
  r-tidygraph                           1.3.0           r43h6170684_1                 conda-forge
  r-tidymodels                          1.3.0           r43hc72bb7e_0                 conda-forge
  r-tidyr                               1.3.1           r43h6170684_1                 conda-forge
  r-tidyselect                          1.2.1           r43hc72bb7e_1                 conda-forge
  r-tidyverse                           2.0.0           r43h785f33e_2                 conda-forge
  r-timechange                          0.3.0           r43h6170684_1                 conda-forge
  r-timedate                            4041.110        r43hc72bb7e_0                 conda-forge
  r-tinytex                             0.57            r43hc72bb7e_0                 conda-forge
  r-truncnorm                           1.0_9           r43habd023f_4                 conda-forge
  r-tseries                             0.10_58         r43h65a6711_0                 conda-forge
  r-ttr                                 0.24.4          r43hc1cf72c_1                 conda-forge
  r-tune                                1.3.0           r43hc72bb7e_1                 conda-forge
  r-tweenr                              2.0.3           r43h6170684_1                 conda-forge
  r-tzdb                                0.5.0           r43h21d2c02_0                 conda-forge
  r-urca                                1.3_4           r43h5b510ea_1                 conda-forge
  r-urlchecker                          1.0.1           r43hc72bb7e_3                 conda-forge
  r-usethis                             3.1.0           r43hc72bb7e_0                 conda-forge
  r-utf8                                1.2.6           r43hdd76399_0                 conda-forge
  r-uuid                                1.2_1           r43hc1cf72c_0                 conda-forge
  r-uwot                                0.2.3           r43h21d2c02_0                 conda-forge
  r-vctrs                               0.6.5           r43h6170684_1                 conda-forge
  r-vgam                                1.1_13          r43ha805bf2_0                 conda-forge
  r-vipor                               0.4.7           r43hc72bb7e_1                 conda-forge
  r-viridis                             0.6.5           r43hc72bb7e_1                 conda-forge
  r-viridislite                         0.4.2           r43hc72bb7e_2                 conda-forge
  r-vroom                               1.6.5           r43h6170684_1                 conda-forge
  r-waldo                               0.6.2           r43hc72bb7e_0                 conda-forge
  r-warp                                0.2.1           r43hc1cf72c_1                 conda-forge
  r-whisker                             0.4.1           r43hc72bb7e_2                 conda-forge
  r-withr                               3.0.2           r43hc72bb7e_0                 conda-forge
  r-workflows                           1.2.0           r43hc72bb7e_0                 conda-forge
  r-workflowsets                        1.1.1           r43h785f33e_0                 conda-forge
  r-writexl                             1.5.4           r43he45995e_0                 conda-forge
  r-xfun                                0.52            r43h21d2c02_0                 conda-forge
  r-xml                                 3.99_0.17       r43hed34aec_2                 conda-forge
  r-xml2                                1.3.8           r43hd000c85_0                 conda-forge
  r-xmlparsedata                        1.0.5           r43hc72bb7e_3                 conda-forge
  r-xopen                               1.0.1           r43hc72bb7e_1                 conda-forge
  r-xtable                              1.8_4           r43hc72bb7e_6                 conda-forge
  r-xts                                 0.14.1          r43hdd76399_0                 conda-forge
  r-yaml                                2.3.10          r43hc1cf72c_0                 conda-forge
  r-yardstick                           1.3.2           r43hdd76399_0                 conda-forge
  r-zip                                 2.3.3           r43hdd76399_0                 conda-forge
  r-zoo                                 1.8_14          r43hdd76399_0                 conda-forge
  rav1e                                 0.7.1           ha3529ed_3                    conda-forge
  rdma-core                             58.0            h1d056c8_0                    conda-forge
  re2                                   2025.06.26      haa97905_0                    conda-forge
  readfcs                               1.1.8           pyhd8ed1ab_0                  conda-forge
  readline                              8.2             h8382b9d_2                    conda-forge
  referencing                           0.36.2          pyh29332c3_0                  conda-forge
  reproc                                14.2.5.post0    h86ecc28_0                    conda-forge
  reproc-cpp                            14.2.5.post0    h5ad3122_0                    conda-forge
  requests                              2.32.4          pyhd8ed1ab_0                  conda-forge
  requests-cache                        0.4.13          pypi_0                        pypi
  requests_cache                        0.4.13          py_0                          conda-forge
  rfc3339-validator                     0.1.4           pyhd8ed1ab_1                  conda-forge
  rfc3986-validator                     0.1.1           pyh9f0ad1d_0                  conda-forge
  rfc3987-syntax                        1.1.0           pyhe01879c_1                  conda-forge
  rich                                  14.1.0          pyhe01879c_0                  conda-forge
  roman-numerals-py                     3.1.0           pyhd8ed1ab_0                  conda-forge
  rpds-py                               0.26.0          py312hf05e714_0               conda-forge
  rpsbproc                              0.5.0           h7645e38_3                    bioconda
  rpy2                                  3.5.11          py312r43h3e17d05_3            conda-forge
  ruamel.yaml                           0.18.14         py312hb2c0f52_0               conda-forge
  ruamel.yaml.clib                      0.2.8           py312hb2c0f52_1               conda-forge
  ruff                                  0.12.7          ha8c5b7e_0                    conda-forge
  s2n                                   1.5.11          h3caee7a_0                    conda-forge
  s3fs                                  2025.7.0        pypi_0                        pypi
  scalapack                             2.2.0           h06dcbe5_4                    conda-forge
  scanorama                             1.7.4           pyhdfd78af_0                  bioconda
  scanpy                                1.11.4          pyhd8ed1ab_0                  conda-forge
  scikit-image                          0.25.2          py312ha2895bd_1               conda-forge
  scikit-learn                          1.7.1           py312hb982b15_0               conda-forge
  scikit-misc                           0.5.1           pypi_0                        pypi
  scipy                                 1.16.0          py312h0aa5eff_0               conda-forge
  scrublet                              0.2.3           pyh5e36f6f_1                  bioconda
  scvelo                                0.3.3           pyhd8ed1ab_0                  conda-forge
  scvi-tools                            1.3.3           pyhd8ed1ab_0                  conda-forge
  sdl2                                  2.32.54         h5ad3122_0                    conda-forge
  sdl3                                  3.2.14          h7e2c5d6_0                    conda-forge
  seaborn                               0.13.2          hd8ed1ab_3                    conda-forge
  seaborn-base                          0.13.2          pyhd8ed1ab_3                  conda-forge
  sed                                   4.9             hd4cd8d4_0                    conda-forge
  send2trash                            1.8.3           pyh0d859eb_1                  conda-forge
  session-info                          1.0.0           pyhd8ed1ab_0                  conda-forge
  session-info2                         0.2             pyhd8ed1ab_0                  conda-forge
  setuptools                            80.9.0          pyhff2d567_0                  conda-forge
  shapely                               2.1.1           py312he072a05_0               conda-forge
  shellingham                           1.5.4           pyhd8ed1ab_1                  conda-forge
  simdjson                              3.13.0          h17cf362_0                    conda-forge
  simpervisor                           1.0.0           pyhd8ed1ab_1                  conda-forge
  simplegeneric                         0.8.1           pyhd8ed1ab_2                  conda-forge
  sip                                   6.12.0          py312h3178705_0               conda-forge
  six                                   1.17.0          pyhe01879c_1                  conda-forge
  sleef                                 3.8             h8fb0607_0                    conda-forge
  slepc                                 3.21.2          real_h10bfa42_300             conda-forge
  slepc4py                              3.21.2          py312h9fecd4f_0               conda-forge
  slicerator                            1.1.0           pyhd8ed1ab_1                  conda-forge
  smmap                                 5.0.2           pyhd8ed1ab_0                  conda-forge
  snappy                                1.2.2           he774c54_0                    conda-forge
  sniffio                               1.3.1           pyhd8ed1ab_1                  conda-forge
  snowballstemmer                       3.0.1           pyhd8ed1ab_0                  conda-forge
  sortedcontainers                      2.4.0           pyhd8ed1ab_1                  conda-forge
  soupsieve                             2.7             pyhd8ed1ab_0                  conda-forge
  sparse                                0.17.0          pyhcf101f3_0                  conda-forge
  spatial-image                         1.1.0           pyhd8ed1ab_1                  conda-forge
  spatial_image                         1.2.2           pypi_0                        pypi
  spatialdata                           0.4.0           pyhd8ed1ab_0                  conda-forge
  spatialdata-io                        0.2.0           pyhd8ed1ab_0                  conda-forge
  spatialdata-plot                      0.2.10          pyhd8ed1ab_0                  conda-forge
  sphinx                                8.2.3           pyhd8ed1ab_0                  conda-forge
  sphinxcontrib-applehelp               2.0.0           pyhd8ed1ab_1                  conda-forge
  sphinxcontrib-devhelp                 2.0.0           pyhd8ed1ab_1                  conda-forge
  sphinxcontrib-htmlhelp                2.1.0           pyhd8ed1ab_1                  conda-forge
  sphinxcontrib-jsmath                  1.0.1           pyhd8ed1ab_1                  conda-forge
  sphinxcontrib-qthelp                  2.0.0           pyhd8ed1ab_1                  conda-forge
  sphinxcontrib-serializinghtml         1.1.10          pyhd8ed1ab_1                  conda-forge
  sqlalchemy                            2.0.42          py312hefbd42c_0               conda-forge
  sqlite                                3.50.4          he8854b5_0                    conda-forge
  squidpy                               1.6.5           pyhd8ed1ab_0                  conda-forge
  stack_data                            0.6.3           pyhd8ed1ab_1                  conda-forge
  statsmodels                           0.14.5          py312h5beaf2f_0               conda-forge
  stdlib-list                           0.11.1          pyhd8ed1ab_0                  conda-forge
  suitesparse                           7.8.3           ss783_hc535679                conda-forge
  superlu                               7.0.1           h8effc92_0                    conda-forge
  superlu_dist                          9.1.0           h34d569a_0                    conda-forge
  superqt                               0.7.5           pyhb6d5dde_0                  conda-forge
  svt-av1                               3.0.2           h5ad3122_0                    conda-forge
  sympy                                 1.14.0          pyh2585a3b_105                conda-forge
  sysroot_linux-aarch64                 2.34            h96c1060_2                    conda-forge
  tangram-sc                            1.0.4           pypi_0                        pypi
  tapi                                  1300.6.5        h1d056c8_0                    conda-forge
  tbb                                   2022.2.0        h8f856e4_0                    conda-forge
  tblib                                 3.1.0           pyhd8ed1ab_0                  conda-forge
  tensorboard                           2.20.0          pyhe01879c_0                  conda-forge
  tensorboard-data-server               0.7.0           py312hbefda5e_2               conda-forge
  tensorstore                           0.1.65          py312h4fca0cd_5               conda-forge
  terminado                             0.18.1          pyh0d859eb_0                  conda-forge
  texttable                             1.7.0           pyhd8ed1ab_1                  conda-forge
  threadpoolctl                         3.6.0           pyhecae5ae_0                  conda-forge
  tifffile                              2025.6.11       pyhd8ed1ab_0                  conda-forge
  tinycss2                              1.4.0           pyhd8ed1ab_0                  conda-forge
  tk                                    8.6.13          noxft_h5688188_102            conda-forge
  tktable                               2.10            h89546af_7                    conda-forge
  toml                                  0.10.2          pyhd8ed1ab_1                  conda-forge
  tomli                                 2.2.1           pyhe01879c_2                  conda-forge
  tomli-w                               1.2.0           pyhd8ed1ab_0                  conda-forge
  tomlkit                               0.13.3          pyha770c72_0                  conda-forge
  toolz                                 1.0.0           pyhd8ed1ab_1                  conda-forge
  toposort                              1.10            pyhd8ed1ab_1                  conda-forge
  torchmetrics                          1.8.0           pyhd8ed1ab_0                  conda-forge
  tornado                               6.5.1           py312h52516f5_0               conda-forge
  tqdm                                  4.67.1          pyhd8ed1ab_1                  conda-forge
  traitlets                             5.14.3          pyhd8ed1ab_1                  conda-forge
  truststore                            0.10.3          pyhe01879c_0                  conda-forge
  typeguard                             4.4.4           pyhd8ed1ab_0                  conda-forge
  typer                                 0.16.0          pyh167b9f4_0                  conda-forge
  typer-slim                            0.16.0          pyhe01879c_0                  conda-forge
  typer-slim-standard                   0.16.0          hf964461_0                    conda-forge
  types-python-dateutil                 2.9.0.20250708  pyhd8ed1ab_0                  conda-forge
  typing-extensions                     4.14.1          h4440ef1_0                    conda-forge
  typing-inspection                     0.4.1           pyhd8ed1ab_0                  conda-forge
  typing_extensions                     4.14.1          pyhe01879c_0                  conda-forge
  typing_utils                          0.1.0           pyhd8ed1ab_1                  conda-forge
  tzdata                                2025b           h78e105d_0                    conda-forge
  tzlocal                               5.3             py312h996f985_0               conda-forge
  ucx                                   1.18.1          h5efb5a8_2                    conda-forge
  umap-learn                            0.5.9.post2     py312h996f985_0               conda-forge
  unicodedata2                          16.0.0          py312hb2c0f52_0               conda-forge
  unixodbc                              2.3.12          h7b6a552_0                    conda-forge
  untokenize                            0.1.1           pyhd8ed1ab_2                  conda-forge
  uri-template                          1.3.0           pyhd8ed1ab_1                  conda-forge
  uriparser                             0.9.8           h0a1ffab_0                    conda-forge
  urllib3                               2.5.0           pyhd8ed1ab_0                  conda-forge
  validators                            0.35.0          pyhd8ed1ab_0                  conda-forge
  vispy                                 0.14.3          py312h6461b44_1               conda-forge
  vsearch                               2.30.0          h7645e38_0                    bioconda
  wayland                               1.24.0          h698ed42_0                    conda-forge
  wcwidth                               0.2.13          pyhd8ed1ab_1                  conda-forge
  webcolors                             24.11.1         pyhd8ed1ab_0                  conda-forge
  webencodings                          0.5.1           pyhd8ed1ab_3                  conda-forge
  websocket-client                      1.8.0           pyhd8ed1ab_1                  conda-forge
  werkzeug                              3.1.3           pyhd8ed1ab_1                  conda-forge
  wget                                  1.21.4          h3861a24_0                    conda-forge
  wheel                                 0.45.1          pyhd8ed1ab_1                  conda-forge
  widgetsnbextension                    4.0.14          pyhd8ed1ab_0                  conda-forge
  wrapt                                 1.17.2          py312hb2c0f52_0               conda-forge
  x264                                  1!164.3095      h4e544f5_2                    conda-forge
  x265                                  3.5             hdd96247_3                    conda-forge
  xarray                                2024.11.0       pyhd8ed1ab_0                  conda-forge
  xarray-dataclass                      3.0.0           pypi_0                        pypi
  xarray-dataclasses                    1.9.1           pyhd8ed1ab_1                  conda-forge
  xarray-datatree                       0.0.14          pyhd8ed1ab_0                  conda-forge
  xarray-schema                         0.0.3           pyhd8ed1ab_0                  conda-forge
  xarray-spatial                        0.4.0           pyhd8ed1ab_1                  conda-forge
  xcb-util                              0.4.1           hca56bd8_2                    conda-forge
  xcb-util-image                        0.4.0           h5c728e9_2                    conda-forge
  xcb-util-keysyms                      0.4.1           h5c728e9_0                    conda-forge
  xcb-util-renderutil                   0.3.10          h5c728e9_0                    conda-forge
  xcb-util-wm                           0.4.2           h5c728e9_0                    conda-forge
  xerces-c                              3.2.5           h595f43b_2                    conda-forge
  xgboost                               3.0.3           cpu_pyhb39878e_0              conda-forge
  xkeyboard-config                      2.45            h86ecc28_0                    conda-forge
  xlrd                                  2.0.1           pyhd8ed1ab_3                  conda-forge
  xmltodict                             0.14.2          pyhd8ed1ab_1                  conda-forge
  xorg-libice                           1.1.2           h86ecc28_0                    conda-forge
  xorg-libsm                            1.2.6           h0808dbd_0                    conda-forge
  xorg-libx11                           1.8.12          hca56bd8_0                    conda-forge
  xorg-libxau                           1.0.12          h86ecc28_0                    conda-forge
  xorg-libxcomposite                    0.4.6           h86ecc28_2                    conda-forge
  xorg-libxcursor                       1.2.3           h86ecc28_0                    conda-forge
  xorg-libxdamage                       1.1.6           h86ecc28_0                    conda-forge
  xorg-libxdmcp                         1.1.5           h57736b2_0                    conda-forge
  xorg-libxext                          1.3.6           h57736b2_0                    conda-forge
  xorg-libxfixes                        6.0.1           h57736b2_0                    conda-forge
  xorg-libxi                            1.8.2           h57736b2_0                    conda-forge
  xorg-libxrender                       0.9.12          h86ecc28_0                    conda-forge
  xorg-libxshmfence                     1.3.3           h86ecc28_0                    conda-forge
  xorg-libxt                            1.3.1           h57736b2_0                    conda-forge
  xorg-libxxf86vm                       1.1.6           h86ecc28_0                    conda-forge
  xsdata                                24.3.1          pyhd8ed1ab_0                  conda-forge
  xyzservices                           2025.4.0        pyhd8ed1ab_0                  conda-forge
  xz                                    5.8.1           h2dbfc1b_2                    conda-forge
  xz-gpl-tools                          5.8.1           h2dbfc1b_2                    conda-forge
  xz-tools                              5.8.1           h86ecc28_2                    conda-forge
  yaml                                  0.2.5           h80f16a2_3                    conda-forge
  yaml-cpp                              0.8.0           h5ad3122_0                    conda-forge
  yarl                                  1.20.1          py312hcc812fe_0               conda-forge
  yq                                    3.4.3           pyhe01879c_2                  conda-forge
  zarr                                  2.18.7          pyhd8ed1ab_0                  conda-forge
  zeromq                                4.3.5           h5efb499_7                    conda-forge
  zfp                                   1.0.1           h5ad3122_2                    conda-forge
  zict                                  3.0.0           pyhd8ed1ab_1                  conda-forge
  zipp                                  3.23.0          pyhd8ed1ab_0                  conda-forge
  zlib                                  1.3.1           h86ecc28_2                    conda-forge
  zlib-ng                               2.2.4           hf428078_0                    conda-forge
  zstandard                             0.23.0          py312hb2c0f52_2               conda-forge
  zstd                                  1.5.7           hbcf94c1_2                    conda-forge
```

## Apt Packages

`apt list --installed`:

```text
WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

Listing...
adduser/now 3.137ubuntu1 all [installed,local]
apt/now 2.8.3 arm64 [installed,local]
base-files/now 13ubuntu10.2 arm64 [installed,local]
base-passwd/now 3.6.3build1 arm64 [installed,local]
bash/now 5.2.21-2ubuntu4 arm64 [installed,local]
binutils-aarch64-linux-gnu/now 2.42-4ubuntu2.5 arm64 [installed,local]
binutils-common/now 2.42-4ubuntu2.5 arm64 [installed,local]
binutils/now 2.42-4ubuntu2.5 arm64 [installed,local]
bsdutils/now 1:2.39.3-9ubuntu6.3 arm64 [installed,local]
build-essential/now 12.10ubuntu1 arm64 [installed,local]
bzip2/now 1.0.8-5.1build0.1 arm64 [installed,local]
ca-certificates/now 20240203 all [installed,local]
cm-super-minimal/now 0.3.4-17 all [installed,local]
cm-super/now 0.3.4-17 all [installed,local]
coreutils/now 9.4-3ubuntu6 arm64 [installed,local]
cpp-13-aarch64-linux-gnu/now 13.3.0-6ubuntu2~24.04 arm64 [installed,local]
cpp-13/now 13.3.0-6ubuntu2~24.04 arm64 [installed,local]
cpp-aarch64-linux-gnu/now 4:13.2.0-7ubuntu1 arm64 [installed,local]
cpp/now 4:13.2.0-7ubuntu1 arm64 [installed,local]
curl/now 8.5.0-2ubuntu10.6 arm64 [installed,local]
dash/now 0.5.12-6ubuntu5 arm64 [installed,local]
debconf/now 1.5.86ubuntu1 all [installed,local]
debianutils/now 5.17build1 arm64 [installed,local]
diffutils/now 1:3.10-1build1 arm64 [installed,local]
dpkg-dev/now 1.22.6ubuntu6.1 all [installed,local]
dpkg/now 1.22.6ubuntu6.1 arm64 [installed,local]
dvipng/now 1.15-1.1 arm64 [installed,local]
e2fsprogs/now 1.47.0-2.4~exp1ubuntu4.1 arm64 [installed,local]
ffmpeg/now 7:6.1.1-3ubuntu5 arm64 [installed,local]
findutils/now 4.9.0-5build1 arm64 [installed,local]
fontconfig-config/now 2.15.0-1.1ubuntu2 arm64 [installed,local]
fontconfig/now 2.15.0-1.1ubuntu2 arm64 [installed,local]
fonts-dejavu-core/now 2.37-8 all [installed,local]
fonts-dejavu-extra/now 2.37-8 all [installed,local]
fonts-dejavu-mono/now 2.37-8 all [installed,local]
fonts-dejavu/now 2.37-8 all [installed,local]
fonts-liberation/now 1:2.1.5-3 all [installed,local]
fonts-lmodern/now 2.005-1 all [installed,local]
fonts-urw-base35/now 20200910-8 all [installed,local]
g++-13-aarch64-linux-gnu/now 13.3.0-6ubuntu2~24.04 arm64 [installed,local]
g++-13/now 13.3.0-6ubuntu2~24.04 arm64 [installed,local]
g++-aarch64-linux-gnu/now 4:13.2.0-7ubuntu1 arm64 [installed,local]
g++/now 4:13.2.0-7ubuntu1 arm64 [installed,local]
gcc-13-aarch64-linux-gnu/now 13.3.0-6ubuntu2~24.04 arm64 [installed,local]
gcc-13-base/now 13.3.0-6ubuntu2~24.04 arm64 [installed,local]
gcc-13/now 13.3.0-6ubuntu2~24.04 arm64 [installed,local]
gcc-14-base/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
gcc-aarch64-linux-gnu/now 4:13.2.0-7ubuntu1 arm64 [installed,local]
gcc/now 4:13.2.0-7ubuntu1 arm64 [installed,local]
gfortran-13-aarch64-linux-gnu/now 13.3.0-6ubuntu2~24.04 arm64 [installed,local]
gfortran-13/now 13.3.0-6ubuntu2~24.04 arm64 [installed,local]
gfortran-aarch64-linux-gnu/now 4:13.2.0-7ubuntu1 arm64 [installed,local]
gfortran/now 4:13.2.0-7ubuntu1 arm64 [installed,local]
ghostscript/now 10.02.1~dfsg1-0ubuntu7.7 arm64 [installed,local]
git-lfs/now 3.4.1-1ubuntu0.3 arm64 [installed,local]
git-man/now 1:2.43.0-1ubuntu7.3 all [installed,local]
git/now 1:2.43.0-1ubuntu7.3 arm64 [installed,local]
gpgv/now 2.4.4-2ubuntu17.3 arm64 [installed,local]
grep/now 3.11-4build1 arm64 [installed,local]
gzip/now 1.12-1ubuntu3.1 arm64 [installed,local]
hostname/now 3.23+nmu2ubuntu2 arm64 [installed,local]
init-system-helpers/now 1.66ubuntu1 all [installed,local]
less/now 590-2ubuntu2.1 arm64 [installed,local]
libacl1/now 2.3.2-1build1.1 arm64 [installed,local]
libaom3/now 3.8.2-2ubuntu0.1 arm64 [installed,local]
libapache-pom-java/now 29-2 all [installed,local]
libapparmor1/now 4.0.1really4.0.1-0ubuntu0.24.04.4 arm64 [installed,local]
libapt-pkg6.0t64/now 2.8.3 arm64 [installed,local]
libasan8/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
libasound2-data/now 1.2.11-1ubuntu0.1 all [installed,local]
libasound2t64/now 1.2.11-1ubuntu0.1 arm64 [installed,local]
libass9/now 1:0.17.1-2build1 arm64 [installed,local]
libassuan0/now 2.5.6-1build1 arm64 [installed,local]
libasyncns0/now 0.8-6build4 arm64 [installed,local]
libatomic1/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
libattr1/now 1:2.5.2-1build1.1 arm64 [installed,local]
libaudit-common/now 1:3.1.2-2.1build1.1 all [installed,local]
libaudit1/now 1:3.1.2-2.1build1.1 arm64 [installed,local]
libavahi-client3/now 0.8-13ubuntu6 arm64 [installed,local]
libavahi-common-data/now 0.8-13ubuntu6 arm64 [installed,local]
libavahi-common3/now 0.8-13ubuntu6 arm64 [installed,local]
libavc1394-0/now 0.5.4-5build3 arm64 [installed,local]
libavcodec60/now 7:6.1.1-3ubuntu5 arm64 [installed,local]
libavdevice60/now 7:6.1.1-3ubuntu5 arm64 [installed,local]
libavfilter9/now 7:6.1.1-3ubuntu5 arm64 [installed,local]
libavformat60/now 7:6.1.1-3ubuntu5 arm64 [installed,local]
libavutil58/now 7:6.1.1-3ubuntu5 arm64 [installed,local]
libbinutils/now 2.42-4ubuntu2.5 arm64 [installed,local]
libblas3/now 3.12.0-3build1.1 arm64 [installed,local]
libblkid1/now 2.39.3-9ubuntu6.3 arm64 [installed,local]
libbluray2/now 1:1.3.4-1build1 arm64 [installed,local]
libbrotli1/now 1.1.0-2build2 arm64 [installed,local]
libbs2b0/now 3.1.0+dfsg-7build1 arm64 [installed,local]
libbsd0/now 0.12.1-1build1.1 arm64 [installed,local]
libbz2-1.0/now 1.0.8-5.1build0.1 arm64 [installed,local]
libc-bin/now 2.39-0ubuntu8.5 arm64 [installed,local]
libc-dev-bin/now 2.39-0ubuntu8.5 arm64 [installed,local]
libc6-dev/now 2.39-0ubuntu8.5 arm64 [installed,local]
libc6/now 2.39-0ubuntu8.5 arm64 [installed,local]
libcaca0/now 0.99.beta20-4build2 arm64 [installed,local]
libcairo-gobject2/now 1.18.0-3build1 arm64 [installed,local]
libcairo2/now 1.18.0-3build1 arm64 [installed,local]
libcap-ng0/now 0.8.4-2build2 arm64 [installed,local]
libcap2/now 1:2.66-5ubuntu2.2 arm64 [installed,local]
libcbor0.10/now 0.10.2-1.2ubuntu2 arm64 [installed,local]
libcc1-0/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
libcdio-cdda2t64/now 10.2+2.0.1-1.1build2 arm64 [installed,local]
libcdio-paranoia2t64/now 10.2+2.0.1-1.1build2 arm64 [installed,local]
libcdio19t64/now 2.1.0-4.1ubuntu1.2 arm64 [installed,local]
libchromaprint1/now 1.5.1-5 arm64 [installed,local]
libcjson1/now 1.7.17-1 arm64 [installed,local]
libcodec2-1.2/now 1.2.0-2build1 arm64 [installed,local]
libcom-err2/now 1.47.0-2.4~exp1ubuntu4.1 arm64 [installed,local]
libcommons-logging-java/now 1.3.0-1ubuntu1 all [installed,local]
libcommons-parent-java/now 56-1 all [installed,local]
libcrypt-dev/now 1:4.4.36-4build1 arm64 [installed,local]
libcrypt1/now 1:4.4.36-4build1 arm64 [installed,local]
libctf-nobfd0/now 2.42-4ubuntu2.5 arm64 [installed,local]
libctf0/now 2.42-4ubuntu2.5 arm64 [installed,local]
libcups2t64/now 2.4.7-1.2ubuntu7.3 arm64 [installed,local]
libcurl3t64-gnutls/now 8.5.0-2ubuntu10.6 arm64 [installed,local]
libcurl4t64/now 8.5.0-2ubuntu10.6 arm64 [installed,local]
libdatrie1/now 0.2.13-3build1 arm64 [installed,local]
libdav1d7/now 1.4.1-1build1 arm64 [installed,local]
libdb5.3t64/now 5.3.28+dfsg2-7 arm64 [installed,local]
libdbus-1-3/now 1.14.10-4ubuntu4.1 arm64 [installed,local]
libdc1394-25/now 2.2.6-4build1 arm64 [installed,local]
libde265-0/now 1.0.15-1build3 arm64 [installed,local]
libdebconfclient0/now 0.271ubuntu3 arm64 [installed,local]
libdecor-0-0/now 0.2.2-1build2 arm64 [installed,local]
libdeflate0/now 1.19-1build1.1 arm64 [installed,local]
libdpkg-perl/now 1.22.6ubuntu6.1 all [installed,local]
libdrm-amdgpu1/now 2.4.122-1~ubuntu0.24.04.1 arm64 [installed,local]
libdrm-common/now 2.4.122-1~ubuntu0.24.04.1 all [installed,local]
libdrm-radeon1/now 2.4.122-1~ubuntu0.24.04.1 arm64 [installed,local]
libdrm2/now 2.4.122-1~ubuntu0.24.04.1 arm64 [installed,local]
libedit2/now 3.1-20230828-1build1 arm64 [installed,local]
libelf1t64/now 0.190-1.1ubuntu0.1 arm64 [installed,local]
liberror-perl/now 0.17029-2 all [installed,local]
libexpat1/now 2.6.1-2ubuntu0.3 arm64 [installed,local]
libext2fs2t64/now 1.47.0-2.4~exp1ubuntu4.1 arm64 [installed,local]
libffi8/now 3.4.6-1build1 arm64 [installed,local]
libfftw3-double3/now 3.3.10-1ubuntu3 arm64 [installed,local]
libfido2-1/now 1.14.0-1build3 arm64 [installed,local]
libflac12t64/now 1.4.3+ds-2.1ubuntu2 arm64 [installed,local]
libflite1/now 2.2-6build3 arm64 [installed,local]
libfontbox-java/now 1:1.8.16-5 all [installed,local]
libfontconfig1/now 2.15.0-1.1ubuntu2 arm64 [installed,local]
libfontenc1/now 1:1.1.8-1build1 arm64 [installed,local]
libfreetype6/now 2.13.2+dfsg-1build3 arm64 [installed,local]
libfribidi0/now 1.0.13-3build1 arm64 [installed,local]
libgbm1/now 24.2.8-1ubuntu1~24.04.1 arm64 [installed,local]
libgcc-13-dev/now 13.3.0-6ubuntu2~24.04 arm64 [installed,local]
libgcc-s1/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
libgcrypt20/now 1.10.3-2build1 arm64 [installed,local]
libgd3/now 2.3.3-9ubuntu5 arm64 [installed,local]
libgdbm-compat4t64/now 1.23-5.1build1 arm64 [installed,local]
libgdbm6t64/now 1.23-5.1build1 arm64 [installed,local]
libgdk-pixbuf-2.0-0/now 2.42.10+dfsg-3ubuntu3.2 arm64 [installed,local]
libgdk-pixbuf2.0-common/now 2.42.10+dfsg-3ubuntu3.2 all [installed,local]
libgfortran-13-dev/now 13.3.0-6ubuntu2~24.04 arm64 [installed,local]
libgfortran5/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
libgl1-mesa-dri/now 24.2.8-1ubuntu1~24.04.1 arm64 [installed,local]
libgl1/now 1.7.0-1build1 arm64 [installed,local]
libglapi-mesa/now 24.2.8-1ubuntu1~24.04.1 arm64 [installed,local]
libglib2.0-0t64/now 2.80.0-6ubuntu3.4 arm64 [installed,local]
libglvnd0/now 1.7.0-1build1 arm64 [installed,local]
libglx-mesa0/now 24.2.8-1ubuntu1~24.04.1 arm64 [installed,local]
libglx0/now 1.7.0-1build1 arm64 [installed,local]
libgme0/now 0.6.3-7build1 arm64 [installed,local]
libgmp10/now 2:6.3.0+dfsg-2ubuntu6.1 arm64 [installed,local]
libgnutls30t64/now 3.8.3-1.1ubuntu3.4 arm64 [installed,local]
libgomp1/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
libgpg-error0/now 1.47-3build2.1 arm64 [installed,local]
libgprofng0/now 2.42-4ubuntu2.5 arm64 [installed,local]
libgraphite2-3/now 1.3.14-2build1 arm64 [installed,local]
libgs-common/now 10.02.1~dfsg1-0ubuntu7.7 all [installed,local]
libgs10-common/now 10.02.1~dfsg1-0ubuntu7.7 all [installed,local]
libgs10/now 10.02.1~dfsg1-0ubuntu7.7 arm64 [installed,local]
libgsm1/now 1.0.22-1build1 arm64 [installed,local]
libgssapi-krb5-2/now 1.20.1-6ubuntu2.6 arm64 [installed,local]
libharfbuzz0b/now 8.3.0-2build2 arm64 [installed,local]
libheif-plugin-aomdec/now 1.17.6-1ubuntu4.1 arm64 [installed,local]
libheif-plugin-libde265/now 1.17.6-1ubuntu4.1 arm64 [installed,local]
libheif1/now 1.17.6-1ubuntu4.1 arm64 [installed,local]
libhogweed6t64/now 3.9.1-2.2build1.1 arm64 [installed,local]
libhwasan0/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
libhwy1t64/now 1.0.7-8.1build1 arm64 [installed,local]
libice6/now 2:1.0.10-1build3 arm64 [installed,local]
libicu74/now 74.2-1ubuntu3.1 arm64 [installed,local]
libidn12/now 1.42-1build1 arm64 [installed,local]
libidn2-0/now 2.3.7-2build1.1 arm64 [installed,local]
libiec61883-0/now 1.2.0-6build1 arm64 [installed,local]
libijs-0.35/now 0.35-15.1build1 arm64 [installed,local]
libisl23/now 0.26-3build1.1 arm64 [installed,local]
libitm1/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
libjack-jackd2-0/now 1.9.21~dfsg-3ubuntu3 arm64 [installed,local]
libjansson4/now 2.14-2build2 arm64 [installed,local]
libjbig0/now 2.1-6.1ubuntu2 arm64 [installed,local]
libjbig2dec0/now 0.20-1build3 arm64 [installed,local]
libjpeg-turbo8/now 2.1.5-2ubuntu2 arm64 [installed,local]
libjpeg8/now 8c-2ubuntu11 arm64 [installed,local]
libjxl0.7/now 0.7.0-10.2ubuntu6.1 arm64 [installed,local]
libk5crypto3/now 1.20.1-6ubuntu2.6 arm64 [installed,local]
libkeyutils1/now 1.6.3-3build1 arm64 [installed,local]
libkpathsea6/now 2023.20230311.66589-9build3 arm64 [installed,local]
libkrb5-3/now 1.20.1-6ubuntu2.6 arm64 [installed,local]
libkrb5support0/now 1.20.1-6ubuntu2.6 arm64 [installed,local]
liblapack3/now 3.12.0-3build1.1 arm64 [installed,local]
liblcms2-2/now 2.14-2build1 arm64 [installed,local]
libldap2/now 2.6.7+dfsg-1~exp1ubuntu8.2 arm64 [installed,local]
liblerc4/now 4.0.0+ds-4ubuntu2 arm64 [installed,local]
liblilv-0-0/now 0.24.22-1build1 arm64 [installed,local]
libllvm19/now 1:19.1.1-1ubuntu1~24.04.2 arm64 [installed,local]
liblsan0/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
liblua5.4-0/now 5.4.6-3build2 arm64 [installed,local]
liblz4-1/now 1.9.4-1build1.1 arm64 [installed,local]
liblzma5/now 5.6.1+really5.4.5-1ubuntu0.2 arm64 [installed,local]
libmbedcrypto7t64/now 2.28.8-1 arm64 [installed,local]
libmd0/now 1.1.0-2build1.1 arm64 [installed,local]
libmount1/now 2.39.3-9ubuntu6.3 arm64 [installed,local]
libmp3lame0/now 3.100-6build1 arm64 [installed,local]
libmpc3/now 1.3.1-1build1.1 arm64 [installed,local]
libmpfr6/now 4.2.1-1build1.1 arm64 [installed,local]
libmpg123-0t64/now 1.32.5-1ubuntu1.1 arm64 [installed,local]
libmysofa1/now 1.3.2+dfsg-2ubuntu2 arm64 [installed,local]
libncursesw6/now 6.4+20240113-1ubuntu2 arm64 [installed,local]
libnettle8t64/now 3.9.1-2.2build1.1 arm64 [installed,local]
libnghttp2-14/now 1.59.0-1ubuntu0.2 arm64 [installed,local]
libnorm1t64/now 1.5.9+dfsg-3.1build1 arm64 [installed,local]
libnpth0t64/now 1.6-3.1build1 arm64 [installed,local]
libnuma1/now 2.0.18-1build1 arm64 [installed,local]
libogg0/now 1.3.5-3build1 arm64 [installed,local]
libopenal-data/now 1:1.23.1-4build1 all [installed,local]
libopenal1/now 1:1.23.1-4build1 arm64 [installed,local]
libopenjp2-7/now 2.5.0-2ubuntu0.3 arm64 [installed,local]
libopenmpt0t64/now 0.7.3-1.1build3 arm64 [installed,local]
libopus0/now 1.4-1build1 arm64 [installed,local]
libp11-kit0/now 0.25.3-4ubuntu2.1 arm64 [installed,local]
libpam-modules-bin/now 1.5.3-5ubuntu5.4 arm64 [installed,local]
libpam-modules/now 1.5.3-5ubuntu5.4 arm64 [installed,local]
libpam-runtime/now 1.5.3-5ubuntu5.4 all [installed,local]
libpam0g/now 1.5.3-5ubuntu5.4 arm64 [installed,local]
libpango-1.0-0/now 1.52.1+ds-1build1 arm64 [installed,local]
libpangocairo-1.0-0/now 1.52.1+ds-1build1 arm64 [installed,local]
libpangoft2-1.0-0/now 1.52.1+ds-1build1 arm64 [installed,local]
libpaper-utils/now 1.1.29build1 arm64 [installed,local]
libpaper1/now 1.1.29build1 arm64 [installed,local]
libpcre2-8-0/now 10.42-4ubuntu2.1 arm64 [installed,local]
libpdfbox-java/now 1:1.8.16-5 all [installed,local]
libperl5.38t64/now 5.38.2-3.2ubuntu0.2 arm64 [installed,local]
libpgm-5.3-0t64/now 5.3.128~dfsg-2.1build1 arm64 [installed,local]
libpixman-1-0/now 0.42.2-1build1 arm64 [installed,local]
libplacebo338/now 6.338.2-2build1 arm64 [installed,local]
libpng16-16t64/now 1.6.43-5build1 arm64 [installed,local]
libpocketsphinx3/now 0.8.0+real5prealpha+1-15ubuntu5 arm64 [installed,local]
libpostproc57/now 7:6.1.1-3ubuntu5 arm64 [installed,local]
libpotrace0/now 1.16-2build1 arm64 [installed,local]
libproc2-0/now 2:4.0.4-4ubuntu3.2 arm64 [installed,local]
libpsl5t64/now 0.21.2-1.1build1 arm64 [installed,local]
libptexenc1/now 2023.20230311.66589-9build3 arm64 [installed,local]
libpulse0/now 1:16.1+dfsg1-2ubuntu10.1 arm64 [installed,local]
libpython3-stdlib/now 3.12.3-0ubuntu2 arm64 [installed,local]
libpython3.12-minimal/now 3.12.3-1ubuntu0.7 arm64 [installed,local]
libpython3.12-stdlib/now 3.12.3-1ubuntu0.7 arm64 [installed,local]
librabbitmq4/now 0.11.0-1build2 arm64 [installed,local]
librav1e0/now 0.7.1-2 arm64 [installed,local]
libraw1394-11/now 2.1.2-2build3 arm64 [installed,local]
libreadline8t64/now 8.2-4build1 arm64 [installed,local]
librist4/now 0.2.10+dfsg-2 arm64 [installed,local]
librsvg2-2/now 2.58.0+dfsg-1build1 arm64 [installed,local]
librtmp1/now 2.4+20151223.gitfa8646d.1-2build7 arm64 [installed,local]
librubberband2/now 3.3.0+dfsg-2build1 arm64 [installed,local]
libsamplerate0/now 0.2.2-4build1 arm64 [installed,local]
libsasl2-2/now 2.1.28+dfsg1-5ubuntu3.1 arm64 [installed,local]
libsasl2-modules-db/now 2.1.28+dfsg1-5ubuntu3.1 arm64 [installed,local]
libsdl2-2.0-0/now 2.30.0+dfsg-1ubuntu3.1 arm64 [installed,local]
libseccomp2/now 2.5.5-1ubuntu3.1 arm64 [installed,local]
libselinux1/now 3.5-2ubuntu2.1 arm64 [installed,local]
libsemanage-common/now 3.5-1build5 all [installed,local]
libsemanage2/now 3.5-1build5 arm64 [installed,local]
libsensors-config/now 1:3.6.0-9build1 all [installed,local]
libsensors5/now 1:3.6.0-9build1 arm64 [installed,local]
libsepol2/now 3.5-2build1 arm64 [installed,local]
libserd-0-0/now 0.32.2-1 arm64 [installed,local]
libsframe1/now 2.42-4ubuntu2.5 arm64 [installed,local]
libsharpyuv0/now 1.3.2-0.4build3 arm64 [installed,local]
libshine3/now 3.1.1-2build1 arm64 [installed,local]
libslang2/now 2.3.3-3build2 arm64 [installed,local]
libsm6/now 2:1.2.3-1build3 arm64 [installed,local]
libsmartcols1/now 2.39.3-9ubuntu6.3 arm64 [installed,local]
libsnappy1v5/now 1.1.10-1build1 arm64 [installed,local]
libsndfile1/now 1.2.2-1ubuntu5.24.04.1 arm64 [installed,local]
libsndio7.0/now 1.9.0-0.3build3 arm64 [installed,local]
libsodium23/now 1.0.18-1build3 arm64 [installed,local]
libsord-0-0/now 0.16.16-2build1 arm64 [installed,local]
libsoxr0/now 0.1.3-4build3 arm64 [installed,local]
libspeex1/now 1.2.1-2ubuntu2.24.04.1 arm64 [installed,local]
libsphinxbase3t64/now 0.8+5prealpha+1-17build2 arm64 [installed,local]
libsqlite3-0/now 3.45.1-1ubuntu2.4 arm64 [installed,local]
libsratom-0-0/now 0.6.16-1build1 arm64 [installed,local]
libsrt1.5-gnutls/now 1.5.3-1build2 arm64 [installed,local]
libss2/now 1.47.0-2.4~exp1ubuntu4.1 arm64 [installed,local]
libssh-4/now 0.10.6-2ubuntu0.1 arm64 [installed,local]
libssh-gcrypt-4/now 0.10.6-2ubuntu0.1 arm64 [installed,local]
libssl3t64/now 3.0.13-0ubuntu3.5 arm64 [installed,local]
libstdc++-13-dev/now 13.3.0-6ubuntu2~24.04 arm64 [installed,local]
libstdc++6/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
libsvtav1enc1d1/now 1.7.0+dfsg-2build1 arm64 [installed,local]
libswresample4/now 7:6.1.1-3ubuntu5 arm64 [installed,local]
libswscale7/now 7:6.1.1-3ubuntu5 arm64 [installed,local]
libsynctex2/now 2023.20230311.66589-9build3 arm64 [installed,local]
libsystemd0/now 255.4-1ubuntu8.10 arm64 [installed,local]
libtasn1-6/now 4.19.0-3ubuntu0.24.04.1 arm64 [installed,local]
libteckit0/now 2.5.12+ds1-1 arm64 [installed,local]
libtexlua53-5/now 2023.20230311.66589-9build3 arm64 [installed,local]
libthai-data/now 0.1.29-2build1 all [installed,local]
libthai0/now 0.1.29-2build1 arm64 [installed,local]
libtheora0/now 1.1.1+dfsg.1-16.1build3 arm64 [installed,local]
libtiff6/now 4.5.1+git230720-4ubuntu2.2 arm64 [installed,local]
libtinfo6/now 6.4+20240113-1ubuntu2 arm64 [installed,local]
libtsan2/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
libtwolame0/now 0.4.0-2build3 arm64 [installed,local]
libubsan1/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
libudev1/now 255.4-1ubuntu8.10 arm64 [installed,local]
libudfread0/now 1.1.2-1build1 arm64 [installed,local]
libunibreak5/now 5.1-2build1 arm64 [installed,local]
libunistring5/now 1.1-2build1.1 arm64 [installed,local]
libusb-1.0-0/now 2:1.0.27-1 arm64 [installed,local]
libuuid1/now 2.39.3-9ubuntu6.3 arm64 [installed,local]
libva-drm2/now 2.20.0-2build1 arm64 [installed,local]
libva-x11-2/now 2.20.0-2build1 arm64 [installed,local]
libva2/now 2.20.0-2build1 arm64 [installed,local]
libvdpau1/now 1.5-2build1 arm64 [installed,local]
libvidstab1.1/now 1.1.0-2build1 arm64 [installed,local]
libvorbis0a/now 1.3.7-1build3 arm64 [installed,local]
libvorbisenc2/now 1.3.7-1build3 arm64 [installed,local]
libvorbisfile3/now 1.3.7-1build3 arm64 [installed,local]
libvpx9/now 1.14.0-1ubuntu2.2 arm64 [installed,local]
libvulkan1/now 1.3.275.0-1build1 arm64 [installed,local]
libwayland-client0/now 1.22.0-2.1build1 arm64 [installed,local]
libwayland-cursor0/now 1.22.0-2.1build1 arm64 [installed,local]
libwayland-egl1/now 1.22.0-2.1build1 arm64 [installed,local]
libwayland-server0/now 1.22.0-2.1build1 arm64 [installed,local]
libwebp7/now 1.3.2-0.4build3 arm64 [installed,local]
libwebpmux3/now 1.3.2-0.4build3 arm64 [installed,local]
libx11-6/now 2:1.8.7-1build1 arm64 [installed,local]
libx11-data/now 2:1.8.7-1build1 all [installed,local]
libx11-xcb1/now 2:1.8.7-1build1 arm64 [installed,local]
libx264-164/now 2:0.164.3108+git31e19f9-1 arm64 [installed,local]
libx265-199/now 3.5-2build1 arm64 [installed,local]
libxau6/now 1:1.0.9-1build6 arm64 [installed,local]
libxaw7/now 2:1.0.14-1build2 arm64 [installed,local]
libxcb-dri2-0/now 1.15-1ubuntu2 arm64 [installed,local]
libxcb-dri3-0/now 1.15-1ubuntu2 arm64 [installed,local]
libxcb-glx0/now 1.15-1ubuntu2 arm64 [installed,local]
libxcb-present0/now 1.15-1ubuntu2 arm64 [installed,local]
libxcb-randr0/now 1.15-1ubuntu2 arm64 [installed,local]
libxcb-render0/now 1.15-1ubuntu2 arm64 [installed,local]
libxcb-shape0/now 1.15-1ubuntu2 arm64 [installed,local]
libxcb-shm0/now 1.15-1ubuntu2 arm64 [installed,local]
libxcb-sync1/now 1.15-1ubuntu2 arm64 [installed,local]
libxcb-xfixes0/now 1.15-1ubuntu2 arm64 [installed,local]
libxcb1/now 1.15-1ubuntu2 arm64 [installed,local]
libxcursor1/now 1:1.2.1-1build1 arm64 [installed,local]
libxdmcp6/now 1:1.1.3-0ubuntu6 arm64 [installed,local]
libxext6/now 2:1.3.4-1build2 arm64 [installed,local]
libxfixes3/now 1:6.0.0-2build1 arm64 [installed,local]
libxi6/now 2:1.8.1-1build1 arm64 [installed,local]
libxkbcommon0/now 1.6.0-1build1 arm64 [installed,local]
libxml2/now 2.9.14+dfsg-1.3ubuntu3.3 arm64 [installed,local]
libxmu6/now 2:1.1.3-3build2 arm64 [installed,local]
libxpm4/now 1:3.5.17-1build2 arm64 [installed,local]
libxrandr2/now 2:1.5.2-2build1 arm64 [installed,local]
libxrender1/now 1:0.9.10-1.1build1 arm64 [installed,local]
libxshmfence1/now 1.3-1build5 arm64 [installed,local]
libxss1/now 1:1.2.3-1build3 arm64 [installed,local]
libxt6t64/now 1:1.2.1-1.2build1 arm64 [installed,local]
libxv1/now 2:1.0.11-1.1build1 arm64 [installed,local]
libxvidcore4/now 2:1.3.7-1build1 arm64 [installed,local]
libxxf86vm1/now 1:1.1.4-1build4 arm64 [installed,local]
libxxhash0/now 0.8.2-2build1 arm64 [installed,local]
libyaml-0-2/now 0.2.5-1build1 arm64 [installed,local]
libzimg2/now 3.0.5+ds1-1build1 arm64 [installed,local]
libzix-0-0/now 0.4.2-2build1 arm64 [installed,local]
libzmq5/now 4.3.5-1build2 arm64 [installed,local]
libzstd1/now 1.5.5+dfsg2-2build1.1 arm64 [installed,local]
libzvbi-common/now 0.2.42-2 all [installed,local]
libzvbi0t64/now 0.2.42-2 arm64 [installed,local]
libzzip-0-13t64/now 0.13.72+dfsg.1-1.2build1 arm64 [installed,local]
linux-libc-dev/now 6.8.0-71.71 arm64 [installed,local]
locales/now 2.39-0ubuntu8.5 all [installed,local]
login/now 1:4.13+dfsg1-4ubuntu3.2 arm64 [installed,local]
logsave/now 1.47.0-2.4~exp1ubuntu4.1 arm64 [installed,local]
lto-disabled-list/now 47 all [installed,local]
make/now 4.3-4.1build2 arm64 [installed,local]
mawk/now 1.3.4.20240123-1build1 arm64 [installed,local]
media-types/now 10.1.0 all [installed,local]
mesa-libgallium/now 24.2.8-1ubuntu1~24.04.1 arm64 [installed,local]
mount/now 2.39.3-9ubuntu6.3 arm64 [installed,local]
nano-tiny/now 7.2-2ubuntu0.1 arm64 [installed,local]
ncurses-base/now 6.4+20240113-1ubuntu2 all [installed,local]
ncurses-bin/now 6.4+20240113-1ubuntu2 arm64 [installed,local]
netbase/now 6.4 all [installed,local]
ocl-icd-libopencl1/now 2.3.2-1build1 arm64 [installed,local]
openssh-client/now 1:9.6p1-3ubuntu13.13 arm64 [installed,local]
openssl/now 3.0.13-0ubuntu3.5 arm64 [installed,local]
pandoc-data/now 3.1.3-1 all [installed,local]
pandoc/now 3.1.3+ds-2 arm64 [installed,local]
passwd/now 1:4.13+dfsg1-4ubuntu3.2 arm64 [installed,local]
patch/now 2.7.6-7build3 arm64 [installed,local]
perl-base/now 5.38.2-3.2ubuntu0.2 arm64 [installed,local]
perl-modules-5.38/now 5.38.2-3.2ubuntu0.2 all [installed,local]
perl/now 5.38.2-3.2ubuntu0.2 arm64 [installed,local]
pfb2t1c2pfb/now 0.3-11build1 arm64 [installed,local]
poppler-data/now 0.4.12-1 all [installed,local]
preview-latex-style/now 13.2-1 all [installed,local]
procps/now 2:4.0.4-4ubuntu3.2 arm64 [installed,local]
python3-minimal/now 3.12.3-0ubuntu2 arm64 [installed,local]
python3.12-minimal/now 3.12.3-1ubuntu0.7 arm64 [installed,local]
python3.12/now 3.12.3-1ubuntu0.7 arm64 [installed,local]
python3/now 3.12.3-0ubuntu2 arm64 [installed,local]
readline-common/now 8.2-4build1 all [installed,local]
rpcsvc-proto/now 1.4.2-0ubuntu7 arm64 [installed,local]
run-one/now 1.17-0ubuntu2 all [installed,local]
sed/now 4.9-2build1 arm64 [installed,local]
sensible-utils/now 0.0.22 all [installed,local]
shared-mime-info/now 2.4-4 arm64 [installed,local]
sudo/now 1.9.15p5-3ubuntu5.24.04.1 arm64 [installed,local]
sysvinit-utils/now 3.08-6ubuntu3 arm64 [installed,local]
t1utils/now 1.41-4build3 arm64 [installed,local]
tar/now 1.35+dfsg-3build1 arm64 [installed,local]
teckit/now 2.5.12+ds1-1 arm64 [installed,local]
tex-common/now 6.18 all [installed,local]
texlive-base/now 2023.20240207-1 all [installed,local]
texlive-binaries/now 2023.20230311.66589-9build3 arm64 [installed,local]
texlive-fonts-recommended/now 2023.20240207-1 all [installed,local]
texlive-latex-base/now 2023.20240207-1 all [installed,local]
texlive-latex-extra/now 2023.20240207-1 all [installed,local]
texlive-latex-recommended/now 2023.20240207-1 all [installed,local]
texlive-pictures/now 2023.20240207-1 all [installed,local]
texlive-plain-generic/now 2023.20240207-1 all [installed,local]
texlive-xetex/now 2023.20240207-1 all [installed,local]
tini/now 0.19.0-1 arm64 [installed,local]
tipa/now 2:1.3-21 all [installed,local]
tzdata/now 2025b-0ubuntu0.24.04.1 all [installed,local]
ubuntu-keyring/now 2023.11.28.1 all [installed,local]
ucf/now 3.0043+nmu1 all [installed,local]
unminimize/now 0.2.1 arm64 [installed,local]
unzip/now 6.0-28ubuntu4.1 arm64 [installed,local]
util-linux/now 2.39.3-9ubuntu6.3 arm64 [installed,local]
vim-common/now 2:9.1.0016-1ubuntu7.8 all [installed,local]
vim-tiny/now 2:9.1.0016-1ubuntu7.8 arm64 [installed,local]
wget/now 1.21.4-1ubuntu4.1 arm64 [installed,local]
x11-common/now 1:7.7+23ubuntu3 all [installed,local]
xclip/now 0.13-3 arm64 [installed,local]
xdg-utils/now 1.1.3-4.1ubuntu3 all [installed,local]
xfonts-encodings/now 1:1.0.5-0ubuntu2 all [installed,local]
xfonts-utils/now 1:7.7+6build3 arm64 [installed,local]
xkb-data/now 2.41-2ubuntu1.1 all [installed,local]
xz-utils/now 5.6.1+really5.4.5-1ubuntu0.2 arm64 [installed,local]
zlib1g/now 1:1.3.dfsg-3.1ubuntu2.1 arm64 [installed,local]
```

## R Packages

`R --version`:

```text
R version 4.3.3 (2024-02-29) -- "Angel Food Cake"
Copyright (C) 2024 The R Foundation for Statistical Computing
Platform: aarch64-conda-linux-gnu (64-bit)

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
abind                "abind"                "1.4-5"
anndata              "anndata"              "0.7.5.6"
apeglm               "apeglm"               "1.24.0"
ashr                 "ashr"                 "2.2-63"
askpass              "askpass"              "1.2.1"
assertthat           "assertthat"           "0.2.1"
backports            "backports"            "1.5.0"
base                 "base"                 "4.3.3"
base64enc            "base64enc"            "0.1-3"
basilisk             "basilisk"             "1.14.1"
basilisk.utils       "basilisk.utils"       "1.14.1"
bbmle                "bbmle"                "1.0.25.1"
bdsmatrix            "bdsmatrix"            "1.3-7"
beachmat             "beachmat"             "2.18.0"
beeswarm             "beeswarm"             "0.4.0"
BH                   "BH"                   "1.87.0-1"
Biobase              "Biobase"              "2.62.0"
BiocGenerics         "BiocGenerics"         "0.48.1"
BiocIO               "BiocIO"               "1.12.0"
BiocManager          "BiocManager"          "1.30.26"
BiocNeighbors        "BiocNeighbors"        "1.20.0"
BiocParallel         "BiocParallel"         "1.36.0"
BiocSingular         "BiocSingular"         "1.18.0"
biocViews            "biocViews"            "1.70.0"
bit                  "bit"                  "4.6.0"
bit64                "bit64"                "4.6.0-1"
bitops               "bitops"               "1.0-9"
blob                 "blob"                 "1.2.4"
bluster              "bluster"              "1.12.0"
boot                 "boot"                 "1.3-31"
brew                 "brew"                 "1.0-10"
brio                 "brio"                 "1.1.5"
broom                "broom"                "1.0.9"
broom.helpers        "broom.helpers"        "1.21.0"
bslib                "bslib"                "0.9.0"
cachem               "cachem"               "1.1.0"
Cairo                "Cairo"                "1.6-2"
callr                "callr"                "3.7.6"
car                  "car"                  "3.1-3"
carData              "carData"              "3.0-5"
cards                "cards"                "0.6.1"
caret                "caret"                "6.0-94"
caTools              "caTools"              "1.18.3"
cellranger           "cellranger"           "1.1.0"
circlize             "circlize"             "0.4.16"
class                "class"                "7.3-23"
cli                  "cli"                  "3.6.5"
clipr                "clipr"                "0.8.0"
clock                "clock"                "0.7.3"
clue                 "clue"                 "0.3-66"
cluster              "cluster"              "2.1.8.1"
coda                 "coda"                 "0.19-4.1"
codetools            "codetools"            "0.2-20"
collections          "collections"          "0.3.8"
colorspace           "colorspace"           "2.1-1"
combinat             "combinat"             "0.0-8"
commonmark           "commonmark"           "2.0.0"
compiler             "compiler"             "4.3.3"
ComplexHeatmap       "ComplexHeatmap"       "2.18.0"
conflicted           "conflicted"           "1.2.0"
conquer              "conquer"              "1.3.3"
corrplot             "corrplot"             "0.95"
cowplot              "cowplot"              "1.2.0"
cpp11                "cpp11"                "0.5.2"
crayon               "crayon"               "1.5.3"
credentials          "credentials"          "2.0.2"
crosstalk            "crosstalk"            "1.2.1"
curl                 "curl"                 "6.4.0"
cyclocomp            "cyclocomp"            "1.1.1"
data.table           "data.table"           "1.17.8"
datasets             "datasets"             "4.3.3"
DBI                  "DBI"                  "1.2.3"
dbplyr               "dbplyr"               "2.5.0"
DDRTree              "DDRTree"              "0.1.5"
DelayedArray         "DelayedArray"         "0.28.0"
DelayedMatrixStats   "DelayedMatrixStats"   "1.24.0"
deldir               "deldir"               "2.0-4"
Deriv                "Deriv"                "4.2.0"
desc                 "desc"                 "1.4.3"
DESeq2               "DESeq2"               "1.42.0"
devtools             "devtools"             "2.4.5"
diagram              "diagram"              "1.6.5"
dials                "dials"                "1.4.1"
DiceDesign           "DiceDesign"           "1.10"
dichromat            "dichromat"            "2.0-0.1"
diffobj              "diffobj"              "0.3.6"
digest               "digest"               "0.6.37"
dir.expiry           "dir.expiry"           "1.10.0"
doBy                 "doBy"                 "4.7.0"
docopt               "docopt"               "0.7.2"
doFuture             "doFuture"             "1.1.2"
doParallel           "doParallel"           "1.0.17"
dotCall64            "dotCall64"            "1.2"
downlit              "downlit"              "0.4.4"
dplyr                "dplyr"                "1.1.4"
dqrng                "dqrng"                "0.3.2"
dtplyr               "dtplyr"               "1.3.1"
e1071                "e1071"                "1.7-16"
edgeR                "edgeR"                "4.0.16"
ellipsis             "ellipsis"             "0.3.2"
emdbook              "emdbook"              "1.3.14"
etrunct              "etrunct"              "0.1"
evaluate             "evaluate"             "1.0.4"
fansi                "fansi"                "1.0.6"
farver               "farver"               "2.1.2"
fastcluster          "fastcluster"          "1.3.0"
fastDummies          "fastDummies"          "1.7.5"
fastICA              "fastICA"              "1.2-7"
fastmap              "fastmap"              "1.2.0"
fastmatch            "fastmatch"            "1.1-6"
fgsea                "fgsea"                "1.28.0"
filelock             "filelock"             "1.0.3"
fitdistrplus         "fitdistrplus"         "1.2-4"
FNN                  "FNN"                  "1.1.4.1"
fontawesome          "fontawesome"          "0.5.3"
forcats              "forcats"              "1.0.0"
foreach              "foreach"              "1.5.2"
forecast             "forecast"             "8.24.0"
formatR              "formatR"              "1.14"
Formula              "Formula"              "1.2-5"
fracdiff             "fracdiff"             "1.5-3"
fs                   "fs"                   "1.6.6"
furrr                "furrr"                "0.3.1"
futile.logger        "futile.logger"        "1.4.3"
futile.options       "futile.options"       "1.0.1"
future               "future"               "1.67.0"
future.apply         "future.apply"         "1.20.0"
gameofthrones        "gameofthrones"        "1.0.2"
gargle               "gargle"               "1.5.2"
gbRd                 "gbRd"                 "0.4.12"
generics             "generics"             "0.1.4"
GenomeInfoDb         "GenomeInfoDb"         "1.38.1"
GenomeInfoDbData     "GenomeInfoDbData"     "1.2.11"
GenomicRanges        "GenomicRanges"        "1.54.1"
gert                 "gert"                 "2.1.4"
GetoptLong           "GetoptLong"           "1.0.5"
GGally               "GGally"               "2.3.0"
ggbeeswarm           "ggbeeswarm"           "0.7.2"
ggforce              "ggforce"              "0.5.0"
ggplot2              "ggplot2"              "3.5.2"
ggpubr               "ggpubr"               "0.6.1"
ggraph               "ggraph"               "2.2.1"
ggrastr              "ggrastr"              "1.0.2"
ggrepel              "ggrepel"              "0.9.6"
ggridges             "ggridges"             "0.5.6"
ggsci                "ggsci"                "3.2.0"
ggsignif             "ggsignif"             "0.6.4"
ggstats              "ggstats"              "0.10.0"
ggthemes             "ggthemes"             "5.1.0"
gh                   "gh"                   "1.5.0"
gitcreds             "gitcreds"             "0.1.2"
GlobalOptions        "GlobalOptions"        "0.1.2"
globals              "globals"              "0.18.0"
glue                 "glue"                 "1.8.0"
goftest              "goftest"              "1.2-3"
googledrive          "googledrive"          "2.1.1"
googlesheets4        "googlesheets4"        "1.1.1"
gower                "gower"                "1.0.1"
GPfit                "GPfit"                "1.0-9"
gplots               "gplots"               "3.2.0"
graph                "graph"                "1.80.0"
graphics             "graphics"             "4.3.3"
graphlayouts         "graphlayouts"         "1.2.2"
grDevices            "grDevices"            "4.3.3"
grid                 "grid"                 "4.3.3"
gridExtra            "gridExtra"            "2.3"
gtable               "gtable"               "0.3.6"
gtools               "gtools"               "3.9.5"
hardhat              "hardhat"              "1.4.1"
harrypotter          "harrypotter"          "2.1.1"
haven                "haven"                "2.5.5"
HDF5Array            "HDF5Array"            "1.30.0"
here                 "here"                 "1.0.1"
hexbin               "hexbin"               "1.28.5"
highr                "highr"                "0.11"
hms                  "hms"                  "1.1.3"
HSMMSingleCell       "HSMMSingleCell"       "1.22.0"
htmltools            "htmltools"            "0.5.8.1"
htmlwidgets          "htmlwidgets"          "1.6.4"
httpuv               "httpuv"               "1.6.15"
httr                 "httr"                 "1.4.7"
httr2                "httr2"                "1.2.1"
ica                  "ica"                  "1.0-3"
ids                  "ids"                  "1.0.1"
igraph               "igraph"               "2.0.3"
infer                "infer"                "1.0.9"
ini                  "ini"                  "0.3.1"
invgamma             "invgamma"             "1.2"
ipred                "ipred"                "0.9-15"
IRanges              "IRanges"              "2.36.0"
IRdisplay            "IRdisplay"            "1.1"
IRkernel             "IRkernel"             "1.3.2"
irlba                "irlba"                "2.3.5.1"
isoband              "isoband"              "0.2.7"
iterators            "iterators"            "1.0.14"
jcolors              "jcolors"              "0.0.5"
jquerylib            "jquerylib"            "0.1.4"
jsonlite             "jsonlite"             "2.0.0"
KernSmooth           "KernSmooth"           "2.23-26"
knitr                "knitr"                "1.50"
labeling             "labeling"             "0.4.3"
labelled             "labelled"             "2.14.1"
lambda.r             "lambda.r"             "1.2.4"
languageserver       "languageserver"       "0.3.16"
later                "later"                "1.4.2"
lattice              "lattice"              "0.22-7"
lava                 "lava"                 "1.8.1"
lazyeval             "lazyeval"             "0.2.2"
leidenbase           "leidenbase"           "0.1.32"
lhs                  "lhs"                  "1.2.0"
lifecycle            "lifecycle"            "1.0.4"
limma                "limma"                "3.58.1"
lintr                "lintr"                "3.2.0"
listenv              "listenv"              "0.9.1"
lme4                 "lme4"                 "1.1-37"
lmtest               "lmtest"               "0.9-40"
locfit               "locfit"               "1.5-9.12"
LoomExperiment       "LoomExperiment"       "1.20.0"
lubridate            "lubridate"            "1.9.4"
magrittr             "magrittr"             "2.0.3"
mapproj              "mapproj"              "1.2.12"
maps                 "maps"                 "3.4.3"
MASS                 "MASS"                 "7.3-60.0.1"
MAST                 "MAST"                 "1.28.0"
Matrix               "Matrix"               "1.6-5"
MatrixGenerics       "MatrixGenerics"       "1.14.0"
MatrixModels         "MatrixModels"         "0.5-4"
matrixStats          "matrixStats"          "1.5.0"
memoise              "memoise"              "2.0.1"
metapod              "metapod"              "1.10.0"
methods              "methods"              "4.3.3"
mgcv                 "mgcv"                 "1.9-3"
microbenchmark       "microbenchmark"       "1.5.0"
miloR                "miloR"                "1.10.0"
mime                 "mime"                 "0.13"
miniUI               "miniUI"               "0.1.2"
minqa                "minqa"                "1.2.8"
mixsqp               "mixsqp"               "0.3-54"
modeldata            "modeldata"            "1.5.0"
modelenv             "modelenv"             "0.2.0"
ModelMetrics         "ModelMetrics"         "1.2.2.2"
modelr               "modelr"               "0.1.11"
monocle              "monocle"              "2.30.0"
munsell              "munsell"              "0.5.1"
mvtnorm              "mvtnorm"              "1.3-3"
nlme                 "nlme"                 "3.1-168"
nloptr               "nloptr"               "2.2.1"
nnet                 "nnet"                 "7.3-20"
numDeriv             "numDeriv"             "2016.8-1.1"
nycflights13         "nycflights13"         "1.0.2"
oompaBase            "oompaBase"            "3.2.9"
openssl              "openssl"              "2.3.3"
paletteer            "paletteer"            "1.6.0"
palr                 "palr"                 "0.4.0"
pals                 "pals"                 "1.10"
parallel             "parallel"             "4.3.3"
parallelDist         "parallelDist"         "0.2.6"
parallelly           "parallelly"           "1.45.1"
parsnip              "parsnip"              "1.3.2"
patchwork            "patchwork"            "1.3.1"
pbapply              "pbapply"              "1.7-4"
pbdZMQ               "pbdZMQ"               "0.3-14"
pbkrtest             "pbkrtest"             "0.5.5"
pheatmap             "pheatmap"             "1.0.13"
pillar               "pillar"               "1.11.0"
pkgbuild             "pkgbuild"             "1.4.8"
pkgconfig            "pkgconfig"            "2.0.3"
pkgdown              "pkgdown"              "2.1.3"
pkgload              "pkgload"              "1.4.0"
plogr                "plogr"                "0.2.0"
plotly               "plotly"               "4.11.0"
plyr                 "plyr"                 "1.8.9"
png                  "png"                  "0.1-8"
polyclip             "polyclip"             "1.10-7"
polynom              "polynom"              "1.4-1"
praise               "praise"               "1.0.0"
prettyunits          "prettyunits"          "1.2.0"
prismatic            "prismatic"            "1.1.2"
pROC                 "pROC"                 "1.19.0.1"
processx             "processx"             "3.8.6"
prodlim              "prodlim"              "2025.04.28"
profvis              "profvis"              "0.4.0"
progress             "progress"             "1.2.3"
progressr            "progressr"            "0.15.1"
promises             "promises"             "1.3.2"
proxy                "proxy"                "0.4-27"
ps                   "ps"                   "1.9.1"
purrr                "purrr"                "1.1.0"
qlcMatrix            "qlcMatrix"            "0.9.9"
quadprog             "quadprog"             "1.5-8"
quantmod             "quantmod"             "0.4.28"
quantreg             "quantreg"             "6.1"
R.cache              "R.cache"              "0.17.0"
R.methodsS3          "R.methodsS3"          "1.8.2"
R.oo                 "R.oo"                 "1.27.1"
R.utils              "R.utils"              "2.13.0"
R6                   "R6"                   "2.6.1"
ragg                 "ragg"                 "1.4.0"
randomForest         "randomForest"         "4.7-1.2"
RANN                 "RANN"                 "2.6.2"
rappdirs             "rappdirs"             "0.3.3"
RBGL                 "RBGL"                 "1.78.0"
rbibutils            "rbibutils"            "2.3"
rcmdcheck            "rcmdcheck"            "1.4.0"
RColorBrewer         "RColorBrewer"         "1.1-3"
Rcpp                 "Rcpp"                 "1.1.0"
RcppAnnoy            "RcppAnnoy"            "0.0.22"
RcppArmadillo        "RcppArmadillo"        "14.6.0-1"
RcppEigen            "RcppEigen"            "0.3.4.0.2"
RcppHNSW             "RcppHNSW"             "0.6.0"
RcppML               "RcppML"               "0.3.7"
RcppNumerical        "RcppNumerical"        "0.6-0"
RcppParallel         "RcppParallel"         "5.1.9"
RcppProgress         "RcppProgress"         "0.4.2"
RcppTOML             "RcppTOML"             "0.2.3"
RCurl                "RCurl"                "1.98-1.16"
Rdpack               "Rdpack"               "2.6.4"
readr                "readr"                "2.1.5"
readxl               "readxl"               "1.4.5"
recipes              "recipes"              "1.3.1"
reformulas           "reformulas"           "0.4.1"
rematch              "rematch"              "2.0.0"
rematch2             "rematch2"             "2.1.2"
remotes              "remotes"              "2.5.0"
repr                 "repr"                 "1.1.7"
reprex               "reprex"               "2.1.1"
reshape2             "reshape2"             "1.4.4"
reticulate           "reticulate"           "1.43.0"
rex                  "rex"                  "1.2.1"
rgl                  "rgl"                  "1.3.24"
rhdf5                "rhdf5"                "2.46.1"
rhdf5filters         "rhdf5filters"         "1.14.1"
Rhdf5lib             "Rhdf5lib"             "1.24.0"
rjson                "rjson"                "0.2.23"
rlang                "rlang"                "1.1.6"
rmarkdown            "rmarkdown"            "2.29"
ROCR                 "ROCR"                 "1.0-11"
RODBC                "RODBC"                "1.3-26"
roxygen2             "roxygen2"             "7.3.2"
rpart                "rpart"                "4.1.24"
rprojroot            "rprojroot"            "2.1.0"
rsample              "rsample"              "1.3.1"
RSpectra             "RSpectra"             "0.16-2"
RSQLite              "RSQLite"              "2.4.2"
rstatix              "rstatix"              "0.7.2"
rstudioapi           "rstudioapi"           "0.17.1"
rsvd                 "rsvd"                 "1.0.5"
Rtsne                "Rtsne"                "0.17"
RUnit                "RUnit"                "0.4.33.1"
rversions            "rversions"            "2.1.2"
rvest                "rvest"                "1.0.4"
S4Arrays             "S4Arrays"             "1.2.0"
S4Vectors            "S4Vectors"            "0.40.2"
S7                   "S7"                   "0.2.0"
sass                 "sass"                 "0.4.10"
ScaledMatrix         "ScaledMatrix"         "1.10.0"
scales               "scales"               "1.4.0"
scater               "scater"               "1.30.1"
scattermore          "scattermore"          "1.2"
sceasy               "sceasy"               "0.0.7"
scico                "scico"                "1.5.0"
scran                "scran"                "1.30.0"
sctransform          "sctransform"          "0.4.2"
scuttle              "scuttle"              "1.12.0"
selectr              "selectr"              "0.4-2"
sessioninfo          "sessioninfo"          "1.2.3"
Seurat               "Seurat"               "5.3.0"
SeuratObject         "SeuratObject"         "5.1.0"
sfd                  "sfd"                  "0.1.0"
shape                "shape"                "1.4.6.1"
shiny                "shiny"                "1.11.1"
SingleCellExperiment "SingleCellExperiment" "1.24.0"
sitmo                "sitmo"                "2.0.2"
slam                 "slam"                 "0.1-55"
slider               "slider"               "0.3.2"
snow                 "snow"                 "0.4-4"
sourcetools          "sourcetools"          "0.1.7-1"
sp                   "sp"                   "2.2-0"
spam                 "spam"                 "2.11-1"
SparseArray          "SparseArray"          "1.2.2"
SparseM              "SparseM"              "1.84-2"
sparseMatrixStats    "sparseMatrixStats"    "1.14.0"
sparsesvd            "sparsesvd"            "0.2-2"
sparsevctrs          "sparsevctrs"          "0.3.4"
spatstat.data        "spatstat.data"        "3.1-6"
spatstat.explore     "spatstat.explore"     "3.5-2"
spatstat.geom        "spatstat.geom"        "3.5-0"
spatstat.random      "spatstat.random"      "3.4-1"
spatstat.sparse      "spatstat.sparse"      "3.1-0"
spatstat.univar      "spatstat.univar"      "3.1-4"
spatstat.utils       "spatstat.utils"       "3.1-5"
splines              "splines"              "4.3.3"
SQUAREM              "SQUAREM"              "2021.1"
statmod              "statmod"              "1.5.0"
stats                "stats"                "4.3.3"
stats4               "stats4"               "4.3.3"
stringi              "stringi"              "1.8.7"
stringr              "stringr"              "1.5.1"
styler               "styler"               "1.10.3"
SummarizedExperiment "SummarizedExperiment" "1.32.0"
survival             "survival"             "3.8-3"
sys                  "sys"                  "3.4.3"
systemfonts          "systemfonts"          "1.2.3"
tcltk                "tcltk"                "4.3.3"
tensor               "tensor"               "1.5.1"
testthat             "testthat"             "3.2.3"
textshaping          "textshaping"          "1.0.1"
tibble               "tibble"               "3.3.0"
tidygraph            "tidygraph"            "1.3.0"
tidymodels           "tidymodels"           "1.3.0"
tidyr                "tidyr"                "1.3.1"
tidyselect           "tidyselect"           "1.2.1"
tidyverse            "tidyverse"            "2.0.0"
timechange           "timechange"           "0.3.0"
timeDate             "timeDate"             "4041.110"
tinytex              "tinytex"              "0.57"
tools                "tools"                "4.3.3"
truncnorm            "truncnorm"            "1.0-9"
tseries              "tseries"              "0.10-58"
TTR                  "TTR"                  "0.24.4"
tune                 "tune"                 "1.3.0"
tweenr               "tweenr"               "2.0.3"
tzdb                 "tzdb"                 "0.5.0"
urca                 "urca"                 "1.3-4"
urlchecker           "urlchecker"           "1.0.1"
usethis              "usethis"              "3.1.0"
utf8                 "utf8"                 "1.2.6"
utils                "utils"                "4.3.3"
uuid                 "uuid"                 "1.2-1"
uwot                 "uwot"                 "0.2.3"
vctrs                "vctrs"                "0.6.5"
VGAM                 "VGAM"                 "1.1-13"
vipor                "vipor"                "0.4.7"
viridis              "viridis"              "0.6.5"
viridisLite          "viridisLite"          "0.4.2"
vroom                "vroom"                "1.6.5"
waldo                "waldo"                "0.6.2"
warp                 "warp"                 "0.2.1"
whisker              "whisker"              "0.4.1"
withr                "withr"                "3.0.2"
workflows            "workflows"            "1.2.0"
workflowsets         "workflowsets"         "1.1.1"
writexl              "writexl"              "1.5.4"
xfun                 "xfun"                 "0.52"
XML                  "XML"                  "3.99-0.17"
xml2                 "xml2"                 "1.3.8"
xmlparsedata         "xmlparsedata"         "1.0.5"
xopen                "xopen"                "1.0.1"
xtable               "xtable"               "1.8-4"
xts                  "xts"                  "0.14.1"
XVector              "XVector"              "0.42.0"
yaml                 "yaml"                 "2.3.10"
yardstick            "yardstick"            "1.3.2"
zellkonverter        "zellkonverter"        "1.12.1"
zip                  "zip"                  "2.3.3"
zlibbioc             "zlibbioc"             "1.48.0"
zoo                  "zoo"                  "1.8-14"
>
>
```

## Julia Packages

`julia -E 'using InteractiveUtils; versioninfo()'`:

```text
Julia Version 1.11.6
Commit 9615af0f269 (2025-07-09 12:58 UTC)
Build Info:
  Official https://julialang.org/ release
Platform Info:
  OS: Linux (aarch64-linux-gnu)
  CPU: 4 × unknown
  WORD_SIZE: 64
  LLVM: libLLVM-16.0.6 (ORCJIT, neoverse-n2)
Threads: 1 default, 0 interactive, 1 GC (on 4 virtual cores)
Environment:
  JULIA_DEPOT_PATH = /opt/julia
  JULIA_PKGDIR = /opt/julia
nothing
```

`julia -E 'import Pkg; Pkg.status()'`:

```text
Status `/opt/julia/environments/v1.11/Project.toml`
  [f67ccb44] HDF5 v0.17.2
  [7073ff75] IJulia v1.29.2
  [c3e4b0f8] Pluto v0.20.13
nothing
```
