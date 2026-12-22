# VM Guia Clínico — Guia Prático de Ventilação Mecânica

Aplicação web estática e responsiva de apoio beira-leito para consulta rápida e cálculo seguro de parâmetros de **ventilação mecânica (VM)** em adultos.

## Funcionalidades

- **Calculadoras Rápidas**
  - **Peso Corporal Predito (PBW) & Volume Corrente (VC):** fórmula ARDSNet (`4` a `8 mL/kg`, com destaque para `6 mL/kg`).
  - **Mecânica Respiratória:** Driving Pressure (ΔP), Pressão Resistiva (`Ppico − Pplatô`), Complacência Estática (`Cest`), Resistência de Vias Aéreas (`Rva`) e **Constante de Tempo expiratória (`τ = Rva × Cest`, com `3τ`)**, com alertas de segurança (`ΔP > 15`, `Pplatô > 30`, `Ppico > 40`, `Rva > 10 cmH₂O/L/s`).
  - **Relação PaO₂/FiO₂ (P/F):** classificação de Berlim para SDRA (`PEEP/CPAP ≥ 5 cmH₂O`) e alerta de prona quando `P/F < 150`.
  - **Gradiente Alvéolo-Arterial P(A-a)O₂:** equação completa do gás alveolar (`QR = 0,8`), seleção de altitude, FiO₂ e cálculo do valor esperado pela idade (`Idade/4 + 4`).
- **Decisão Inicial: VNI vs. VMI**
  - Checklist interativo, contraindicações absolutas e relativas, configuração inicial de CPAP/BiPAP e critérios de IOT.
- **Contextos Clínicos Específicos**
  - Pulmão normal, **Asma Grave**, **DPOC Exacerbado**, **SARA/SDRA** (tabelas `PEEP Baixo`, `ALVEOLI` e `LOVS`), **Perioperatório (SAESP 2024 + escore ARISCAT)**, **Paciente Obeso** e **Trauma & Emergência**.
- **Experiência & Tema**
  - **Modo escuro** (detecção automática do sistema + alternância persistida em `localStorage`) e layout responsivo otimizado para celular/tablet/desktop.
- **Assincronias Paciente-Ventilador**
  - Catálogo interativo com **9 exemplos visuais em SVG** e filtros por fase (*Disparo, Fluxo, Ciclagem, Expiração*): disparo ineficaz, duplo disparo, **disparo reverso (entrainment)**, **atraso de disparo (> 100 ms)**, auto-disparo, fluxo insuficiente, **fluxo excessivo (overshoot)**, **expiração incompleta (auto-PEEP)** e ciclagem prematura/tardia, além do alerta de **IA > 10%**.
- **Simulador de Ventilação Mecânica**
  - Monitor interativo em tempo real (modelo pulmonar RC linear) com modos **VCV** e **PCV**, **4 cenários clínicos** (*Pulmão Normal, SDRA, DPOC e Asma Grave*), controles de `Cest`, `Rva` e `PBW`, **3 curvas sincronizadas** (*Pressão com `Palv` tracejada, Fluxo e Volume*), manobras de **Pausa Inspiratória (3 s)**, **Pausa Expiratória (3 s)** e **Congelar/Retomar**, alertas de proteção em tempo real e **gasometria didática estimada**.
- **Sedação, Analgesia e Cuidados**
  - Tabela de fármacos (incluindo Dexmedetomidina, Propofol, Midazolam, Fentanil, Morfina, Remifentanil e Cisatracúrio) e *bundle* de prevenção de PAV (inclui aspiração segura, MDI com espaçador a 15–30 cm do Y e troca de circuito apenas se necessário).
- **Desmame & Complicações**
  - Critérios de aptidão, Teste de Respiração Espontânea (TRE, repouso ≥ 24 h se falha), classificação (Simples/Difícil/Prolongado), *cuff-leak test*, uso da VNI no desmame (ERS/ATS) e resumo de PAV, VILI, P-SILI e **VIDD / MRC < 48/60**.

## Revisão Clínica Aplicada

