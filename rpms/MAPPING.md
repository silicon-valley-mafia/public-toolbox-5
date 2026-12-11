# deb -> rpm mapping (public-toolbox-4 debs -> public-toolbox-5 rpms)

Target: **Azure Linux 3.0** (x86_64, glibc 2.38). Source rule: Azure Linux 3.0 first, then Fedora 39 (same glibc 2.38; also gives one consistent TeX Live 2023), then AlmaLinux 9 + EPEL.

291 deb packages: 167 from Azure Linux 3.0, 120 from Fedora 39, 0 from AlmaLinux 9, 4 without any RPM (libreoffice-report-builder, libreoffice-script-provider-bsh, libreoffice-script-provider-js, libreoffice-sdbc-firebird).

| set | deb (toolbox-4) | rpm name(s) | source | note |
|---|---|---|---|---|
| office | libreoffice-writer | libreoffice-writer | Fedora 39 |  |
| office | libreoffice-calc | libreoffice-calc | Fedora 39 |  |
| office | libreoffice-impress | libreoffice-impress | Fedora 39 |  |
| office | libreoffice-draw | libreoffice-draw | Fedora 39 |  |
| office | libreoffice-java-common | libreoffice-core | Fedora 39 |  |
| office | libreoffice-style-colibre | libreoffice-x11 libreoffice-core | Fedora 39 |  |
| office | python3-uno | libreoffice-pyuno | Fedora 39 |  |
| office | fonts-opensymbol | libreoffice-opensymbol-fonts | Fedora 39 |  |
| office | pandoc | pandoc | Fedora 39 |  |
| office | poppler-utils | poppler-utils | Fedora 39 |  |
| office | qpdf | qpdf | Azure Linux 3.0 |  |
| office | pdftk-java | pdftk-java | Fedora 39 |  |
| office | wkhtmltopdf | wkhtmltopdf | Fedora 39 |  |
| office | tesseract-ocr | tesseract | Fedora 39 |  |
| office | tesseract-ocr-eng | tesseract-langpack-eng | Fedora 39 |  |
| office | tesseract-ocr-osd | tesseract-osd | Fedora 39 |  |
| office | imagemagick | ImageMagick | Fedora 39 |  |
| office | graphviz | graphviz | Azure Linux 3.0 |  |
| office | hunspell-en-us | hunspell-en-US hunspell-en | Azure Linux 3.0 |  |
| office | openjdk-21-jre-headless | msopenjdk-21 | Azure Linux 3.0 |  |
| office | default-jre-headless | msopenjdk-21 | Azure Linux 3.0 |  |
| office | libpdfbox-java | pdfbox | Fedora 39 |  |
| office | libfontbox-java | fontbox pdfbox | Fedora 39 | fontbox is part of the pdfbox RPM |
| office | libbcprov-java | bouncycastle | Fedora 39 |  |
| office | libcommons-lang3-java | apache-commons-lang3 | Azure Linux 3.0 |  |
| office | libcommons-logging-java | apache-commons-logging | Azure Linux 3.0 |  |
| texlive | texlive-base | texlive-base texlive-scheme-basic | Fedora 39 |  |
| texlive | texlive-binaries | texlive-kpathsea texlive-lib | Fedora 39 |  |
| texlive | texlive-latex-base | texlive-latex texlive-collection-latex | Fedora 39 |  |
| texlive | texlive-latex-recommended | texlive-collection-latexrecommended | Fedora 39 |  |
| texlive | texlive-latex-extra | texlive-collection-latexextra | Fedora 39 |  |
| texlive | texlive-fonts-recommended | texlive-collection-fontsrecommended | Fedora 39 |  |
| texlive | texlive-pictures | texlive-collection-pictures texlive-pgf | Fedora 39 |  |
| texlive | texlive-plain-generic | texlive-collection-plaingeneric | Fedora 39 |  |
| texlive | texlive-science | texlive-collection-mathscience | Fedora 39 |  |
| texlive | texlive-xetex | texlive-xetex texlive-collection-xetex | Fedora 39 |  |
| texlive | texlive-lang-greek | texlive-collection-langgreek | Fedora 39 |  |
| texlive | latexmk | latexmk | Fedora 39 |  |
| texlive | lmodern | texlive-lm | Fedora 39 |  |
| texlive | fonts-lmodern | texlive-lm | Fedora 39 |  |
| texlive | fonts-texgyre | texlive-tex-gyre | Fedora 39 |  |
| texlive | tipa | texlive-tipa | Fedora 39 |  |
| texlive | preview-latex-style | texlive-collection-latexextra | Fedora 39 | no own RPM: preview.sty ships inside texlive-collection-latexextra (checked by the smoke test) |
| texlive | t1utils | t1utils | Azure Linux 3.0 |  |
| texlive | teckit | teckit | Azure Linux 3.0 |  |
| texlive | tex-common | texlive-base | Fedora 39 | Debian-only glue; texlive-base covers it |
| runtime | ffmpeg | ffmpeg-free | Fedora 39 |  |
| runtime | gstreamer1.0-libav | gstreamer1-plugin-libav | Fedora 39 |  |
| runtime | gstreamer1.0-plugins-base | gstreamer1-plugins-base | Azure Linux 3.0 |  |
| runtime | gstreamer1.0-plugins-good | gstreamer1-plugins-good | Fedora 39 |  |
| runtime | gstreamer1.0-plugins-bad | gstreamer1-plugins-bad-free | Fedora 39 |  |
| runtime | gstreamer1.0-tools | gstreamer1 | Azure Linux 3.0 |  |
| runtime | build-essential | gcc gcc-c++ make glibc-devel kernel-headers | Azure Linux 3.0 |  |
| runtime | gcc | gcc | Azure Linux 3.0 |  |
| runtime | g++ | gcc-c++ | Azure Linux 3.0 |  |
| runtime | make | make | Azure Linux 3.0 |  |
| runtime | pkg-config | pkgconf pkgconf-pkg-config | Azure Linux 3.0 |  |
| runtime | dpkg-dev | dpkg-dev dpkg | Azure Linux 3.0 |  |
| runtime | patch | patch | Azure Linux 3.0 |  |
| runtime | binutils | binutils | Azure Linux 3.0 |  |
| runtime | git | git | Azure Linux 3.0 |  |
| runtime | curl | curl | Azure Linux 3.0 |  |
| runtime | wget | wget | Azure Linux 3.0 |  |
| runtime | zip | zip | Azure Linux 3.0 |  |
| runtime | unzip | unzip | Azure Linux 3.0 |  |
| runtime | xz-utils | xz | Azure Linux 3.0 |  |
| runtime | bzip2 | bzip2 | Azure Linux 3.0 |  |
| runtime | file | file | Azure Linux 3.0 |  |
| runtime | bc | bc | Azure Linux 3.0 |  |
| runtime | xxd | vim-extra vim | Azure Linux 3.0 | xxd is part of vim (Azure Linux) / vim-common (Fedora) |
| runtime | netcat-openbsd | nmap-ncat | Azure Linux 3.0 |  |
| runtime | openssl | openssl | Azure Linux 3.0 |  |
| runtime | gnupg | gnupg2 | Azure Linux 3.0 |  |
| runtime | xvfb | xorg-x11-server-Xvfb | Azure Linux 3.0 |  |
| runtime | xauth | xorg-x11-xauth | Azure Linux 3.0 |  |
| runtime | x11-xkb-utils | xorg-x11-xkb-utils | Azure Linux 3.0 |  |
| runtime | xdg-utils | xdg-utils | Azure Linux 3.0 |  |
| runtime | libxml2-utils | libxml2 | Azure Linux 3.0 | xmllint is part of libxml2 on RPM distros |
| runtime | lp-solve | lpsolve | Azure Linux 3.0 |  |
| runtime | python3-dev | python3-devel | Azure Linux 3.0 |  |
| runtime | python3-venv | python3 | Azure Linux 3.0 | venv is part of python3 on RPM distros |
| runtime | python3-pip | python3-pip | Azure Linux 3.0 |  |
| runtime | pipx | pipx | Fedora 39 |  |
| runtime | libcairo2-dev | cairo-devel | Azure Linux 3.0 |  |
| runtime | libffi-dev | libffi-devel | Azure Linux 3.0 |  |
| runtime | zlib1g-dev | zlib-devel | Azure Linux 3.0 |  |
| runtime | libpng-dev | libpng-devel | Azure Linux 3.0 |  |
| runtime | libfreetype-dev | freetype-devel | Azure Linux 3.0 |  |
| runtime | libfontconfig-dev | fontconfig-devel | Azure Linux 3.0 |  |
| runtime | libbz2-dev | bzip2-devel | Azure Linux 3.0 |  |
| runtime | libexpat1-dev | expat-devel | Azure Linux 3.0 |  |
| runtime | uuid-dev | util-linux-devel | Azure Linux 3.0 |  |
| runtime | libglib2.0-dev | glib-devel | Azure Linux 3.0 |  |
| runtime | libx11-dev | libX11-devel | Azure Linux 3.0 |  |
| runtime | libxext-dev | libXext-devel | Azure Linux 3.0 |  |
| runtime | libxrender-dev | libXrender-devel | Azure Linux 3.0 |  |
| runtime | libsm-dev | libSM-devel | Azure Linux 3.0 |  |
| runtime | libpixman-1-dev | pixman-devel | Azure Linux 3.0 |  |
| runtime | libbrotli-dev | brotli-devel | Azure Linux 3.0 |  |
| runtime | libpcre2-dev | pcre2-devel | Azure Linux 3.0 |  |
| runtime | libnss3-tools | nss-tools | Azure Linux 3.0 |  |
| runtime | timgm6mb-soundfont | fluid-soundfont-gm | Fedora 39 | alternative: fluid-soundfont-gm (General MIDI soundfont, same role) |
| fonts | fontconfig | fontconfig | Azure Linux 3.0 |  |
| fonts | fonts-adf-gillius | adf-gillius-fonts | Fedora 39 |  |
| fonts | fonts-crosextra-caladea | google-crosextra-caladea-fonts | Azure Linux 3.0 |  |
| fonts | fonts-crosextra-carlito | google-carlito-fonts | Fedora 39 |  |
| fonts | fonts-dejavu | dejavu-sans-fonts dejavu-serif-fonts dejavu-sans-mono-fonts | Azure Linux 3.0 |  |
| fonts | fonts-dejavu-extra | dejavu-lgc-sans-fonts | Fedora 39 |  |
| fonts | fonts-freefont-ttf | gnu-free-sans-fonts gnu-free-serif-fonts gnu-free-mono-fonts gnu-free-fonts-common | Fedora 39 |  |
| fonts | fonts-gfs-baskerville | gfs-baskerville-fonts | Fedora 39 |  |
| fonts | fonts-gfs-porson | gfs-porson-fonts | Fedora 39 |  |
| fonts | fonts-inter | rsms-inter-fonts | Fedora 39 |  |
| fonts | fonts-ipafont-gothic | ipa-gothic-fonts | Fedora 39 |  |
| fonts | fonts-liberation | liberation-fonts liberation-sans-fonts liberation-serif-fonts liberation-mono-fonts | Fedora 39 |  |
| fonts | fonts-liberation2 | liberation-fonts liberation-sans-fonts | Fedora 39 |  |
| fonts | fonts-liberation-sans-narrow | liberation-narrow-fonts | Fedora 39 |  |
| fonts | fonts-noto-cjk | google-noto-sans-cjk-ttc-fonts | Azure Linux 3.0 |  |
| fonts | fonts-noto-cjk-extra | google-noto-serif-cjk-ttc-fonts | Azure Linux 3.0 |  |
| fonts | fonts-noto-color-emoji | google-noto-emoji-color-fonts | Azure Linux 3.0 |  |
| fonts | fonts-tlwg-loma-otf | tlwg-loma-fonts | Fedora 39 |  |
| fonts | fonts-unifont | unifont-fonts unifont | Fedora 39 |  |
| fonts | fonts-wqy-zenhei | wqy-zenhei-fonts | Fedora 39 |  |
| fonts | xfonts-cyrillic | xorg-x11-fonts-cyrillic | Azure Linux 3.0 |  |
| fonts | xfonts-scalable | xorg-x11-fonts-Type1 xorg-x11-fonts-misc | Azure Linux 3.0 |  |
| graphviz | graphviz | graphviz | Azure Linux 3.0 |  |
| icarus | iverilog | iverilog | Fedora 39 |  |
| icarus | libreadline8 | readline | Azure Linux 3.0 |  |
| icarus | libtinfo6 | ncurses-libs | Azure Linux 3.0 |  |
| icarus | zlib1g | zlib | Azure Linux 3.0 |  |
| icarus | libbz2-1.0 | bzip2-libs | Azure Linux 3.0 |  |
| chatgpt-office | libreoffice | libreoffice-writer libreoffice-calc libreoffice-impress libreoffice-draw | Fedora 39 |  |
| chatgpt-office | libreoffice-base | libreoffice-base | Fedora 39 |  |
| chatgpt-office | libreoffice-math | libreoffice-math | Fedora 39 |  |
| chatgpt-office | libreoffice-gtk3 | libreoffice-gtk3 | Fedora 39 |  |
| chatgpt-office | libreoffice-nlpsolver | libreoffice-nlpsolver | Fedora 39 |  |
| chatgpt-office | libreoffice-report-builder | - | NONE |  |
| chatgpt-office | libreoffice-script-provider-bsh | - | NONE |  |
| chatgpt-office | libreoffice-script-provider-js | - | NONE |  |
| chatgpt-office | libreoffice-script-provider-python | libreoffice-pyuno | Fedora 39 |  |
| chatgpt-office | libreoffice-sdbc-firebird | - | NONE |  |
| chatgpt-office | libreoffice-sdbc-postgresql | libreoffice-postgresql | Fedora 39 |  |
| chatgpt-office | libreoffice-wiki-publisher | libreoffice-wiki-publisher | Fedora 39 |  |
| chatgpt-office | pandoc | pandoc | Fedora 39 |  |
| chatgpt-office | antiword | antiword | Fedora 39 |  |
| chatgpt-office | unrtf | unrtf | Fedora 39 |  |
| chatgpt-office | xmlstarlet | xmlstarlet | Azure Linux 3.0 |  |
| chatgpt-office | tesseract-ocr | tesseract tesseract-langpack-eng tesseract-osd | Fedora 39 |  |
| chatgpt-office | graphviz | graphviz | Azure Linux 3.0 |  |
| chatgpt-office | hunspell-en-us | hunspell-en-US hunspell-en | Azure Linux 3.0 |  |
| chatgpt-ocrlangs | tesseract-ocr-all | tesseract-langpack-deu tesseract-langpack-fra tesseract-langpack-spa tesseract-langpack-ita tesseract-langpack-por tesseract-langpack-rus tesseract-langpack-chi_sim tesseract-langpack-chi_tra tesseract-langpack-jpn tesseract-langpack-kor tesseract-langpack-ara tesseract-langpack-hin tesseract-langpack-tam tesseract-langpack-tel tesseract-langpack-kan tesseract-langpack-mal tesseract-langpack-ben tesseract-langpack-guj tesseract-langpack-mar tesseract-langpack-pan | Fedora 39 |  |
| chatgpt-browser | chromium | chromium chromium-headless | Fedora 39 |  |
| chatgpt-media | ffmpeg | ffmpeg-free | Fedora 39 |  |
| chatgpt-media | sox | sox | Azure Linux 3.0 |  |
| chatgpt-media | lame | lame | Azure Linux 3.0 |  |
| chatgpt-media | flac | flac | Azure Linux 3.0 |  |
| chatgpt-media | espeak | espeak-ng | Azure Linux 3.0 |  |
| chatgpt-media | gstreamer1.0-plugins-good | gstreamer1-plugins-good | Fedora 39 |  |
| chatgpt-media | gstreamer1.0-plugins-bad | gstreamer1-plugins-bad-free | Fedora 39 |  |
| chatgpt-media | gstreamer1.0-plugins-ugly | gstreamer1-plugins-ugly-free | Fedora 39 |  |
| chatgpt-media | gstreamer1.0-libav | gstreamer1-plugin-libav | Fedora 39 |  |
| chatgpt-media | timgm6mb-soundfont | fluid-soundfont-gm | Fedora 39 | alternative: fluid-soundfont-gm (General MIDI soundfont, same role) |
| chatgpt-media | python3-pyaudio | python3-pyaudio | Fedora 39 |  |
| chatgpt-media | libportaudio2 | portaudio | Fedora 39 |  |
| chatgpt-cad | openscad | openscad | Fedora 39 |  |
| chatgpt-cad | openscad-mcad | openscad-MCAD | Fedora 39 |  |
| chatgpt-dev | build-essential | gcc gcc-c++ make glibc-devel kernel-headers binutils | Azure Linux 3.0 |  |
| chatgpt-dev | gfortran | gcc-gfortran | Fedora 39 |  |
| chatgpt-dev | cmake | cmake | Azure Linux 3.0 |  |
| chatgpt-dev | ninja-build | ninja-build | Azure Linux 3.0 |  |
| chatgpt-dev | autoconf | autoconf | Azure Linux 3.0 |  |
| chatgpt-dev | automake | automake | Azure Linux 3.0 |  |
| chatgpt-dev | libtool | libtool | Azure Linux 3.0 |  |
| chatgpt-dev | swig | swig | Azure Linux 3.0 |  |
| chatgpt-dev | pkgconf | pkgconf pkgconf-pkg-config | Azure Linux 3.0 |  |
| chatgpt-dev | m4 | m4 | Azure Linux 3.0 |  |
| chatgpt-dev | patch | patch | Azure Linux 3.0 |  |
| chatgpt-dev | pahole | dwarves | Azure Linux 3.0 |  |
| chatgpt-dev | git | git | Azure Linux 3.0 |  |
| chatgpt-dev | jq | jq | Azure Linux 3.0 |  |
| chatgpt-dev | ripgrep | ripgrep | Azure Linux 3.0 |  |
| chatgpt-dev | rsync | rsync | Azure Linux 3.0 |  |
| chatgpt-dev | zip | zip | Azure Linux 3.0 |  |
| chatgpt-dev | unzip | unzip | Azure Linux 3.0 |  |
| chatgpt-dev | zstd | zstd | Azure Linux 3.0 |  |
| chatgpt-dev | socat | socat | Azure Linux 3.0 |  |
| chatgpt-dev | netcat-openbsd | nmap-ncat | Azure Linux 3.0 |  |
| chatgpt-dev | vim | vim | Azure Linux 3.0 |  |
| chatgpt-dev | python3-dev | python3-devel | Azure Linux 3.0 |  |
| chatgpt-dev | python3-tk | python3-tkinter | Fedora 39 |  |
| chatgpt-dev | pipx | pipx | Fedora 39 |  |
| chatgpt-devlibs | libgdal-dev | gdal-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libgeos-dev | geos-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libproj-dev | proj-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | proj-bin | proj | Azure Linux 3.0 |  |
| chatgpt-devlibs | libhdf5-dev | hdf5-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libnetcdf-dev | netcdf-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libpq-dev | postgresql-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libmariadb-dev | mariadb-connector-c-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | unixodbc-dev | unixODBC-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libssl-dev | openssl-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libxml2-dev | libxml2-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libxslt1-dev | libxslt-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libcurl4-openssl-dev | curl-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libboost-dev | boost-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libarmadillo-dev | armadillo-devel | Fedora 39 |  |
| chatgpt-devlibs | libspatialite-dev | libspatialite-devel | Fedora 39 |  |
| chatgpt-devlibs | libkml-dev | libkml-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libicu-dev | libicu-devel | Fedora 39 |  |
| chatgpt-devlibs | libjpeg-dev | libjpeg-turbo-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libpng-dev | libpng-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libtiff-dev | libtiff-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libwebp-dev | libwebp-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libavif-dev | libavif-devel | Fedora 39 |  |
| chatgpt-devlibs | libheif-dev | libheif-devel | Fedora 39 |  |
| chatgpt-devlibs | libsqlite3-dev | sqlite-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libzstd-dev | libzstd-devel | Fedora 39 |  |
| chatgpt-devlibs | liblz4-dev | lz4-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libbz2-dev | bzip2-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | liblzma-dev | xz-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | zlib1g-dev | zlib-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libx11-dev | libX11-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libxt-dev | libXt-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libcfitsio-dev | cfitsio-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libfreexl-dev | freexl-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libqhull-dev | qhull-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libsuperlu-dev | SuperLU-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libxerces-c-dev | xerces-c-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | liburiparser-dev | uriparser-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | librttopo-dev | librttopo-devel | Fedora 39 |  |
| chatgpt-devlibs | libblosc-dev | blosc-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libgnutls28-dev | gnutls-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libssh2-1-dev | libssh2-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libkrb5-dev | krb5-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libldap-dev | openldap-devel | Fedora 39 |  |
| chatgpt-devlibs | libgmp-dev | gmp-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libtirpc-dev | libtirpc-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | uuid-dev | libuuid-devel | Fedora 39 |  |
| chatgpt-devlibs | libxxhash-dev | xxhash-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libdav1d-dev | libdav1d-devel | Fedora 39 |  |
| chatgpt-devlibs | libaom-dev | libaom-devel | Fedora 39 |  |
| chatgpt-devlibs | libgif-dev | giflib-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libopenjp2-7-dev | openjpeg2-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libexpat1-dev | expat-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libarchive-dev | libarchive-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libjson-c-dev | json-c-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libltdl-dev | libtool-ltdl-devel | Fedora 39 |  |
| chatgpt-devlibs | libblas-dev | blas-devel openblas-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | liblapack-dev | lapack-devel | Azure Linux 3.0 |  |
| chatgpt-devlibs | libarpack2-dev | arpack-devel | Fedora 39 |  |
| chatgpt-devlibs | libtesseract-dev | tesseract-devel | Fedora 39 |  |
| chatgpt-devlibs | libleptonica-dev | leptonica-devel | Fedora 39 |  |
| chatgpt-devlibs | libpoppler-dev | poppler-devel poppler-cpp-devel | Fedora 39 |  |
| chatgpt-devlibs | libgraphviz-dev | graphviz-devel | Azure Linux 3.0 |  |
| chatgpt-langs | openjdk-21-jdk | msopenjdk-21 | Azure Linux 3.0 |  |
| chatgpt-langs | ant | ant | Azure Linux 3.0 |  |
| chatgpt-langs | ruby-full | ruby rubygems rubygem-rake | Azure Linux 3.0 |  |
| chatgpt-langs | php8.4-cli | php-cli php | Azure Linux 3.0 |  |
| chatgpt-langs | tcl | tcl | Azure Linux 3.0 |  |
| chatgpt-langs | tk | tk | Azure Linux 3.0 |  |
| chatgpt-server | nginx | nginx | Azure Linux 3.0 |  |
| chatgpt-server | apache2 | httpd | Azure Linux 3.0 |  |
| chatgpt-server | supervisor | supervisor | Fedora 39 |  |
| chatgpt-server | firebird4.0-utils | firebird-utils firebird | Fedora 39 |  |
| chatgpt-desktop | xvfb | xorg-x11-server-Xvfb | Azure Linux 3.0 |  |
| chatgpt-desktop | x11vnc | x11vnc | Fedora 39 |  |
| chatgpt-desktop | websockify | python3-websockify | Fedora 39 |  |
| chatgpt-desktop | openbox | openbox | Fedora 39 |  |
| chatgpt-desktop | picom | picom | Fedora 39 |  |
| chatgpt-desktop | scrot | scrot | Fedora 39 |  |
| chatgpt-desktop | wmctrl | wmctrl | Fedora 39 |  |
| chatgpt-desktop | x11-utils | xorg-x11-utils | Azure Linux 3.0 |  |
| chatgpt-desktop | xauth | xorg-x11-xauth | Azure Linux 3.0 |  |
| chatgpt-desktop | xdg-utils | xdg-utils | Azure Linux 3.0 |  |
| chatgpt-desktop | gnome-screenshot | gnome-screenshot | Fedora 39 |  |
| chatgpt-desktop | inotify-tools | inotify-tools | Azure Linux 3.0 |  |
| chatgpt-desktop | xserver-xorg-video-dummy | xorg-x11-drv-dummy | Fedora 39 |  |
| chatgpt-desktop | dbus-x11 | dbus-x11 | Fedora 39 |  |
| chatgpt-fonts | fonts-croscore | google-arimo-fonts google-cousine-fonts google-tinos-fonts | Fedora 39 |  |
| chatgpt-fonts | fonts-crosextra-caladea | google-crosextra-caladea-fonts | Azure Linux 3.0 |  |
| chatgpt-fonts | fonts-crosextra-carlito | google-crosextra-carlito-fonts | Azure Linux 3.0 |  |
| chatgpt-fonts | fonts-dejavu | dejavu-sans-fonts dejavu-serif-fonts dejavu-sans-mono-fonts | Azure Linux 3.0 |  |
| chatgpt-fonts | fonts-lato | lato-fonts | Azure Linux 3.0 |  |
| chatgpt-fonts | fonts-liberation | liberation-sans-fonts liberation-serif-fonts liberation-mono-fonts liberation-fonts | Fedora 39 |  |
| chatgpt-fonts | fonts-liberation-sans-narrow | liberation-narrow-fonts | Fedora 39 |  |
| chatgpt-fonts | fonts-linuxlibertine | linux-libertine-fonts linux-libertine-biolinum-fonts | Fedora 39 |  |
| chatgpt-fonts | fonts-noto | google-noto-sans-fonts google-noto-serif-fonts google-noto-sans-mono-fonts | Fedora 39 |  |
| chatgpt-fonts | fonts-noto-cjk | google-noto-sans-cjk-ttc-fonts google-noto-serif-cjk-ttc-fonts | Azure Linux 3.0 |  |
| chatgpt-fonts | fonts-noto-color-emoji | google-noto-emoji-color-fonts | Azure Linux 3.0 |  |
| chatgpt-fonts | fonts-opensymbol | libreoffice-opensymbol-fonts | Fedora 39 |  |
| chatgpt-fonts | fonts-sil-gentium | sil-gentium-fonts sil-gentium-basic-fonts | Fedora 39 |  |
| chatgpt-fonts | fonts-urw-base35 | urw-base35-fonts | Fedora 39 |  |
