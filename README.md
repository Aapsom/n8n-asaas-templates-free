# Free n8n templates for Asaas billing (Pix, boleto, recurring)

Six free n8n workflows for companies that bill through **Asaas** in Brazil. Import the JSON in n8n (**Workflows → Import from File**), fill the `Config` node and add your credentials. Every workflow has sticky notes explaining setup.

| File | What it does |
|---|---|
| `01-asaas-pix-automatico-failure-alert.json` | Alerts your team when a Pix Automático authorization or debit fails (Asaas webhook) |
| `02-asaas-overdue-recovery-sequence.json` | Overdue reminder sequence (day 1, 3 and 7) with Pix copy-and-paste code |
| `03-asaas-delinquency-dashboard-sheets.json` | Daily delinquency snapshot in Google Sheets with aging buckets |
| `04-asaas-ai-billing-assistant-chat.json` | AI chat agent: identifies the customer, lists open invoices, returns the Pix code, hands off to a human |
| `05-asaas-daily-reconciliation-sheets.json` | Daily reconciliation: Asaas payments vs. your invoice list, exceptions tab and alert |
| `06-asaas-churn-risk-ai-retention-approval.json` | Churn radar: scores subscriptions, drafts a retention email with AI, sends only after your approval |

Test everything in the **Asaas sandbox** first.

## Want retries for declined Pix Automático debits?
Asaas allows up to 3 retries within 7 days, but your integration has to request each one. The **Kit Régua de Cobrança no n8n** (Portuguese) has two production workflows that request each retry on a valid date, email the customer and reconcile recovered vs. lost in Google Sheets, plus short video lessons and a setup guide: *(Hotmart link coming soon)*

---

## Em português
Seis workflows n8n grátis para quem cobra pelo Asaas. Importe o JSON, preencha o nó `Config`, cadastre as credenciais e teste na sandbox. Para retentativa de Pix Automático recusado com conciliação do que voltou, veja o **Kit Régua de Cobrança no n8n**: *(link da Hotmart em breve)*

## License
MIT. Not affiliated with Asaas or n8n.
