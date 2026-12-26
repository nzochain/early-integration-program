# NZOChain — Early Integration Program

**Documentação pública e exemplos de integração REST da infraestrutura de segurança Web3 NZOChain.**

> **Percurso principal:** [site NZOChain](https://nzochain.com/) → [página Early Integration](https://nzochain.com/early-integration/) → este repositório.  
> Documentação oficial: [https://docs.nzochain.com/](https://docs.nzochain.com/)

**Versão:** 2.1.0 · **Data:** 2026-12-26

Idioma técnico principal: [README.md](./README.md) (inglês).

---

## Estado do produto (resumo)

- RiskScore: heurísticas, regras e sinais multi-fonte. Não é um modelo de IA/ML treinado.
- Scans: on-demand; reavaliação heurística a cada 4h; re-scan agendado opt-in a cada 6h.
- **18 redes EVM** para RPC, scans, contratos e revogação.
- **4 mainnets** no âmbito de Real-Time Monitoring (`ethereum`, `bnb`, `polygon`, `base`). A cobertura live ainda não está verificada. Esta lista é distinta do conjunto Forensics (`ethereum`, `bnb`, `polygon`, `arbitrum`).
- **Solana:** capacidade nativa Base58 (`solana`, `solana-devnet`) para SOL, SPL Token e Token-2022. Não é uma rede EVM.
- SDK oficial: não publicado. Integração via REST com `X-API-Key`.
- Webhook live: apenas `revocation.completed`.

## Preços B2B (referência)

| Plano | Preço/mês | API calls/mês | Simulações/mês |
|---|---:|---:|---:|
| Free | $0 | 4.000 | 0 |
| Starter | $49 | 100.000 | 1.000 |
| Growth | $149 | 300.000 | 5.000 |
| Business | $499 | 1.000.000 | 25.000 |
| Enterprise | Negociado | Negociado | Negociado |

A quota mensal é aplicada no limite contratado (`429 RATE_LIMIT`). Não há overage automático de 3×.

## Preços B2C

| Plano | Preço/mês | Wallets |
|---|---:|---:|
| Free | $0 | 1 |
| Basic | $4.99 | 3 |
| Pro | $9.99 | 10 |
| Premium | $19.99 | 50 |

Pagamento B2C: crypto on-chain. Stripe B2C e NOWPayments desactivados. Stripe B2B activo.

Detalhes: [PRODUCT-STATUS.md](./PRODUCT-STATUS.md) · [PRICING.md](./PRICING.md) · [QUICKSTART.md](./QUICKSTART.md)
