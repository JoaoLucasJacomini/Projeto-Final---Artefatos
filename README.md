# Agente Fiscal (CONF.IA) — técnico

Pipeline em Python para **auditoria fiscal** com conferência **Pedido × Nota (NFe)**,
regras configuráveis (YAML) e relatório HTML/CSV.

## Como rodar (local)
```bash
python -m venv .venv && . .venv/bin/activate  # Windows: .\.venv\Scripts\activate
pip install -r requirements.txt
python cli.py --pos data/pos --notas data/notas --out artefatos
```
Os artefatos serão gerados em `./artefatos`.

## Estrutura
```
agente_fiscal/
  ingestion/        # leitores CSV / (XML demo)
  transform/        # normalização
  matching/         # matching pedido×nota
  rules/            # engine de regras (YAML)
  audit/            # scoring/prioridade
  reporting/        # relatório HTML + CSV
data/
  pos/              # pedidos (CSV)
  notas/            # notas (CSV ou XML demo)
```
