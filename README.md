# public-toolbox-5 - RPMs for Azure Linux 3.0

The **RPM equivalent of every `.deb` in [public-toolbox-4](https://github.com/silicon-valley-mafia/public-toolbox-4)**,
built for **Azure Linux 3.0** (x86_64, glibc 2.38) and usable **unpacked, without root** (no `rpm -i`, `tdnf` or `dnf`).
Every file is smaller than 100 MB (bigger ones are split into `.partNN` + `.parts.sha256`).

## Where the packages come from

| order | source | why |
|---|---|---|
| 1 | Azure Linux 3.0 official repos (base, extended, ms-oss, cloud-native, ms-non-oss) | native |
| 2 | Fedora 39 (archives.fedoraproject.org) | same glibc 2.38 as Azure Linux 3.0; has LibreOffice, pandoc, TeX Live 2023 with every collection, ffmpeg-free, iverilog, the extra fonts |
| 3 | AlmaLinux 9 + EPEL + CRB | last resort only (not needed so far) |

Per deb: [`rpms/MAPPING.md`](rpms/MAPPING.md) (deb -> rpm name(s) -> source -> note). Discovery data: [`fetch/DISCOVERY.md`](fetch/DISCOVERY.md).

## Layout

- `rpms/azl3/<set>/` and `rpms/f39/<set>/` (one folder per source, read `rpms/NOTE.md`) - the RPMs of a set (requested packages + full dependency closure, minus
  what every Azure Linux 3.0 system already has) + `MANIFEST.txt` (name, version-release, arch, size).
  Sets: `office`, `texlive`, `runtime`, `fonts`, `graphviz`, `icarus`.
  **The ChatGPT-sandbox (Debian 13) equivalent sets `chatgpt-*` moved to
  [public-toolbox-6](https://github.com/silicon-valley-mafia/public-toolbox-6)** on 2026-12-12 (5 GB repo cap; history of
  this repo restarted the same day to drop the old copies).
- `rpms/SMOKE-azl3.md` - result of the smoke test (unpacked by a normal user inside Azure Linux 3.0).
- `tools/unpack_rpms.py` - rootless unpacker (pure Python RPM + cpio reader; gzip/bzip2/xz/zstd).
- `tools/tex_env.sh` - builds the TeX file database, font maps and formats in the prefix.
- `tools/wheels/` - zstandard wheels so `unpack_rpms.py` reads zstd payloads without pip.
- `fetch/` - how it is made: `candidates.txt` -> `discover.yml` -> `make_requests.py` -> `requests/` -> `fetch-rpm.yml`.

## Use (no root)

Fetch only the folders you need (no full clone needed), then:

```sh
# one prefix per source: each program only sees libraries of its own distro; fonts are shared
for s in rpms/f39/*/;  do python3 tools/unpack_rpms.py "$s" ~/tbx/f39;  done
for s in rpms/azl3/*/; do python3 tools/unpack_rpms.py "$s" ~/tbx/azl3; done
python3 tools/unpack_rpms.py --fix ~/tbx/f39      # refresh fonts.conf now that both prefixes exist
export PATH="$HOME/tbx/azl3/bin:$HOME/tbx/f39/bin:$PATH"
soffice --headless --convert-to pdf file.docx
gcc hello.c -o hello           # the gcc/g++ wrappers add the prefix's headers, crt files and libc.so
# TeX: sh tools/tex_env.sh ~/tbx/f39 && . /tmp/tbx-tex.env && pdflatex file.tex
```

Split files are joined automatically by `unpack_rpms.py`; by hand: `cat x.rpm.part?? > x.rpm && sha256sum -c x.rpm.parts.sha256`.
