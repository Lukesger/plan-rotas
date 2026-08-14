# Planejador de Rotas de Mapeamento com Drone — Documentação Técnica

Documento de handoff para quem for editar ou estender o arquivo `planejador-rotas-drone.html`.

---

## 1. Visão geral

Aplicação de página única (**~550 linhas, arquivo único**) que recebe um ponto de partida e uma lista de municípios com coordenadas e hectares, e devolve:

- a **ordem ótima** de visita das cidades (menor deslocamento total);
- a **divisão do trabalho** entre N pilotos;
- as **distâncias e tempos reais por rodovia** de cada trecho;
- um **cronograma dia a dia** por piloto, com almoço, pernoites e horários;
- um **mapa** com o traçado real das rotas.

### Decisões de arquitetura

| Decisão | Motivo |
|---|---|
| Arquivo único, sem build | Abre com duplo-clique, funciona offline (salvo o roteamento), fácil de versionar e enviar por e-mail |
| Sem framework (JS puro) | Zero dependência de toolchain; qualquer pessoa edita com um editor de texto |
| Sem backend | Não há servidor para manter; todo o cálculo roda no navegador do usuário |
| Sem persistência | **A planilha Excel é o "banco de dados"** — recarregar a página zera o estado por design |

> **Importante:** não use `localStorage`/`sessionStorage` se for editar este arquivo dentro do ambiente Claude Artifacts — não são suportados lá. Rodando como arquivo local no navegador, funcionam normalmente.

---

## 2. Dependências externas (via CDN)

Ambas carregam no topo do arquivo (linhas 4–6):

| Biblioteca | Versão | Para quê |
|---|---|---|
| **Leaflet** | 1.9.4 | Renderização do mapa |
| **SheetJS (xlsx)** | 0.18.5 | Leitura de planilhas Excel/CSV |

Serviços de rede consumidos em runtime:

- **CartoDB dark tiles** — fundo do mapa
- **OSRM** (`router.project-osrm.org`) — roteamento real por rodovia

**Sem internet:** o app ainda calcula tudo, mas o mapa fica sem fundo e as distâncias caem para o modo estimativa.

---

## 3. Estrutura do arquivo

O arquivo tem três blocos na ordem:

```
linhas   1–6     <head>: meta tags + CDNs
linhas   7–98    <style>: CSS completo (design tokens no :root)
linhas  99–208   HTML: painel de entrada (esquerda) + saída (direita)
linhas 209–551   <script>: toda a lógica
```

### Mapa das funções (bloco `<script>`)

| Linha | Função | Responsabilidade |
|---|---|---|
| 210 | `PALETTE` | Cores dos pilotos (1 cor por piloto, cicla se >8) |
| 212 | `haversine(a,b)` | Distância em linha reta entre dois pontos (km) |
| 217 | `solveTSP(nodes,ret)` | **Ordem ótima das cidades** |
| 249 | `kmeans(points,k)` | Agrupamento geográfico → modo "Compacto" |
| 268 | `cstat(g)` | Centro geográfico de um grupo |
| 269 | `balancedClusters(points,k)` | **Modo "Híbrido"** — equilibra carga |
| 291 | `buildSchedule(...)` | **Cronograma**: almoço, pernoites, jornada |
| 338–380 | `cellNum`, `twoCoords`, `rowsToStops`, `importFile` | Importação de planilha |
| 398 | `drawMap(start,pilotsData)` | Desenho do mapa |
| 422 | `estimateLegs(...)` | Distâncias estimadas (fallback) |
| 428 | `osrmLegs(...)` | **Distâncias reais** via OSRM (async) |
| 443 | `run()` | **Orquestrador** — chama tudo e renderiza |
| 548–549 | listeners | Botão "Gerar roteiro" e input de arquivo |

---

## 4. O pipeline (como tudo se conecta)

Esta é a parte mais importante para entender antes de editar. Tudo acontece dentro de `run()`:

```
1. LER ENTRADAS
   ↓ texto do textarea + campos de parâmetros → objeto P

2. DIVIDIR ENTRE PILOTOS
   ↓ kmeans() ou balancedClusters() → N grupos de cidades

3. PARA CADA PILOTO:
   ├─ solveTSP()      → define a ORDEM das cidades
   ├─ osrmLegs()      → distâncias REAIS na ordem definida
   │  └─ (falhou?)    → estimateLegs() como fallback
   └─ buildSchedule() → monta o cronograma dia a dia

4. RENDERIZAR
   ↓ estatísticas + mapa + cronogramas
```

**Regra de ouro:** a ordem é decidida **antes** do roteamento real. O TSP usa distância em linha reta (barata, permite testar milhares de combinações); só depois de fixada a ordem é que se consulta o OSRM, com **1 requisição por piloto**. Inverter isso exigiria milhares de requisições e tornaria o app inutilizável.

---

## 5. Os algoritmos

### 5.1 `solveTSP` — ordem das cidades

Problema do Caixeiro Viajante, com dois caminhos conforme o tamanho:

