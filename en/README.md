# Assembly One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/assembly-one"><img src="../docs/covers/assembly-one-en.png" alt="Capa Assembly One" width="280"></a>
</p>


The hospital has a bed problem. RISC-V from the register to the night-shift panel. The last chapter writes the same `livres` in C — so you see what the compiler was doing.

<p align="center">
  [![Preview](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/assembly-one)
  [![Amazon](https://img.shields.io/badge/Amazon-buy-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HM87N91B)
</p>

## Architecture

```mermaid
flowchart LR
  TECLA[Tecla] --> CPU[RISC-V]
  CPU --> MEM[Memória]
  CPU --> PAINEL[Painel de leitos]
```


## How to follow the book

The e-book teaches; this folder lets the program run. Open `../pt`, build the image and start a shell. Each chapter has an examples folder — the file **as it stood at that point in the story**, not the finished system.

```bash
cd ../pt
docker build -t assembly-one:riscv docker
docker run -it --rm -v "${PWD}:/livro" assembly-one:riscv bash
```

In PowerShell the volume is `"${PWD}:/projeto"`. The final project, when present, is the whole system at the last chapter — useful once you have built the pieces.


Portuguese sources live in [`pt/`](../pt/). Chapter folders follow the book; `projeto-final/`, when present, is the system at the last chapter.

## How this book connects

- **[C One](../../c-one/en/README.md)** — the next step: the same hardware, the language the hospital will keep
- **[Linux One](../../linux-one/en/README.md)** — the environment the RISC-V simulator runs in

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
