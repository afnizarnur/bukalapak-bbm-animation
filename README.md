<div align="center">
  <img src=".github/icon.svg" width="64" alt="">
  <h1>BBM Animation</h1>
  <p>Ready-made CSS animations for Bukalapak on BBM Shopping.</p>
  <br>
  <img src=".github/shot.png" width="100%" alt="The preview page with the bounce animation and its code">
</div>

## Install

Copy [animation.css](assets/css/animation.css) into your project, or [animation.scss](assets/css/animation.scss) if you use Sass.

## Use

Add a class to the element you want to move:

```html
<div class="bounce"></div>
```

| Class | For example |
| :-- | :-- |
| `bounce` | An item was added to the cart |
| `slideLeft`, `slideRight`, `slideUp`, `slideDown` | Showing a page overlay |
| `fadeIn`, `fadeOut` | Showing or hiding something |
| `flyInDown`, `flyOutDown` | Dropping something in or out |

The classes repeat forever, because they were made for the preview page. Remove `infinite` to play one once.

## Develop

Open `index.html` to see them all with their code. Edit the `.scss` files, then compile them to `.css`.

## License

© [Afnizar Nur Ghifari](https://afnizarnur.com)