- **≤ 13 paradas → Held-Karp** (programação dinâmica). Resultado **matematicamente ótimo**, testa todas as combinações. Complexidade `O(n²·2ⁿ)`.
- **> 13 paradas → Vizinho Mais Próximo + 2-opt.** Heurística: resultado muito bom, mas sem garantia de ser o ótimo.

O índice `0` é **sempre** o ponto de partida e fica fixo. O parâmetro `ret` indica se a rota fecha o ciclo de volta ao início.

> **Ao editar:** o limite de 13 está no `if(n<=13)`. Subir para 15–16 ainda roda, mas o tempo cresce exponencialmente — 20 paradas travariam o navegador.

### 5.2 `kmeans` / `balancedClusters` — divisão entre pilotos

**Modo Compacto (`kmeans`):** agrupa por proximidade geográfica pura. Regiões bem fechadas, menos deslocamento, mas **cargas desiguais** (ignora hectares).

**Modo Híbrido (`balancedClusters`, padrão):** parte do k-means e itera — a cada rodada, pega o piloto **mais carregado** e transfere a cidade que mais reduz o pico para o **vizinho geograficamente mais próximo**. Para quando nenhuma transferência melhora.

Exemplo real (11 cidades, 1.230 ha, 3 pilotos):

```
Compacto: 360 / 600 / 270 ha   → pico 600
Híbrido:  480 / 480 / 270 ha   → pico 480  ✓
```

> **Limitação conhecida e intencional:** o híbrido **não iguala perfeitamente**. Quando um conjunto de cidades é geograficamente isolado (o grupo de 270 ha acima), enchê-lo obrigaria um piloto a cruzar o território de outro. O algoritmo prefere deixar desigual a violar a geografia. Para forçar equilíbrio máximo ignorando geografia, seria preciso um terceiro modo.
>
> **Cuidado ao editar:** já houve um bug aqui com **1 piloto** (tentava transferir para vizinho inexistente). A guarda `if(k<=1||clusters.length<2) return clusters;` e o `if(tgt<0) continue;` existem por isso — **não remova**.

### 5.3 `buildSchedule` — cronograma

Recebe a ordem e as distâncias já resolvidas, e simula o relógio minuto a minuto.

Monta uma fila de tarefas alternadas — `drive` (deslocamento) e `map` (mapeamento) — e as encaixa no calendário respeitando:

- **Início e fim da jornada** (`ws` / `we`)
- **Almoço** — inserido ao cruzar o horário definido
- **Fim do dia** — se a tarefa não cabe, ela é **partida** (marcada com a tag "continua") e retomada no dia seguinte
- **Pernoite** — registrado no local onde o piloto parou; se parou em deslocamento, marca "em trânsito → destino"

Fórmula do tempo de mapeamento:

```js
minutos = setup + (hectares / (rate * 2)) * 60
// rate = ha por 30min; rate*2 = ha por hora
```

Retorna: `{events, nights, totalKm, totalMapMin, days}`.

---

## 6. Roteamento real (OSRM)

`osrmLegs()` monta **uma** requisição por piloto com todos os waypoints na ordem já definida:

```
https://router.project-osrm.org/route/v1/driving/{lon,lat};{lon,lat};...
  ?overview=full&geometries=geojson&annotations=distance,duration
```

Retorna `legs` (km e minutos de cada trecho) e `geo` (traçado da estrada para o mapa). Timeout de 12s via `AbortController`.

O **buffer de trânsito** multiplica o tempo do OSRM, que é de fluxo livre:

```js
minutes: (l.duration/60) * P.buffer   // buffer = 1 + (campo% / 100)
```

**Fallback:** qualquer falha (rede, sandbox, timeout) cai em `estimateLegs()` silenciosamente e o indicador de status fica âmbar. O app nunca quebra por causa do roteamento.

### Trocar o provedor de roteamento

O servidor público do OSRM é gratuito e sem chave, mas é destinado a testes — para uso rotineiro em volume, considere:

| Opção | Como fazer |
|---|---|
| **OSRM próprio** | Suba um servidor OSRM e troque só a URL base em `osrmLegs()`. Mesma API, zero mudança de lógica. |
| **OpenRouteService** | Chave gratuita (~2.000 req/dia). Formato de resposta diferente — adaptar o parsing de `legs`. |
| **Google Directions** | Mais preciso (trânsito em tempo real), pago. Trocar URL e parsing. |

Em todos os casos, a mudança fica **contida dentro de `osrmLegs()`** — o resto do pipeline não muda, desde que a função continue devolvendo `{legs:[{km,minutes}], geo:[[lat,lon],...]}`.

---

## 7. Importação de planilha

`rowsToStops()` detecta as colunas automaticamente por **regex sobre o cabeçalho normalizado** (minúsculas, sem acento):

| Coluna | Padrões reconhecidos |
|---|---|
| Nome | `munic`, `cidade`, `nome`, `local` |
| Latitude | `lat` |
| Longitude | `lon`, `lng`, `long` |
| Coordenadas juntas | `coord` |
| Hectares | `hectar`, `area`/`área`, `ha` |

