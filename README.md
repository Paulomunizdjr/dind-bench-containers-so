<img width="100%" src="https://capsule-render.vercel.app/api?type=soft&color=0:0A0A0A,50:0B4F7A,100:0D80BF&height=140&section=header&text=DinD-Bench%20%E2%80%94%20Containers&fontSize=36&fontColor=FFFFFF&animation=fadeIn&fontAlignY=42&desc=Avalia%C3%A7%C3%A3o%20de%20Performance%20em%20Docker%20e%20Docker-in-Docker&descAlignY=70&descSize=15" alt="DinD-Bench Header"/>

<div align="center">

![Docker](https://img.shields.io/badge/Docker-29.10.1-0D80BF?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Kernel%206.12-0A0A0A?style=for-the-badge&logo=linux&logoColor=white)
![Alpine](https://img.shields.io/badge/Alpine-3.18%20(17.5MB)-0B4F7A?style=for-the-badge&logo=alpinelinux&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-12.1%20(357MB)-A81D33?style=for-the-badge&logo=debian&logoColor=white)

<br/>

📄 **[Acessar o Relatório Técnico Completo (PDF)](./relatorio_dind_bench_containers.pdf)**

</div>

---

# Avaliação de Performance de Arquiteturas em Contêineres (DinD-Bench)

Estudo experimental desenvolvido na disciplina de **Sistemas Operacionais** — **Universidade Federal do Pampa (UNIPAMPA)**, Campus Alegrete, RS.

---

## Objetivo

Avaliar comparativamente o desempenho de I/O de disco (`sysbench fileio rndrw`) e a pegada de armazenamento em quatro combinações arquiteturais de contêineres baseadas no repositório [DinDperf/DinD-Bench](https://github.com/DinDperf/DinD-Bench):

1. **Docker nativo + Alpine 3.18** (`musl libc`)
2. **Docker nativo + Debian 12.1** (`glibc`)
3. **Docker-in-Docker (DinD) + Alpine 3.18**
4. **Docker-in-Docker (DinD) + Debian 12.1**

---

## Ambiente Experimental

| Componente | Especificação |
| :--- | :--- |
| **CPU** | AMD Ryzen 5 7520U (x86_64, 4 núcleos / 8 threads, até 4,38 GHz) |
| **Memória RAM** | 14,91 GiB RAM |
| **Sistema Operacional** | Debian GNU/Linux 13 (trixie) — Kernel `6.12.118+deb13-amd64` |
| **Docker Engine** | `29.10.1` (`overlayfs` \| `systemd` cgroups) |
| **Workload** | `sysbench fileio rndrw`, 1 GiB (128 × 8 MiB), 4 threads, 10 s, 3 repetições por cenário |

---

## Principais Resultados

| Cenário | Reads/s (média ± dp) | Writes/s (média ± dp) | Leitura (MiB/s) | Escrita (MiB/s) | Lat. Média | Lat. p95 | Tamanho da Imagem |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Docker + Alpine** | 5.201,60 ± 6,52 | 3.467,73 ± 4,19 | 81,27 ± 0,10 | 54,18 ± 0,06 | 0,20 ms | 0,59 ms | **17,5 MB** |
| **Docker + Debian** | 5.177,96 ± 25,77 | 3.452,15 ± 17,20 | 80,90 ± 0,40 | 53,94 ± 0,27 | 0,20 ms | 0,59 ms | 357 MB |
| **DinD + Alpine** | 5.200,51 ± 5,18 | 3.467,06 ± 3,53 | 81,26 ± 0,08 | 54,17 ± 0,06 | 0,20 ms | 0,59 ms | **17,5 MB** |
| **DinD + Debian** | 5.204,70 ± 3,01 | 3.469,69 ± 2,05 | 81,32 ± 0,05 | 54,22 ± 0,03 | 0,20 ms | 0,59 ms | 357 MB |

### Gráficos Comparativos

![Throughput e IOPS](./charts/throughput_iops.png)

![Pegada de Armazenamento e Latência](./charts/footprint_latencia.png)

---

## Principais Conclusões

- **Overhead mínimo do DinD (< 0,5%):** em regime permanente de I/O sobre kernel Linux 6.12 + `overlayfs`, a execução aninhada (Docker-in-Docker) manteve vazão e latência equivalentes ao Docker nativo.
- **Melhor custo-benefício com Alpine:** o Alpine Linux entregou a mesma vazão (~81,3 MiB/s leitura, ~54,2 MiB/s escrita) e latência (p95 de 0,59 ms) do Debian, ocupando **20,4× menos espaço em disco** (`17,5 MB` vs. `357 MB`).

---

## Estrutura do Repositório

- [`relatorio_dind_bench_containers.pdf`](./relatorio_dind_bench_containers.pdf) — Relatório técnico completo
- [`charts/`](./charts) — Gráficos comparativos gerados com Matplotlib
- [`results/`](./results) — Logs brutos das 12 execuções do `sysbench` e especificações do host
