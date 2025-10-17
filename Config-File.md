## Base
### Required
- `baseURL`: Your site url.
- `languageCode`: Your site language.
- `title`: Your site name.
- `theme`: Your site theme. You should set to `chord`.

### Example
```toml
baseURL = 'https://icysamon.com/'
languageCode = 'ja-jp'
title = 'Hugo Theme Chord'
theme = 'chord'
```

## permalinks
- `post`: Your post slug.
- `page`: Your page slug.

### Example
```toml
[permalinks]
  post = '/post/:year/:month/:slug/'
  page = '/:slug/'
```

## Params
### Header
#### License
- `svg`: License icon directory.
- `text`: License content.
- `weight`: Order.

##### Example
```toml
[[params.license.terms]]
  svg = 'svg/license.svg'
  text = 'Terms 1'
  weight = 10

[[params.license.terms]]
  svg = 'svg/license.svg'
  text = 'Terms 2'
  weight = 20

[[params.license.terms]]
  svg = 'svg/license.svg'
  text = 'Terms 3'
  weight = 30
```

### Footer
- `copyright`: copyright information.
- `year`: The year when the site is created.

#### Example
```toml
year = '2025'
copyright = 'icysamon'
homepageurl = 'https://icysamon.com/'
```