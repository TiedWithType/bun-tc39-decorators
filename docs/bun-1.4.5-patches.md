# Bun 1.4.5 — patch zbiorczy i platformy

## Przypięta baza

Jedyny patch w repozytorium to [`patches/bun-combined.patch`](../patches/bun-combined.patch). Został przygotowany dla oficjalnego tagu `bun-v1.4.5`, commit:

```text
a7733435cf40429e3b35c36072769df2052b80f1
```

Nie nakładaj go na inną wersję Bun bez ponownego przygotowania i sprawdzenia patcha.

## Zakres zmian

1. **TC39 decorators + HMR** — syntetyczny moduł `bun:wrap` udostępnia helpery dekoratorów standardowych i prywatnych elementów. Testy obejmują HMR klienta i serwera, dekoratory klas/pól/metod/auto-accessorów, metadane, inicjalizatory i prywatne elementy.
2. **Android shared storage** — resolver toleruje określony przypadek `ENOENT` dla niedostępnego przodka ścieżki wyłącznie na Androidzie; błąd katalogu docelowego nie jest maskowany.
3. **Otwieranie URL w Termuksie** — próbuje `termux-open-url`, a następnie `xdg-open`, z obsługą błędów uruchomienia i niezerowego kodu wyjścia.
4. **Instalowanie binarek pakietów w Termuksie** — testy regresji obejmują zagnieżdżone wpisy `bin`, backend `copyfile` i ochronę symlinków.

## Macierz platform

Kod TC39/HMR nie zależy od architektury CPU. Zmiany Android/Termux są warunkowe i nie powinny zmieniać zachowania Linux, Windows ani macOS. Budowanie dla konkretnego targetu pozostaje odpowiedzialnością build systemu Bun.

| OS | Architektura | Wariant |
| --- | --- | --- |
| Linux | x86_64 | glibc |
| Linux | x86_64 | musl |
| Linux | AArch64 | glibc |
| Linux | AArch64 | musl |
| Android / Termux | AArch64 | Bionic |
| Windows | x86_64 | MSVC |
| Windows | AArch64 | MSVC |
| macOS | x86_64 | Darwin |
| macOS | AArch64 | Darwin |

Macierz określa zamierzone targety, nie potwierdza wykonania buildów. Cross-kompilacja wymaga właściwych toolchainów, bibliotek, sysrootów/SDK oraz targetów Rust. Dla Windows Bun dokumentuje cross-build z Linuxa z użyciem LLVM, xwin i targetów Rust. Obsługa cross-buildów macOS zależy od konkretnej rewizji systemu budowania Bun i dostępności SDK. Szczegóły: [Bun — building Windows](https://github.com/oven-sh/bun/blob/main/docs/project/building-windows.mdx).

## Nakładanie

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

Testy zależne od Androida są pomijane na innych platformach. Test shared-storage wymaga środowiska Android z odpowiednim zachowaniem montowania.

## Granice odpowiedzialności

Patch modyfikuje źródła Bun; nie zawiera toolchainów, SDK ani skryptów cross-kompilacji. Nie należy dodawać fikcyjnych zmian architektury do pliku diff — target CPU/OS wybiera system budowania Bun. Przed publikacją binarki trzeba wykonać build i test runtime na docelowej platformie.