Formatos suportados: com cabeçalho, sem cabeçalho (adivinha por posição), coordenadas separadas ou juntas numa célula (`-22.47, -46.14`), e vírgula decimal (`-22,471326`).

A saída é **texto** no formato `nome; lat; lon; ha`, injetado no `<textarea id="stops">`. Ou seja: **a planilha só preenche o textarea** — a fonte da verdade continua sendo o texto. Isso mantém tudo editável à mão depois de importar.

> Para aceitar novos nomes de coluna, basta adicionar ao regex correspondente em `rowsToStops()`.

---

## 8. Referência de campos da interface

| ID | Campo | Uso |
|---|---|---|
| `start` | Ponto de partida | `nome; lat; lon` |
| `stops` | Municípios | Uma linha por cidade |
| `xlsx` / `fname` | Importar planilha | Input de arquivo e nome exibido |
| `pilots` | Nº de pilotos | 1–8 (limitado no código) |
| `mode` | Divisão do trabalho | `hybrid` \| `compact` |
| `rate` | Ritmo | ha por 30 min (padrão 50) |
| `defHa` | ha padrão | Usado quando a linha não traz hectares |
| `setup` | Setup por área | Minutos de montagem/decolagem |
| `ws` / `we` | Jornada | Início e fim (`HH:MM`) |
| `lunch` / `lt` | Almoço | Duração (min) e horário de início |
| `real` | Distâncias reais | Checkbox — liga o OSRM |
| `buffer` | Buffer de trânsito | % sobre o tempo do OSRM |
| `speed` / `wind` | Estimativa | **Só usados no fallback** |
| `ret` | Retorno | Cada piloto volta ao início |

Elementos de saída: `stats`, `caption`, `routestatus`, `map`, `schedule`, `err`.

---

## 9. Como estender — receitas práticas

### Adicionar um novo parâmetro
1. Criar o `<input id="meuParam">` na seção apropriada do HTML;
2. Ler dentro de `run()`, no objeto `P`: `meuParam: +document.getElementById('meuParam').value || padrao`;
3. Usar em `buildSchedule()` ou onde fizer sentido.

### Ideias de funcionalidades (com onde mexer)

| Funcionalidade | Onde |
|---|---|
| **Exportar cronograma (Excel/PDF)** | Nova função lendo `pilotsData`; SheetJS já está carregado para XLSX |
| **Janela de voo** (ex.: só das 9h às 16h por causa de luz/vento) | `buildSchedule()`, nova restrição de horário |
| **Pausa a cada X horas** | `buildSchedule()`, mesma lógica do almoço |
| **Equilibrar por tempo total** (não só hectares) | `balancedClusters()`, trocar o peso `s.ha` por tempo estimado |
| **Modo "equilíbrio máximo"** | Novo valor no `<select id="mode">` + função que ignora a distância geográfica |
| **Salvar/carregar projeto** | Serializar entradas em JSON (⚠ ver nota sobre storage na seção 1) |
| **Custo estimado** (diárias, combustível, hotel) | Novos campos + cálculo sobre `totalKm` e `nights` |
| **Múltiplas bases de partida** | Mudança estrutural: hoje o índice `0` é a base única |

### Ao mexer no CSS
Todas as cores estão como variáveis em `:root` (linhas 8–15). Mudar o tema é editar ali. `PALETTE` (linha 210) é separada — são as cores dos pilotos no mapa e nos blocos.

---

## 10. Armadilhas conhecidas

1. **`run()` é `async`.** Se for chamá-la de algum lugar novo, use `await` ou `.then()`.
2. **Nunca remova as guardas de `balancedClusters`** (seção 5.2) — foram adicionadas para corrigir um crash real.
3. **O limite de 13 no TSP é exponencial.** Subir demais trava o navegador.
4. **OSRM pode ser bloqueado em sandboxes.** Se o status ficar âmbar, baixe o HTML e abra direto no navegador.
5. **Coordenadas: o OSRM usa `lon,lat`** (invertido em relação ao Leaflet, que usa `lat,lon`). Confira a ordem ao mexer nessas funções.
6. **Sem persistência por design.** Recarregar zera tudo — a planilha é o backup.
7. **A precisão do cronograma depende dos parâmetros.** `setup`, `rate` e `buffer` são suposições iniciais; **calibre com dados reais de campo** — é o que mais afeta a fidelidade do resultado.

---

## 11. Como testar uma alteração

Não há suíte automatizada. Checklist manual mínimo após qualquer mudança:

- [ ] **1 piloto** (caso que já quebrou uma vez)
- [ ] **3 pilotos**, nos dois modos (híbrido e compacto)
- [ ] **Mais pilotos que cidades** (ex.: 8 pilotos, 3 cidades)
- [ ] **Importar planilha** nos formatos com e sem hectares
- [ ] **Sem internet / OSRM off** — confirmar que cai na estimativa sem quebrar
- [ ] **Uma cidade só**
- [ ] Console do navegador (F12) sem erros

Para checar a sintaxe do JS antes de abrir no navegador, extraia o bloco `<script>` e rode `node --check`.
