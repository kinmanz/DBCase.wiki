T1: deal_id,deal_time,deal_type,deal_amount,deal_quantity,deal_instrument_id,counterparty_name,instrument_name

```
SELECT deal_id, deal_time, deal_type, deal_amount, deal_quantity, deal_instrument_id, counterparty_name,instrument_name
FROM deal
JOIN counterparty c ON deal.deal_counterparty_id = c.counterparty_id
JOIN instrument i ON deal.deal_instrument_id = i.instrument_id
```

Find new requirements and + instrument + counterpatry + token

Plan in project wiki

Dashreil has to work with nginx for assurance