# Esvaziamento de um reservatório com múltiplos orifícios: dados, vídeos e o programa Tank

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24661461.svg)](https://doi.org/10.5281/zenodo.24661461)

Material do artigo *Modelagem, simulação e videoanálise da drenagem de um reservatório por meio de múltiplos orifícios* (L.M.N. Cardoso, N.S. da Silva e L.F.N. Marques, Revista Brasileira de Ensino de Física). **Leia o artigo primeiro**: ele explica o modelo, o experimento e o roteiro didático; aqui estão só os arquivos para você refazer os resultados e ir além.

## Conteúdo

| Pasta | O que tem |
|---|---|
| `dados/` | nível da água h(t) medido no Tracker, um `.txt` por ensaio (colunas `t` em s e `y` em mm, separadas por tabulação, ponto decimal; h = 0 no centro do orifício aberto mais baixo) |
| `videos/` | vídeo de cada ensaio (`.mp4`), para refazer a videoanálise no [Tracker](https://physlets.org/tracker/). **Os vídeos ficam em Assets da [release v1.0.0](https://github.com/FitSym/tanque-esvaziamento/releases/tag/v1.0.0) e no [Zenodo](https://doi.org/10.5281/zenodo.24661461)**; a pasta guarda só as somas de verificação |
| `programa/` | o programa Tank (Windows 10/11, 64 bits, sem instalação). **Baixe o `Tank.exe` em Assets da [release v1.0.0](https://github.com/FitSym/tanque-esvaziamento/releases/tag/v1.0.0) ou no [Zenodo](https://doi.org/10.5281/zenodo.24661461)** |

| Ensaio | Dados | Vídeo | Orifícios abertos | No artigo |
|---|---|---|---|---|
| E1 | `E1_orificio_unico_4mm.txt` | `E1_orificio_unico_4mm.mp4` | um Ø 4 mm | Figs. 3, 5a, 6, 7a; Tabs. 3, 4 |
| E2 | `E2_orificio_unico_6mm.txt` | `E2_orificio_unico_6mm.mp4` | um Ø 6 mm | Figs. 1a, 5b, 6, 7b, 10; Tabs. 3, 4 |
| E3 | `E3_par_4mm_6mm_mesmo_nivel.txt` | `E3_par_4mm_6mm_mesmo_nivel.mp4` | par Ø 4 + Ø 6 mm no mesmo nível | Figs. 5c, 6, 7c; Tabs. 3, 4 |
| E4 | `E4_tres_pares.txt` | `E4_tres_pares.mp4` | os seis orifícios (pares em H = 0, 40 e 80 mm) | Figs. 5d, 7d, 8, 9; Tabs. 3, 4 |

## Reproduza os erros do artigo no Tank

1. Baixe o `Tank.exe` em Assets da [release v1.0.0](https://github.com/FitSym/tanque-esvaziamento/releases/tag/v1.0.0) (ou no [Zenodo](https://doi.org/10.5281/zenodo.24661461)) e abra. Se o Windows avisar "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo** (o programa não tem assinatura digital).
2. Mantenha Tempo máximo = 1000 s e Aresta da base = 120 mm, e preencha a Coluna do líquido e os furos conforme a tabela.
3. Clique em **Simular**, depois em **Importar** (escolha o `.txt` do ensaio) e em **Erro RMS (%)**.

Pares no mesmo nível entram como um orifício equivalente: Ø = 7.2111 mm (√(4² + 6²)) e C<sub>d</sub> = 0.7538 para os coeficientes calibrados 0,83 e 0,72 (equação 28 do artigo).

| Ensaio | Coluna do líquido (mm) | Furo 1 (Ø; C<sub>d</sub>) | Furos 2 e 3 (H; Ø; C<sub>d</sub>) | Erro RMS (%) |
|---|---|---|---|---|
| E1 | 396.4 | 4; 1 → 0.83 | — | 7,32 → 0,51 |
| E2 | 440 | 6; 1 → 0.72 | — | 13,68 → 0,83 |
| E3 | 314.7 | 7.2111; 1 → 0.78 → 0.7538 | — | 10,32 → 0,95 → 1,55 |
| E4 | 474 | 7.2111; 1 → 0.7538 | 40 e 80; 7.2111; mesmo C<sub>d</sub> do furo 1 | 9,32 → 1,31 |

Para a Figura 6, varie C<sub>d</sub> de 0,60 a 1,00: os mínimos ficam em 0,83 (E1), 0,72 (E2) e 0,78 (E3). O botão **Salvar curvas** grava a curva simulada em `.txt`, para comparar tempos (Tabela 4) ou fazer seus próprios gráficos.

## Vá além

Os gráficos do artigo são só o começo. **Use estes dados para fazer os seus próprios gráficos e análises**, em aula, em trabalhos ou em pesquisa. Algumas ideias:

- √h × t para um orifício é uma reta: obtenha C<sub>d</sub> pela inclinação, sem o programa.
- Compare a vazão real, −A<sub>T</sub> dh/dt, com a ideal, A√(2gh). O C<sub>d</sub> é constante ao longo do ensaio?
- Faça h/h<sub>0</sub> × t/t<sub>v</sub> para os quatro ensaios no mesmo gráfico.
- Refaça a videoanálise de um vídeo e veja quanto a sua curva e o erro mudam.

Os `.txt` abrem no Excel, no LibreOffice, no Python, no Octave/MATLAB, no R ou no próprio Tank. Se fizer algo interessante, conte para nós abrindo uma *issue*.

## Citação e licenças

Cite o artigo e este repositório: L.M.N. Cardoso, N.S. da Silva e L.F.N. Marques, versão 1.0.0, https://github.com/FitSym/tanque-esvaziamento, Zenodo (2026), https://doi.org/10.5281/zenodo.24661461 (ver `CITATION.cff`). Programa: licença MIT (`LICENSE`). Dados e vídeos: CC BY 4.0 (`LICENSE-DADOS.md`). Contato: lfernando@unifesspa.edu.br.

---

**English.** Data, videos, and the portable Windows program Tank that accompany the paper *Modeling, simulation, and video analysis of reservoir drainage through multiple orifices* (Revista Brasileira de Ensino de Física). Please read the paper first. `dados/` holds the water level h(t) measured with Tracker for each test (t in s, y in mm), `videos/` the corresponding videos, and `programa/` the Tank program (interface available in English). The table above gives the inputs that reproduce the errors reported in the paper. You are encouraged to use these data to build your own plots and analyses. Program: MIT license; data and videos: CC BY 4.0.
