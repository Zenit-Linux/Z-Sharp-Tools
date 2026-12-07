# Z-Sharp-Tools

Narzędzia deweloperskie języka Z# — **wersja 0.0.1** (numeracja: `Z-Sharp/docs/VERSIONING.md`).

| Narzędzie | Rola | Wersja |
|---|---|---|
| `zfmt` | formatter | 0.0.1 |
| `zlint` | linter (reguły Z000–Z061; Z060/Z061 dotyczą atrybutów `#[when(...)]`) | 0.0.1 |
| `ztest` | runner testów | 0.0.1 |
| `zls` | serwer języka (LSP) | 0.0.1 |
| `zdoc` | generator dokumentacji | 0.0.1 |

Każde narzędzie jest osobnym pakietem (`<narzędzie>/Z#.toml`, `edition = "0.2"`) zależnym od rdzenia `Z-Sharp` (katalog `Z-Sharp/`).
Wspólny manifest workspace'u: `Z#.toml` w katalogu głównym.

## Budowanie

CI (`.github/workflows/build.yml`) instaluje Z# instalatorem z repozytorium Z-Sharp, klonuje rdzeń i dla każdego narzędzia wykonuje:

```
cd <narzędzie> && ln -s ../Z-Sharp Z-Sharp
zsi --compile src/main.zsharp -o ../build/<narzędzie>
```

Test dymny sprawdza, że `<narzędzie> --version` zwraca `<narzędzie> 0.0.1`.
