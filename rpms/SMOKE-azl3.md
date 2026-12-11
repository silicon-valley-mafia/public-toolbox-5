# Smoke test (2026-12-11, Microsoft Azure Linux 3.0, glibc 2.38)

Unpacked with `tools/unpack_rpms.py` as a normal user (no root, no rpm/tdnf): Fedora 39 sets into one prefix,
Azure Linux 3.0 sets into another (`PATH=azl3/bin:f39/bin`), then each check run once.

| check | result | first output line |
|---|---|---|
| iverilog | PASS | Icarus Verilog version 12.0 (stable) () |
| iverilog compile + vvp run | PASS | iverilog ok |
| pandoc | PASS | pandoc 3.1.3 |
| pandoc md to docx | PASS | docx ok |
| poppler pdftotext | PASS | pdftotext version 23.08.0 |
| qpdf | PASS | qpdf version 11.9.1 |
| pdftk | PASS | pdftk port to java 3.3.3 a Handy Tool for Manipulating PDF Documents |
| tesseract | PASS | tesseract 5.3.2 |
| tesseract languages | PASS | List of available languages in "/tmp/tbx/f39/usr/share/tesseract/tessdata/" (2): |
| imagemagick | PASS | Version: ImageMagick 7.1.1-39 Q16-HDRI x86_64 22428 https://imagemagick.org |
| imagemagick png | PASS | png ok |
| graphviz | PASS | dot - graphviz version 2.42.4 (0) |
| wkhtmltopdf | PASS | wkhtmltopdf 0.12.6 |
| wkhtmltopdf html to pdf | PASS | Loading page (1/2) |
| java 21 (Azure Linux msopenjdk) | PASS | openjdk version "21.0.13.1" 2026-11-17 LTS |
| pdfbox jar | PASS | /tmp/tbx/f39/usr/share/java/pdfbox.jar |
| libreoffice version | PASS | LibreOffice 7.6.7.2 60(Build:2) |
| libreoffice txt to pdf | PASS | I/O warning : failed to load external entity "/usr/share/liblangtag/language-subtag-registry.xml" |
| libreoffice docx to pdf | PASS | I/O warning : failed to load external entity "/usr/share/liblangtag/language-subtag-registry.xml" |
| libreoffice dangling links | PASS | 0 dangling |
| ffmpeg | PASS | ffmpeg version 6.1.2 Copyright (c) 2000-2024 the FFmpeg developers |
| ffmpeg encode mp4 | PASS | t.mp4 6702 bytes |
| gst-inspect | PASS | gst-inspect-1.0 version 1.20.0 |
| gcc | PASS | gcc (GCC) 13.2.0 |
| libc.so / libc_nonshared.a found (diagnostic) | PASS | lrwxrwxrwx 1 tester tester 7 Dec 11 22:35 /tmp/tbx/azl3/lib64 -> usr/lib lrwxrwxrwx 1 tester tester 3 Dec 11 22:35 /tmp/tbx/azl3/usr/lib64 -> lib /tmp/tbx/azl3/usr/lib/libc.so /tmp |
| ld scripts point into the prefix | PASS | /tmp/tbx/azl3/usr/lib64/libc.so |
| gcc compile + run (wrapper adds prefix paths) | PASS | gcc ok |
| g++ compile + run | PASS | g++ ok |
| make | PASS | GNU Make 4.4.1 |
| git | PASS | git version 2.45.4 |
| curl | PASS | curl 8.11.1 (x86_64-pc-linux-gnu) libcurl/8.11.1 OpenSSL/3.3.7 zlib/1.3.2 zstd/1.5.5 libssh2/1.11.1 nghttp2/1.61.0 |
| openssl | PASS | OpenSSL 3.3.7 7 Apr 2026 (Library: OpenSSL 3.3.7 7 Apr 2026) |
| xxd | PASS | 00000000: 6869 0a                                  hi. |
| Xvfb | PASS | Xvfb present |
| python3 headers | PASS | /tmp/tbx/azl3/usr/include/python3.12/Python.h |
| pipx | PASS | 1.7.1 |
| perl (bundled) | PASS | perl v5.38.2 |
| font files | PASS | 207 |
| font families (shared by both prefixes) | PASS | 203 |
| soundfont | PASS | /tmp/tbx/f39/usr/share/soundfonts/FluidR3_GM.sf2 |
| pdftex | PASS | pdfTeX 3.141592653-2.6-1.40.25 (TeX Live 2023/Fedora 39) |
| xetex | PASS | XeTeX 3.141592653-2.6-0.999995 (TeX Live 2023/Fedora 39) |
| luatex | PASS | This is LuaTeX, Version 1.17.0 (TeX Live 2023/Fedora 39) |
| kpathsea | PASS | kpathsea version 6.3.5 |
| latexmk | PASS | Latexmk, John Collins, 7 Apr. 2024. Version 4.85 |
| tex_env.sh (file db + maps + formats) | PASS | updmap.cfg: 231 maps |
| pdflatex hello | PASS | h.pdf 24045 bytes |
| preview.sty (preview-latex-style) | PASS | /tmp/tbx/f39/usr/share/texlive/texmf-dist/tex/latex/preview/preview.sty |
| latex-extra / science / greek files | PASS | 4 of 4 found |
| xelatex hello | PASS | x.pdf ok |
| lualatex hello | PASS | l.pdf ok |
