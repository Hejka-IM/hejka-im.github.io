# hejka-im.github.io

Witryna komunikatora [Hejka IM](https://github.com/sdorpl/Hejka-IM): https://hejka-im.github.io/

To repozytorium nie zawiera treści strony – przepływ `.github/workflows/pages.yml` składa ją z publicznych
repozytoriów programu (`site/`, `docs/index.html`, skrypt `tools/build-site.sh`) i SDK wtyczek
(`docs/sdk.html`) i publikuje na GitHub Pages. Zmiany treści – w repozytorium programu.

Przebudowa: codziennie, ręcznie (Actions → „Witryna” → Run workflow) albo
`gh workflow run pages.yml -R Hejka-IM/hejka-im.github.io`.
