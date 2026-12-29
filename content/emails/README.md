# Gift card emails

Copies of the two customised gift card notifications on the live shop (Settings → Notifications → Customer notifications). The shop is the source; update the copy here after editing there.

- `new-gift-card.liquid` → *New gift card*: the email with the code, to the recipient, or to the buyer when no recipient was filled in.
- `gift-card-receipt.liquid` → *Gift card receipt*: the buyer's copy when it was sent to someone else.

The photo is the product image `kadootjes.png` in Files; deleting that file breaks both emails.

Subjects:

```
🎁 {% if gift_card.recipient %}Verrassing! Je krijgt een cadeaubon van {{ gift_card.initial_value | money_without_trailing_zeros }}{% else %}Hoera, je cadeaubon van {{ gift_card.initial_value | money_without_trailing_zeros }} is er!{% endif %}
🎁 Je cadeaubon van {{ gift_card.initial_value | money_without_trailing_zeros }}{% if gift_card.recipient.nickname != blank %} voor {{ gift_card.recipient.nickname }}{% elsif gift_card.recipient.name != blank %} voor {{ gift_card.recipient.name }}{% endif %} {% if gift_card.send_on != blank %}staat klaar{% else %}is verstuurd{% endif %}
```
