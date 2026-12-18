# etracker Lead to Sale Confirmation API (unofficial) – Server-side GTM Tag Template

An **unofficial** server-side Google Tag Manager tag template for the
[etracker Lead to Sale Confirmation API](https://ws.etracker.com/openapi/leadsale.yaml). It confirms orders
sent to etracker as leads (status *lead* becomes *sale*) or cancels orders, e.g. when the payment arrives or a
refund is made.

Orders can be sent to etracker with the companion template
[etracker Conversion API (unofficial) – Server-side](https://github.com/mbaersch/etracker-capi-server) or with the etracker code
in the browser.

This template is not affiliated with or supported by etracker.

[![Template Status](https://img.shields.io/badge/Community%20Template%20Gallery%20Status-published-green)](https://tagmanager.google.com/gallery/#/owners/mbaersch/templates/etracker-leadsale-server) ![Repo Size](https://img.shields.io/github/repo-size/mbaersch/etracker-leadsale-server) ![License](https://img.shields.io/github/license/mbaersch/etracker-leadsale-server)

## Setup

1. Import `template.tpl` in your server container under *Templates → Tag Templates → New → ⋮ → Import*.
2. Create a tag, enter the **account ID** and add a trigger for the events that confirm or cancel orders.

The account ID is the number shown in the etracker account settings next to the domain. It is not the account
key (`data-secure-code`) of the tracking code.

![Tag configuration](res/etracker-lead-template.jpg)

## Actions

| Action | Request |
|---|---|
| Automatic (default) | `refund` cancels the order, all other events confirm it |
| Confirm order | `orderConfirmation` |
| Cancel order | `orderCancellation` |

The order number is `transaction_id` of the event or the value of *Order number*. Events without an order
number are not sent.

## Notes

- etracker responds with 200 for unknown order numbers and account IDs as well. Whether a confirmation or
  cancellation worked is only visible in the order reports of etracker: a confirmed lead keeps its values
  under *Order* and gets the same values under *Lead to Sale*, not under *Purchase*.
- The API needs no authentication: the account ID and the order number are enough. Treat order numbers in
  URLs and logs accordingly.
- The order number is sent base64 encoded in the URL path. Order numbers whose base64 form contains a `/`
  cannot be sent: etracker rejects an encoded `/` and ignores the order with an unencoded one. The tag fails
  for them with a message in the console. This only happens with `?` or some non-ASCII
  characters; order numbers with other ASCII characters, e.g. letters, digits, `-`, `_` and `.`, are not affected.

## Debugging

The tag fails if etracker responds with a status other than 2xx, e.g. for an account ID that is not a number,
or if the order number cannot be sent (see above).
Errors are written to the console in preview mode, prefixed with `[etracker Lead to Sale tag]`.

## Permissions

| Permission | Scope |
|---|---|
| Reads event data | any |
| Sends HTTP requests | `https://www.etracker.de/api/v6/orderConfirmation/*`, `https://www.etracker.de/api/v6/orderCancellation/*` |
| Logs to console | debug mode only |

## Development

The tests in the `___TESTS___` section of `template.tpl` run in the GTM template editor (*Tests → Run
tests*). For quick local checks of the template logic there is a Node runner with a minimal emulation of
the sandbox APIs:

```bash
node res/run-tests.js            # VERBOSE=1 also prints the logToConsole output
```

It does not replace the test run in GTM: the real sandbox, permissions and API behavior are only checked
there.

## License

[Apache License 2.0](LICENSE)
