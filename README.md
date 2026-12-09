# 🤖 Self-Evolving RL-PID-AGV — Reinforcement Learning como camada adaptativa sobre PID para rastreamento de trajetória de AGVs

### Python · NumPy · PyTorch · Matplotlib · Jupyter · Reinforcement Learning · Controle PID · MCTS · Robust RL · GitHub Actions

[![ci](https://github.com/Yuri-Fernando/Self_Evolving_RL_PID-AGV/actions/workflows/ci.yml/badge.svg)](https://github.com/Yuri-Fernando/Self_Evolving_RL_PID-AGV/actions/workflows/ci.yml)
![testes](https://img.shields.io/badge/testes%20robust%20RL-10-2a78d6)
![versão](https://img.shields.io/badge/vers%C3%A3o-v3.0-4a5563)
![license](https://img.shields.io/badge/license-n%C3%A3o%20definida-4a5563)

## Status

🟢 **Concluído — projeto de portfólio / pesquisa aplicada em controle e IA (V1 RL+PID · V2 Dual Network + MCTS · V3 Robust / Adversarial RL)**

Projeto desenvolvido para investigar a aplicação de **Reinforcement Learning como camada adaptativa sobre controladores PID clássicos**, com foco em rastreamento de trajetória de **AGVs (Automated Guided Vehicles)**.

A solução utiliza um agente de Reinforcement Learning para ajustar dinamicamente os ganhos do controlador PID durante a operação, buscando melhorar a precisão e a estabilidade do rastreamento sob diferentes condições de trajetória.

O projeto prioriza **baixa complexidade computacional, interpretabilidade, reprodutibilidade e compatibilidade com estratégias de controle industrial**.

---

## Descrição / Contexto

Controladores PID tradicionais normalmente utilizam ganhos definidos previamente. Em cenários nos quais as condições de operação variam, uma sintonia fixa pode não apresentar o mesmo desempenho em todas as situações.

A proposta deste projeto é adicionar uma camada adaptativa baseada em Reinforcement Learning:

```text
Trajetória do AGV
       ↓
Erro de Rastreamento
       ↓
Controlador PID
       ↓
Ação do AGV
       ↓
Estado do Sistema
       ↓
Agente RL
       ↓
Ajuste dos Ganhos PID
       ↓
Novo Ciclo de Controle
```

O agente atua como uma camada de adaptação sobre o controlador clássico, mantendo a estrutura PID como elemento central da estratégia de controle.

---

## 🧭 Origem do Projeto

O projeto nasceu em dezembro de 2025 a partir da proposta documentada em [`PROJETO PROPOSTO.pdf`](PROJETO%20PROPOSTO.pdf), com a estrutura inicial de código descrita em [`Estrutura do Codigo.txt`](Estrutura%20do%20Codigo.txt):

```text
[ Ambiente AGV ]
      ↑       ↓
  Estado   Recompensa
      ↑       ↓
 [ Agente RL ]
      ↓
 Ajuste de Ganhos PID
```

A evolução seguiu três versões, cada uma aditiva sobre a anterior:

1. **V1** — ambiente AGV, controlador PID e um agente no formato DQN (ainda placeholder).
2. **V2** — agente real com rede dual (policy + value) e Monte Carlo Tree Search.
3. **V3** — ataques à observação de estado, avaliação de robustez e treino robusto.

---

## 🎯 Objetivo

Desenvolver uma abordagem de **RL adaptativo para sintonia dinâmica de PID** aplicada ao rastreamento de trajetória de AGVs.

O projeto busca demonstrar:

- Ajuste adaptativo dos ganhos PID;
- Integração entre Reinforcement Learning e controle clássico;
- Adaptação a diferentes condições de trajetória;
- Melhoria da precisão do rastreamento;
- Melhoria da estabilidade do sistema;
- Baixa complexidade computacional;
- Arquitetura reproduzível;
- Aplicabilidade conceitual a ambientes industriais.

---

## 🔬 Linha de Pesquisa / Desenvolvimento

O que este projeto demonstra:

- Reinforcement Learning;
- Adaptive Control;
- PID Control;
- AGV Control;
- Trajectory Tracking;
- Robotics;
- Industrial AI;
- Controle adaptativo;
- Integração entre IA e controle clássico;
- Ajuste dinâmico de parâmetros;
- Arquitetura modular;
- Simulação de sistemas de controle;
- Desenvolvimento de soluções orientadas à reprodutibilidade.

### Foco técnico

- **Baixa complexidade** — a solução busca utilizar uma arquitetura de RL relativamente leve, evitando complexidade desnecessária para o problema.
- **Interpretabilidade** — o controlador PID permanece explícito, permitindo relacionar diretamente as ações do agente aos ganhos `Kp`, `Ki` e `Kd`.
- **Reprodutibilidade** — a arquitetura foi construída com foco em experimentação controlada e repetível.
- **Compatibilidade industrial** — a abordagem preserva um controlador clássico amplamente conhecido na indústria e adiciona uma camada adaptativa baseada em IA.

---

## 🏗️ Arquitetura

```text
                    ┌─────────────────────┐
                    │ Planned Trajectory  │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   AGV Environment   │
                    └──────────┬──────────┘
                               │
                               ▼
                       Tracking Error
                               │
                               ▼
                    ┌─────────────────────┐
                    │    PID Controller   │
                    │     Kp / Ki / Kd     │
                    └──────────┬──────────┘
                               │
                               ▼
                         AGV Dynamics
                               │
                               ▼
                          New State
                               │
                               ▼
                    ┌─────────────────────┐
                    │      RL Agent       │
                    │   Adaptive Layer    │
                    └──────────┬──────────┘
                               │
                               ▼
                      PID Gain Adjustment
                               │
                               └───────────┐
                                           │
                                           ▼
                                   Next Control Cycle
```

### PID adaptativo

A estrutura tradicional:

```text
PID
 ↓
Kp + Ki + Kd
```

é evoluída para:

```text
RL Agent
    ↓
PID Gain Adaptation
    ↓
Kp / Ki / Kd
    ↓
Trajectory Tracking
```

A principal característica da abordagem é permitir que os ganhos sejam ajustados dinamicamente em vez de depender exclusivamente de uma sintonia fixa.

### Módulos

| Módulo | Função | Teste |
|---|---|---|
| `env/agv_env.py` | ambiente AGV simulado (`AGVEnv`) | usado pelos testes e scripts |
| `agent/gains_actions.py` | espaço de ações de ajuste de ganho | — |
| `agent/dqn_agent.py` | agente V1 no formato DQN (placeholder) | — |
| `agent/network_v2.py` · `agent/mcts_v2.py` · `agent/pmcts_agent_v2.py` | rede dual, MCTS e agente Policy+Value MCTS (V2) | `main_v2.ipynb` |
| `adversarial/state_attacks.py` · `robust_eval.py` · `robust_training.py` | ataques à observação, avaliação comparativa e ambiente de treino robusto (V3) | `tests/test_adversarial.py` (10 testes, CI) |

### Versão 2.0 — Extensão de Arquitetura: Dual Network + MCTS

A V1 usava um agente no formato de DQN (`agent/dqn_agent.py`) que era essencialmente um
placeholder: `select_action` e `update` não tinham aprendizado real por trás. A V2 mantém a
V1 intacta e adiciona, ao lado dela, um segundo agente totalmente implementado, construído em
torno de uma rede dual e planejamento por busca em vez de um stub aleatório.

O que foi adicionado:

- **Dual Network** (`agent/network_v2.py`): um torso MLP compartilhado com duas cabeças — uma
  **Policy head**, que produz uma distribuição de probabilidade sobre as 7 ações de ajuste de
  ganho, e uma **Value head**, que estima o retorno esperado a partir de um estado.
- **Policy Network**: a policy head acima, usada para guiar a busca em árvore em vez de um
  softmax simples sobre Q-values.
- **Value Network**: a value head acima, usada para avaliar nós-folha durante a busca sem
  precisar simular o episódio até o fim.
- **Monte Carlo Tree Search** (`agent/mcts_v2.py`): uma busca estilo PUCT (no espírito do
  AlphaZero), adaptada de jogos de dois jogadores para um problema de controle de único
  agente — a árvore busca sobre sequências de ajustes de ganho PID, usando o próprio
  ambiente como modelo forward.
- **Policy+Value MCTS Agent** (`agent/pmcts_agent_v2.py`): une a rede dual e o MCTS em um
  agente treinado por atualizações estilo auto-jogo — a rede aprende a imitar a distribuição
  de visitas do MCTS (policy loss) e o retorno descontado observado (value loss).
- **Scripts de treino/avaliação**: `train_v2.py` e `evaluate_v2.py`, espelhando `train.py` e
  `evaluate.py` mas ligados ao novo agente; `main_v2.ipynb` espelha a estrutura de
  `main.ipynb` (imports → inicialização → loop de treino → resultados → benchmark V1 vs V2).

Por quê: adicionar MCTS sobre uma rede policy/value só faz sentido depois que as duas cabeças
produzem sinal útil — então a prioridade foi implementar primeiro um agente de rede dual de
verdade (fechando a lacuna deixada pelo stub vazio da V1) e só depois adicionar a busca por
cima — a mesma progressão usada em sistemas estilo AlphaGo/AlphaZero (rede policy+value
primeiro, busca em árvore depois).

```text
                    AGV Environment
                           │
                           ▼
                      State s
                           │
                           ▼
                 ┌───────────────────┐
                 │   Dual Network    │
                 │                   │
                 │ Policy Head p(a)  │
                 │ Value Head  V(s)  │
                 └─────────┬─────────┘
                           │
                     Policy + Value
                           │
                           ▼
                          MCTS
                           │
                           ▼
                     Best Action
                           │
                           ▼
                     PID Adaptation
                           │
                           ▼
                          AGV
```

| | V1 | V2 |
|---|---|---|
| Agente | Placeholder no formato DQN (sem update real) | Dual Network + MCTS |
| Decisão | aleatória / fallback no-op | busca em árvore guiada por priors aprendidos |
| Estimativa de valor | nenhuma | value head aprendida |
| Sinal de treino | nenhum (stub) | policy cross-entropy + value MSE |

### Versão 3.0 — Robust / Adversarial RL

A V2 escolhe *o melhor* ajuste de ganho quando a observação de estado é
confiável. A V3 pergunta: **e quando não é?** — ruído de LiDAR, erro de
encoder, perda de pacote, latência, *sensor spoofing*. O módulo
`adversarial/` ataca a observação (`s_t^adv = s_t + δ`) e mede/endurece a
robustez do controle.

O que foi adicionado:

- `adversarial/state_attacks.py` — perturbações sobre a observação:
  `gaussian_noise` (ruído de sensor), `bias` (offset de calibração),
  `dropout` (falha de um sensor), `Latency` (observação de k passos atrás)
  e `spoofing` — perturbação **adversarial** worst-case: dentro de uma bola
  L-infinito de raio `epsilon`, o `δ` que mais afasta a ação da política da
  ação nominal (busca, sem gradiente — a política é caixa-preta).
- `adversarial/robust_eval.py` — `compare(politicas, ataques)`: PID fixo vs.
  RL+PID vs. Robust RL, **nominal vs. cada ataque**, com métricas de
  rastreamento: erro médio absoluto, **IAE**, **ITAE**, retorno acumulado e
  **`perturbation_tolerance`** (maior `epsilon` de spoofing antes do retorno
  cair abaixo de 70% do nominal).
- `adversarial/robust_training.py` — `RobustAGVEnv` (drop-in de `AGVEnv` com
  observação perturbada durante o treino: ruído na maioria dos passos +
  spoofing adversarial numa fração).
- **`train_robust_v3.py`** — treina a mesma `DualPolicyValueNetwork` da V2
  por REINFORCE (com baseline da value head) contra o `RobustAGVEnv`, **sem
  MCTS no loop** (roda em segundos/minutos). `--nominal` gera o baseline
  treinado no ambiente limpo; sem flag, gera `agent_robust_v3.pt`.
- **`evaluate_robust_v3.py`** — compara PID fixo · política nominal ·
  política robusta sob todos os ataques (usa `robust_eval.compare`).
- `robust_rl_v3.ipynb` — matriz nominal×ataque, curva de degradação sob
  spoofing e o treino + comparação real das duas políticas.
- 10 testes (`tests/test_adversarial.py`) + CI (`.github/workflows/ci.yml`).

A coluna que faltava na tabela:

```text
               nominal      adversarial
PID fixo          ✓              ?
RL + PID (V2)     ✓              ?
Robust RL (V3)    ✓              ✓
```

A V3 preenche a coluna da direita — e o `perturbation_tolerance` quantifica
*quanto* de corrupção cada controlador aguenta antes de degradar.

---

## ⚙️ Funcionamento

O agente observa o estado do sistema de controle e utiliza essa informação para ajustar os parâmetros do controlador PID.

```text
Estado
  ↓
RL Agent
  ↓
Ação
  ↓
ΔKp / ΔKi / ΔKd
  ↓
Novo PID
  ↓
AGV
  ↓
Novo Estado
```

Dessa forma, o PID permanece responsável pelo controle, enquanto o agente de Reinforcement Learning atua como uma camada adaptativa.

### Pipeline de execução

```text
1. Inicialização do ambiente
        ↓
2. Definição da trajetória
        ↓
3. Inicialização do controlador PID
        ↓
4. Inicialização do agente RL
        ↓
5. Observação do estado
        ↓
6. Seleção da ação
        ↓
7. Ajuste dos ganhos PID
        ↓
8. Aplicação do controle
        ↓
9. Atualização do estado do AGV
        ↓
10. Cálculo do erro
        ↓
11. Atualização do agente
        ↓
12. Próximo ciclo
```

---

## 🧠 Verificação / Modelagem

A arquitetura foi desenvolvida para utilizar RL em uma função de ajuste incremental dos ganhos.

O agente pode observar variáveis relacionadas a:

- Erro de trajetória;
- Estado do AGV;
- Evolução do erro;
- Condições do controlador.

A ação está relacionada ao ajuste dos ganhos:

```text
Kp
Ki
Kd
```

O objetivo é encontrar configurações que proporcionem um melhor compromisso entre:

- Precisão;
- Estabilidade;
- Resposta do controlador.

| Camada | O que prova | Resultado |
|---|---|---|
| `tests/test_adversarial.py` (10 testes) | ataques de observação, avaliação comparativa e ambiente robusto da V3 | executados no CI (`.github/workflows/ci.yml`) |
| baseline PID fixo | referência independente do agente: `evaluate_v2.py` e `evaluate_robust_v3.py` comparam contra ganhos fixos | gerado localmente ao rodar os scripts |
| `main_v2.ipynb` · `robust_rl_v3.ipynb` | benchmark V1 vs V2 e matriz nominal × ataque | walkthrough em notebook |

---

## 🧪 Desenvolvimento Experimental

```text
V1 ambiente + PID + agente placeholder
   ↓
V2 rede dual + MCTS (agente real)
   ↓
V3 ataques à observação · avaliação · treino robusto (REINFORCE)
```

**Achado real (não plantado):** na revisão para a V2 constatou-se que o agente da V1 (`agent/dqn_agent.py`) era um placeholder — `select_action` e `update` não tinham aprendizado real. A correção foi implementar primeiro a rede dual com sinal de treino de verdade e só depois acrescentar a busca MCTS, mantendo a V1 intacta para comparação.

---

## 🛠️ Tecnologias

| Categoria | Tecnologia / Conceito |
|---|---|
| IA | Reinforcement Learning (Policy+Value, MCTS estilo PUCT, REINFORCE) |
| Controle | PID |
| Aplicação | AGV / Robotics |
| Problema | Trajectory Tracking |
| Abordagem | Adaptive PID Tuning |
| Ambiente | Simulação |
| Arquitetura | RL + Classical Control |
| Desenvolvimento | Python · NumPy · PyTorch · Matplotlib · Jupyter |
| CI | GitHub Actions (pytest) |

---

## 📊 Resultados

O repositório não publica números de desempenho medidos no README. As métricas de rastreamento implementadas (erro médio absoluto, IAE, ITAE, retorno acumulado e `perturbation_tolerance`) são calculadas por `adversarial/robust_eval.py` ao rodar `evaluate_robust_v3.py` ou `robust_rl_v3.ipynb`; os resultados dependem da dinâmica e das condições do ambiente simulado.

---

## 🖼️ Evidências

<p align="center">
  <a href="WgwboFNJaciEcSg6h4TKiz_1765909373968_na1fn_L2hvbWUvdWJ1bnR1L2Fndl9ybF9waWRfZGlhZ3JhbQ.webp"><img src="WgwboFNJaciEcSg6h4TKiz_1765909373968_na1fn_L2hvbWUvdWJ1bnR1L2Fndl9ybF9waWRfZGlhZ3JhbQ.webp" width="520"></a><br>
  <sub>Diagrama da arquitetura RL + PID para AGV.</sub>
</p>

<p align="center">
  <a href="Captura%20de%20tela%202025-12-16%20141932.jpg"><img src="Captura%20de%20tela%202025-12-16%20141932.jpg" width="380"></a>
  <a href="Captura%20de%20tela%202025-12-16%20141951.jpg"><img src="Captura%20de%20tela%202025-12-16%20141951.jpg" width="380"></a><br>
  <a href="Captura%20de%20tela%202025-12-16%20142035.jpg"><img src="Captura%20de%20tela%202025-12-16%20142035.jpg" width="380"></a>
  <a href="Captura%20de%20tela%202025-12-16%20142052.jpg"><img src="Captura%20de%20tela%202025-12-16%20142052.jpg" width="380"></a><br>
  <sub>Capturas de tela da versão inicial (16/12/2025).</sub>
</p>

---

## 🚀 Aplicações

O projeto é direcionado ao problema de **trajectory tracking de AGVs**, especialmente em cenários nos quais diferentes condições de trajetória podem exigir diferentes comportamentos do controlador.

A arquitetura pode ser explorada em situações como:

- Trajetórias retas;
- Curvas;
- Mudanças de trajetória;
- Diferentes condições de controle.

---

## 🔭 Visão de Longo Prazo

```text
RL + PID em simulação (V1)
   ↓
Dual Network + MCTS (V2)
   ↓
Robust / Adversarial RL (V3)
   ↓
Sim-to-Real · sensores reais · ROS
   ↓
Validação em AGV físico e implementação embarcada
```

---

## 🗺️ Roadmap

- **V1 — RL + PID em simulação** ✅ Concluída — `env/`, `agent/dqn_agent.py`, `train.py`, `evaluate.py`, `main.ipynb`.
- **V2 — Dual Network + MCTS** ✅ Concluída — `agent/*_v2.py`, `train_v2.py`, `evaluate_v2.py`, `main_v2.ipynb`.
- **V3 — Robust / Adversarial RL** ✅ Concluída — `adversarial/`, `train_robust_v3.py`, `evaluate_robust_v3.py`, 10 testes no CI.
- **Validação física / Sim-to-Real** ⏳ Planejada — listada em Próximos Passos.

---

## 🕓 Histórico e Mudanças

| Versão | Data | O que mudou |
|---|---|---|
| V1 | 2025-12-16 | Commit inicial, proposta, estrutura do código e capturas de tela |
| V2 | 2026-09-04 | Rede dual (policy + value) + MCTS para ajuste de ganhos |
| V3 | 2026-09-10 | Robust / Adversarial RL (ataques de observação, avaliação, treino REINFORCE) e workflow de CI |

---

## 🔮 Próximos Passos

Concluídos nesta versão: ✅ agente de Reinforcement Learning · ✅ ajuste adaptativo dos ganhos PID · ✅ rastreamento de trajetória de AGV · ✅ integração RL + PID · ✅ arquitetura orientada à baixa complexidade · ✅ estrutura interpretável · ✅ ambiente de simulação · ✅ foco em reprodutibilidade · ✅ base para evolução para aplicações físicas · ✅ V2: Dual Network (Policy + Value) + MCTS · ✅ V3: Robust / Adversarial RL.

Melhorias futuras:

- Validação em AGV físico;
- Integração com sensores reais;
- Sim-to-Real;
- Transfer Learning;
- Novos espaços de ação;
- Reward shaping avançado;
- Comparação com diferentes algoritmos de RL;
- Testes com trajetórias mais complexas;
- Otimização dos hiperparâmetros;
- Avaliação sistemática de robustez;
- Integração com ROS;
- Implementação embarcada;
- Comparação com métodos clássicos de sintonia PID;
- Aplicação em ambientes industriais mais complexos.

---

## ▶️ Como rodar localmente

```bash
# V1
pip install -r requirements.txt        # numpy, matplotlib, jupyter
python train.py
python evaluate.py

# V2 (adiciona torch)
pip install -r requirements_v2.txt
python train_v2.py                     # treina e salva agent_v2.pt
python evaluate_v2.py                  # compara com a baseline de PID fixo da V1

# V3 — Robust / Adversarial RL
python train_robust_v3.py --nominal    # baseline treinado no ambiente limpo
python train_robust_v3.py              # gera agent_robust_v3.pt
python evaluate_robust_v3.py           # PID fixo · política nominal · política robusta sob ataques

# Testes (os mesmos do CI)
pytest tests/test_adversarial.py -q
```

| Notebook | Conteúdo |
|---|---|
| `main.ipynb` | walkthrough V1 |
| `main_v2.ipynb` | imports → inicialização → loop de treino → resultados → benchmark V1 vs V2, com gráficos |
| `robust_rl_v3.ipynb` | matriz nominal × ataque, curva de degradação sob spoofing, treino e comparação das políticas |

---

## 📁 Estrutura do repositório

```text
Self_Evolving_RL_PID-AGV/
├── env/agv_env.py                 # ambiente AGV simulado
├── agent/
│   ├── dqn_agent.py               # agente V1 (placeholder no formato DQN)
│   ├── gains_actions.py           # ações de ajuste de ganho
│   ├── network_v2.py              # Dual Network (V2)
│   ├── mcts_v2.py                 # MCTS estilo PUCT (V2)
│   └── pmcts_agent_v2.py          # agente Policy+Value MCTS (V2)
├── adversarial/                   # ataques, avaliação e treino robusto (V3)
├── tests/test_adversarial.py      # 10 testes (CI)
├── train.py · evaluate.py         # V1
├── train_v2.py · evaluate_v2.py   # V2
├── train_robust_v3.py · evaluate_robust_v3.py   # V3
├── main.ipynb · main_v2.ipynb · robust_rl_v3.ipynb
├── requirements.txt · requirements_v2.txt
├── PROJETO PROPOSTO.pdf           # proposta original
├── Estrutura do Codigo.txt        # estrutura inicial planejada
├── rl_agent.rar                   # arquivo compactado enviado na versão inicial (16/12/2025)
├── *.jpg · *.webp                 # capturas e diagrama (ver Evidências)
└── .github/workflows/ci.yml
```

Os pesos treinados (`agent_v2.pt`, `agent_robust_v3.pt`) são gerados localmente pelos scripts.

---

## 📚 Documentação

| Documento | Conteúdo |
|---|---|
| [`PROJETO PROPOSTO.pdf`](PROJETO%20PROPOSTO.pdf) | proposta original do projeto |
| [`Estrutura do Codigo.txt`](Estrutura%20do%20Codigo.txt) | estrutura inicial planejada |
| [`robust_rl_v3.ipynb`](robust_rl_v3.ipynb) | walkthrough da V3 |
| [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | definição do CI |

---

## ⚠️ Limitações

- A abordagem atual é baseada em ambiente de simulação;
- Os resultados dependem da dinâmica e das condições utilizadas no ambiente;
- A aplicação em um AGV físico exige validação adicional;
- Transferência do agente da simulação para hardware real pode exigir ajustes;
- Diferentes trajetórias e dinâmicas podem demandar novas estratégias de treinamento;
- A implementação atual prioriza simplicidade e interpretabilidade em vez de arquiteturas RL mais complexas;
- O agente da V1 continua como placeholder (mantido para comparação); o aprendizado real está na V2 e na V3.

---

## Status

🟢 **Concluído** — a implementação estabelece a arquitetura principal de **Reinforcement Learning como camada adaptativa sobre controle PID**, com V2 (Dual Network + MCTS) e V3 (Robust / Adversarial RL). O projeto permanece como uma demonstração de **IA aplicada ao controle industrial e robótica**, explorando a combinação entre métodos clássicos de controle e técnicas modernas de aprendizado por reforço.

---

## Contexto / Observações

Projeto de portfólio em simulação, sem validação em hardware físico. Caso de uso de **adversarial reinforcement learning** da trilha de AI Security centralizada no **ThemisAI** (`core/adversarial_ml/`), alimentando o *robustness gate* do **Argus**. Ver também VisionGuard (adversarial vision), Credit Score (adversarial tabular) e Churn (robustness testing).

---

## 🔗 Projetos Relacionados

| Projeto | Relação |
|---|---|
| [ThemisAI](https://github.com/Yuri-Fernando/ThemisAI) | centraliza a trilha de AI Security (`core/adversarial_ml/`) |
| [OOP_Project (VisionGuard)](https://github.com/Yuri-Fernando/OOP_Project) | caso de adversarial computer vision da mesma trilha |

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

Sem licença definida no repositório; todos os direitos reservados ao autor.
