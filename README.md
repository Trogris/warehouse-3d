# Fiscaltech · Armazém 3D

Dashboard de visibilidade 3D do armazém da Fiscaltech — visualização em tempo real de estoque por zona, endereçamento e produto.

## 🗺️ Zonas do Armazém

| Zona | Descrição | Localização |
|---|---|---|
| **Rack 15** | Porta-Paletes Principal | Salão principal · 14 bays · 3 níveis A/B/C |
| **Rack 12** | Porta-Paletes Recebimento | Área de entrada · 6 bays · 2 níveis A/B |
| **EST 1–4** | Estantes Grandes | Salão principal · níveis A–H |
| **ALMOX** | Almoxarifado Interno | Sala fechada · MP · PL · MP · PV · RP |

## 🎨 Código de Cores

| Cor | Zona |
|---|---|
| 🟢 Verde | PV — Produto para Venda |
| 🔵 Azul | MP — Matéria Prima |
| 🟣 Roxo | PL — Produto para Locação |
| 🔴 Vermelho | RP — Reparados |

## 🖱️ Controles

- **Arrastar** → Rotacionar câmera
- **Scroll** → Zoom in/out
- **Botões +/−** → Zoom controlado
- **Click** → Selecionar posição e ver produtos
- **2× Click** → Focar câmera na posição
- **Botões de zona** → Navegar entre áreas
- **Ícone painel** → Abrir/fechar sidebar

## 📁 Estrutura

```
fiscaltech-warehouse-3d/
├── index.html          ← Dashboard 3D principal
├── README.md
├── data/
│   ├── produtos.json   ← Dados de estoque (atual: exportado manualmente)
│   └── schema.json     ← Schema de integração com Protheus
├── assets/
│   └── planta-baixa.pdf
└── docs/
    └── architecture.md ← Arquitetura de integração Protheus
```

## 🔌 Roadmap de Integração

### Fase 1 — Atual
- Dados estáticos embutidos no HTML via exportação manual do Protheus

### Fase 2 — Próxima
- `data/produtos.json` atualizado via script que consome API REST Protheus
- Refresh automático a cada N minutos

### Fase 3 — Completa
- WebSocket ou polling para atualização em tempo real
- Alertas automáticos (aging, quarentena, saldo mínimo)
- Integração com módulo de Endereçamento (SBF/SBE)

## 🛠️ Tecnologias

- **Three.js r128** — renderização 3D WebGL
- **Vanilla JS** — sem framework
- **API REST Protheus** — fonte de dados (fase 2+)

## 📊 Dados Atuais

- **927 produtos** cadastrados
- **249 posições** mapeadas com endereçamento real
- **4 zonas** de produto: PV · MP · PL · RP

---

*Fiscaltech · Araucária/PR*
