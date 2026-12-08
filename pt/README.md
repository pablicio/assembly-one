# Assembly One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="../en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


O hospital tem um problema de leitos. RISC-V do registrador ao painel da madrugada: memória não é banco, o computador não sabe o que você quis dizer, o loop, a fila, a prioridade. No último capítulo, o mesmo `livres` em C — para você ver o que o compilador estava fazendo.

```mermaid
flowchart LR
  TECLA[Tecla] --> CPU[RISC-V]
  CPU --> MEM[Memória]
  CPU --> PAINEL[Painel de leitos]
```


## Rodar

O livro está em pensarbem.com.br. Aqui é o laboratório: o código da página, na ordem dos capítulos. Nesta pasta, monte a imagem e abra um terminal.

```bash
cd .
docker build -t assembly-one:riscv docker
docker run -it --rm -v "${PWD}:/livro" assembly-one:riscv bash
```

No PowerShell o volume fica `"${PWD}:/projeto"`. Quando tem `projeto-final/` (ou `projeto/`), é o sistema no último capítulo.


Documentação completa: [README da série](../README.md).