O conteúdo foi padronizado com base nas referências mais atualizadas, corrigindo divergências e erros tipográficos encontrados entre manuais:

- **Tabelas PEEP/FiO₂ (`ALVEOLI` e `LOVS`):** corrigidas conforme *ARDSNet ALVEOLI (2004)* (`PEEP 12–24 cmH₂O` a partir de `FiO₂ 0,30`) e *LOVS (2008)*.
- **P(A-a)O₂:** corrigida para incluir o quociente respiratório (`PaCO₂ / 0,8`), FiO₂ e altitude.
- **Asma grave:** meta de `Pplatô < 30 cmH₂O` (Sarmento et al., 2ª ed. 2022) e alerta contra morfina/meperidina.
- **DPOC exacerbado:** alvo conservador de `SpO₂ 88–92%` (BTS/TSANZ 2022).
- **SDRA:** `VC 4–6 mL/kg PBW` (iniciar em 6), `FR ≤ 35 rpm`, `ΔP ≤ 15 cmH₂O`, posição prona `≥ 16 h/sessão` se `P/F < 150`.
- **VNI pós-extubação:** alinhada à diretriz *ERS/ATS* (facilitadora/preventiva recomendadas; resgate curativo tardio desaconselhado).
- **Aspiração subglótica (PAV):** corrigida para VM prevista **`> 48 h`**.
- **Mecânica respiratória:** `Cest` normal `50–80 mL/cmH₂O`, `Rva` normal em VM `4–10 cmH₂O/L/s` e adição da constante de tempo expiratória (`τ = Rva × Cest`).
- **Priorização de evidência mais recente:** onde manuais de 2015 divergem de diretrizes mais atuais (ex.: `SpO₂ 93–97%` e `VC 5–7 mL/kg` na DPOC), foram mantidas as metas atualizadas (`SpO₂ 88–92%`, BTS/TSANZ 2022; `VC 4–6 mL/kg`, Sarmento et al. 2022).

## Estrutura do Projeto

```text
.
├── index.html      # Aplicação completa (funciona direto no GitHub Pages)
├── server.js       # Servidor HTTP Node.js sem dependências (porta 3000)
├── package.json    # Scripts dev / start / build / lint
├── metadata.json   # Metadados do aplicativo
└── README.md       # Documentação do repositório
```

## Como Executar

### 1. Abrir diretamente no navegador
Basta abrir o arquivo `index.html` no navegador (não requer etapa de build).

### 2. Via Node.js (local / servidor)
Requer Node.js ≥ 20:

```bash
npm run dev
```

O servidor iniciará em `http://localhost:3000` (com endpoint de saúde em `/health`).

### 3. Deploy no GitHub Pages
1. No repositório do GitHub, acesse **Settings → Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch principal (`main`) e a pasta **`/ (root)`**.
4. Salve — o arquivo `index.html` será publicado automaticamente.

## Referências Principais

- Sarmento GJV, Carr AMG, Scatimburgo MM (eds.). *Princípios e Práticas da Ventilação Mecânica em Adultos*. 2ª ed. Manole, 2022.
- Carvalho CRR, Ferreira JC, Costa ELV (eds.). *Ventilação Mecânica: Princípios e Aplicação*. Atheneu, 2015.
- Diretrizes Brasileiras de Ventilação Mecânica (AMIB / SBPT).
- ARDSNet / ALVEOLI (NEJM, 2004) & LOVS (JAMA, 2008).
- ERS/ATS Clinical Practice Guidelines: Noninvasive Ventilation for Acute Respiratory Failure (2017).
- ATS/ESICM/SCCM Clinical Practice Guideline: Mechanical Ventilation in Adult Patients with ARDS.
- BTS / TSANZ Oxygen Therapy Guidelines (2022).
- Guérin C et al. PROSEVA Study (NEJM, 2013).
- SAESP — Ventilação Mecânica Perioperatória (2024).

## Aviso Clínico

Este aplicativo tem caráter estritamente **educacional e de apoio à decisão clínica**. Não substitui a avaliação médica individualizada, a monitorização contínua à beira do leito nem os protocolos institucionais vigentes.