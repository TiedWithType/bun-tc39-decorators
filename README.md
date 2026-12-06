# Bun Runtime Patch

Jeden zbiorczy patch dla [Bun](https://github.com/oven-sh/bun), oparty na oficjalnym Bun **1.4.5** (`a7733435cf40429e3b35c36072769df2052b80f1`).

## Co zawiera

- **TC39 decorators w HMR** — udostępnia helpery dekoratorów w syntetycznym module `bun:wrap`, dla HMR klienta i serwera.
- **Android / Termux** — poprawia obsługę niedostępnego przodka ścieżek w shared storage, otwieranie URL oraz testy instalowania binarek pakietów i ochrony symlinków.
- **Testy regresji** — sprawdzają dekoratory TC39, aktualizacje HMR, zachowanie CWD w warunkach Androida oraz instalowanie poleceń pakietów w Termuksie.

## Jeden patch

Jedynym utrzymywanym plikiem patcha jest [`patches/bun-combined.patch`](patches/bun-combined.patch). Nie łącz go z innymi patchami. Jest kompletnym zestawem zmian dla przypiętej bazy Bun 1.4.5 — nie jest patchem dla dowolnej wersji Bun.

## Platformy i architektury

Zmiany TC39/HMR są niezależne od architektury CPU. Poprawki Termuksa są aktywowane warunkowo na Androidzie. Sam patch nie dodaje kompilatorów, SDK ani cross-toolchainów: wybór targetu i budowanie binarki wykonuje system budowania Bun.

| System | Architektura | ABI / wariant |
| --- | --- | --- |
| Linux | x86_64 | glibc |
| Linux | x86_64 | musl |
| Linux | AArch64 | glibc |
| Linux | AArch64 | musl |
| Android (Termux) | AArch64 | Bionic |
| Windows | x86_64 | MSVC |
| Windows | AArch64 | MSVC |
| macOS | x86_64 | Darwin |
| macOS | AArch64 | Darwin |

Macierz opisuje zamierzone targety platformowe Bun, a nie potwierdzone buildy tego repozytorium. Każdy target wymaga odpowiednich toolchainów, sysrootów/SDK i targetów Rust. Cross-build Windows i macOS ma dodatkowe wymagania opisane w dokumentacji upstream Bun. Binarki trzeba testować na docelowym systemie lub odpowiednim runnerze.

## Nakładanie patcha

```sh
git clone https://github.com/oven-sh/bun.git bun-source
cd bun-source
git checkout a7733435cf40429e3b35c36072769df2052b80f1
curl -fL https://raw.githubusercontent.com/TiedWithType/bun-tc39-decorators/main/patches/bun-combined.patch -o ../bun-combined.patch
git apply --check ../bun-combined.patch
git apply ../bun-combined.patch
git diff --check
```

## Testy regresji

```sh
bun bd test test/bake/dev/bundle.test.ts -t "TC39 decorators"
bun bd test test/cli/run/run_command.test.ts
bun bd test test/cli/install/termux-bin.test.ts
```

Testy specyficzne dla Androida są pomijane na pozostałych platformach. Test shared-storage wymaga środowiska Android, które odtwarza opisywany problem montowania.

## Ograniczenia

- Patch jest przypięty do Bun 1.4.5. Przed użyciem z inną wersją należy odświeżyć hunki i uruchomić testy.
- Zmiany w patchu nie implementują toolchainów ani obsługi ABI.
- Sukces kompilacji nie zastępuje testu uruchomienia binarki na docelowej platformie.
- Nie deklarujemy, że wszystkie targety z macierzy zostały zbudowane i przetestowane w tym repozytorium.