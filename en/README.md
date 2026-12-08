# Assembly One — companion source code

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="https://www.pensarbem.com.br/assembly-one">
    <img src="../docs/covers/assembly-one-en.png" alt="Cover of Assembly One: From Zero to RISC-V, Editora Pensar Bem" width="280">
  </a>
</p>


<p align="center">
  [![Preview and buy](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/assembly-one)
  [![Amazon](https://img.shields.io/badge/Amazon-buy-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HM87N91B)
  [![Portuguese edition](https://img.shields.io/badge/Edição-português-009739?style=for-the-badge)](https://www.pensarbem.com.br/assembly-one)
</p>

**From Zero to RISC-V**

Official examples, Docker environment and final project for **Assembly One**, from [Editora Pensar Bem](https://www.pensarbem.com.br/tecnologia). Learn by building the system in the story. The e-book is not in this repository; this is the code the page asks you to run.

Learn Assembly from the ground up on a real, open-design processor: RISC-V running Linux. Memory, registers, branches, loops, addresses, subroutines, the stack, and an instruction's path through the processor, all while building an emergency department bed-status board with a complete Docker workbench and nothing to buy.

This archive is meant to be found by people looking for **Assembly One source code**, chapter-by-chapter examples, a reproducible environment and the portfolio project the book finishes. Keywords: RISC-V assembly.

## Buy Assembly One

Preview and purchase: [https://www.pensarbem.com.br/assembly-one](https://www.pensarbem.com.br/assembly-one). Full technology catalog: [https://www.pensarbem.com.br/tecnologia](https://www.pensarbem.com.br/tecnologia).

Amazon: [https://www.amazon.com.br/dp/B0HM87N91B](https://www.amazon.com.br/dp/B0HM87N91B).

## How to run the examples

Chapter folders keep the Portuguese slugs (`capitulos/00-antes-de-comecar`, …) because that is how the book — including the English edition — names them, except when a dedicated English tree exists.

```bash
git clone <this-repo-url> assembly-one
cd assembly-one
cd ../pt
docker build -t assembly-one:riscv docker
docker run -it --rm -v "${PWD}:/livro" assembly-one:riscv bash
# dentro do contêiner: roda capitulos/00-antes-de-comecar/leitos.s
```

In PowerShell the volume is `"${PWD}:/projeto"`.

## What is in this archive

- `pt/capitulos/` — one file per example, in book order
- `pt/Dockerfile` — pinned versions so the terminal output matches the page
- a final project under `pt/projeto-final/` when the volume ships a full system

### Files by chapter

| Capítulo | Arquivos |
|---|---|
| `00-antes-de-comecar` | `Dockerfile`, `leitos.s` |
| `01-o-hospital-tem-um-problema` | `leitos.s`, `roda`, `semfim.s`, `uti.s`, `leitos94.s` |
| `03-conhecendo-o-risc-v` | `leitos3.s` |
| `04-hello-hospital` | `oi.s`, `display`, `leitos.s`, `maximo.s`, `erro1.s`, `erro2.s`, `erro3.s`, `ps.s` |
| `05-memoria-nao-e-banco-de-dados` | `disponiveis.s`, `atualizar.s`, `uti.s`, `duas-alas.s` |
| `06-trinta-e-dois-registradores` | `livres.s`, `livres-a0.s`, `refeicoes.s`, `refeicoes2.s`, `conferencia.s` |
| `07-se-houver-leito-interne` | `admitir.s`, `admitir0.s`, `imediato.s`, `admitir-sem-j.s`, `lotado.s`, `dois.s` |
| `08-o-computador-nao-sabe-o-que-voce-quis-dizer` | `livres71.s`, `sem-la.s`, `depura`, `livres.s`, `livres-add.s`, `livres-sanidade.s` |
| `09-o-dia-em-que-o-hospital-descobriu-o-loop` | `semana.s`, `semana-sem-passo.s`, `semana-depois.s`, `semana-zero.s`, `contagem.s`, `quinzenas.s` |
| `10-fila-de-pacientes` | `fila.s`, `chegada.s`, `chegadas.s`, `soma-espera.s`, `chegadas-limite.s` |
| `11-prioridade` | `prioridade.s`, `empate.s`, `empate-bgt.s`, `maior-espera.s` |
| `12-tres-da-manha` | `noite.s`, `noite-depuracao.s`, `noite45.s` |
| `13-dezesseis-bits` | `ano.s`, `ano-lhu.s`, `setenta-mil.s`, `saida300.s`, `contador.s`, `menos40.s`, `contador-milhao.s` |
| `14-o-paciente-chegou` | `tecla.s`, `eco.s`, `plantao.s`, `painel.s`, `painel-sanidade.s` |
| `15-triagem` | `triagem.s`, `triagem-bruno.s` |
| `16-vamos-fazer-o-sistema` | `menu.s`, `menu-sem-faixa.s` |
| `17-dividindo-o-problema` | `sub.s`, `livres-sub.s`, `mostra-livres.s`, `refeicoes-sub.s`, `fatorial.s` |
| `18-o-turno-da-noite` | `painel-v1.s` |
| `19-o-que-acontece-num-load` | `teclas.txt` |
| `20-uma-instrucao-uma-viagem` | `teclas4.txt` |
| `21-so-falta-testar` | `testes.sh`, `painel-v2.s` |
| `22-o-codigo-que-ninguem-quer-mexer` | `painel_v0.s`, `painel_v0_nop.s`, `painel_v0_legivel.s` |
| `23-assembly-nao-era-sobre-assembly` | `livres.c`, `soma.c` |


If a file appears in more than one chapter, each chapter folder keeps the version from that point in the book.

## Series

**Assembly One** belongs to Programming One. More titles — Java, Python, PHP, AI One, Infra One, Mobile One — live in the [technology catalog](https://www.pensarbem.com.br/tecnologia).

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [Assembly One](https://www.pensarbem.com.br/assembly-one)
