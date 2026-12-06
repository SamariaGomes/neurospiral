# 🧠 NeuroSpiral — Biomarcadores Cinemáticos Digitais para Triagem Precoce de Distúrbios Motores

> Projeto desenvolvido para o **NeuroQuest 2026: Explorando a Ciência da Mente**  
> **Áreas:** Distúrbios Neurológicos • Neurociência Computacional • Neurobiologia

---

## 🎯 Visão Geral

O **NeuroSpiral** é uma ferramenta web interativa que transforma o clássico teste clínico da **Espiral de Arquimedes** em uma avaliação cinemática quantitativa e acessível. Executado diretamente no navegador sem necessidade de hardware especializado, o sistema captura coordenadas espaço-temporais $(x, y, t)$ a ~60 Hz e extrai biomarcadores motores objetivos em tempo real.

🔗 **Acesse a Demonstração Online:** `[INSIRA AQUI O LINK DO SEU GITHUB PAGES]`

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
| **Velocidade Angular Média** | $\omega = \frac{\sum |\Delta \theta|}{\Delta t_{total}}$ (rad/s) | Bradicinesia e hipoativação da via direta |
| **Frequência de Tremor** | Transformada Discreta de Fourier (DFT) sobre o erro radial $e(t)$ | Oscilações patológicas tálamo-corticais (4–6 Hz vs. 8–12 Hz) |
| **Índice de Fluidez (Jerk)** | Derivada discreta de segunda ordem do erro radial | Suavidade da modulação motora em $M_1$ |

### Funcionalidades da Interface
* **Captura Interativa:** Suporte a mouse, trackpad e telas sensíveis ao toque (`Pointer Events API`).
* **Simulador de Padrões Clínicos:** Modelos matemáticos embutidos (*Controle Saudável*, *Tremor 5 Hz* e *Bradicinesia + Micrografia*) para validação e demonstração instantânea.
* **Visualização Espectral/Temporal:** Gráfico dinâmico do desvio radial ao longo do tempo via Chart.js.

---

## 🚀 Como Executar Localmente

Nenhuma instalação ou servidor é necessário:

1. Clone este repositório ou baixe o arquivo `index.html`.
2. Abra o arquivo `index.html` em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).
3. Partindo do ponto azul central, desenhe sobre a espiral pontilhada ou utilize os botões de simulação.

---

## ⚠️ Ética e Pesquisa Responsável

Esta aplicação possui caráter estritamente **educacional, experimental e de triagem cinemática preliminar**. Variáveis periféricas (como atrito do dispositivo, fadiga muscular e ergonomia) afetam a captura do traço. O **NeuroSpiral não substitui avaliação médica especializada nem fornece diagnóstico clínico**.

---

## 📚 Referências Científicas

1. Pullman, S. L. (1998). *Spiral analysis: a new technique for measuring tremor with a digitizing tablet*. Movement Disorders, 13(S3), 85–89.
2. Saunders-Pullman, R., et al. (2008). *Validity of spiral analysis in early Parkinson's disease*. Movement Disorders, 23(4), 531–537.
3. Kandel, E. R., Koester, J. D., Mack, S. H., & Siegelbaum, S. A. (2021). *Principles of Neural Science* (6th ed.). McGraw-Hill.
4. DeLong, M. R., & Wichmann, T. (2007). *Circuits and circuit disorders of the basal ganglia*. Archives of Neurology, 64(1), 20–24.