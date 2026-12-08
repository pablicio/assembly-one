# Assembly One — código-fonte do livro

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="https://www.pensarbem.com.br/assembly-one">
    <img src="docs/covers/assembly-one.png" alt="Capa do livro Assembly One: Do zero ao RISC-V, Editora Pensar Bem" width="280">
  </a>
</p>


<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/assembly-one)
  [![Amazon](https://img.shields.io/badge/Amazon-comprar-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HM87N91B)
</p>

**Do zero ao RISC-V**

Acervo oficial de exemplos, Docker e projeto final do livro **Assembly One**, da [Editora Pensar Bem](https://www.pensarbem.com.br/tecnologia). Aprenda Assembly construindo o sistema da história — não decorando slides. O e-book não entra neste repositório; aqui está o código que a página pede para você rodar.

Assembly do zero num processador de verdade e de projeto aberto: o RISC-V, rodando Linux. Memória, registradores, desvio, laço, endereço, sub-rotina, pilha e o caminho de uma instrução por dentro do processador, construindo o painel de leitos de um pronto-socorro — com toda uma bancada num contêiner Docker, sem nada para comprar.

Este repositório responde buscas de quem quer **código-fonte Assembly One**, exemplos por capítulo, ambiente reproduzível e o projeto de portfólio que o livro fecha. Palavras-chave: RISC-V assembly hospital leitos.

## Comprar o livro Assembly One

O PDF, o EPUB e a prévia grátis estão em [https://www.pensarbem.com.br/assembly-one](https://www.pensarbem.com.br/assembly-one). O catálogo completo de programação, IA e infraestrutura: [https://www.pensarbem.com.br/tecnologia](https://www.pensarbem.com.br/tecnologia).

Edição impressa/Kindle na Amazon: [https://www.amazon.com.br/dp/B0HM87N91B](https://www.amazon.com.br/dp/B0HM87N91B).

## Como executar os exemplos

```bash
git clone <url-deste-repositorio> assembly-one
cd assembly-one
cd pt
docker build -t assembly-one:riscv docker
docker run -it --rm -v "${PWD}:/livro" assembly-one:riscv bash
# dentro do contêiner: roda capitulos/00-antes-de-comecar/leitos.s
```

No PowerShell o volume é `"${PWD}:/projeto"`.

O código em português vive em [`pt/`](pt/). Cada capítulo do livro tem uma pasta em `pt/capitulos/` (ou o equivalente deste título). O primeiro arquivo é:

`pt/capitulos/00-antes-de-comecar/Dockerfile`

Abra o [README da pasta pt](pt/README.md) para o comando Docker original, sem o `cd pt`.

## O que tem neste acervo

- `pt/capitulos/` — um arquivo por exemplo, na ordem do livro **Assembly One**
- `pt/Dockerfile` — versões fixadas, para a saída do terminal ser a da página
- projeto final em `pt/projeto-final/` quando o volume constrói um sistema completo
- `en/` — documentação em inglês (e código com nomes em inglês, se a edição existir)

### Arquivos por capítulo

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


Se um arquivo aparece em mais de um capítulo, a pasta de cada capítulo guarda a versão daquele ponto do livro.

## Série

**Assembly One** faz parte de [Programming One](https://www.pensarbem.com.br/tecnologia). Outros títulos da editora — Java, Python, PHP, AI One, Infra One, Mobile One — estão no [catálogo de tecnologia](https://www.pensarbem.com.br/tecnologia).

## Licença

Código em MIT (Thiago Nogueira / Editora Pensar Bem). Texto, capas e artes dos livros são da editora.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [Assembly One no site](https://www.pensarbem.com.br/assembly-one)
