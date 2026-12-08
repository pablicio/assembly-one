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


## Como acompanhar o livro

O e-book ensina; esta pasta deixa o programa rodando. Entre em `.`, construa a imagem e abra um terminal nela. Cada capítulo do livro tem uma pasta de exemplos — a versão do arquivo **naquele ponto da história**, não a versão final.

```bash
cd .
docker build -t assembly-one:riscv docker
docker run -it --rm -v "${PWD}:/livro" assembly-one:riscv bash
```

No PowerShell o volume é `"${PWD}:/projeto"`. O projeto final, quando existe, é o sistema inteiro no estado do último capítulo — útil para ver o desenho completo depois de ter construído as peças.


Documentação completa: [README da série](../README.md).
