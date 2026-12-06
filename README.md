# 🧠 NeuroSpiral — Biomarcadores Cinemáticos Digitais para Triagem Precoce de Distúrbios Motores

> Projeto desenvolvido para o **NeuroQuest 2026: Explorando a Ciência da Mente**  
> **Áreas:** Distúrbios Neurológicos • Neurociência Computacional • Neurobiologia

---

## 🔗 Links do Projeto

* **Aplicação Online (Demonstração Interativa):** [https://samariagomes.github.io/neurospiral/](https://samariagomes.github.io/neurospiral/)
* **Repositório Oficial (Código-Fonte):** [https://github.com/SamariaGomes/neurospiral](https://github.com/SamariaGomes/neurospiral)

---

## 🎯 Visão Geral

O **NeuroSpiral** é uma ferramenta web interativa que transforma o clássico teste clínico da **Espiral de Arquimedes** em uma avaliação cinemática quantitativa e acessível. Executado diretamente no navegador sem necessidade de hardware especializado ou instalação, o sistema captura coordenadas espaço-temporais $(x, y, t)$ a ~60 Hz e extrai biomarcadores motores objetivos em tempo real.

---

## 🧬 Fundamentação Neurobiológica

Distúrbios neurodegenerativos do movimento, como a **Doença de Parkinson**, frequentemente apresentam perda de **60% a 80% dos neurônios dopaminérgicos** na *substantia nigra pars compacta* antes que o diagnóstico clínico seja estabelecido.

* **Desequilíbrio dos Núcleos da Base:** A depleção de dopamina no estriado reduz a excitabilidade da **via direta** (receptores $D_1$) e desinibe a **via indireta** (receptores $D_2$).
* **Inibição Tálamo-Cortical:** O resultado é a hiperatividade do Globo Pálido Interno ($GPi$) e da *substantia nigra pars reticulata* ($SNr$), aumentando o tônus inibitório GABAérgico sobre o tálamo e reduzindo a ativação do **Córtex Motor Primário ($M_1$)**.
* **Manifestação Motora:** Essa disfunção produz sinais clássicos mensuráveis no traçado da espiral: **tremor de repouso (4–6 Hz)**, **bradicinesia** (lentidão na execução), **micrografia** (redução progressiva de amplitude) e perda de fluidez (*jerk*).

---

## ⚙️ Metodologia e Engenharia Matemática

O motor analítico do NeuroSpiral converte o traçado cartesiano $(x_i, y_i, t_i)$ em coordenadas polares contínuas $(r_i, \theta_i)$ em relação à espiral ideal $r(\theta) = a + b\theta$, extraindo quatro métricas principais:

| Biomarcador | Cálculo Matemático | Correlato Fisiológico |
| :--- | :--- | :--- |
| **Desvio Radial (RMSE)** | $\sqrt{\frac{1}{N}\sum_{i=1}^{N} (r_{real,i} - r_{ideal}(\theta_i))^2}$ | Dismetria e controle motor cerebelar/estriatal |
| **Velocidade Angular Média** | $\omega = \frac{\sum \vert{}\Delta \theta\vert{}}{\Delta t_{total}}$ (rad/s) | Bradicinesia e hipoativação da via direta |
| **Frequência de Tremor** | Transformada Discreta de Fourier (DFT) sobre o erro radial $e(t)$ | Oscilações patológicas tálamo-corticais (4–6 Hz vs. 8–12 Hz) |
| **Índice de Fluidez (Jerk)** | Derivada discreta de segunda ordem do erro radial | Suavidade da modulação motora em $M_1$ |

### Funcionalidades da Interface
* **Captura Interativa:** Suporte a mouse, trackpad e telas sensíveis ao toque (`Pointer Events API`).
* **Simulador de Padrões Clínicos:** Modelos matemáticos embutidos (*Controle Saudável*, *Tremor 5 Hz* e *Bradicinesia + Micrografia*) para validação e demonstração instantânea.
* **Visualização Espectral/Temporal:** Gráfico dinâmico do desvio radial ao longo do tempo via Chart.js.

---

## 🗂️ Estrutura do Projeto

```text
neurospiral/
├── index.html    # Aplicação completa (Interface HTML5 Canvas, estilos CSS3 e motor cinemático JS)
└── README.md     # Documentação científica, arquitetura matemática e referências