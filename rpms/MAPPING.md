# deb -> rpm mapping (public-toolbox-4 debs -> public-toolbox-5 rpms)

Target: **Azure Linux 3.0** (x86_64, glibc 2.38). Source rule: Azure Linux 3.0 first, then Fedora 39 (same glibc 2.38; also gives one consistent TeX Live 2023), then AlmaLinux 9 + EPEL.

130 deb packages: 72 from Azure Linux 3.0, 58 from Fedora 39, 0 from AlmaLinux 9, 0 without any RPM.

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
