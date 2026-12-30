# Retro Arcade 🕹️

**🏆 IT Fair winner: the only winning project from the IT328 Network Principles course**

A multi-client online store for retro gaming consoles, accessories and games. It is built from scratch in Java on raw TCP sockets, with a custom text protocol, a multithreaded server and a retro-styled Swing interface.

![Two clients: one buys the last item and the other sees it sold out](media/live-stock.gif)

**[Watch the full demo](media/demo.mp4)** (about 40 seconds)

> This repository presents the project. The source code is not included and is available on request.

## Features

- **Connect:** join the server with a unique username. Duplicate names are rejected.
- **Browse:** 12 products in 3 categories, with stock levels that update live.
- **Cart:** add, update and remove items. The server checks stock before accepting an item.
- **Order:** all-or-nothing checkout. If one item is unavailable, nothing is deducted.
- **Order history:** each user sees only their own orders.
- **Cancel:** cancelling an order returns its items to stock.
- **Live updates:** every stock change is broadcast to all connected clients, so a sold-out item is disabled for everyone.

## How it works

```mermaid
flowchart LR
    C1[Swing client] <-->|TCP 5001| H1[ClientHandler thread]
    C2[Swing client] <-->|TCP 5001| H2[ClientHandler thread]
    H1 --> O[OrderManager]
    H2 --> O
    H1 --> I[InventoryManager]
    H2 --> I
    O --> I
```

- **One thread per client.** The server accepts each connection and hands it to its own `ClientHandler`.
- **No overselling.** Placing and cancelling orders is synchronized on one shared `OrderManager`, so two clients cannot buy the same last item.
- **Responsive UI.** Connecting and listening run on background threads, and screen updates return to the Swing event thread.

### Protocol

Each message is one line of text, with fields separated by `|`.

| Client sends | Server replies |
|---|---|
| `CONNECT\|username` | `CONNECTED\|username` or `ERROR\|reason` |
| `GET_PRODUCTS` | `PRODUCTS\|id,name,category,stock,price\|...` |
| `CART_ADD\|productId\|qty` | `CART_ADD_RESULT\|SUCCESS\|productId\|qty` or `CART_ADD_RESULT\|FAILED\|productId\|reason` |
| `PLACE_ORDER\|id:qty;id:qty` | `ORDER_RESULT\|SUCCESS\|orderId\|timestamp\|total` or `ORDER_RESULT\|FAILED\|reason` |
| `GET_ORDERS` | `ORDERS\|record\|record\|...` |
| `CANCEL_ORDER\|orderId` | `CANCEL_RESULT\|SUCCESS\|orderId` or `CANCEL_RESULT\|FAILED\|orderId\|reason` |

After an order is placed or cancelled, the server also sends `STOCK_UPDATE|productId|stock` to all clients.

## Screenshots

![Store screen](media/store.png)

| Home | My orders |
|---|---|
| ![Home screen](media/home.png) | ![Orders screen](media/orders.png) |

## Limitations

Data is kept in memory, so products and orders reset when the server restarts. Users are identified by username only, with no passwords, and traffic is not encrypted.

## Team

Built for IT328 (Network Principles) at King Saud University by:

- Ghala Alharbi ([GitHub](https://github.com/ghalaIter))
- Sara Almazroa ([GitHub](https://github.com/saraalmazroa), [LinkedIn](https://www.linkedin.com/in/sara-almazroa-61031a320/))
- Dana Alturaifi ([GitHub](https://github.com/danalturaifi), [LinkedIn](https://www.linkedin.com/in/dana-alturaifi-b31472293/))
- Allolo Aljunaydil ([GitHub](https://github.com/Allolo-ksu20))

---

Product names and images belong to their respective owners and are used for educational purposes only.
