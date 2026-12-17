# ÆRAM — Artes HD & Balanceamento Remoto (CDN)

Esta pasta permite atualizar remotamente em **todos os celulares já instalados** sem precisar gerar ou enviar um novo APK:
1. **Artes HD das Cartas (`manifest.json` + `.webp`)**
2. **Balanceamento de Batalha, Custos & Drops (`balance.json`)**

## Como Subir / Atualizar o `balance.json` no GitHub (`Kllum/aeram-assets`)
1. Baixe o arquivo `balance.json` desta pasta (`cdn-assets/balance.json`).
2. Abra seu repositório público `https://github.com/Kllum/aeram-assets` e clique em **Add file -> Upload files** (se for atualizar depois, basta subir o novo `balance.json` por cima!).
3. Quando você pedir para ajustar **custos, drops, recompensas, ou status/efeitos de cartas na batalha**, basta subir o `balance.json` atualizado — **todos os celulares aplicam as mudanças automaticamente ao abrir o jogo** (ou tocando em *Sincronizar Artes* nas Configurações).

## O Que Dá Para Ajustar no `balance.json` (Zero Reinstalação!)
- **`economy`**:
  - Multiplicadores de Ouro/Essência da Campanha (`campaignGoldMultiplier`, `campaignEssenceMultiplier`)
  - Multiplicadores de Treino XP e Fusão (`xpGoldMultiplier`, `xpEssenceMultiplier`, `fusionGoldMultiplier`, `fusionEssenceMultiplier`)
  - Preços do Mercador Diário (`merchantCardCosts`, `merchantShardCosts`, `merchantTomeGoldCost`, `merchantRefreshCosts`) e pacotes (`packGoldCosts`).
- **`drops`**:
  - Limiares de Pity por fase/raridade (`pityThreshold`, `stagePityThresholds`), estágio mínimo de Lendárias (`legendaryMinStage`)
  - Bônus de Carta Verde (`commonCardGoldBonusPct`, `commonCardLuckBonusPct`), Pacto de Risco (`riskPact*`), Baú do Reino (`kingdomChestTokenChancePct`) e Collector na Fase 50 (`stage50Collector*`)
  - Tabelas de pesos de drop por fase (`stageWeightsByTier`) e por pacote (`packWeightsById`).
- **`cards`**:
  - `baseAttack`, `maxHealth`, `defense`, `speed`, `critChance` de qualquer carta
  - `value`, `unlockStar`, `effectType`, `requiredSymbols` e textos das `skills` de batalha.

## Passo a Passo para Artes HD (`manifest.json`)
- Todas as 291 artes HD + `manifest.json` já estão hospedadas em `https://raw.githubusercontent.com/Kllum/aeram-assets/main/`.
- Para trocar uma arte ou ícone visual, suba o novo `.webp` com o mesmo nome e rode `gradle :app:generateCdnManifest` para atualizar o `manifest.json`.
