# Assembly One

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/assembly-one"><img src="docs/covers/assembly-one.png" alt="Capa Assembly One" width="280"></a>
</p>


O hospital tem um problema de leitos. RISC-V do registrador ao painel da madrugada: memória não é banco, o computador não sabe o que você quis dizer, o loop, a fila, a prioridade. No último capítulo, o mesmo `livres` em C — para você ver o que o compilador estava fazendo.

<p align="center">
  <a href="https://www.pensarbem.com.br/assembly-one"><img src="https://img.shields.io/badge/Prévia-Pensar_Bem-009739?style=for-the-badge" alt="Prévia e compra"></a>
  <a href="https://www.amazon.com.br/dp/B0HM87N91B"><img src="https://img.shields.io/badge/Amazon-comprar-FF9900?style=for-the-badge" alt="Amazon"></a>
</p>

## Arquitetura

```mermaid
flowchart LR
  TECLA[Tecla] --> CPU[RISC-V]
  CPU --> MEM[Memória]
  CPU --> PAINEL[Painel de leitos]
```


## Rodar

O livro está em pensarbem.com.br. Aqui é o laboratório: o código da página, na ordem dos capítulos. Entre em `pt`, monte a imagem e abra um terminal.

```bash
cd pt
docker build -t assembly-one:riscv docker
docker run -it --rm -v "${PWD}:/livro" assembly-one:riscv bash
```

No PowerShell o volume fica `"${PWD}:/projeto"`. Quando tem `projeto-final/` (ou `projeto/`), é o sistema no último capítulo.


O código em português está em [`pt/`](pt/). `capitulos/` acompanha o livro; `projeto-final/`, quando existe, é o sistema no último capítulo.

## Com quem este livro conversa

- **[C One](../c-one/)** — o próximo degrau: o mesmo hardware, a linguagem que o hospital vai manter
- **[Linux One](../linux-one/)** — o ambiente em que o simulador RISC-V roda

## Licença

O código é MIT (Thiago Nogueira / Editora Pensar Bem). O texto, as capas e as artes dos livros são da editora.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [catálogo de tecnologia](https://www.pensarbem.com.br/tecnologia)
