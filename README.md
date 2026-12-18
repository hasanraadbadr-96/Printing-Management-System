# Etezan Printing Management System

**C# · Windows Forms · SQL Server**  
Desktop software for managing print orders, materials and customer balances.

I founded Etezan Printing in Basra. One question from the shop shaped this application: **Which job needs attention next?** The dashboard brings unfinished orders and their deadlines together so the operator can decide what to print first.

## Follow an order through the code

| Question | Where to look |
| --- | --- |
| How does the operator see time left on active jobs? | [Active orders form](./forms%20And%20Contrls/Orders/From/frmActiveOrdersWithRemainingTime.cs) — list refresh, order details and WhatsApp actions |
| What information travels with an order event? | [Order notifier](./forms%20And%20Contrls/GlobalClasses/clsOrderNotifier.cs) — the event data includes order ID, product, price and delivery details |

## A typical print job

1. **Queue the order.** The operator checks pending work and the time remaining before delivery.
2. **Start production.** The order moves into progress. Material usage is calculated from the job settings, and low stock triggers an alert.
3. **Notify the customer.** WhatsApp updates cover production and completion. The operator can generate an invoice image with `System.Drawing`, save a local copy and share it.
4. **Follow up on payment.** Outstanding balances stay visible for monthly reminders. Managers can receive overdue payment alerts.

## Architecture

| Layer | Responsibility |
| --- | --- |
| Presentation | WinForms screens, filtering, context menus and order timers |
| Business logic | Status transitions, stock calculations and notification events |
| Data access | Reading and writing business records in SQL Server |

The desktop client stores display preferences locally and uses Windows Event Viewer for runtime diagnostics. Access logs track sign-ins and permissions.

## Roadmap

- [ ] Move selected SQL queries into stored procedures.
- [ ] Add language switching between Arabic and English.

**Hasan Raad Badr** · [GitHub](https://github.com/hasanraadbadr-96)
