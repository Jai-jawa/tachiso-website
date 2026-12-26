# Tachiso website

The Tachiso online catalogue. Customers browse, build an enquiry list and send it on WhatsApp. There is no online payment.

- `index.html`: the pages, styles and script
- `data.js`: every product, with its code, name, category and prices
- `img/`: product photos, named by product number
- `insta/`: cover pictures of the Instagram posts on the home page. The list is `posts` in `index.html`
- `hero.jpg`: the large photo on the home page

There is no build step. To change a price, edit the product's line in `data.js`: `mrp` is the MRP and `price` is the selling price (`null` when there is none). `"confirm":true` shows the "to confirm" tag; delete it once the price is settled.
