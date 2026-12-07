# Otimização de aletas em foguetes acadêmicos

Trabalho final de DCC136 (Inteligência Computacional), UFJF, 2026.3. Brendo Lee e Vinícius Martins.

O programa escolhe a geometria das aletas de um foguete para que o apogeu simulado fique perto
de um apogeu alvo `h*`. Ele respeita margem estática, flutter, rolamento e limites
geométricos. Os algoritmos estão em **C++**:

- inicialização por hipercubo latino;
- evolução diferencial;
- busca local simplificada e COBYQA;
- regras de Deb.

O voo é simulado pela biblioteca **RocketPy** (Python), chamada pelo C++ por processos
persistentes. O Python do projeto (`sim/`) só monta o foguete e roda o RocketPy.
O integrador padrão do voo é RK45; uma instância pode sobrescrevê-lo em `VOO`.

O repositório contém o código, as instâncias e os resultados finais usados no relatório em
`relatorio/`.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `include/aletas`, `src/` | Biblioteca C++: geometria, modelo, simulador (ponte), algoritmos, COBYQA, exportação, experimentos |
| `app/main.cpp` | Programa `aletas` (linha de comando) |
| `tests/` | Testes (CTest + mini-framework próprio) |
| `sim/` | `nucleo.py` (monta e simula no RocketPy), `worker.py` (processo persistente), `validar_instancias.py` |
| `instancias/<nome>/` | `foguete.py` (cópia fiel do exemplo do RocketPy), `instancia.json` (metadados, alvos, material), `dados/` |
| `experimentos/` | Configurações dos experimentos finais descritos no relatório |
| `resultados/` | Validação das instâncias, resultados finais, aletas exportadas e análises |
| `relatorio/` | Relatório em LaTeX (modelo SBC) |

## Montar o ambiente (Linux)

Requisitos: g++ com C++17, CMake ≥ 3.20 e [uv](https://docs.astral.sh/uv/). Para o relatório,
[tectonic](https://tectonic-typesetting.github.io/) (baixa os pacotes LaTeX sozinho).

```bash
git clone https://github.com/BrendoAlmeida/AutoAleta2.0.git
cd AutoAleta2.0
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python -r sim/requirements.txt   # rocketpy==1.14.0
git clone https://github.com/BrendoAlmeida/RocketPy.git ../RocketPy
uv pip install --python .venv/bin/python -e ../RocketPy            # fork local corrigido, enquanto o fix não sai em release
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build --output-on-failure      # inclui testes que chamam o RocketPy
```

Variáveis opcionais: `ALETAS_PYTHON` (interpretador) e `ALETAS_RAIZ` (raiz do projeto).

## Uso

```bash
# Validar as instâncias (aleta original × apogeu publicado pelo RocketPy, tolerância de 1%)
.venv/bin/python sim/validar_instancias.py              # todas; ou: ... genesis lince

# Rodar um experimento (retomável: execuções já presentes em resumo.csv são puladas; os
# parâmetros ficam em parametros.json e retomar com valores diferentes é recusado)
./build/aletas rodar --config experimentos/principal_reexecucao_20261206.json

# Validar com passo fino e exportar a melhor aleta por instância e representação
# (CSV, SVG em escala 1:1, DXF em mm e JSON em resultados/aletas/<inst>_<rep>_{original,otimizada}/)
./build/aletas exportar --config experimentos/principal_reexecucao_20261206.json

# Validar/exportar uma solução específica, ou a aleta original
./build/aletas validar  --instancia genesis --representacao trapezoidal --x "0.2;0.55;0.105;1;0;0.015" --saida /tmp/aleta
./build/aletas original --instancia lince --representacao livre

# Medir a vazão do simulador
./build/aletas bench --instancia genesis --processos 8 --n 48

# Estatística e tabelas para o relatório
./build/aletas analisar --config experimentos/principal_reexecucao_20261206.json

# Compilar o relatório (usa os dados finais e a comparação da ordem das buscas locais)
cd relatorio && tectonic -X compile relatorio.tex
```

O experimento principal usa `experimentos/principal_reexecucao_20261206.json`; a comparação
da ordem das buscas locais usa `experimentos/comparacao_ordem_busca_local_20261206.json`.
Os resultados finais já estão no repositório, então as tabelas e o relatório podem ser
recompilados sem repetir as simulações. Com a mesma semente, a execução é determinística.

### Configuração de experimento

As configurações completas ficam nos dois arquivos JSON citados acima. O principal compara
busca aleatória, evolução diferencial e buscas locais; o segundo compara as ordens das buscas
locais sob o mesmo orçamento.

- `orcamento`: número de simulações do RocketPy por execução. Geometrias inválidas não são
  simuladas e não contam.
- `de_bl` e `de_cobyqa`: a DE usa `(1 − fracao_busca_local)·orcamento` e a busca local usa o resto.
- `original`: avalia a aleta original uma vez (semente 0).
- Para acrescentar uma instância, crie `instancias/<nome>/` como as existentes, valide com
  `sim/validar_instancias.py <nome>` e inclua o nome na configuração.

## Saídas

- `resultados/validacao_instancias.csv`: reprodução dos exemplos do RocketPy.
- `resultados/conferencia_modelo.csv`: área e flutter do C++ × RocketPy.
- `resultados/experimentos/<nome>/resumo.csv` (uma linha por execução) e `convergencia/*.csv`.
- `resultados/aletas/`: aletas exportadas e `validacao.csv`.
- `resultados/analise/`: estatísticas e testes de Wilcoxon (`aletas analisar`).
- `relatorio/dados/<nome>/`: tabelas `.tex` e curvas de convergência para o relatório.
- `relatorio/relatorio.pdf`: o relatório compilado.

## Resultados principais (B = 800, 10 sementes)

- As aletas originais dos três foguetes são inviáveis sob as nossas hipóteses (G10 de 3 mm,
  SM entre 1,5 e 3,5 cal, flutter com margem de 50%).
- GENESIS: os métodos baseados em DE chegam a poucos centímetros da meta.
- Prometheus e Lince: as melhores soluções ficam a cerca de 212 m e 69 m do alvo, na fronteira
  das restrições de projeto.
- Wilcoxon (α = 0,05, correção de Holm): DE supera a busca aleatória nos seis casos; BL melhora
  a DE em quatro. COBYQA isolado para cedo, e a ordem das buscas locais pouco altera o resultado.

Dados das instâncias: repositório do RocketPy v1.14.0 (licença MIT). Bibliotecas de terceiros:
`third_party/nlohmann/json.hpp` (MIT).
