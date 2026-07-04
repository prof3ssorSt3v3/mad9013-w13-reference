# Setting up for Tailwind

1. install tailwind in new project folder.

```sh
npm install tailwindcss @tailwindcss/cli
```

2. Add the import for Tailwind to the main `input.css` file

```css
@import 'tailwindcss';
```

3. Add things like custom colors to `input.css`

```css
@theme {
  --color-primary: hsl(200, 50%, 50%);
}
```

4. Run the command to compile tailwind from `input.css` to `output.css`

```sh
npx @tailwindcss/cli -i ./input.css -o ./dist/output.css --watch
```

5. Add the link to the `dist` version of the css into the HTML.

```html
<head>
  <link rel="stylesheet" href="./dist/output.css" />
</head>
```
