# 🩺 Guia Médico, Farmacológico & Protocolos Clínicos

Em situações de emergência isolada, a indisponibilidade de assistência hospitalar especializada exige acesso imediato a informações clínicas confiáveis. O **Nexus N.O.M.A.D.** inclui um módulo médico de referência farmacológica e protocolos de trauma acessível em /drug-reference e /conditions.

---

## 💊 1. Bulário Tático e Dicionário de Fármacos (/drug-reference)

O sistema conta com um banco de dados de substâncias ativas, nomes comerciais e princípios farmacológicos:

### Informações Padronizadas por Medicamento:
* **Classe Terapêutica:** Antibióticos, analgésicos, anti-inflamatórios, anestésicos locais, sedativos e hemostáticos.
* **Posologia e Dosagem de Emergência:** Cálculo de doses por peso corporal (mg/kg) para adultos e crianças em cenários de atendimento pré-hospitalar.
* **Vias de Administração:** Oral, intramuscular (IM), intravenosa (IV), subcutânea e tópica.
* **Contraindicações Absolutas:** Alergias cruzadas, insuficiência renal e riscos gestacionais.

---

## ⚠️ 2. Verificador de Interações Medicamentosas Perigosas (/drug-reference/interactions)

A administração concomitante de múltiplos medicamentos em ambiente de crise pode ser fatal. A ferramenta de interações cruzadas permite ao operador selecionar dois ou mais fármacos e receber um alerta visual imediato:

* 🔴 **Grave / Crítica:** Risco de parada cardíaca, choque anafilático ou depressão respiratória. Bloqueio imediato recomendado.
* 🟡 **Moderada:** Monitoramento contínuo de sinais vitais requerido.
* 🟢 **Sem Interação Significativa Conhecida:** Administração permitida sob acompanhamento.

---

## 🩹 3. Protocolos Clínicos de Trauma e Primeiros Socorros (/conditions)

Fichas rápidas de conduta passo a passo baseadas nas diretrizes de Medicina Tática de Combate (TCCC) e Primeiros Socorros em Áreas Remotas:
* **Controle de Hemorragias Massivas:** Aplicação correta de torniquete tático e curativo compressivo.
* **Manejo de Vias Aéreas:** Cânula nasofaríngea, tração de mandíbula e posição lateral de segurança.
* **Tratamento de Choque Hipovolêmico:** Reposição de fluidos e manutenção de temperatura corporal.
* **Tratamento de Fraturas e Queimaduras:** Imobilizações improvisadas e prevenção de infecção por queimaduras térmicas e químicas.
