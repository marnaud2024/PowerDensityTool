# Power Density Tool

Interface em MATLAB para estimar perdas, volume, rendimento e densidade de potência
(W/L) de um conversor CC-CC isolado. A ferramenta varre MOSFETs e diodos de SiC com
seus dissipadores, indutores de filtro e transformadores de alta frequência, e depois
combina os projetos viáveis de cada família num mapa de rendimento contra densidade.

Foi desenvolvida no GPEC/UFC e validada num conversor CC-CC isolado trifásico de 10 kW
com comutação suave. As equações estão descritas em [`docs/THEORY.txt`](docs/THEORY.txt).

## Como rodar

**No MATLAB** (Windows, macOS ou Linux), sem instalar nada:

```matlab
cd PowerDensityTool/src
PowerDensityApp
```

Testado no MATLAB R2023b. Não precisa de toolbox além do MATLAB base.

**No Windows, sem MATLAB:** baixe o `MyAppInstaller.exe` na
[página de Releases](https://github.com/marnaud2024/PowerDensityTool/releases) e
instale. O instalador baixa o MATLAB Runtime (gratuito), então precisa de internet. Para
atualizar, desinstale a versão anterior antes. A primeira abertura costuma levar alguns
minutos, e em algumas máquinas o programa empacotado não abre; nesse caso, use o
MATLAB.

## O que cada aba faz

| Aba | Modelo |
|---|---|
| MOSFET-I e MOSFET-II | Perdas de condução (Vdrop interpolado) e de comutação (Eon e Eoff dos modelos PLECS), com opção de ZVS. Dimensiona o dissipador de cada grupo. |
| Diode | Perda de condução do diodo SiC Schottky, com V_TO e R_d dependentes de Tj. |
| Dissipador (nas duas abas acima) | Cadeia térmica em regime permanente (Rjc, Rcs, Rha). Convecção natural e forçada pelas curvas de catálogo; as duas opções são geradas. |
| Inductor | Espiras com roll-off da permeabilidade, perda de núcleo por Steinmetz de cada material e permeabilidade, perda no cobre na temperatura do enrolamento, elevação de temperatura e volume. Núcleos de pó Magnetics e Magmattec. |
| Transformer | Espiras pela lei de Faraday com constante k informada, perda de núcleo pela GSE sobre a forma de onda real (grupos superior e inferior), rede neural para ferrites TDK, fator Fr de perda CA no cobre, perdas acopladas à temperatura do núcleo e volume com as camadas do enrolamento. |
| Power Density | Combina um projeto de cada família, aplica os multiplicadores e calcula perdas, volume, rendimento η = P_out/(P_out + perdas) e densidade P_out/volume. |

Nas abas de componente o eixo X é o volume e o Y são as perdas; o melhor projeto fica
perto da origem. O botão Calculate varre todo o catálogo; Filter / Plot restringe pelo
que está marcado nas árvores, e essa seleção é a que entra na combinação final.

## Valores padrão

Os campos abrem com os dados do conversor de referência (600 V de entrada, 920 V de
saída, 10 kW, 50 kHz):

- indutor: Vd = 300 V, corrente média 4,76 A, ripple de 1,5 A pico a pico, o que dá
  L = 1 mH;
- transformador: 600 V no primário, relação 1,2, 8 A RMS, k = 9, fio Litz AWG 38;
- Power Density: P_out = 10 kW e multiplicadores 1, 1, 1, 3 e 6 (MOSFET-I, MOSFET-II,
  diodo, indutor, transformador).

O ripple do indutor é em ampères (pico a pico) e é o mesmo valor usado no cálculo de L,
da corrente RMS e da excursão de fluxo. A frequência da aba do indutor é a da ondulação
que o indutor vê, e é nela que a perda no núcleo é calculada. No conversor de referência
ela é o dobro da de chaveamento (100 kHz), com pulsos de 720 V. Os valores padrão (300 V,
50 kHz, 1,5 A) dão o mesmo L = 1 mH, mas calculam a perda no núcleo em 50 kHz. A conta
está no docs/THEORY.txt, seção 5. No transformador, o multiplicador é o número
total de transformadores, metade em cada ponte.

## Resultados

Cada aba grava o que calculou em `.xlsx` e `.csv`. Rodando no MATLAB, os arquivos vão
para `output/`; no programa instalado, para `Documentos\PowerDensityTool\output`. O
botão "Open results folder" da aba Power Density abre essa pasta.

## Estrutura

```
src/
  PowerDensityApp.m      janela principal (7 abas)
  build_installer.m      gera o instalador para Windows
  pdpwr_demo.m           verificação rápida sem abrir a interface
  +test/regression.m     bateria de testes
  +pdpwr/
    density.m            combinação e métricas
    +loss/               mosfet, diode, core, pcore_magmattec
    +design/             inductor, transformer, heatsink
    +util/               catálogo, modelos PLECS, rede neural, caminhos, exportação
    +ui/                 uma função por aba
data/                    Catalog.xlsx, modelos PLECS e pesos da rede neural
docs/                    THEORY.txt (teoria) e DEVELOPER_GUIDE.txt (código)
reference/               planilhas de onde saíram os coeficientes do catálogo
assets/                  logos
build/                   instruções do instalador
```

Todo o cálculo está no pacote `+pdpwr`, que pode ser usado sem a interface. O
[`docs/DEVELOPER_GUIDE.txt`](docs/DEVELOPER_GUIDE.txt) descreve o catálogo, as
estruturas de dados e os cuidados para estender o código.

## Testes

```matlab
cd src
test.regression          % espera "Total failures: 0"
```

São 18 testes. Além da leitura do catálogo e de valores calculados à mão para MOSFET,
diodo, dissipador e combinação, eles conferem o coeficiente k1 da GSE contra a definição
de Li (2001), a GSE do transformador contra uma integração independente do fluxo
montado pela lei de Faraday, a perda de núcleo das ferrites TDK e, no indutor, o Bpk e a
temperatura do cobre. O penúltimo confere a leitura dos núcleos de transformador do
catálogo, e o último, que um Vgs acima da tabela PLECS da GeneSiC usa a curva de 18 V
sem virar escada na corrente.

## Instalador

```matlab
cd src
build_installer          % gera build/setup/MyAppInstaller.exe
```

Precisa do MATLAB Compiler (`license('test','Compiler')` deve retornar 1). O instalador
gerado só serve para Windows; em macOS ou Linux, rode pelo MATLAB ou compile no próprio
sistema.

## Versões

**1.2 (dezembro de 2026)**

- MOSFET: as tabelas PLECS passam a ser consultadas com cada eixo limitado
  separadamente. Nos G3R da GeneSiC a tabela de queda de tensão só tem Vgs de 15 e 18 V.
  Com Vgs acima de 18 V a versão anterior levava também a corrente para o ponto mais
  próximo da grade, e a queda de tensão virava uma escada na corrente. Agora vale a
  curva de 18 V com a corrente interpolada, e a aba MOSFET avisa quando o Vgs sai de 15
  a 18 V.
- Documentação: frequência da ondulação no indutor (docs/THEORY.txt, seção 5).

Os resultados do artigo da Revista Eletrônica de Potência (REP-2026-0038) foram
calculados com a versão 1.1.1 e Vgs = 20 V. Para reproduzir os números do artigo, use
a 1.1.1 (página de Releases). Na 1.2, nos G3R, 18 e 20 V dão o mesmo resultado.

**1.1.1 (outubro de 2026):** leitura dos núcleos de transformador do catálogo escritos
com vírgula decimal.

**1.1 (outubro de 2026)**

- Indutor: ripple em ampères e o mesmo valor no L, na corrente RMS e no fluxo; Bpk como
  metade da excursão de fluxo; roll-off sem a dupla multiplicação por 100, que anulava
  a queda de permeabilidade; resistência do cobre na temperatura ambiente mais a
  elevação.
- Transformador: perda total pela GSE com o coeficiente k1 (antes somava o Steinmetz
  clássico e usava k no lugar de k1); cada trecho de B(t) integrado no seu intervalo de
  tempo, com integral em forma fechada; perdas acopladas à temperatura do núcleo com
  iteração convergente; fator Fr; perda de núcleo das ferrites TDK, que estava zerada;
  volume do toroide com as camadas do enrolamento; números de peça Magmattec no lugar de
  "R-Ae".
- Power Density: rendimento P_out/(P_out + perdas); multiplicadores em todas as
  famílias; o filtro de cada aba vale na combinação.

**1.0 (julho de 2026):** primeira versão pública.

Os resultados da versão 1.1 diferem dos da 1.0 no indutor e no transformador por causa
dessas correções.

## Créditos

GPEC, Universidade Federal do Ceará. Autores: Adolfo José M. F. Araújo, João Felipe X.
P. Lima, Davi C. Amorim, João Rodrigo Arnaud da Cruz, Samanta Gadelha Barbosa e
Demercil de S. Oliveira Júnior. Licença MIT (ver [`LICENSE`](LICENSE)).

Os modelos PLECS em `data/plecs_mosfets/` foram derivados dos datasheets da Wolfspeed e
da GeneSiC e continuam sendo dos fabricantes. Estão aqui só para permitir reproduzir os
resultados.
